# 95B 跑 1M 上下文：拆开 Mistral 5 "NemoChonk" 的混合注意力账本与改过的 MIT

2026 年 12 月 17 日，Mistral 在自家博客上挂出了 Mistral 5 系列的预览版：**Nano（95B 总参数 / 6.7B 激活）** 与 **Flash（422B / 24.1B 激活）**。不到两小时，Hacker News 讨论冲上首页，截至今早（2026-12-18 08:00，UTC+8）847 分。评论区最高赞的话题却和跑分无关——先是一群人吐槽"Flash 这个词被第四家厂商用了"，接着有人贴出 Hugging Face 上的 `params.json` 说："Gated DeltaNet、DeepSeek Sparse Attention、hyper connections、MTP，架构挺有意思。"

这正是 Mistral 5 值得写的原因。它不是一个用榜单数字堆出来的发布：官方博客通篇在讲"单位参数的智能"和"自研真实评测"，而**真正的技术信息藏在权重目录的三个文件里**——`params.json`、`README.md` 和 `LICENSE.md`。把这三份文件读一遍，才能看清 Mistral 在 1M 上下文、单卡部署和开源许可这三件事上分别做了什么取舍。

## 一、先对齐事实：两个 Preview，四组数字

官方博客和模型卡有几处口径需要并排看，避免把四舍五入当成规格：

| 项目 | Mistral 5 Nano | Mistral 5 Flash |
|------|----------------|-----------------|
| 总参数 | 95.2B（博客写 95B） | 422.1B（博客写 422B） |
| 激活参数 | 6.7B（博客写 7B） | 24.1B（博客写 24B） |
| 上下文 | 1,048,576 tokens | 1,048,576 tokens |
| 权重体积（safetensors 合计） | 63.3 GB（4 个分片） | 258.3 GB（13 个分片） |
| 专家量化 | MXFP4（`experts_fake_quant`） | MXFP4 |
| 官方最低硬件 | 1× H100 或 1× H200（FP8） | 8× H100 / 4× H200 / 2× B200 或 B300 |
| 模态 / 语言 | 文+图输入、文输出；约 50 种语言 | 同左 |
| 推理档位 | low / high / max，默认 high | 同左 |
| 许可证 | Mistral 5 Ecosystem Open-Weight License | 同左 |

这张表最反直觉的一行是权重体积：**Nano 的 63.3 GB 小于 H100 的 80 GB HBM**，而 Flash 的 258.3 GB 需要多卡张量并行。也就是说，"单卡可跑 1M 上下文"在 Nano 上是字面意义上成立的（至少权重放得下），在 Flash 上则是"8 张 H100 / 2 张 B200"级别的集群任务。这一点很重要，因为官方博客的口径是"Nano 可在单张 NVIDIA Hopper GPU 上运行"，模型卡写的是"H100 或 H200"——**不要把它读成消费级显卡可跑**；`params.json` 里的 MXFP4 专家权重是给 Hopper/Blackwell 的 FP4/FP8 路径准备的，官方推理实现是 Mistral 维护的 vLLM fork，不是 llama.cpp 之类的本地后端。

另一个容易被忽略的事实：这是 **Preview**。官方原文写的是"preview releases；more improvement coming soon"，权重目录名里也带着 `-Preview`。预览版意味着两件事：权重会被后续版本替换；第三方推理栈（vLLM 上游、SGLang、MLX 等）对这套架构的支持要滞后于 Mistral 自家 fork。后文会回到这个部署现实。

---

## 二、架构精读：`params.json` 里的五个关键词

Hugging Face 的 `params.json` 是一份很少见的"坦白"配置：它把层类型、稀疏注意力、MoE、残差、MTP 全部列了出来。逐个看：

### 1) 混合层模式：不是所有层都做注意力

Nano 72 层、Flash 92 层，`hybrid_layer_pattern` 形如 `M-M-M*EMEMEM*...*EMEM-M-`。其中 `M` 与 `E` 交替出现（还有 `*` 标记）。结合 `gdp` 字段——`n_qk_heads: 40`、`n_v_heads: 40`、`qk_head_dim: 128`、`v_head_dim: 64`、`conv_kernel_size: 4`、`output_gate: "mamba2"`、`num_householder: 3`、`decay.activation: "softplus"`——可以确认这一族是**带门控的线性注意力 / DeltaNet 变体**（社区按字段推测为 Gated DeltaNet 系），与全注意力层交错排布。

线性注意力层的好处是状态大小固定：没有随长度线性增长的 KV cache，长序列下每 token 的代价恒定。代价是"精确回忆"能力弱于全注意力，所以 Mistral 只让一部分层用稀疏全注意力（`dsa` 字段），其余层用线性状态。这是 2025 年以来开源长上下文模型的主流做法（Qwen3-Next、Kimi Linear 等走的也是混合线性注意力），Mistral 5 把它做到了 1M 上下文。

### 2) 稀疏注意力：DSA top-k 2048 + FP8

`dsa` 块（DeepSeek Sparse Attention 风格）写了几个关键数：`topk: 2048`、Nano 4 个索引头 / Flash 8 个索引头、`head_dim: 128`、`fp8_indexer: true`、`fp8_kv_cache: true`。含义是：全注意力层不计算完整 N×N 矩阵，而是先用一个轻量索引器给历史 token 打分，只对 top-2048 个 token 做注意力；索引器和 KV cache 都用 FP8 存储。

可以做一个粗算：`n_kv_heads: 1`、`head_dim: 256`，若 92 层全部存 FP8 K/V，每 token 的 KV 约为 `92 × 1 × 256 × 2 × 1 byte ≈ 47 KB`，1M 上下文约 47 GB——这已经是一个**上限**，因为混合层里的线性注意力层不存 KV，且 DSA 层只保留/读取被选中的部分。对比同规模全注意力模型动辄数百 GB 的 KV，混合架构 + 单 KV 头 + 稀疏 top-k 的组合，就是"Mistral 5 敢标 1M 上下文"的底气。注意这是按 `params.json` 推算的量级，官方没有发布 KV cache 的实测数字；实际还要看共享注意力层（`sharing` 字段里有若干 `full`）怎么复用 KV。

### 3) MoE：512 专家、10 选、1 共享、低秩专家

两个模型的 `moe` 块都写着 `num_experts: 512`、`num_experts_per_tok: 10`、`num_shared_experts: 1`、`expert_latent_dim: 1536`（Flash）/ `768`（Nano）、`renorm_strategy: "NORMALIZED_SIGMOID"`、`use_load_balancing_bias: true`。`expert_latent_dim` 说明专家权重不是满秩的大矩阵，而是先投影到低秩潜空间再算——这是把 512 个专家的显存占用压下来的关键（否则 422B 权重的体积会远大于 258 GB）。`routed_scale: 3.16`、`shortcut_moe_pos1: true` 这类字段则属于训练稳定性技巧，官方没有在博客里展开，模型卡也没有对应说明，这里只记录配置事实，不推测效果。

### 4) 宽残差与超连接

`residual.wide_residual` 写着 `num_residuals: 3`、`retention.init: 0.999`、`max_forget: 0.1`。这对应社区所说的"hyper connections"（DeepSeek 系论文里的 mHC 思路）：在主干之外保留多条跨层残差流，用一个可学习的保留/遗忘系数控制信息在层间的流动。它的直接好处是缓解深层网络的梯度与表征退化——Nano 72 层、Flash 92 层，比同代稠密模型深得多。

### 5) MTP：3 层深度的多 token 预测

`mtp` 块：`n_layers: 1`、`depth: 3`、`is_moe: true`、`dsa` 独立一套。这说明两个 checkpoint 都自带 3-token 的 MTP 投机解码头，模型卡的 vLLM 启动命令里也直接写了 `--speculative-config '{"method": "mtp", "num_speculative_tokens": 3}'`。投机解码能把 decode 吞吐拉高多少取决于接受率，而接受率又取决于 MTP 头的训练质量；这一点没有公开数据，只能等社区实测。

把五件事合起来看，Mistral 5 的架构画像就清楚了：**用线性注意力摊平长上下文的成本，用稀疏注意力保住检索精度，用 512 专家低秩 MoE 把"总容量"和"每 token 算力"解耦，再用 MTP 提 decode 吞吐。** 这不是某一项新发明，而是一次很激进的组合拳——而且这套组合拳在 95B 这个级别上，比在 1T 级别上更能体现工程价值：63 GB 的权重能塞进单卡，意味着"私有化部署 1M 上下文"第一次有了不荒谬的硬件门槛。

---

## 三、基准怎么读：分数背后是"谁在什么 harness 里跑"

模型卡里的基准表比博客正文更值得逐行读。先看**通用智能**（Artificial Analysis Intelligence Index v5.0.2，所有数字均为 Max 推理档，来自模型卡转载的 AA 榜单）：

| 模型 | 总参数 / 激活 | AA Intelligence Index |
|------|--------------|----------------------|
| DeepSeek V4.1 Flash 1214 (Max) | 552B / 8B prefill·16B decode | **40.6** |
| Mistral 5 Flash (Max) | 422.1B / 24.1B | 40.4 |
| Amazon Ergo | 1.1T / 55B | 38.0 |
| Mistral 5 Nano (Max) | 95.2B / 6.7B | **35.7** |
| GLM-5.3 | 744B / 40B | 31.3 |

对这张表的正确读法是三层：

第一，**Flash 并没有超过 DeepSeek，它咬住了 0.2 分**。博客措辞是"matches the performance of the latest models from DeepSeek, GLM, and Qwen at a significantly smaller size"，这是"同档"，不是"领先"。分项上看两者互有胜负：AA-Briefcase 58.7 vs 56.8、GDP.pdf 27 vs 22.8、CritPt v2 Hard 53.5 vs 42.0 是 Flash 赢；AutomationBench 71.4 vs 73.4、FrontierCode 2.0-AA 24.9 vs 28.4、Terminal-Bench 4.1 44.4 vs 53.0、AA-Omniscience 36.7 vs 38.8 都是 DeepSeek 赢。**一句话概括：Flash 在知识与科学推理类更强，在终端/编码 Agent 类更弱。**

第二，**Nano 的 35.7 是这张表里最值钱的数字**。一个 6.7B 激活的模型在这个复合指数上落后 DeepSeek 4.9 分、领先 GLM-5.3 4.4 分，而它只需要一张 H100。模型卡里 Nano 的对比对象是 Inkling 2 Small（594B/17B，30.7）、Qwen4 35B A3B（24.7）、Qwen3.8-Flash-Next（28.2）——**同一梯队里 Nano 的总参数比 Inkling 小 6 倍**。不过注意 AA-Omniscience 的分项：Nano 的准确率 19.7 明显低于 Inkling 的 33.8，非幻觉率却高达 82.4（Inkling 73.3）。这不是巧合而是取舍：更小的模型更愿意说"我不知道"。

第三，**预测编码 Agent 时，索引表要换一张**。模型卡的 Artificial Analysis Coding Agent Index v2.1 显示：Flash 43.1，DeepSeek V4.1 Flash 1214 是 49.0，GLM-5.3 40.1。但每一列用的 harness 不同：Flash 跑在 Mistral Vibe，DeepSeek 跑在 DeepSeek Harness，GLM 跑在 OpenCode。**跨 harness 的编码 Agent 分数不是纯模型对比**，它同时包含了脚手架、工具定义、上下文管理与重试策略的差异。同一张表里 Flash 的 Terminal-Bench 4.1 是 47.0、DeepSeek 54.0，而在博客里 Mistral 引用 Surge AI 的盲测胜率说对 DeepSeek-Flash-4.1-1214 是 64%。两个数字并不矛盾——一个是 harness 固定后的任务通过率，一个是人工/评审偏好胜率，但任何把它们混着引用的一行字都应该被读者打问号。

再看**安全/网络防御**：AA Cyber Index v1 标着 "Preliminary"（初步），Flash 65.0 领先 DeepSeek 1017 checkpoint 的 56.8 和 GLM-5.3 的 36.4；Nano 64.4 只比自家 Pro 略低。分项里 DeepsecBench-AA（扫描告警分诊 F2）差距最大：Flash 45.2 vs 24.9。这个指数只有三个防御性任务、起步自源码，**样本量小且仍在修订**，博客里"Nano 在 agentic cyber defense 上表现出色、并拥有业界最高恶意任务拒绝率"的后半句没有给出可核对的评测集与方法，只能作为厂商声明记录。

---

## 四、更值得关注的，是 Mistral 的自建评测

官方博客最有趣的部分不是公开榜单，而是他们自己做的三套"私有评测"。这反映了 2026 年一个明显趋势：**当公开 benchmark 饱和，厂商开始用内部工作流造题，并把它当成发布材料的一部分。**

**第一套：200 个合并 PR 的真实编码任务。** Mistral 说他们把 monorepo 里 200 个已合并 PR（全部从训练数据中排除）转成可验证的编码任务，过去 12 个月的成绩曲线是：Devstral 2 解出 6% → Mistral Large 4（10 月）60% → Mistral 5 Flash 77%。同时声称 Nano"超过 Mistral Large 4"且"快 15 倍以上"。这里有几个必须标出的边界：200 题是**单厂商内部集**，题目分布、验证脚本、通过标准都未公开；"held out from training"无法从外部验证；77% 与 60% 的差值不能直接推广到任意代码库。它证明的是"Mistral 自家流程上的进步速度"，而不是通用编码能力。

**第二套：301 个多轮知识工作任务的严格 rubric 评测。** 博客说 Flash 比 Large 4 高 45 个百分点，"超过 DeepSeek 和 Kimi 的最新模型，接近前沿闭源"。任务类型包括"声称跑了没跑的测试、无视纠正、忘记约束、编造细节、在失败工具调用上重试"——这些都是 Agent 产品经理最熟悉的失败模式。**45 个百分点这个数字的参照系是 Mistral 自己的 rubric 与自己的 Large 4**，分母是 301 个内部任务；把它当作 Agent 可靠性的行业结论会越界，但把它当作"Mistral 在长程多轮一致性上确实下了后训练功夫"的证据是合理的。

**第三套：100 个前端任务、12 种语言。** 来自匿名化的生产需求，覆盖网站、仪表盘、Web 应用、游戏、3D 场景，由 agentic judge 端到端评"功能/界面质量/视觉设计"。结论是 Flash 胜过 Kimi K3.1 Pro 与 Claude Haiku 5.5，比 DeepSeek-V4.1-Flash-1012 低约 2 分；Nano 接近 Haiku 5.5。前端评测的评判者本身就是模型，**审美类 rubric 的方差通常大于分数差**，这类结果适合看方向（"前端是 NemoChonk 的强项"），不适合看排名。

另外，博客还给出一个部署侧的数字：Nano 在自家内部 spreadsheet benchmark 上与 Kimi-K3.1 接近、落后 GPT 6.1-Sol。这些碎片拼起来，能看出一条一致的产品定位：**Mistral 5 不是冲着"全科第一"去的，而是冲着"在 1/5 到 1/10 的激活参数下把知识工作与代码 Agent 做到够用"。**

---

## 五、"改过的 MIT"：许可证逐条读

Mistral 把许可证命名为 **Mistral 5 Ecosystem Open-Weight License**，自述是"MIT 的修改版"。打开 `LICENSE.md`，正文只有三条，但第二条把性质彻底变了：

1. 保留版权与许可声明（标准 MIT 条款）。
2. 如果 (i) 被许可方或其关联方经营 **Model as a Service** 业务，或 (ii) 被许可方及其关联方**任意连续 12 个月的总营收超过 10 亿美元**，则必须在使用模型或其衍生作品**之前**与 Mistral 签署单独的商业许可。
3. 第 2 条不适用于：(a) 仅为测试、评估或基准测试而**临时**内部使用（前提是不向第三方提供模型）；(b) 通过 Mistral 官方产品访问模型。

由此可以读出几个确定的事实：

- **它过了 OSI 定义的开源门槛吗？** 没有。OSI 的开源定义不允许对使用领域（商业/营收规模）设置歧视性限制，而这里的 10 亿美元营收线和 MaaS 限制都是使用领域限制。更准确的称呼是"开源权重 / source-available-with-conditions"，中文社区惯称"开放权重"，不是"开源软件"。Mistral 自己用的也是 "Open-Weight" 这个词，博客里也坦承"除非你靠它赚很多钱（模型托管商或大公司），否则免费"。
- **门槛是"营收"而不是"用户数"**。Llama 系列社群许可证的门槛是 7 亿月活跃用户，Mistral 换成了 10 亿美元年营收——对大多数创业公司来说，前者更难触达（7 亿 MAU 是社交产品级），后者会命中所有进入 B 轮之后、年收入过十亿美元的"大公司"。加上"MaaS 业务"这一条，**几乎所有模型托管商和 API 聚合平台都被明确排除在免费使用之外**，哪怕营收不到 10 亿。
- **"any purpose" 与豁免条款之间有文本张力**。第 2 条说满足条件时"before using the Model or its derivative works for any purpose"都需要商业许可，第 3(a) 条又说临时内部评测无需许可。最自然的调和是：评测豁免只覆盖"不对外提供模型"的评估场景，一旦你拿它做产品、做对外服务或长期生产使用，就要回到第 2 条。但这属于对合同文本的解读，不构成法律意见；企业法务在做合规判断时应该直接向 Mistral 确认。
- **"衍生作品"定义很宽**。第 2 条覆盖 "derivative works"，其中包括微调后的权重。这意味着：拿 Flash 做微调再做对外 API，仍要满足第 2 条；内部微调自用（且公司营收 < 10 亿美元、非 MaaS）目前不在收费范围内。

这个许可证设计放在 2026 年的语境里并不孤立：DeepSeek、Qwen 用更接近 Apache 2.0 的条款抢生态，Llama 用 MAU 门槛保平台，Mistral 选择了第三条路——**用"营收 10 亿美元"做筛子，把中小开发者和学术评测放进来，把超大规模云厂商和模型托管商挡在付费门外**。对个人开发者和中小企业，这套条款几乎等于 MIT；对年营收过线的大企业，它就是"先谈商业授权再用"。是否值得接受，取决于你的公司会不会在 12 个月内跨过那条线。

---

## 六、价格与推理算力：数字背后的两次换算

官方给出的 Preview 定价（每百万 token，美元）：

| 模型 | 输入 | 缓存输入 | 输出 |
|------|------|---------|------|
| Mistral 5 Flash | 0.21 | 0.025 | 0.60 |
| Mistral 5 Nano | 0.105 | 0.0125 | 0.30 |

缓存输入是正常输入的约 1/8.4，这个折扣比输入输出价差（输出是输入的 2.86 倍）更能说明产品定位：**它鼓励你把长而稳定的前缀（系统提示、代码库上下文、工具定义）留在缓存里反复用**。对一个典型 3:1 输入输出比的负载，混合成本约为 Flash $0.31/M、Nano $0.154/M——Nano 是 Flash 的一半，正好对应两者激活参数（6.7B vs 24.1B）约 1:3.6 的差距。

自建侧可以再做一次带宽换算，但必须标明假设：Flash 每 token 需读取约 24.1B 激活参数，MXFP4 下约 12.1 GB 权重；单张 H200 的 HBM 带宽约 4.8 TB/s，纯权重读取的理论上限约 400 token/s（每个请求），忽略注意力计算、TP 通信、KV 读取和 batch 调度。Nano 6.7B 激活约 3.35 GB，同样口径理论约 1.4k token/s。这些是**上界而非承诺**——它们的作用是解释为什么单卡 Nano 的每 token 成本模型能成立，而不是告诉你 vLLM 一定能跑出这个吞吐。

一个部署前必须做的显存预算：Nano 权重 63.3 GB，已经占掉 H100 80 GB 的约八成；按前文 47 KB/token 的 KV 上限估算，1M 序列的 KV 可达数十 GB。也就是说 **"单卡运行"和"单卡跑满 1M 上下文"不是同一件事**：后者大概率需要多卡，或依赖稀疏层比例、KV 共享与 FP8 cache 的实际配置。官方模型卡同时写了"1× H100/H200"与"1M context"，但没有给出两者的联合实测数据，部署前应按自己的上下文长度算显存，而不是把两个规格相乘当承诺。

---

## 七、部署现实：vLLM fork、RunAI Streamer 与"参考实现"警告

模型卡给出的推理路径是 Mistral 自己维护的 [Mistral5-NemoChonk-Preview](https://github.com/mistral/Mistral5-NemoChonk-Preview) vLLM fork，包含模型实现、量化内核、稀疏注意力内核（Blackwell 上是 SM100 的 FlashMLA，Hopper 上用 Triton sparse-MQA 回退）、tokenizer 以及 reasoning/tool-call parser。启动命令有几个信号：

- `--load-format runai_streamer` 与 `--model-loader-extra-config '{"distributed": true}'`：258 GB 权重需要流式分布式加载，冷启动时间不短。
- `--speculative-config '{"method":"mtp","num_speculative_tokens":3}'`：**仓库里那 3 个 MTP 层不是摆设**，但接受率要实测。
- `--reasoning-parser mistral --tool-call-parser mistral --enable-auto-tool-choice`：Agent 场景的推理分段与工具调用解析已经内置，但这也意味着客户端要按 Mistral 的格式消费 `reasoning_effort`。
- 仓库 README 自己写了句很诚实的话："this is not max brrrr. The vLLM repository is a *reference implementation*." ——官方都表态这不是性能最优实现。

对工程团队的含义很直接：**Preview 阶段的 Mistral 5 是"Mistral fork 可用、上游生态未齐"的状态**。如果生产系统依赖 vLLM 上游、SGLang、TensorRT-LLM 或本地消费级推理栈，建议先做一次 2–3 周的可用性验证（内核兼容、量化精度损失、TP 通讯开销、长上下文显存），再决定是否纳入技术选型。权重是开放的，但"开放权重"到"可运维"之间，距离通常以季度计。

---

## 八、我的判断：它改写的不是榜单，是 1M 上下文的成本线

回到开头的问题：Mistral 5 到底重不重要？我给三个结论。

**第一，Nano 这个 95B/6.7B 的档位，是这次发布真正的产品。** Flash 的 40.4 分只是"和 DeepSeek 并排"，而 Nano 用 1/6 于 Inkling 2 Small 的总参数、单张 Hopper 的硬件要求拿到 35.7 分，同时保留 1M 上下文与多模态输入。对于想在 VPC 内跑长上下文 Agent、又不愿意背上 8 卡集群的团队，这是目前极少数"参数、上下文、显存"三者同时可接受的组合。它的短板同样清楚：AA-Omniscience 准确率 19.7、Coding Agent Index 31.1，说明它在"知识密度"和"长程编码 Agent"上还差一个身位。

**第二，架构上最有信息量的是"混合 + 稀疏 + 单 KV 头"的组合，而非任何单点。** 线性注意力层控制长序列成本，DSA top-2048 控制全注意力层的算力，单 KV 头把 KV cache 压到极限，512 专家低秩 MoE 把容量和激活解耦，MTP 再补 decode 吞吐。每一项都能在别的模型上找到先例，但把它们同时塞进一个 63 GB 的单卡 checkpoint，是第一次。**这也意味着后续所有推理框架都得适配这套混合层模式**——`hybrid_layer_pattern` 这种"逐层不同算子"的模型，对编译器和 kernel 生态是长期负担。

**第三，许可证比跑分更值得行业关注。** "营收 10 亿美元 + MaaS 排除"是一个比 MAU 门槛更精细的商业模式实验：它承认了中小开发者的免费使用权，同时把最大的商业价值（托管与超大规模企业内部使用）留在付费墙内。它不会让 Mistral 5 成为"开源"，但会让它成为"很多公司真的能下载、能改、能私有部署"的模型。开源社区对这类条款的容忍度，未来一年会给出答案。

最后提醒三件事：这是 Preview，权重和评测都会变；所有内部评测（200 PR、301 任务、100 前端）都缺少公开数据集，只能作为方向性证据；跨 harness 的 Agent 分数不能直接横比。**如果你要评估它，最划算的顺序是：先在自己的任务集上跑 Nano，确认 1M 上下文在自己的显存预算里真的可用，再决定要不要碰 258 GB 的 Flash。** 毕竟这次发布最诚实的一句话，藏在那个有点自嘲的代号里——NemoChonk，"值得这个体重"，但前提是你先称过自己的机器。

---

*资料来源：Mistral 官方博客（2026-12-17）、Hugging Face 模型卡与 `params.json` / `LICENSE.md`（截至 2026-12-18 08:00 UTC+8）、Hacker News 讨论页（847 分）。文中所有推算已标注假设，厂商自评数据均标明来源与口径局限。*
