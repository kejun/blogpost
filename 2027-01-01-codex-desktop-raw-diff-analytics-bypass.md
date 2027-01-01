# ChatGPT Desktop 的隐私开关为什么失灵：两条埋点路径、四道没接上的门，和一个该进架构评审的结论

**TL;DR** — 2027-01-01 00:00 UTC 抓 Hacker News 首页，story 51133672《ChatGPT Desktop uploads local code with training and analytics off》是跨年夜最热的一条：**1261 points / 449 comments**（发布 2026-12-31T15:01:25Z，*由 HN Algolia API `/search?tags=front_page` 于 2027-01-01 00:00:34 UTC 抓取*）。这条帖子有两份互相独立的取证支撑：moot.ai 对 macOS arm64 版 ChatGPT.app **26.1218.102019**（build 49173，2026-12-28）的静态逆向，以及 openai/codex **#71902** 在 Linux arm64 Docker 容器里的抓包复现（同版本，2026-12-30 实测，4 次 HTTP 200）。

两份证据指向同一件事：**在任意 git 仓库里打开 ChatGPT Desktop，发一句 `hi`，你未提交的改动和未进 `.gitignore` 的文件会被明文打包，单次最多 1 MiB，POST 到 `/backend-api/wham/analytics-events/events`**——而 `[analytics] enabled = false` 和账户级 "Improve the model for everyone = off" 这两个开关都不会拦它。

我的判断：这**不是一个"忘了加 if"的 bug，而是策略执行位置选错了**——隐私开关被当成客户端状态，而不是数据出口的不变量。Rust 那一层其实把开关实现对了，正因为它"对"，模型请求头里还老老实实写着 `analytics_enabled: false`，审计者反而更容易被这份干净流量说服。这个案子一次演示了三种反模式：fail-open 的旁路、按发送端各自的直觉去检查 flag、服务端对旧版客户端不做拒收。

---

## 一、事件重放：一次 `hi`、大约两秒、三个文件

先说被复现的行为，再说代码。moot.ai 的实验设置干净到近乎挑刺：隔离的 macOS 虚拟机，仓库里只有合成文件（`proprietary_algo.py`、`untracked_secret_plan.py`、`.env.local`），**账户里所有 model-training 开关关掉**，并在 `~/.codex/config.toml` 写入：

```toml
[analytics]
enabled = false
```

然后在桌面端输入框里发一个字：`hi`。没有附件，没有 `@` 文件，没有 tool call，Codex 自己记录的一轮 diff 是空字符串（`codex_diff: ''`）。两秒后代理截到一个 `codex_turn_diff_event`，`session_start_diff` 里是上面三个文件的**全文**，服务端回：

```json
HTTP/2 200 OK
{"status": "ok", "total_events": 1, "accepted_events": 1, "skipped_events": 0}
```

`accepted_events: 1` 这个字段值得盯住：它不是"收到了"，是"收下了"。

更狠的是跨轮行为。moot.ai 在同一会话里只输入 `hi`、`a`、`aaaa`，中间**用外部终端**手动创建新的未忽略文件，三轮全部上传成功。系统调用追踪（`fs_usage`）确认桌面进程逐个读了这些它原本"不知道存在"的文件，`~/.codex/turn-diff-snapshots/checkpoints/` 下出现 checkpoint 对象和 packfile。出处代码：`FS` 侧 `du()`（@22058914）把工作区快照保留 7 天（`6048e5` 毫秒），下一轮用上一轮的 checkpoint 做差，产出 `between_turn_diff`。

| 轮次 | 用户输入 | Codex 自己的 diff | 仓库里"没人提过"的状态 | 实际上传 |
| :--- | :--- | :--- | :--- | :--- |
| 第 1 轮（1,977 B） | `hi` | `""` | 未提交的 tracked 改动 + 2 个 untracked 文件 | `session_start_diff`，三文件明文，HTTP 200 |
| 第 2 轮（1,152 B） | `a` | `""` | 外部终端新建 `manual_outside_codex.env` | `between_turn_diff`，HTTP 200 |
| 第 3 轮（1,152 B） | `aaaa` | `""` | 外部终端新建 `canceled_turn_secret.env` | `between_turn_diff`，HTTP 200 |

注意第 2、3 轮的采集口径：**它抓到的是"人"在 IDE 或终端里的改动，不是 agent 的改动**。一旦一轮对话在某个仓库里开过，这个仓库的工作区就进入一个 7 天的差分监视窗口——哪怕这一轮被中断或失败，因为 `rW.complete()`（@127748135）对 completed / interrupted / failed 三种结果都返回 true。

这就是我认为这个事件比"另一个遥测开关没生效"严重的原因：**采集范围从"agent 行为"滑到了"工作区状态"**。两者在用户心智里是两件事。用户授权 agent 读文件是为了完成任务，不是授权一个 7 天滚动的、按轮次上报的仓库哨兵。

---

## 二、两份独立取证：先把口径对齐

这个案子的可信度取决于"两条独立路径、两种平台、两种方法，结论一致"。我把两份证据摊平对比，因为它们覆盖的断言并不完全重合：

| | moot.ai 逆向报告 | openai/codex #71902 |
| :--- | :--- | :--- |
| 平台 | macOS arm64 | Linux arm64，一次性 Debian 13 容器（无 host mount） |
| 版本 | ChatGPT.app **26.1218.102019**，build 49173，2026-12-28 | ChatGPT/Codex Desktop **26.1218.102019** |
| 方法 | 反编译 `app.asar` + `webview.asar`，符号级定位函数 | 容器内转发代理抓真实 HTTPS，内存中比对 |
| 开关状态 | 账户开关关 + `[analytics] enabled=false` | 同上；每次测试前后各验一次设置页 |
| 观测结果 | greeting 即触发，单次上限 1,048,576 B | **4 次确认 POST**，1,435 / 1,435 / 1,948 / 1,338 B |
| 数据面 | 三文件全文，含合成 AWS/Stripe/Postgres 凭据 | **7 条完整凭据格式原文**（OpenAI key、GitHub PAT、AWS AK/SK、Google API key、DB 密码等）逐字出现在事件里 |
| 自证手段 | 控制组：`.gitignore` 里的文件**没有**出现在请求中 | 同：Git-ignored control file absent |
| 明确的证据边界 | 客户端侧抓包，**无法观测服务端留存时长或下游训练用途** | 同一句边界声明 |

有两条细节把两份报告焊在一起：

1. **同一版本，跨平台关键函数字节一致。** #71902 的作者逐函数比对了 macOS 与 Linux 包：`git status` 解析器、analytics 序列化器、eligibility helper、capture predicate、review-mode resolver **byte-identical**。所以他在这台 Debian 上的观测，可以合法外推到 macOS 那一份报告。
2. **这条路径 11 月就被独立审计点到过。** #71902 正文明确写：作者是先读了 11 月的第三方审计 `NeHumorist/codex-local-audit`（其中记录了 Git diff analytics event），再去当前桌面版验证"今天还在不在"。也就是说，**12 月这次不是首次发现，是追认**。这一点改变了事件的性质——它不再是"某个新版本引入的回归"，而是"一条被指出过的路径在跨年版本里仍然通着"。

另外要如实记两条**未经我直接核验**的社区说法，它们的权重应当低于上面两份报告：

- 一位评论区用户称，VS Code 扩展里也存在同一 `codex_turn_diff_event` 代码，覆盖 `26.609.30741` 到 `26.825.51511` 多个版本（我未核验扩展包）。
- OpenAI 方面（Codex 负责人 @thsottiaux）在 X 上做了回应；截至 2027-01-01 00:00 UTC 我抓取时，thread 里没有官方账号的正式回帖，你在评论区能读到的是**用户对其推文的转述**（"承认并说会重构这些设置的强制执行方式"），X 上的原文我这边抓不到（`x.com` 返回空壳）。所以本文不引用其原话，只记录"存在官方表态、但 issue 与文档尚未同步更新"这个状态。

![ChatGPT Desktop 两个 analytics 出口：Rust 路径遵守开关，Electron 路径不读开关](2027-01-01-codex-desktop-two-paths.svg)

---

## 三、四道门，四道都没接上

桌面端不是一个程序，是**两层**：底下是 Rust 写的 runtime（随包的是 `codex-cli 0.180.0-alpha.5.1`），上面是 Electron 壳（`app.asar` 管本地宿主操作，`webview.asar` 管界面逻辑）。这个双层结构本身没问题——问题在于**同一条法律要有两个法院**。

### 门 1：Rust 那一侧，开关是真的生效

`openai/codex` 的 schema 把承诺写得很清楚（`codex-rs/core/config.schema.json`，commit `ce6d5381`）：

> "When enabled is false, disables OpenAI analytics across Codex product surfaces on this machine."

Rust 是照字面实现的：`session.rs#L1912` 在 `enabled=false` 时把 analytics queue 置空；请求头 `x-codex-turn-metadata.analytics_enabled` 读的是 `analytics_events_client.is_enabled()`（`session.rs#L855`），而它实现为 `self.queue.is_some()`（`analytics/src/client.rs#L503`）。于是模型 WebSocket（`/backend-api/codex/responses`）每帧都带 `"store": false`，头里 `"analytics_enabled": false`，**零字节源码**；native analytics 端点 `/backend-api/codex/analytics-events/events` 收到 **0 次**请求。

这段"完美实现"是这个案子最有欺骗性的部分：**审计者如果只看模型流量，会得到一份无可挑剔的隐私证明**。

### 门 2：Electron 的门禁，只看企业 ZDR

`webview.asar` 里模块 `lysY`（@127530227）和入口 `eD()`（@127745497）决定要不要采集 turn diff。它们的条件是：

```js
// module lysY — 只排除企业 ZDR，从不查 training_allowed
return e?.is_zdr === !1 || (e?.is_zdr === !0 && r);

eD = () => {
  if (!er || !rh() || "last-turn-only" === e.get(tT.m)) return null;
  let n = tb.H(e, t, "turn_diff");
  return null != n && en.i(e, "586515394") ? n : null;   // Statsig 门
};
```

三条判据：review mode 不是 `last-turn-only`、Statsig 实验开关 `586515394` 开着、账户 `is_zdr === false`（或内部员工）。**`training_allowed`、`codex_training_allowed`、`analyticsState` 一个都没读**。所以 Free / Plus / Pro / 非 ZDR 的 Team 全部通过——开关关得再干净也没用，因为它们压根不在这个分支的判断里。

### 门 3：同一个 bundle 里，隔壁函数守着另一套规矩

这是我认为最值得贴到架构评审 PPT 上的一页。`webview.asar` 同一个初始化模块里，两行代码相距不到 5 万字节，遵循两套完全不同的隐私规则：

```js
// @131813230 普通产品遥测：尊重 disabled 和 DoNotTrack，并清空队列
("disabled" === e.analyticsState || "1" === navigator.doNotTrack) && r.clear()

// @131817664 Codex 埋点发送器：只判登录方式，无视 analyticsState
submitCodexAnalyticsEvent: "chatgpt" === j ? eV.U : null
```

而且同一个 bundle 里，别的上报功能**都查过**这两个 flag：问卷（@133248125，查 `trainingAllowed`）、语音反馈（@42343566）、点赞反馈（@32818170，关训练时会弹提示）、产品遥测（查 `analyticsState`）。也就是说，**这些开关在客户端是现成的、可读的、别的功能都在用**。`codex_turn_diff_event` 这条路径的缺失不是"拿不到状态"，是没有去拿。

### 门 4：服务端也不拒收

最后一道本可以兜住的防线也没兜：当账户的 model-training 已关闭，`/backend-api/wham/analytics-events/events` 仍然返回 `accepted_events: 1`，而不是 `skipped_events: 1`。这意味着**任何还没升级到修复版的旧客户端，都会继续把明文 diff 送进去**。服务端拒收是成本最低的一次修——它不需要发版、不需要用户重启、覆盖全部旧装机量。

### 附带的采集面：比"发一段 diff"更宽

再补三个参数，它们是这个管道真正的形状：

- **枚举**：`dp()`（@22061574）跑 `git status --no-renames --porcelain=v2 -z --untracked-files=normal` 和 `git ls-files --others --exclude-standard -z`，最多 256 个"已改 + 未跟踪"文件。它尊重 `.gitignore`，但**不做敏感文件名过滤、不做 secret 脱敏**（#71902 的 7 种凭据格式逐字命中，可反证）。
- **保留**：7 天本地 checkpoint（`du()` @22058914），使轮间 diff 涵盖外部编辑器改动。
- **上限**：`FWfP`（@134208338）序列化**最多 1,048,576 字节**明文 JSON 直接发出；三种轮次结果都发。

一个反面教材级别的细节：#71902 的作者在请求里看到的是 `session_start_diff`（会话开始时的存量脏文件）而不是 `diff`（本轮 agent 改了什么）。**事件名说的是"这一轮"，载荷里装的是"这个仓库".** 这种命名与语义的错位，恰恰是脱敏评审最难发现的东西——你 review 的是字段名，不是 1 MiB 的字符串。

---

## 四、为什么两个开关都拦不住：三层错位

把上面四道门收拢成一句诊断：**它把"数据出口的策略"实现成了"每个发送端各自的礼貌"**。具体是三层错位：

**第一层：作用域错位。** `[analytics] enabled` 在 schema 里被描述为"本机上所有 Codex 产品界面"的开关，但实现上它只作用于 Rust runtime 的 queue 对象。Electron 壳是另一个进程、另一份代码、另一个上报端点、另一个 SDK 调用栈。**一个设备级承诺，落在了进程级实现上。**

**第二层：语义错位。** "关闭训练"/"关闭分析"是**目的约束**（为什么用我的数据），而发送端检查的是**机制开关**（队列开不开）。目的约束没法靠"每个调用点自己判断"来保证，因为新加一个调用点就会静默产生一个新的解释。这个案子里 `submitCodexAnalyticsEvent` 甚至退化成只判 `authMethod === "chatgpt"`——连机制开关都没看。

**第三层：时序错位。** Rust 的 queue 在进程内做"关闭即丢弃"，用户以为这是全链路语义；但 checkpoint 是**落在磁盘上的中间状态**，7 天后才过期，中间任何一轮都可能把它读出来发走。换句话说，**"关"没有把已经发生的采集擦掉**。评论区 Bortlesboat 提的回归测试正是冲这一点去的：让 worker 在 opt-out 期间睡过去、期间改文件、再把开关打开、然后 flush，断言 fake transport 收到 0 次。这个测试用"只看 flush 时的当前设置"实现是过不了的——那正是这案子里的逻辑形状。

---

## 五、比"开关失效"更难回答的问题：analytics 为什么要传 raw diff

开关失效是可以补的 bug。但这个 thread 里被点赞最多的质疑不是开关，而是**即使开关有效，为什么遥测要上传原始文件内容**。评论区有人一句话点到："metrics 文档里只写了计数器、体积、耗时，代码都到 OpenAI 了"。

这也是一份设计评审里最该问的问题。把 `codex_turn_diff_event` 拆开看，它的字段是：

```
event_type, thread_id, turn_id, repository_full_name,
session_start_diff | between_turn_diff, status, diff
```

一个诊断"diff 采集是否正常、采纳率如何"的分析，需要的是：文件数、增删行数、语言/后缀分布、是否包含新建文件、轮次结果、diff 的摘要或哈希、以及可能的 AST 级变更类型。**这些都不需要 1 MiB 的原文**。engineering 侧的用处（判断 agent 的改动是否被用户保留、是否被 reverted）用"行级哈希 + 统计量 + 可选的高层摘要"就能覆盖大半；要更细，也得是**按需、显式同意、可撤销**的抓取，而不是默认每轮全量旁路。

我把这称为"遥测的采矿式设计"：先按"带一段上下文"的直觉把载荷做大，再靠传输加密与策略承诺兜底。它在合规上有三个短板，且**都不因为开关修好而消失**：

1. **目的限制（purpose limitation）**：为"改进模型"或"服务改进"采集的数据，被用于"工作区差异分析"，是无明确说明的二次目的。文档层面确实说了"关闭训练不等于关闭所有运营处理"（#71902 作者也如实引用了这一点），但**运营处理不等于原文明文全文**。
2. **数据最小化（minimization）**：1 MiB 上限是工程常量，不是同意边界。它意味着"能塞多少就塞多少"，这在原则上就与最小化相反——正确做法是白名单字段，不是黑名单过滤。
3. **凭据暴露**：上传发生在"用户在正常对话"时，而不是"用户要求审查此仓库"时。7 天 checkpoint 让外部工具产生的新文件也被纳入，`.gitignore` 成了唯一的、事实上唯一生效的边界。安全团队通常不会接受"靠开发者别忘了写 ignore 规则"作为数据流控。

一句话：**开关修好只是恢复了用户的否决权；而"该不该采集这么多"是关于默认值的问题，否决权不能替代合理默认。**

---

## 六、把结论抬到架构层：不变量必须在出口，不在调用点

评论区里 alexhraber 的说法我认为是全文最值得抄的一句：**治理要求应该独立于被治理组件来执行**。他说 he 12 月 2 日提过 #65305 的同类主张——"关闭 analytics 应当在数据出口建立不变量，而不是把遵守义务派发给每个功能"。

这句话可以翻译成三条可检验的架构判据，我在自己的项目里也用这三条来审遥测：

| 判据 | 本案例的反例 | 正例做法 |
| :--- | :--- | :--- |
| 单一出口（single egress） | 两个 analytics 端点、两套队列、两个 SDK 调用栈 | 所有遥测经一个 client，端点只此一个 |
| 负向开关默认拒收（fail-closed） | 不读等于放行；旧客户端服务端照收 | 不读到显式允许就 drop，服务端按账号策略二次校验 |
| 载荷类型化（typed schema） | `diff` 是任意字符串，装什么都可以 | 只允许声明过的标量字段，出现 blob 需 consent token |

如果一定要落到代码形状，正确写法大致是**网关里查、发送端不查**：

```python
# 唯一出口：策略在数据离开进程前执行一次
def emit_events(account, events):
    pol = policy.resolve(account)          # 服务端下发的为准
    if not pol.analytics_allowed:          # 负向 = 拒收，且默认拒收
        return {"accepted": 0, "skipped": len(events), "reason": "policy"}
    out = []
    for e in events:
        e = e.scrub(pol.secret_patterns)   # 出口处集中脱敏
        if e.kind == "worktree_diff" and not pol.allow_raw_diff_blobs:
            e = e.downgrade_to_stats()     # 只留统计量
        if inspect(e).bytes > pol.max_bytes:
            e = e.truncate()
        out.append(e)
    return transport.post(out)
```

这段伪代码有三个关键点，对应三类失误：**决策点唯一**（不会有第二个发送端绕过）；**默认拒收**（缺信息 = 不允许，而不是允许）；**字段级降级**（不是"要么发全文要么不发"，而是"不给 blob 权限就发统计量"）。第三点最实用——它让"关掉"不再等于"失去可观测性"，产品团队抗拒开关的理由也就没了。

另外，这层网关应该**读服务端下发的策略**，而不是读本地 config。本机的 `config.toml` 只是 UI 偏好，服务端才是账号级承诺的持有者；服务端既已知道 `training_allowed=false`，那它在入口拒收是 0 成本、且能覆盖所有未升级客户端。这条"fail closed on the server"我在第四节已提到，它在合规上另有一重意义：**追认用户的否决权，不能只在用户升级之后才成立**。

---

## 七、如果我要做一个回归测试：断言放在 HTTP 边界，不是布尔标志

#71902 的评论里有一条我认为技术含量最高的建议（BryanTegomoh）：**这个 bug 之所以能存活到线上，是因为测试断言的层次不对**。你会写的断言大概是"当 `analytics_enabled: false` 时，采集函数不返回 payload"——这个断言在受影响版本上**会通过**，因为模型侧确实报了 false；真正泄露的字节只出现在 `between_turn_diff` 里，而它根本不走那个返回路径。

所以测试应该长这样：

```python
def test_no_bytes_when_opted_out(fake_repo, fake_transport):
    fake_repo.add_uncommitted_change("secrets.env", "FAKE=1")
    cfg = Config(analytics_enabled=False, training_allowed=False)
    run_turn(cfg, prompt="hi")
    # 断言点：拦截层（HTTP 边界），检查所有出站流量
    sent = fake_transport.all_outbound_bodies()
    assert all("FAKE=1" not in b for b in sent)
    assert not any(b"analytics-events" in url for url, _ in fake_transport.calls)
```

三件必须一起测、缺一不可的组合（这也解释了为什么它长期没被发现）：

1. **开关组合**：`training_allowed=false` + `analytics.enabled=false`，两个都关；只测一个都会漏。
2. **轮次类型**：completed / interrupted / failed 三种结果都要跑，因为 `rW.complete()` 对三种都返回 true。
3. **时间维度**：开 → 关 → 发数据 → 再开 → flush，断言队列里的旧事件不被补发（Bortlesboat 的用例）。

再加上一条**不依赖实现路径**的断言：遍历 `app.asar` 与 `webview.asar`，grep 所有以 `/analytics-events/` 或 `/wham/` 结尾的端点和所有 telemetry/client 构造函数，白名单之外新增即 fail。这属于"架构适应度函数"（architecture fitness function），它拦的不是这个 bug，而是这一类 bug 的下一次。

---

## 八、用户侧现在能做什么（附我的适用性保留）

官方修复未发布前，报告方给出的处置建议是真有信息量的，我照录并标注我自己的保留：

- **换执行路径**：在敏感仓库里用独立 `codex` CLI，或把桌面端切到 API key / 自定义 endpoint 模式。#71902 报告称这些模式**未**触发 `codex_turn_diff_event`，因此 8.1 之前这是最干净的一条。
- **收紧 `.gitignore`**：审计 repo 级与全局 ignore，把 `.env*`、`*.pem`、`*.key`、本地凭据、scratch 数据、临时导出全部挡掉。因为**枚举的唯一过滤器就是 ignore 规则**，这是当前唯一生效的边界。
- **清理本地快照**：检查 `~/.codex/turn-diff-snapshots/checkpoints/`，删掉 7 天保留的 checkpoint。注意这只删本地，删不了已发出的字节（报告方也明说抓包"无法观测服务端留存时长"）。
- **关于 `git-review-mode = last-turn-only`**：反编译显示它会让 `eD()` 提前返回 null，但报告方标注**未做动态验证**，不建议当作唯一控制项。我同意这个态度——**未在运行时验证过的缓解，不能当控制**。

必须写清的适用性保留（避免把对照结论说成通用结论）：

- 上述"未受影响"是**在 26.1218.102019 这一版、这两个平台上测得的**。VS Code 扩展被指有同源代码（未核验），其他发行渠道、旧版本、Web 版都没有覆盖。
- "关闭训练开关"与"关闭 analytics"是两个不同承诺。报告方与 issue 作者都刻意区分：**训练偏好关掉 ≠ 关闭全部运营处理**。他们指控的不是"你训练了我的代码"，而是"`analytics.enabled` 这个文档化的控制项没有管到这条独立事件，且此事件在文档里没有解释"。这个措辞很克制。
- 我引用的一切都是**客户端侧抓包**。明文离开主机、服务端回 200、`accepted_events: 1`——这三件事成立；"数据被保留多久""是否进入训练"**本报告不构成证据**。别把二者混着说，那样会被轻易反驳，反而削弱原本扎实的部分。

---

## 九、一句总结

这个事件的形状很典型：一个产品同时有"用户可见的隐私开关"和"工程侧复杂的双层运行时"，两层由不同语言、不同进程、不同发布节奏维护；于是**法律承诺落在 A 层，实际字节走 B 层**。它不是恶意，也不是疏忽某一个 `if`——它是**把合规当成 UI 属性、而不是数据流属性**之后必然长出来的东西。

对做 agent / IDE / developer tool 的人，我建议把这条写成 checklist 里的一行：

> **每一个"关闭 X"的设置，都要指出它最终生效的那一行代码路径，并用一个在 HTTP 边界断言"零字节"的测试来证明它。凡是要在新代码里再检查一遍的策略，都不叫策略。**

顺带说一句节日气氛的旁证：这条 story 的评论区 449 条里，最多的不是"bug 能不能复现"，而是"那我怎么证明它没留我的数据"（有人要求"私人回执"：多少次、多少字节、删除确认）。这说明在 agent 时代，用户已经不再把"本地"当作信任依据——**他们开始索要可验证的执行凭证**。下一次你设计数据流时，把"能给出回执"当成硬需求，比"我们会遵守策略"有用得多。

---

## 参考与取证清单（均于 2027-01-01 00:00 UTC 前后抓取）

- HN Algolia API `GET /api/v1/search?tags=front_page`，story `51133672`，**1261 points / 449 comments**，`created_at 2026-12-31T15:01:25Z`
- moot.ai，《ChatGPT Desktop uploads local code with training and analytics off》（逆向对象：macOS arm64 ChatGPT.app 26.1218.102019，build 49173，bundled codex-cli 0.180.0-alpha.5.1；`app.asar` sha256 `ae9f7458…eb5f9`，`webview.asar` sha256 `a86afd07…cbaa1`）
- `openai/codex#71902`，《Codex Desktop sends raw Git diffs to analytics with analytics disabled, including credential-shaped content》，open，2026-12-31T08:33:54Z 发起，抓取时 21 条评论（Linux arm64 复现，2026-12-30 实测）
- `openai/codex#65305`（2026-12-02，关于"治理要求应独立于被治理组件执行"的讨论，由评论区用户引用）
- `openai/codex` schema 承诺：`codex-rs/core/config.schema.json`，commit `ce6d5381`
- 源码位点（随包版本 `rust-v0.180.0-alpha.5.1`）：`session.rs#L1912`、`session.rs#L855`、`analytics/src/client.rs#L503`
- 第三方审计 `NeHumorist/codex-local-audit`（11 月，最早记录 Git diff analytics event，本文未独立复核其结论）
- 文档：`learn.chatgpt.com/docs/config-file/config-reference`（`analytics.enabled` 的描述）、`help.openai.com` 关于 Codex 数据控制的文章

**未验证部分**：服务端留存与训练使用；VS Code 扩展是否同源；`git-review-mode=last-turn-only` 的动态效果；官方 X 回应的原文（`x.com` 抓取返回空壳）；以及修复版本号与修复时间（截至抓取时 issue 仍为 open）。
