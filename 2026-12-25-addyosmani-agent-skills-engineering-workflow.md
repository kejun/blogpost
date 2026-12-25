# 把“资深工程师的工作程序”写进 Agent：addyosmani/agent-skills 的 26 个 Skill、反合理化表与 16 个路由用例

> 12.6 万星的仓库，本体只有 3.6 MB、171 个 Markdown 文件。它贩卖的不是新能力，而是“让 Agent 不要走最短路径”的约束。

2026 年 12 月 25 日早上的 GitHub Trending 日榜上，`addyosmani/agent-skills` 夹在浏览器、爬虫与芯片工具之间，显得不太像“代码项目”：没有模型权重，没有服务端，`git clone --depth 1` 下来只有 **3.6 MB**，其中 171 个 `.md` 文件占了绝大部分体积。主目录 `skills/` 里是 26 个文件夹，每个文件夹的核心只有一份 `SKILL.md`。

但截至 **2026-12-25 08:01（北京时间）**，GitHub API 返回的数据是 **126,621 stars、13,170 forks**；仓库创建于 2026-02-15，我 clone 到的 HEAD 是 `702dac3`（2026-12-22 的 `chore(release): bump plugin manifests to 0.6.21`），许可证 MIT。它属于 2026 年最典型的一类新增量：不是“更强的模型”，而是“把资深工程师的执行流程写成 Agent 可加载的协议”，并配套安装器、校验器和回归用例。

先把可核验的体检数据摆在一起：

| 项目 | 数值（2026-12-25 08:01 北京时间） |
|---|---|
| Stars / Forks | 126,621 / 13,170 |
| 创建时间 | 2026-02-15 |
| 最近 push | 2026-12-23 22:32 UTC |
| clone 时 HEAD | `702dac3`，plugin 版本 0.6.21 |
| 许可证 | MIT |
| 仓库体积（depth 1 clone） | 3.6 MB |
| Markdown 文件数 | 171 |
| Skills 数量 | 26（25 个生命周期 skill + 1 个 `using-agent-skills` 元 skill） |
| `SKILL.md` 总字节数 | 366,161 B（约 366 KB） |
| Slash commands | 10（`/spec` `/plan` `/build` `/test` `/constraints` `/review` `/webperf` `/a11y` `/code-simplify` `/ship`） |
| `evals/plugin` 路由用例 | 16 个（每个目录一个 `prompt.md` + graders） |

这个仓库真正新增到生态系统里的东西是什么。它的 README 写得很直接：AI 编码 Agent 默认倾向于走最短路径，于是跳过规格、测试、安全审查这些“让软件可靠”的步骤；`Agent Skills` 要做的是把这些纪律固化成结构化的工作流。换言之，它不提供能力，提供的是**流程约束、验证门和反借口机制**。

为什么是 2026 年，而不是更早的“提示词工程”？因为 Agent Skills 已经有了公共格式。截至同一时间，`agentskills.io` 的文档把 Skill 定义为一个文件夹加一份 `SKILL.md`（至少包含 `name` 与 `description` 两个元数据字段），可选 `scripts/`、`references/`、`assets/`；并明确说明该格式**最初由 Anthropic 开发并作为开放标准发布**，此后由多家 Agent 产品采纳。加载方式被标准化为三级“渐进披露”：启动时只载入每个 skill 的 name/description；任务匹配时再读完整 `SKILL.md`；执行过程中按需加载引用文件或运行附带脚本。

标准解决“怎么写”，安装器解决“怎么分发”。`vercel-labs/skills`（npm 包名 `skills`，当前 npm 版本 1.12.2）在 2026-01-14 创建，同时点也已有 44,974 stars；`addyosmani/agent-skills` 的 Quick Start 第一条就是 `npx skills add addyosmani/agent-skills`，README 称该 CLI 可安装到 70+ 个 Agent（Claude Code、Cursor、Codex、Copilot、Cline 等）。格式标准化 + 一条命令分发，才让“一个 Markdown 包覆盖 12 万星”成为可能。

但星数不等于质量，也不等于效果。这个仓库真正值得拆的不是热度，而是它在 26 个 Skill 里塞进去的几个工程机制：**描述即路由、反合理化表、验证门、把 Skill 本身放进回归测试**。

## 一、解剖一个 Skill：description 是 API，正文只是实现

`docs/skill-anatomy.md` 把格式约束写得很死：每个 skill 一个目录，必须同名；frontmatter 的顶层键只允许 Agent Skills 规范的 `name`、`description`、`license`、`compatibility`、`metadata`、`allowed-tools`，`model`、`max_turns` 这类运行时控制必须下放到 `metadata` 或 per-agent 适配文件，否则校验器直接拒绝。`description` 上限 1024 字符，要求“先用第三人称说清楚这个 skill 做什么，再给出明确的 Use when 触发条件”。

这里有一条很容易被忽略、但决定成败的设计原则，文档原话是：**不要在 description 里概括工作流**，否则 Agent 可能照着摘要执行，而不是去读完整的 `SKILL.md`。换句话说，description 的职责只是“被检索到并触发”，不是“压缩版说明书”。以 `test-driven-development` 为例，它的 description 不写“红-绿-重构三步法”，而是列触发场景：“实现任何逻辑、修任何 bug、改任何行为时使用；即使请求里没提测试、即使代码是内联贴进来的、即使答案看起来显而易见——也要写失败测试，再改函数”。这段话本身就在堵后面会出现的借口。

正文的推荐结构也不是散文，而是五段式：Overview、When to Use（含 **When NOT to use** 排除项）、核心流程（编号步骤 + ASCII 流程图）、常见合理化与反驳表、Red Flags、最后是 Verification 清单。仓库强调“Process, not prose”——Skill 是 Agent 要执行的流程，不是给它读的参考文档，所以每一节都要落到检查点与退出条件。

这带来一个反直觉的结论：**Skill 的质量上限，主要取决于负例写得多好**。任何提示词都能说“要写测试”，但只有明确写出“什么情况下不该启用这个 skill”“Agent 说这句话时是在偷懒”，它才在长会话里守得住。26 个 Skill 的总体积是 366,161 字节，全部塞进上下文约 9.2 万 token（按 4 字节/token 粗估），没有哪个 Agent 的上下文愿意常态背着它。真正常驻的只有 description：26 段描述合计 10,389 字符，约 2.6K token。两者相差约 35 倍——这就是“渐进披露”不是概念、而是可算出来的账：

![SKILL.md 体积分布](2026-12-25-agent-skills-sizes.svg)

*图：26 个 SKILL.md 的体量分布（按 KiB，前 12 名；数据来自 commit 702dac3 实测）。最大 21.9 KiB（constraint-driven-development），最小 7.7 KiB（using-agent-skills），均值 13.8 KiB。*

上图还说明另一件事：即使在同一套包里，“什么时候加载”仍然重要。`constraint-driven-development`（21.9 KiB）和 `code-review-and-quality`（21.3 KiB）是最重的两个，而它们的触发条件恰恰最窄——“没有写下质量门槛时”“合并前审查时”。把重内容绑在窄触发条件上，是这套目录结构的隐含预算管理。

## 二、三个真正有价值的机制

### 1. 反合理化表：把 Agent 的借口提前写死

26 个 Skill 几乎都有一节 `Common Rationalizations`，两列对照：左边是 Agent 常用的偷懒话术，右边是反驳。`test-driven-development` 里能看到几条非常具体的：

| Agent 的合理化 | 仓库给出的反驳 |
|---|---|
| “先把代码跑通，之后补测试” | 你不会补的。而且事后写的测试测试的是实现，不是行为。 |
| “这太简单了，不用测” | 简单代码会变复杂，测试记录了预期行为。 |
| “我手动测过了” | 手动测试不会留下痕迹，明天的改动可能悄悄弄坏它。 |
| “代码自解释” | 测试才是规格，它描述代码应该做什么，而不是现在做了什么。 |
| “只是原型” | 原型会变成生产代码，从第一天写测试才能避免测试债。 |

最后还有一条反向的：“为了保险再把测试跑一遍”——反驳是干净的测试跑完后重复同一命令不增加信息，除非代码变了。这一条尤其能说明作者的目标不是“让 Agent 更听话”，而是**减少两种浪费**：跳过验证的浪费，和假装验证的浪费。

局限也要说清楚：这张表是文本，不是强制。它依赖模型在生成时真的读到了这一节。所以仓库才要另外做两件事——把高后果的约束变成脚本，把流程变成可回归的用例。

### 2. 从“建议”到“钩子”：能机械检查的就不要靠自觉

仓库里的 `hooks/` 给出的信号是：一旦某项纪律可以被检测，就不该只停留在 Markdown 里。`simplify-ignore.sh` 在 `PreToolUse` 读文件时把已审过的代码块替换成 `BLOCK_<hash>` 占位符，在 `Edit|Write` 之后再把占位符展开，会话结束时在磁盘上恢复；它保证“当前文件永远处于占位状态”，从而让 Agent 的注意力只落在变更区域。`sdd-cache` 钩子是另一个思路：对 `source-driven-development` 反复抓取的官方文档做本地缓存，但每次复用都带 `If-None-Match` / `If-Modified-Since` 向源站重新校验，只有 304 才用缓存——它解决的是 token 浪费，同时明确拒绝用“记忆”替代“验证”。

这与 `constraint-driven-development` 的定位一致：它要求把项目质量门槛写进 `CONSTRAINTS.md`，并在 diff 里盯住质量门槛被降低的迹象——`@ts-ignore`、`eslint-disable`、被 skip 或删除的测试、被拿掉的断言、空实现、被调低的阈值。**Skill 定义“该守什么”，钩子和校验器负责“守得住”**，两者缺一，约束都会在长会话里衰减。

### 3. 给 Skill 自己写回归测试

多数“提示词包”只发布文本，这个仓库带了 `evals/`。我实测 `evals/plugin/` 下有 **16 个用例目录**，每个目录是 `prompt.md`（一段真实用户输入 + 期望结果 + `max_turns` + `allowed_tools`）加 graders。用例同时包含正例和负例，命名直接写明了意图：

- `perf-fires-on-pasted-slow-function`：贴出 200 万行数据下 `seen.includes` 慢的代码，期望触发 `performance-optimization`，指出线性查找代价并建议用 Set + 同数据计时对比；
- `perf-stays-quiet-on-simplify`、`tdd-stays-quiet-on-refactor`、`code-review-stays-quiet-on-commit-message`：这些是**不该触发**的负例，测试的是路由是否会误报；
- `tdd-fires-on-pasted-bug`、`gitflow-fires-on-what-broke`：测试边界场景下能否命中。

这实际上把 Skill 的触发问题当成分类器来评估：正例测召回，负例测误报。对于 26 个描述互相有语义重叠的 skill 来说，后者往往更难——`review`、`simplify`、`perf` 的 description 都包含“代码质量”语义，如果路由只看关键词，很容易一起触发，把上下文塞满还会给出互相冲突的指令。

一个必须指出的事实差异：README 的“Project Structure”表格写的是 `evals/ (26 case files)`，但在 commit `702dac3` 里，`evals/plugin` 实际只有 16 个带 `prompt.md` 的目录（另有一批 `evals/fixtures` 夹具目录）。这可能是文档滞后，也可能是“26”把 fixture 计入了；无论如何，仓库内的路由回归集会随版本漂移，**引用数字时应回到具体 commit 去数**。同样，README 的“How it compares”里与 Superpowers（约 14 个 skill）、Matt Pocock skills（约 30 个）的对比是作者主观的形态对比，文档自己明确说“刻意不列星数和采用量，因为各家引用的口径差异很大、且每周在变”。这类自我限定反而提高了可信度。

## 三、它和 MCP、AGENTS.md、普通 Prompt 的边界

把这四样放在一起才知道该往哪儿投精力：

- **Prompt**：一次性任务指令，随会话消失，不可复用、不可评测。
- **AGENTS.md / CLAUDE.md**：项目事实与约定（构建命令、目录规范、禁忌），始终在场，属于“环境说明”。
- **MCP**：工具与数据连接协议，负责“Agent 能碰到什么”。
- **Skill**：可复用的**工作程序**，负责“碰到之后按什么顺序做、做到什么程度算完”。

四者是叠加关系，不是替代关系。也正因为 Skill 回答的是“流程”，它才有 `SKILL.md` 这种“先给摘要、再按需展开、最后给验证证据”的结构；MCP 的 tool schema 无法表达“写测试再改代码”这种顺序纪律。仓库的 `docs/comparison.md` 把三个主流技能包放在一张表里比较，也点出了三种不同的押注：`agent-skills` 押“全生命周期 + 反合理化 + 仓库内 eval”，Superpowers 押“子代理驱动的长程自主流水线”，Matt Pocock 的包押“单个专家的每日工作流 + 逐问引导（grill me）”。它们没有绝对的优劣，只对应不同的任务形态：前者适合“从一个功能想法推进到上线，每个阶段有人类检查点”，后两者适合“把一个已经清楚的需求丢给 Agent 自主跑很久”或“在需求不清时被追问到清楚”。

## 四、如果你要写自己的 Skill，这份仓库里能直接抄的清单

1. **一句话说清“做什么”，再加一组“Use when”触发条件**；把“When NOT to use”写在正文最前面。触发条件要写到具体症状（“请求里没提测试”“代码内联贴进来”），不要写“代码质量相关”。
2. **description 里不要写流程摘要**，否则模型会拿摘要当完整指令；description 只做路由。
3. **流程必须可执行**：编号步骤、每步的产出物、退出条件；能用 ASCII 流程图就别用长段落。
4. **写一张反合理化表**，至少覆盖你最怕 Agent 跳过的那三步；再写 Red Flags 让人类一眼看出跑偏。
5. **Verification 必须要求证据**：测试命令与输出、构建结果、运行时数据，而不是“看起来对了”。
6. **给 skill 写负例**：同一批请求里加入“不该触发”的对照，验证误报率；否则 skill 越多，路由越糊。
7. **能机械检查的，做成脚本或钩子**：阈值、文件路径、禁止项、缓存的重新校验；文本负责解释，代码负责强制。
8. **版本化并跑校验**：这个仓库自带 `validate-skills.js`、`validate-commands.js`、`validate-reference-links.js`、`validate-versions.js`，把“描述超长、命令与 skill 不一致、引用断链、版本号漂移”变成 CI 失败，而不是靠自觉。

## 五、风险与未被回答的问题

**供应链风险。** Skill 可以带 `scripts/` 与钩子，安装器会把它复制进 70+ 个 Agent 的发现目录；`npx skills add` 拉取的是 Git 仓库内容。一个 12 万星的包可信，不代表任意一个 skill 的钩子可信。`simplify-ignore.sh` 这类钩子会改写磁盘上的文件（虽然是可逆的占位符方案），这类能力一旦被恶意 skill 借用，风险远高于纯提示词。安装前读脚本、锁定 commit、审查钩子应该是默认动作。

**路由冲突会随规模恶化。** 26 个 skill 的描述里“review / quality / verify / tests”高度重叠，靠 description 做检索本身就是模糊匹配。仓库用 16 个用例做回归是正确方向，但规模远不足以覆盖 26×26 的组合；社区贡献增加后，描述漂移、触发重叠、以及“两个 skill 给出相反步骤”的冲突，都会变成维护负担。

**没有公开的效果数据。** 仓库没有发布“装了这 26 个 skill 之后任务通过率提升多少”的对照数据；README 提到一个第三方受控对比实验（LinkedIn 文章），但不在仓库内、我未复现。因此能成立的结论只有：“它提供了一套可执行、可检查的流程编码方式”，而不能说“它比别的技能包更快/更准”。星数衡量的是注意力，不是效果。

**适用边界。** 对于一次性脚本、配置修改、小重构，加载重量级 skill 的成本大于收益；仓库自己也给出了排除项（例如 TDD 明确不用于纯配置、文档、静态内容变更）。Skill 不是越多越好，26 个已经是需要元 skill（`using-agent-skills`）来做路由的规模；再多，路由本身就会成为瓶颈。

## 结语

`addyosmani/agent-skills` 的启示不在“它有多少星”，而在它把提示词工程往前推进了一步：把资深工程师的暗知识拆成**可触发、可执行、可验证、可回归测试**的流程资产，再用渐进披露控制上下文成本。12 万星背后是一个很朴素的事实——模型能力越强，瓶颈越不在“会不会写”，而在“会不会在没人盯着的时候仍然按规矩做”。

从这个角度看，Skill 不是 prompt 的升级版，而是 Agent 的流程标准库：description 是接口，正文是流程，反合理化表是防御性设计，eval 是回归测试，钩子是强制执行。谁先把这套东西做进自己的工程体系，谁就少交一点“Agent 觉得这样更快”的学费。当然，标准库只保证“有规矩可依”，不保证“规矩一定被执行”；真正的效果，仍要靠你自己的负例、校验和长期维护来证明。
