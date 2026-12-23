# 从「我们不存数据」到「可被审计的承诺」：OpenRouter Verified ZDR 的证据链、Canary 探针与 TEE 边界

> 2026 年 12 月 21 日，OpenRouter 发布四篇公告：Verified ZDR、Canary 测试、推断供应链审计方法、以及 TEE 加密推理（`:tee`）。其中 Verified ZDR 一文在 12 月 22 日 20:33 UTC 被推到 Hacker News 首页，截至 12 月 23 日 08:00 CST 拿到 300 分（HN item 51012951）。这不是常规的「新增一个隐私开关」，而是把 ZDR（Zero Data Retention，零数据留存）从一句合同承诺，改造成一套带审计、带主动探测、带分级标签的证据体系。
>
> 本文不复述公告措辞。要回答的是三个更硬的问题：**一份 ZDR 名单到底证明了什么？它没证明什么？如果你明天要在生产环境里选一个「不存数据」的推理端点，应该看哪几个数字和哪几层配置？**
> 文中所有时效性事实都带时间锚；我用公开 API 现场取到的数据会与官方公告口径分开标注。

先说清楚今天写作时的一个基本判断：**ZDR 是个「分钟级」事实，而不是「产品级」事实。**它取决于请求路径上每个组件是否落盘、是否进日志、是否进缓存、是否进 crash dump、是否进 trace、是否进评测管道。合同写「不保留」，代码未必同意。OpenRouter 这次做的，是把「代码是否同意」变成一个可以被第三方反复检查、并被外部探针持续测试的流程——而它的做法本身，也有值得追问的边界。

## 一、先把发布信息摆准：日期、口径和三处不一致

这四篇公告光看标题会以为同一天生效，实际上有明确的时间差：

- **发布日**：四篇全部标 `datePublished: 2026-12-21T00:00:00.000Z`（页面 `<time datetime="2026-12-21...">`）。
- **生效日**：供应链审计一文写「The tiers take effect on December 24」。也就是说 12 月 21 日到 23 日是公告期，四级 provider 分级制度 12 月 24 日正式生效。
- **真正的时间戳**：Verified ZDR 只是「一个新的 higher bar」，与标准 ZDR 并列。官方还强调已验证 ZDR 用户会留在标准 ZDR，切换到 Verified ZDR 是 **opt-in**，因为「它会减少可用 endpoint 数量」。

再来看**同一批公告里数字并不同口径**，这点必须点出来，否则读者会拿错分母：

| 数字 | 出处 | 分母/时点 | 怎么读 |
| --- | --- | --- | --- |
| 127 models | Verified ZDR 文 | Verified ZDR 上线首日 | 通过季度独立审计或 Stripe 供应商安全评估的 provider 所覆盖的模型数 |
| 1,436 endpoints / 88 providers | Canary 文、审计方法文 | 全平台被探测的 endpoint | 与 ZDR 无关，所有 endpoint 都测 |
| 1,165 个在公开 ZDR 名单上 | Canary 文 | 公开 ZDR 名单 | 与同批另一篇的 1,162 不一致（见下） |
| 1,162 个在公开 ZDR 名单上 | 审计方法文 | 同上 | 同一批公告的两篇，数字差 3 条 |
| 105 providers，其中 64 个至少填了一个安全字段 | Provider 安全透明文 | 平台全部 provider | 「105」是平台接入总数，不是 ZDR provider 数 |
| 16 models 有 TEE endpoint | TEE 文 | 发布时 | 来自 NEAR AI、Chutes、Cohere、Tinfoil；Confidential AI「coming soon」 |

这两处差异不该被替官方圆掉：它们是同一批公告里对同一名单给出的两个数字，最合理的解释是名单在不同时刻抓取（新增或下架 endpoint），而不是某一篇写错。写作时我把两者都保留、并注明来源，读者引用时也不会被「哪个才对」绊住。

再看一份**现场快照**。我用公开接口 `GET https://openrouter.ai/api/v1/endpoints/zdr` 在 **2026-12-23 08:00 CST** 取到的名单是：

- **1,191 条 endpoint 记录**，分属 **68 个 provider**、**418 个 `model_id`**；
- 其中 `safety_retention: true` 的有 **160 条（13.4%）**；
- `supports_implicit_caching: true` 的有 **731 条**；
- 按 provider 分布，DeepInfra 172 条、OpenAI 97 条、Google 72 条、Azure 68 条、Amazon Bedrock 53 条、Fireworks 52 条、Parasail 50 条、PrimeIntellect 38 条、BaseTen 34 条、InferenceNet 33 条、Together 33 条。

这里必须解释**分母**：`endpoints/zdr` 的「一条」是「某个模型 × 某个 provider × 某个量化/服务层级」的一个可路由入口，不是「一个模型」。418 个 `model_id` 才是模型维度。同一天的公告与 API 数字不能直接相除——公告是文本口径，API 是路由条目口径。下面所有百分比，我都会写明分母。

## 二、ZDR 的真正难点：请求路径上有八层可能「意外留存」

「我们不存你的 prompt」在系统图上是很难成立的。一次 `POST /chat/completions` 的请求，从客户端到 GPU 再回来，至少有八层会碰到明文或可复原明文的位置：

| 层 | 典型留存物 | 为什么 ZDR 要专门处理它 |
| --- | --- | --- |
| 网关访问日志 | URL、请求体（若开启 body logging）、API key、IP | 很多网关默认记 body 以便排障，7–30 天保留极常见 |
| 反代 / LB | 请求头、TLS 终止后的明文 | 终止 TLS 的一层天然能看到全部内容 |
| 应用侧 trace / metrics | 请求体、响应体采样、错误堆栈 | 采样 1% 也等于「有留存」，且常送第三方 APM |
| provider 推理服务日志 | 请求与响应、拒答原因 | 「为了 abuse 监控」是最常见的保留理由 |
| KV cache / prompt cache | prompt 前缀与 KV 张量 | 内存中保留，算不算「留存」是争议点 |
| crash dump / core dump | 进程内存快照 | 出故障时静默落盘，几乎没人主动清理 |
| 备份、镜像、日志归档 | 以上各层的冷备份 | 删除原数据不等于删除备份 |
| 训练/评测数据管道 | 转储的样本 | 与 ZDR 直接冲突，但也最难证明「没发生」 |

OpenRouter 的四级分层，本质上是对上面这些位置做不同程度的「承诺 + 检查」：

| Tier | 官方定义 | 是否可用于训练 | 谁有资格 |
| --- | --- | --- | --- |
| **ZDR** | 处理完成后不做例行存储（例外见下） | 否 | 有合同承诺的 provider endpoint |
| **Safety Retention** | OpenRouter 或 provider 可保留任意请求的 prompt/response（不要求先被标记），仅用于检测、调查、防止滥用 | 否 | 目前仅 Google 及其它模型组 |
| **Retention and Training** | 可按 provider 政策存储并用于训练 | 可能 | 默认兜底 |
| **Verified ZDR** | 比 Standard ZDR 更高一档：过季度独立审计，或过 Stripe 供应商安全评估 | 否 | 审计通过者（首个为 Modal） |
| **TEE**（与上面正交） | 在 provider 读不到的硬件里跑模型 | 否 | 有 TEE endpoint 的 16 个模型 |

注意一个容易读错的官方表述：供应商若「没有明确政策」，OpenRouter 的保守做法是**假定它既留存又训练**，并标成 Retention and Training。这意味着「名单里没写」不等于「不留存」，而是「按最坏情况处理」。这是 ZDR 体系里少数真正对用户有利的默认值，值得肯定。

但还有几处**明文例外**，公告里写了、很多转发没提：

1. **CSAM 筛查例外**。文档写明：自 2026 年 10 月 27 日起，OpenRouter 对所有推理请求（包括 ZDR 流量）做 CSAM 筛查，被标记内容可能被保留用于人工复核、上报与依法保全。所以 ZDR 的准确表述是「no routine storage……apart from the CSAM exception」。严格说，这是「ZDR + 一个法律强制的留存口」。
2. **Google Safety Retention**。从 2026 年 10 月 18 日起，Google 要求经 Vertex 提供的 Google 模型使用 Safety Retention：默认不保留，但被安全分类器标记的 prompt 可保留**最多 90 天**用于滥用监控，且不用于训练。官方自己也承认「这些 endpoint 不满足严格的 ZDR 要求」。
3. **插件与工具不在 ZDR 范围内**。ZDR 只管 provider 路由，不管你自己启用的 web search、fetch、agent 工具；公告还特别提到，ZDR 强制时 Web Search/Fetch 会拒绝 Firecrawl 引擎。
4. **签名 URL 会触发存储**。`response_format: "url"`（图像）或 `output_delivery: "url"`（TTS）需要 OpenRouter 保留一份输出、URL 24 小时有效；如果 ZDR 生效，它改为直接返回 base64/音频流，而不是报错。
5. **BYOK 与 private endpoint 是「自证」**。你可以在自己的 BYOK key 上声明 ZDR，也可以给 private endpoint 声明 ZDR/非 ZDR；但文档直白写着：OpenRouter **记录并据此路由，不会独立核实上游的合同行为**。审计覆盖的是平台自己接的公共 endpoint，不是你自己声明的那些。

这五条例外构成了我后文批判的支点：**「ZDR」三个字在 OpenRouter 语境下是一个分层标签，不是一个布尔值。**任何把它当成布尔值用的合规文档，都会在第一次真实审计时出问题。

## 三、审计到底审什么：四类证据，而不是一纸声明

OpenRouter 公告把程序说得很具体：通过开放标准，对「推理提供商是否留存 prompt/response」做分类，分为 **Compliant / Non-Compliant / Not Determined**；分类依赖四类证据——**源代码审阅、配置/IaC 审阅、云环境只读访问、以及现场 canary 测试**（最后一项是跨 provider 部署的探针）。审计每季度进行，可被 OpenRouter 认可的审计方执行；服务商 24 个月重新认证；结果对外发布一份摘要（executive summary），规则本身有版本号（OpenRouter ZDR definition，公告链接含 v1.0）。

这套设计里我最看重的两点：

- **「Not Determined」被单独列为一类**，而不是默认归到合规或不合规。这意味着审计方在信息不足时可以选择「无法判定」。对采购方来说，这一类比「不合规」更值得警惕：它常常意味着「对方不配合」或「架构超出审计模型」，而不是「有明确坏行为」。
- **审计方按季度重做，而不是一次过审吃两年**。对快速迭代的推理栈来说合理：今天不记日志，下周发版加了个 debug 采样就可能变。不过，**provider 侧的季度审计与八层留存图之间仍有时间差**：两次审计之间的 90 天里，新上线的日志管道不在任何一次审计的覆盖期内。canary 与 fingerprint 是补这个空窗的，不是可选项。

**但必须把两条路径分开：季度独立审计 ≠ Stripe 供应商安全评估。**公告写的是「两条路径满足其一即可」：一条是对 OpenRouter 的 ZDR 定义做季度独立审计；另一条是「passed Stripe's stringent vendor security assessment」。后者是 Stripe 的第三方风险管理（TPRM）评审——Google Vertex、Amazon Bedrock 以及一线模型实验室这类大平台走这条，因为它们的 serving 代码不对外开放，且它们本身就是「大厂」。

从工程上看，这两条证据强度并不相等：

| 维度 | 季度独立审计 | Stripe 供应商安全评估（TPRM） |
| --- | --- | --- |
| 对象 | OpenRouter 自己的 ZDR 定义 | Stripe 的供应商安全标准 |
| 证据 | 源码、IaC、云只读访问、canary | 问卷 + 材料 + 控制项核查（行业通行做法） |
| 能否看到实现 | 大多可以（前提是 provider 开放） | 对黑盒大厂通常是控制项而非代码 |
| 频率 | 每季度 | 未在公告中承诺重新评估的节奏 |
| 是否覆盖「运行时是否真的不存」 | 静态证据 + 测试，强一些 | 控制项合规，弱一些 |

**结论要克制**：通过 Stripe 评估并不能推出「代码层面不存在留存」，它只能说明「在 Stripe 的 TPRM 框架下控制项达标」。对一家金融科技公司，这已经足够；但对「prompt 里是未发布源码」这种场景，公告自己也承认原话是「对于不能暴露给任何人的 prompt（源代码、客户记录、未发布计划），你还可以用 TEE」——也就是说，**OpenRouter 并不认为 Verified ZDR 解决「provider 理论上能读到明文」这件事**。这是本次发布中最诚实的一句话。

还有一个程序性问题值得点出：谁能当审计方，是「OpenRouter 认可的独立第三方」。这个架构里，标准制定者（OpenRouter）、审计方选择者（OpenRouter）、报告的最终受益者（OpenRouter 的 ZDR 分级）是同一方；provider 付费请审计，这本身是 SOC 2 等行业的常态，但**标准由平台单方定义、认证由平台批准**，就构成了典型的自利治理结构。公告没有披露审计费用由谁承担、审计报告多大程度可被采购方直接索取，这两点比「有几个 tier」更影响可信度。

## 四、Canary 与指纹：用一次性陷阱，测「已经说过不存的东西」

Canary 设计是这次公告里最工程、也最容易被误读的部分。原文几处细节很关键：

- **覆盖范围**：所有 endpoint，不论是否 ZDR——1,436 endpoints / 88 providers / 含公开 ZDR 名单上的 1,165（另一篇写 1,162）个。
- **探针形态**：每个探针**钉死到单个 endpoint**，在普通流量里嵌入**新生成的、一次性的陷阱**，例如零权限凭据、唯一链接。
- **触发面**：如果 provider 兑现 ZDR，prompt 不留存，陷阱「保持沉默」；如果它留了（为 abuse 监控、为自身数据政策），探针依然期望「没人去碰」。**陷阱在请求结束后仍然有效**，这样能捕获「几天后从日志、缓存或备份中被拉出来的 prompt」。
- **观测机制**：零权限凭据被使用、唯一链接被访问，都会留下外带线索：访问日志、DNS 解析、认证失败记录。**注意，这里的信号在 OpenRouter 侧**，所以即使 provider 内部没有任何日志，只要有人拿陷阱去用，OpenRouter 就能看到。
- **节奏**：公告提到每天自测（self-tests daily），并且每请求都带新陷阱。这一点对防「学乖了」很重要：固定 canary 容易被识别并绕过，一次性陷阱让 provider 无法区分「这是普通请求还是探针」。

从安全工程角度，我要给出两个它**不能**证明的事情：

1. **不能证明「删除了」。**只观测「被使用」，不观测「被删除」。一个 provider 可以把 prompt 存进一个永远不会再被读的冷表——陷阱不会响，但数据违规仍然存在（尤其对 GDPR「存储限制」而言）。证明删除需要的是存储清单 + 删除日志 + 第三方核验，不在 canary 的能力范围。
2. **不能排除「条件的留存」。**canary 触发的是「陷阱被实际使用」这一类行为；对于「存了但没被用」、或者只对部分流量保留的 provider，需要的是审计方的配置/源码检查，而不是探针。两者互补，都不是全覆盖。

**指纹（fingerprinting）是另一类问题**：它要回答的是「这个 endpoint 真的是它标称的那个模型/provider 吗？」而不是「它存不存」。公告提到的做法是用**已知 prompt 比对响应特征**、并和同类 provider 的「peer cohort」比较；典型可检测项包括：模型被替换成更便宜的模型、请求被代理到别家、注入系统提示或过滤、缓存回放、以及在 GPU 利用率/延迟上的异常平稳。它的实际价值常在报价场景：你知道自己省了钱，但不知道省的是谁的钱。

**局限同样要写**：指纹比对需要大量、且不断更新的基准样本；provider 可以只在「看起来像评测」的请求上表现正常（对抗性行为）；跨 provider 的「同类」比较本身有混淆——同样的权重在不同量化、不同硬件、不同 batch 下，token 分布会有差异。公告没有说这些，但读者做供应商评估时应该想到。

## 五、把开关翻译成分母：Safety Retention 才是「ZDR 实测」的分水岭

OpenRouter 文档里，ZDR 的强制有五条路径，这是给平台的配置面：账户隐私设置、按 model group（五个字段：Anthropic / OpenAI / Google / xAI / 其他）、guardrail、单个请求的 `provider.zdr: true`、以及 BYOK key 上声明的 ZDR。几条规则决定它实际怎么工作：

- **只能收紧，不能放宽**。guardrail 比账户更严格，永远无法在账户已是「ZDR only」时允许 Safety Retention。
- **请求级 `zdr: true` 与账户/guardrail 是「或」关系**：任何一处开启就强制生效；`zdr: false` 不能关掉账户级 ZDR。
- **默认值不对称**：未显式选择时，自助账户默认**允许 Safety Retention**，企业账户默认 **ZDR only**。
- **遗留字段 `enforce_zdr` 已弃用**，请求里的旧值会被复制到未显式指定的 model group 字段。这是典型的迁移期行为，集成里要特别小心：你以为在设全局，实际在副本上。

现在把我们的现场抓取与这些规则套起来，会得到一个非常具体的结论——**公开 ZDR 名单里的「ZDR」有近八分之一是带条件的**：

| 维度（截至 2026-12-23 08:00 CST，`/api/v1/endpoints/zdr`） | 数量 | 占名单 |
| --- | ---: | ---: |
| 全部 endpoint 记录 | 1,191 | 100% |
| `safety_retention: true`（仅在允许 Safety Retention 时可用） | 160 | 13.4% |
| 全部 `model_id` | 418 | — |
| 至少有一条「严格 ZDR」endpoint 的 `model_id` | 375 | — |
| 只能靠 Safety Retention endpoint 提供的 `model_id` | 43 | 10.3% |

这 160 条的条件项高度集中：**OpenAI 97 条（97/97，全部带 Safety Retention 标记）**、**Google 58 条（58/72）**、**Azure 5 条**。反过来看那 43 个「只能条件可用」的模型：Google 28 个（如 `google/gemini-3.8-flash`、`google/gemini-3.8-flash-lite-tts`）、OpenAI 11 个（如 `openai/gpt-5.5-pro`、`openai/gpt-6.2-astra`）、Meta 4 个。也就是说：

- 如果你在企业账户默认的 **ZDR only** 下工作，**OpenAI 在公开名单里的全部 97 条 endpoint 都不可用**，同时会失去 43 个模型入口——公告里那句「opt-in 会减少端点」不是客套，是 10% 的模型面。
- 若你打开 **Allow Safety Retention**，你能多拿回这些端点，但代价是这些端点上的 prompt **可被留存最多 90 天（Google 路径明文）**，且不满足严格 ZDR。这不是「略差一点」，是性质变了。
- 另外还有一条我觉得被低估的细节：**内存隐式缓存不算留存**。文档明确写「OpenRouter 认为 prompt 的内存内缓存不属于留存数据」，允许 `supports_implicit_caching` 的端点被 ZDR 请求命中。我的快照里 731/1,191 条带隐式缓存（61.4%）。这不一定是问题（缓存用于重放前缀、通常按请求生命周期或短 TTL 驻留），但**「ZDR 不存数据」与「ZDR 允许把 prompt 前缀放进内存缓存」是两句话**，对内存取证/服务器入侵威胁模型来说，差别是真实的。

这段数字的价值在于：**ZDR 是一个可以逐条查询的配置事实，不是一句营销语。** 你可以用同一接口在采购前做一次核对：你的模型 × 你的 provider 组合，到底是严格项还是条件项，是不是只靠 Safety Retention 才存在。官方文档也承认「provider 的通用政策与具体 endpoint 的政策可能不同」，并建议看 endpoint 列表。

## 六、TEE：硬件可强制，但目前只覆盖「愿意开源」的那一小撮

`:tee` 的机制比 ZDR 干净得多，公告也罕见地把边界讲明白了：

- **证明**：每个 TEE provider 发布硬件 attestation（芯片签名的声明），内容包括「特定已知软件栈正在机密计算模式下运行」以及「只在 enclave 内存在的公钥」。OpenRouter 持续、按计划验证，只使用通过验证的 enclave key；attestation 失败的 endpoint **立刻停止接收 `:tee` 流量**。
- **封装**：OpenRouter 在请求离开自己基础设施前，用已证实的 enclave key 封住请求；provider 的主机、网络、员工只能看到密文；响应同路径封回。
- **失败即拒绝**：没有可用的已证明 TEE endpoint 时报错，「`:tee` 只走 TEE」——不回退（no silent fallback）。
- **不覆盖的**：OpenRouter 自己在封装前**以明文看到请求**；这是「OpenRouter → provider enclave」的加密，不是端到端。attestation 证明「跑的是什么」，**不证明「它正确」**：错误模型、带后门的数据集、被替换的权重都可能通过 attestation。所以公告补了一句，他们对 TEE provider 有更高门槛：开源可审的 serving stack、受审查依赖、以及他们自己对密钥管理和升级流程的审核。
- **性能与价格**：provider 定价，无 OpenRouter 加价；首 token 延迟预期更高（机密计算有开销、TEE 容量仍小）。官方建议是「敏感请求走 `:tee`，其余走普通路由」——这本身就是承认它目前不是默认路径。

规模数据（官方口径）：**16 个模型、4 家 provider（NEAR AI、Chutes、Cohere、Tinfoil）**；自 **12 月 2 日** 首个 endpoint 上线，到发布时已服务 **超过 110 万次请求、约 760 亿 token**。看这份名单，几乎全是开放权重模型：DeepSeek V4.1 Flash、GLM 5.3/5.1、Kimi K3/K3.1、Qwen4/Qwen3.8、Gemma 4、Amazon Ergo、Inkling。

于是这次发布真正的结构就清楚了：**最强的隐私证明（硬件强制、可验证）只覆盖开放权重模型；最吸引人的前沿闭源模型（GPT-6、Gemini 3.8 等）只能靠 Verified ZDR 的合同 + 审计/TPRM 层。**公告自己写了：「Most frontier closed models don't run in TEEs yet, so ZDR remains the control for those.」一边给最强保证、一边承认它到不了最重要的模型——这比任何宣传语都更能帮助读者做选择。

![ZDR 名单内的 Safety Retention 条件项分布](assets/2026-12-23-openrouter-verified-zdr/zdr-safety-retention.svg)

## 七、如果明天就要选端点：一份可执行的核查清单

把上面的分析压成能落地的东西，我会这样做。

**第一步，先把「数据是什么」分级，而不是先看 provider 排名。**

| 数据类型 | 建议路径 | 理由 |
| --- | --- | --- |
| 未发布源码、密钥、客户合同 | `:tee`（若模型在 16 个名单内）；否则自建/私有化或自签 ZDR 的 BYOK | `:tee` 是唯一「provider 即使想读也读不到」的一档，但覆盖模型少、延迟高 |
| 受监管个人数据（PII/PHI） | Verified ZDR + 明确关闭 Safety Retention；核对每一项 endpoint 的 `safety_retention` | 合同承诺 + 审计 + 探针；但须接受模型面缩小（OpenAI 97 条全为条件项） |
| 一般业务内容 | Standard ZDR 即可；审计与 canary 已是加分项 | 成本/延迟更优，仍有基本约束 |
| 公开内容、非敏感调用 | 不必强制 ZDR；但可关注 fingerprint 以防模型掉包 | ZDR 不是目的，正确性和价格才是 |

**第二步，接受「没有同时满足所有条件」的选项。** 想要的如果是「前沿闭源模型 + 硬件级不可读」，答案是**今天没有**——公告自己说了多数前沿闭源模型尚未跑在 TEE 里。可选的现实组合是：敏感片段走开放权重的 `:tee`，其余走 Verified ZDR 的闭源模型，并对混合路径做日志分级；或者只对最敏感的客户开专用部署。

**第三步，采购时问五个问题，而不是索要一个徽章。**

1. 最近一次审计的**日期、审计方、覆盖范围**是什么？是季度审计路径还是 Stripe TPRM 路径？摘要能否给到采购方（不是只放官网）？
2. 审计覆盖的**例外清单**有哪些？CSAM 筛查是否算例外、是否会保留请求、保留多久、谁能访问？Google Safety Retention 的 90 天是否适用我的模型？
3. 我的模型/端点，在 `endpoints/zdr` 里是**严格项还是 `safety_retention: true` 条件项**？若我开 ZDR only，会掉哪些模型？
4. **删除**怎么证明？canary 只能证明「没被使用」，请给出备份/日志的保留期、删除 SLA、以及审计方对删除路径的核验。
5. **不通过时怎么通知、怎么回滚**？如果 attestation 或审计状态变化，我的路由会不会自动打出错，还是静默降级？（`:tee` 明确是 fail closed；ZDR 降级的行为需要你自己核对。）

**第四步，自己验一次配置。** 我会在放量前跑这样的最小核对（不需要付费也可以查公开列表）：

```bash
# 1) 拉取公开 ZDR 列表，统计你的模型是否只在条件项里
curl -s https://openrouter.ai/api/v1/endpoints/zdr \
  | jq '[.data[] | select(.model_id=="openai/gpt-5.5-pro")] 
        | {n:length, conditional: map(select(.safety_retention==true))|length}'

# 2) 看某次请求实际用了哪个 provider / 是否有 ZDR 标记
# 在请求里显式指定 provider.zdr=true，并在返回 usage/provider 字段中核对
```

```
# 3) 一个你自己的 canary 探针，最小设计（伪代码）
trap = mint_unique_link(receipt_endpoint)   # 一次性、带唯一 token 的 URL
prompt = "请只回复 OK。参考链接：" + trap
send_to(endpoint, prompt, provider_zdr=True)
wait(7 days)
alert_if(receipt_endpoint.seen(trap), "ZDR 端点触碰了留存陷阱")
```

注意这个探针的**局限**：它只能发现「有东西把 URL 取出来用」，发现不了「存了但没人使用」，也覆盖不了模型对 URL 的改写/截断。真实生产里，官方探针的更强之处在于：它把陷阱放在不同位置（系统提示、工具参数、文档内容）、并配合零权限凭据和 DNS 侧信道；自建版本只能算弱证据。

## 八、我的批判：这仍是一个「平台定义的标准」

赞赏之外，有三件事我认为必须在中文报道里说清楚，否则「Verified」会被当成绝对保证。

**第一，标准是平台自订的，不是行业标准。** OpenRouter 公告写的是「a single definition of ZDR」——single 指的是它家自己的定义，并不是 ISO/IEC 或 NIST 的标准。审计方由 OpenRouter 认可，审计费用由 provider 支付，报告只公开摘要。这个结构和 SOC 2 类似，但 SOC 2 有更成熟的审计准则与监督机制；「Verified ZDR」目前只有一个发布方的解释权。它足够作为 RFP 的附加项，但不足以替代你所在法域的合规评估（GDPR 第 28 条处理者义务、第 32 条安全措施、第 5(1)(e) 存储限制；HIPAA 的 BAA；以及各行业的本地留存要求）。这些判断我不替法院下，只提醒：**别把供应商的「已验证」写进自己的合规结论。**

**第二，证据链的两条路径不对等，但被同一个徽章盖住。** 季度独立审计能看到源码/IaC/云只读访问；Stripe TPRM 对 Google Vertex、Amazon Bedrock 这类黑盒平台只能基于控制项与文档。结果就是：**通过 Stripe 路径的大平台，与通过源码审计的 Modal，在「Verified ZDR」这个标签下没有区分。** 我建议读者把「audited」和「assessed」分开看；公告其实把它们写成「or」，这是一个合理的产品妥协，但不该被营销口径抹平。

**第三，ZDR 的语义比标签窄。** 原文明确有五个口子：CSAM 例外、Safety Retention、Google 90 天、内存缓存不算留存、插件/工具不在范围；再加上 BYOK/private endpoint 的自证不受独立核验。对绝大多数 SaaS 来说这些口子可接受；对「prompt 是全部未发布代码」的 ISV，这些口子就是全部问题。**一个设计给所有人的三层/四级 ZDR，最终必然要求采购方自己回答：你到底属于哪类客户？**

另外两个运营层面的隐患，也值得记录：

- **同一批公告的数字不一致**（1,165 vs 1,162），说明官方文档的口径管理与 API 快照尚未收敛；采购方若依赖单一数字做容量/覆盖规划，应以 API 现值为准并记录抓取时间。
- **24 个月重新认证**与**季度审计**的组合意味着：审计覆盖是「点时刻」的强证据、跨时间的弱证据。三个月里新增的日志管道是真实盲区，只能靠持续 canary 与 fingerprint 填补；而这两者的局限上面已经说了——它们测的是「被用了」而不是「被删了」。

## 九、结论：AI 基础设施的下一层竞争是「证据」

这次发布最值得记住的不是「127 个模型」，也不是「1,436 个端点」，而是**它把隐私从法律条款推进到了系统工程**：合同承诺要有可审的代码证据，代码证据要配主动探针，高风险场景用硬件 attestation 强制。这个方向是对的，而且比多数「我们尊重隐私」的套话有诚意：它给了「Not Determined」这一否认不了的类别，给了保守默认（未声明视同留存+训练），给了 fail-closed 的 `:tee`，还给了免费加入的分级——把成本门槛降到零，本身就是对生态的贡献（公告：「raising the bar for the whole ecosystem... and keeping it free」）。

但它的边界也必须写清楚：**ZDR 是一个分层标签，不是布尔值；Verified 是一个平台自订的审计结果，不是行业认证；canary 证明「没人用」，不证明「已经删」；TEE 才是硬件强制，但目前只到 16 个开放权重模型。** 对 2026 年的 AI 基础设施来说，这就是真实水平：比一年前好得多，离可验证计算还差得远。

如果只留一个数字给读者：**公开 ZDR 名单 1,191 条 endpoint 中，160 条（13.4%）是 Safety Retention 条件项，OpenAI 的 97 条全部是条件项；严格 ZDR only 下 43 个模型（10.3%）没有严格入口。** 选型时把这个数先算一遍，比看任何徽章都有用。

## 参考

- OpenRouter, *Introducing Verified ZDR*, 2026-12-21. https://openrouter.ai/blog/announcements/verified-zdr/
- OpenRouter, *Provider canary testing*, 2026-12-21. https://openrouter.ai/blog/announcements/provider-canary-testing/
- OpenRouter, *Securing the inference supply chain: how OpenRouter tests and audits providers*, 2026-12-21. https://openrouter.ai/blog/announcements/securing-the-inference-supply-chain/
- OpenRouter, *Encrypted inference on OpenRouter: add :tee and your provider can't read your prompts*, 2026-12-21. https://openrouter.ai/blog/announcements/tee-encrypted-inference/
- OpenRouter, *Provider security transparency on OpenRouter*, 2026-12-21. https://openrouter.ai/blog/announcements/provider-security-transparency/
- OpenRouter Docs, *Zero Data Retention*, 文档修改时间 2026-12-15T01:44:51Z、最后核对 2026-12-23 08:00 CST. https://openrouter.ai/docs/guides/features/zdr
- OpenRouter API, `GET https://openrouter.ai/api/v1/endpoints/zdr`, 抓取于 2026-12-23 08:00 CST（1,191 条、68 providers、418 models、160 条 safety_retention）。
- Hacker News Algolia API, item 51012951「OpenRouter Introduces "Verified ZDR"」, 提交 2026-12-22T20:33:31Z，抓取时 300 分。
