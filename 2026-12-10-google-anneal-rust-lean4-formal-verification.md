# Google 开源 Anneal：让 unsafe Rust 在 Lean 4 里“过一遍类型检查”

> 一个 alpha 阶段的验证器，15 天涨到 2600+ 星。比“它能证明什么”更有意思的，是它如何设计“自己不被信任”这件事。

2026 年 12 月 9 日，Hacker News 首页出现了一个不算“性感”的项目：**Anneal——用 Lean 4 对 Rust 程序做形式化验证**。抓取时它拿到 741 points，位于首页前列。GitHub 上，这个仓库创建于 11 月 24 日，截至 2026-12-10 08:05（北京时间）已有 **2,681 stars、66 forks**，最新 release 是 12 月 9 日发布的 `anneal-v0.2.0-alpha.17`。

一个形式化验证工具能在半个月左右获得这种关注度，本身就值得分析。原因大概有两个：第一，Rust 生态里“unsafe 代码到底对不对”是一个长期悬而未决的痛点；第二，Anneal 没有要求开发者学习一门新的验证语言，而是直接接进 `cargo`，去验证 `rustc` **实际编译出来的那份 MIR**。这个产品定位，比“又一个定理证明器”要聪明得多。

但真正让这篇文章值得写的，不是它的验证能力——alpha 阶段它能验证的 Rust 子集小得惊人——而是它在文档里反复回答的一个问题：**一个验证器，凭什么让你相信它的“验证通过”？** 在一个 AI agent 既能写实现、又能写测试、还能写证明的时代，这个问题比以往任何时候都更尖锐。

## 一、Rust 的承诺，止步于 unsafe

Anneal 的 README 开头复述了 Rust 社区那句半开玩笑的话：“只要能编译，它就能工作（if it compiles, it works）。”这句话的严格版本是：安全 Rust 的类型系统把内存安全的要求编码进了类型里，只要类型检查通过，程序就不会有未定义行为（UB）——编译器 bug 和平台 bug 除外。

但这个承诺有一个明确的边界：**unsafe Rust**。

README 用标准库里的两个除法函数做了对照，这个例子很能说明问题：

```rust
impl usize {
    /// # Panics
    /// 当 rhs 为 0 时 panic。
    pub fn strict_div(self, rhs: usize) -> usize;
}

impl usize {
    /// # Safety
    /// 当 rhs == 0 或 self % rhs != 0 时产生未定义行为。
    pub unsafe fn unchecked_div_exact(self, rhs: usize) -> usize;
}
```

`safe` 版本的实现必须处理**所有** `usize` 取值，包括 `rhs == 0`，因此编译器能保证它不会踩内存。而 `unsafe` 版本的签名无法表达“一对满足 `rhs != 0` 且 `self % rhs == 0` 的 `usize`”这个前提。类型系统只能排除一部分非法输入（比如 `-1`），剩下的非法值照样能编译通过：

```rust
let res: usize = unsafe { 1usize.unchecked_div_exact(0) };
```

于是就有了那个关键区分：**在安全 Rust 里，所有类型合法的值都是合法的；在 unsafe Rust 里，类型合法的值仍可能是非法的**。所谓“非法”，指的是会触发 UB。

Anneal 想做的事，就是把 Rust 的编译期承诺从 `unsafe` 边界之外接上：让开发者写的契约（“这个函数返回零”“这个转换不丢字节”“这个索引永远在界内”）也变成机器检查的对象，就像类型一样。

| | Rust | Anneal |
| :--- | :--- | :--- |
| 命令 | `cargo check` | `cargo anneal verify` |
| 契约面 | Rust 类型 | Rust 类型 + 形式化规格 |
| 保证 | 安全代码内存安全 | 被验证代码无 UB，且满足声明的规格 |
| 边界 | `unsafe` 代码不检查 | Rust 抽象机之外（FFI、内联汇编）必须公理化 |
| 人工审查面 | 所有 `unsafe` 块及其安全不变量 | 规格 + TCB 审计日志 |

注意最后一行。Anneal 并没有承诺“全自动证明一切”，它把人类的审查面从“所有 unsafe 代码”缩小到了“规格和信任基（TCB）审计日志”。这是一个很务实的交换：你仍然要读东西，但读的东西变少了，而且边界是明确的。

## 二、三件套与一张“收据”

Anneal 的输入由三部分组成：**程序**、**规格**（对预期行为的声明）、**证明**（程序满足规格的证明）。它把这三者相互校验，然后输出一张人类可读的 **receipt（收据）**，明确列出三件事：

- 什么被**证明**了（proven）；
- 什么被**假设**了（assumed）；
- 什么**不成立**（not correct）。

这个“收据”设计是整个项目最值得借鉴的工程决策之一。形式化验证最容易犯的错误，是把“验证通过”变成一个二值信号：绿了就合入，红了就修。但现实中，任何验证结论都依赖一组前提——编译器版本、目标平台布局、panic 策略、规格本身是否正确、验证器自身是否可信。把这些前提显式写进 receipt，等于强迫工具作者和用户一起面对“结论的适用范围”。

当前 alpha 的 receipt 是 `schema_version: 3`，会记录验证范围、编译配置、输入摘要、沙箱后端和假设列表。官方文档里还有一句很克制的自我描述：

> Anneal 目前还不是一个可信的程序正确性 oracle，但它是一个有用的**程序有 bug** 的 oracle。

这句话几乎可以作为所有 alpha 阶段工具的宣传模板：先证明它能发现错误，再谈它能证明正确。

## 三、为什么验证 MIR，而不是重写一遍 Rust

形式化验证工具通常面临一个两难：要么发明一门专用于验证的语言（表达力强，但没人愿意把生产代码重写一遍），要么直接分析源语言（好用，但语义模型和真实编译器之间容易产生偏差）。

Anneal 选了第三条路：**验证 `rustc` 实际编译出来的 MIR**。

它的流程分四段，每一段的职责边界都很清楚：

1. **Capture（`trusted/rustc-capture/`）**：`cargo anneal` 挂在正常的 Cargo 构建图里调用 `rustc`，等类型检查、借用检查、MIR cleanup 都完成、并且确认没有晚期错误之后，把 crate 的 `Runtime(PostCleanup)` MIR 机械地序列化成两个 Lean 文件——`Mir.lean`（纯数据定义 `Mir.crate : Trusted.Crate`）和 `Proof.lean`（声明 `theorem Proof.verify_crate : Trusted.CrateTheorem Mir.crate`）。同时记录目标平台布局、feature gate、panic 策略、溢出检查配置。
2. **Obligation（`trusted/lean/`）**：`Trusted.CrateTheorem Mir.crate` 把捕获的 MIR 和 Anneal 的 MIR 操作语义组合起来，断言“每个目标函数都无 UB，且满足规格”。
3. **Lowering & Proof（`theory/`）**：原始 MIR 里有很多编译器版本相关的细节，直接推理很别扭。`theory/` 里**不被信任**的 pass 把 MIR 降到一个干净、与版本无关的稳定表示，证明一个反向模拟（backward simulation）说明降级保留了验证所需的行为，然后用最弱前置条件（WP）、分离逻辑和领域 tactic 消解每个函数的义务。
4. **Kernel check（Lean 4）**：Lean 4 内核把 `Proof.verify_crate` 的证明项对着命题做类型检查。

这个设计的精髓在第 1 步的“机械翻译”和第 3 步的“降级证明”之间：**捕获阶段刻意不做任何语义归一化**，只做“无脑转写”，这样信任基里的 Rust 代码可以保持简单、小、可审计；所有聪明的变换都放到不被信任的 `theory/` 里，它们即使有 bug，也只能让验证失败，而不能让一个假定理通过内核。

这与“把 Rust 翻译成 Why3 / Boogie / SMT 再验证”的路线有本质区别。后者需要维护一个语义保持的翻译，翻译器本身往往变成新的信任基；Anneal 把翻译的“聪明部分”移出了 TCB，只留下“MIR 到 Lean 数据类型”的机械映射，再用外部参照物去锚定这个映射是否正确。

## 四、信任基：把“你该相信谁”拆成四块

任何验证器最终都会回到一个问题：**验证器自己错了怎么办？**

Anneal 的答案不是“我们的代码很小心”，而是结构性的。它把 TCB（Trusted Computing Base，必须被信任而无法被机器证明的部分）限制在 `trusted/` 目录下，并拆成四个组件：

1. **Compiler-to-MIR capture**：在 pinned `rustc` 完成类型检查、借用检查和 MIR cleanup 之后接入，把 MIR 机械转写成 Lean 数据定义，不做语义归一化；记录 target layout、feature gate、panic 策略和溢出检查配置。
2. **Boundary and specification auditing**：防止不被信任的 Lean 代码用 `sorry`、自定义公理、`native_decide`、编译器覆盖属性（`@[implemented_by]`、`@[extern]`、`@[csimp]`）、编译期元编程或命名空间遮蔽来绕过证明助手；同时用 Cargo workspace 的依赖边界保证可信 Rust 代码不依赖不可信代码。
3. **Orchestration and receipt integrity**：把 Lean 源码暂存、编译器调用、OS 级沙箱、目标定理审计和收据生成串起来，确保每个假设、每个加强/放宽 flag、每个范围边界都写进 TCB 审计日志。
4. **Mechanized Rust MIR semantics**：定义捕获后的 MIR AST、MIR 操作语义和顶层验证定理。这一层和真实 Rust 抽象机的任何偏差，都是直接的可靠性风险。

其中第 2 条里有一个很关键的机制，叫 **statement-origin separation（陈述来源隔离）**：每个顶层验证定理的**陈述**里出现的符号，必须来自 `trusted/`、Lean 的 pinned 基础库、被捕获的 Rust 程序，或人工审查过的规格模块——**绝不能来自 `theory/` 或用户证明模块**。

这条规则解决的是一个很阴险的攻击面：证明库可以在陈述层面做手脚。比如定义一个“看起来像” MIR 语义的抽象，把定理悄悄改写成弱命题，然后轻松证明。来源隔离让这种改写在内核层面无法通过——`theory/` 可以定义中间抽象，也可以证明辅助定理，但辅助定理只有被一个“陈述严格使用可信符号”的顶层 refinement/soundness 定理 roll up 之后，才能 discharge 义务。如果中间抽象曲解了 MIR，rollup 证明会直接类型检查失败。

另外，在新版 Lean 工具链上，Anneal 还能把完成的证明项导出成 NDJSON，交给**独立的 Lean 内核**（`nanoda`、`con-ron`）重放。这是“不要把所有鸡蛋放在一个内核实现里”的标准做法，虽然目前是 opt-in（`--allow-unpinned-lean`，要求 Lean v4.35.0+），但方向是对的。

## 五、AI 时代的特殊问题：自我确认循环

Anneal 文档里有一段话，我认为是整篇文档里最有洞察力的：

> AI agent 对代码质量构成一种独特的威胁：当 agent 同时写实现代码和测试时，存在一种真实的**自我确认循环**风险——agent 在一个模型里写下一个细微错误，再写一个共享同一错误的测试工具，然后报告 100% 通过率。

这不是假设。过去两年里，agent 生成的 PR 里“测试通过但测试是错的”已经成了 code review 的常见噪声。形式化验证本来是对抗这类问题的利器，但如果 agent 也来写证明和规格，同样的循环会以更高的形式复现：**规格写弱了，证明当然通过；证明写错了，验证器当然报错——但没人分得清是哪一种。**

Anneal 的对策是把证据分成两类，并且明确禁止用内部自洽替代外部锚定：

**外部锚定（external grounding）**：

- 与 pinned 的 `lean-miri` 参考模型做形式化 refinement 证明和 fault-equivalence 证明，在 `main` 分支的阻塞 CI 里跑。目前覆盖的是默认的无指针标量 profile（Profile v1）；实验性的 Profile v2（借用切片、数组、裸指针，但没有指针别名模型）还没有通用桥接，只有具体的 canary 证明在推进。
- 与 pinned 的 `MiniRust` 规格做对应性证明。
- 与真实 `rustc`（`-O0` 和 `-O2`）和 Miri（Tree Borrows）做差分测试和 fuzzing：比较标量返回值、可观察的调用/分支轨迹、panic/abort、发散行为，以及粗粒度的 UB/fault 判定。
- 对抗性红队：持续变异 `trusted/` 的守卫、语义规则和真实用户代码，跑红队 campaign，验证“坏代码和恶意输入会 fail closed，而不是悄悄通过”。

**结构与不可伪造的不变量（structural invariants）**：

- 在 Linux 上用 `bwrap` 或 Landlock+seccomp 把 Lean elaboration 关进沙箱，无网络、输入只读。`rustc` 和 build script 仍在沙箱外，所以处理不可信 crate 时要自己提供隔离环境；关闭沙箱会在收据里打上 taint。
- 对 `theory/` 和 `correspondence/` 做默认拒绝的语法预检（allowlist），在 elaboration 之前就挡掉任意编译期元编程、编译器覆盖和自定义公理。
- Cargo 依赖边界单向：CI 发现“更可信的代码依赖了更不可信的代码”就直接失败。
- **Guard-mutation checks**：自动变异防御性守卫，如果测试套件仍然通过，就说明这个守卫是死的或没被测到，构建失败。
- 穷举 match lint（进行中）：拒绝 `_ => ...` 这类兜底分支，防止新增 Rust/MIR 构造时悄悄走默认路径。

注意这套组合的层次感：外部锚定解决“模型是否贴近真实 Rust”，结构不变量解决“信任边界是否被绕过”，红队解决“我们自己写的守卫是否有效”。三者不能互相替代，文档也明确说“绝不把内部自洽当作外部锚定的替代品”。

这也是 Anneal 与许多“AI 辅助验证”项目的关键区别。后者常常停留在“让 LLM 生成证明脚本，跑通了就发布”；Anneal 反过来假设 **LLM 和人类都不可靠**，把可靠性建立在“内核检查 + 外部参照 + 可审计收据”上。这个思路对做 agent 产品的人同样适用：不要问“agent 能不能做对”，要问“agent 做错时，系统能不能 fail closed”。

## 六、它现在到底能验证什么：一份令人清醒的边界表

如果只看宣传，很容易以为 Anneal 已经能处理生产级 Rust。实际上，`docs/alpha.md` 里的支持/拒绝表长得像一份“劝退清单”。

当前 `0.2.0-alpha`（Stage 0）的定位是：**x86_64 Linux + glibc 的标量 MIR 子集（Profile v1）**，只能验证选定的函数/单态化实例（`UnitTheorem`），或者没有必需普通依赖和构建依赖的单个 lib/bin crate（`CrateTheorem`）。捕获时强制 `-Zmir-preserve-ub` 和 `-Zmir-opt-level=0`。

Profile v1 **支持**的类型包括：`bool`、`char`、8 到 128 位整数、`()`、`!`、`Ordering`、`(T, bool)` 溢出对、无 `Drop` 的零变体枚举、无字段枚举等。**拒绝**的包括：引用和裸指针、切片、数组、结构体、带载荷的枚举、`Drop`、浮点、一般元组、泛型。语句层面，字段投影、索引、解引用、`Aggregate`、指针/浮点/`Transmute` cast、内联汇编全部拒绝；终结符只支持 `Goto`、`SwitchInt`、`Return`、`Unreachable` 和一部分直接调用。

也就是说，**今天它连一个普通的 `&[u8]` 解析函数都验证不了**。

实验性的 Profile v2 放宽了不少：支持一般元组、`Range`、`Option<T>`、带载荷枚举、定长数组、无 `Drop` 的 crate 内结构体、单层 `&T`/`&mut T`、单层裸指针、`&str`、`Vec`/`Box` 句柄、`?` 运算符、切片索引等。但它**没有指针别名模型**（既不建模 Stacked Borrows 也不建模 Tree Borrows），因此直接拒绝“同一个函数体里混用引用和非 `FakeForPtrMetadata` 裸指针”的代码——比如 `<&mut [u8] as SplitByteSlice>::split_at_unchecked` 这种先 `as_mut_ptr` 再 `from_raw_parts_mut` 的标准模式。Profile v2 的对应性证明也还只是“curated canary + conservative-edge 域上的内核重放”，没有覆盖任意捕获的通用锁定定理。

这种“宁可拒绝，不可近似”的 fail-closed 策略，短期看会让工具显得很弱，但长期看是唯一能建立信任的路径。一个验证器最危险的失败模式不是“验证不了”，而是“验证错了还告诉你通过了”。Anneal 的文档反复强调“任何 profile 之外的构造都返回显式拒绝，而不是近似语义”，这句话应该被所有做静态分析的人贴在墙上。

那么它现在有真实用例吗？有，但很窄。官方 CI 里跑了一个叫 `verify_starnix_e2e.py` 的端到端检查：验证 **Starnix**（Fuchsia 的 Linux 内核兼容层）里 `ebpf_core` 的字节序转换函数，用 `Anneal.MirWp` 里的符号化 MIR helper 来证。脚本会用源码哈希绑定到原始十文件编译，先证明符号化路径对应真实源码执行，再检查固定的字节反转端点。另一个常被提到的目标是 `zerocopy`——一个大量使用 unsafe 做零拷贝类型转换的库，正好属于“无 `main`、泛型 API、给别人调用”的库型验证场景。

这两个例子说明 Anneal 的目标用户不是“写业务代码的人”，而是**写底层库、内核组件、加密例程、分配器和同步原语的人**。这类代码量不大，但每一行 unsafe 都值得被证明。

## 七、把“写规格”做成 agent 技能：一组反直觉的工作流

Anneal 仓库里有一个容易被忽略的细节：它自带 **agent skills**。运行 `cargo anneal skill` 可以打印 `cargo-anneal` 的 `SKILL.md`，也可以用 GitHub CLI 的 `gh skill install` 把技能装进项目仓库。仓库里还有 `spec-authoring`、`proof-scaling`、`boundary-audit`、`change-review`、`source-control` 等一组技能。

这不是“给项目加个 AI 噱头”。读 `spec-authoring/SKILL.md` 会发现，它实际上把“人类形式化验证专家的工作纪律”编码成了 agent 可执行的步骤，而且每一条都在对抗上面说的自我确认循环。

举几个具体设计：

**1. Body-last spec archaeology（最后才读实现体）**

技能明确要求：**不要**先读 Rust 实现来“发明”规格。先从至少两个非函数体渠道收集信息——文档注释、`# Safety` 注释、类型不变量、模块文档；单元测试、doc test、Miri 测试、真实调用方；上游 RFC、C/hardware 参考规格、ABI 文档。先用这些渠道写出初始的 `Specs.safety`（调用方前置条件）和 `Specs.property`（后置条件），**之后**才看函数体检查边界行为（整数宽度、错误变体、截断）。

如果函数体和至少两个非函数体渠道矛盾，必须停下来向用户提出“意图决策”：是 Rust 代码有 bug，还是文档过期？**绝不允许悄悄放宽规格去迁就可疑代码。**

这一条直接掐死了 agent 最常见的作弊路径：读一遍实现，把实现的行为抄成“规格”，然后证明“实现符合自己”。这种规格在逻辑上永真，在工程上毫无价值。

**2. 反回声（anti-echo）与客户端充分性**

技能要求拒绝“把 Rust 控制流或算术 AST 逐分支抄进 Lean”的同义反复规格。规格应该陈述独立读者能验证的数学或行为性质：边界、守恒律、与更简单标量/参考模型的位精确等价、顺序保持、往返可逆性。

还要检查“客户端充分性”：找出真实调用方的期望，写一个临时 `theorem`，**只使用** `Specs.safety` + `Specs.property`（不准偷看 `Proof.*` 或 `Captured.lean`）去证明调用方需要的后置状态性质。如果证不出来，说明规格不够强；如果某个子句没有任何客户端用到，就要解释或删掉。技能甚至要求记录 `clauses: N, client-exercised: M` 的覆盖统计。

**3. 空真（vacuity）与双极变异检查**

形式化验证里最经典的骗局是：把前置条件写成 `False`，于是没有任何调用方满足它，证明当然通过。技能要求在写证明之前先做“假设级”的健全性检查：构造具体合法参数见证 `Specs.safety` 可满足；构造合法 `(input, output)` 对见证 `Specs.property` 可满足；确认 `Specs.safety` 推不出 `False`。

然后是**双极变异检查**：
- 负极性：临时把 Rust 返回值改掉（`+ 1`，或把 `<` 改成 `<=`），验证要么 `cargo test` 失败，要么 `Expected.lean` 拒绝这个未受保护的规格；
- 正极性：验证一个违反 `Specs.safety` 某个合取项的调用方，无法满足前置条件见证。

这两个检查都很便宜，却能抓住“规格写宽了”和“前置条件写死了”这两类最常见的事故。

**4. 规格与证明分离**

`Spec.lean` 和 `Proof.lean` 的修改要放在不同的可审查 commit 里；每个规格 diff 必须用 `Spec-Change:` 行标注 `initial` / `tightening` / `weakening` / `refactor`；任何 `weakening` 都需要用户显式授权并重跑第 3、4 步。

这套纪律的价值在于：它把“规格变更”从“证明失败的修复动作”里剥离出来。现实中，很多验证事故不是证明写错，而是有人为了让证明通过，悄悄把规格改弱了。把 weakening 变成一个需要授权的显式事件，是最便宜的防御。

从产品角度看，这组技能其实定义了 **agent 在验证工作流里的正确位置**：agent 适合做信息收集、规格草拟、变异测试、证明脚本迭代这些高吞吐、可验证的工作；但“规格是否符合人类意图”必须由人确认。Anneal 没有让 agent 去“证明正确”，而是让 agent 去**扩大可审查面**——这比“让 AI 自动修复一切”要现实得多。

## 八、放在验证工具谱系里看：Anneal 的差异化在哪

Rust 生态里已经有一批验证工具，粗略分三类：

- **模型检查**：以 Kani 为代表，把 Rust 降到 CBMC 的模型里做有界检查。优点是自动化程度高、能直接找到反例；缺点是有界，且信任的是 CBMC 的语义模型。
- **演绎验证（SMT 路线）**：Prusti、Creusot 通过 Viper/Why3 生成验证条件，交给 SMT solver；Verus 则把规格和证明直接嵌进 Rust 语法，用 Z3 消解。优点是表达力强、能证函数性质；缺点是规格语言和 Rust 的融合程度、以及 SMT 编码的可信度，都是长期维护成本。
- **基础验证（foundational）**：Anneal 属于这一类。它不信任 SMT solver 的“unsat”，而是把证明项交给 Lean 4 的小内核检查；所有自动化都在内核之外，错了只会导致证明失败。

这个定位带来的取舍很明显：

**优势**是信任链短且可审计。SMT solver 返回 unsat 时，你相信的是一个几十万行 C++ 程序的正确性；Lean 内核返回通过时，你相信的是一个几千行、被形式化社区长期审视的内核。对于安全关键领域，这个差别不是学术洁癖，而是认证成本。

**代价**是自动化和规模。SMT 路线可以处理更大的函数、更复杂的算术；Lean 路线需要显式的证明脚本，用户（或 agent）要写更多东西。Anneal 的应对是“库优先、增量采用”：先证一个 unsafe 函数的基线内存安全，再扩到 crate 级功能正确性；用 WP、分离逻辑和领域 tactic 降低证明负担。但这条路能不能在真实库的规模上走通，目前还没有公开的硬数据。

**另一个差异化**是“不要求重写”。Verus 需要把 Rust 代码放进它自己的语法和验证环境里；Anneal 走 `cargo anneal verify`，验证的是 `rustc` 编译的那份 MIR。对已有代码库来说，迁移成本差一个数量级。当然，代价是它对 MIR 的建模必须紧跟 `rustc` 版本——这也是为什么它要 pin 工具链、记录编译配置、做多版本工具链策略。

需要强调：**这些工具不是互相替代关系**。Kani 适合在 CI 里快速找 bug，Verus 适合新写的验证友好代码，Anneal 适合给已有的 unsafe 库补“可审计的正确性证据”。把它们放在同一条流水线的不同阶段，比争论“谁更强”更有意义。

## 九、清醒地看：alpha 的六个硬限制

Anneal 值得关注，但不值得现在就押上生产安全。以下几点在官方文档里都写得很清楚，值得逐条记住：

**1. TCB 还没经过独立审计。** `docs/alpha.md` 明确写着：`0.2.0-alpha`（Stage 0）**尚未完成对信任基的独立审计**，不要把它当作生产级安全或可靠性保证，并且要预期频繁的破坏性变更。一个验证器的 TCB 审计，重要性不亚于验证器本身；在审计完成之前，“通过”只能算工程信号，不能算认证证据。

**2. `rustc` 在沙箱外运行。** Lean elaboration 被关进了 `bwrap`/Landlock 沙箱，但 Rust 编译本身仍以调用者身份执行。也就是说，`build.rs` 和 proc-macro 可以在你的机器上做任何事。处理不可信 crate 时，必须自己提供隔离执行环境；在非 Linux 主机上更是如此。

**3. 规格的正确性仍然是人的责任。** Anneal 能证明“程序满足规格”，但不能证明“规格是你要的”。文档把人工审查面定义为“声明的规格 + TCB 审计日志”，并且承认“完整的审查面报告仍在开发中”。这意味着当前版本的收据还不能自动告诉你“所有该看的地方都看了”。

**4. 规模和性能没有公开基准。** Profile v1 只覆盖标量、无指针、无返回调用的子集；Profile v2 虽然扩展了引用和裸指针，但没有别名模型，混用就直接拒绝。对于真实库里的复杂控制流、泛型实例化链（当前上限是 512 个不同实例、32 层实例化链）、大 crate，验证时间和证明工程量都还是未知数。官方给的两个案例（Starnix eBPF 字节序、zerocopy）都是“窄而深”的函数级验证，不是 crate 级全覆盖。

**5. 文档与上手成本不低。** HN 讨论里有一条抱怨值得记录：想找一个最小示例 surprisingly hard，文档很难通读、几乎没有 examples。对一个 alpha 工具来说这不致命，但它会直接影响“可审计”承诺的落地——如果连示例都要从八万多字的 `alpha.md` 里挖，用户很难独立复现验证结论。

**6. “无错误”是一个条件命题。** Anneal 的承诺是：**如果** TCB 审计日志里的代码正确、假设有效、并且 Anneal 在未被攻破的环境里没有报错，**那么** 代码无 UB 且满足规格。这个“如果”不是免责声明，而是整个设计的诚实边界。任何使用它的人都应该把 TCB 审计日志当作交付物的一部分，而不是背景噪声。

那么现在该怎么用？如果你的团队维护底层库，比较务实的起点是：

- 选一个**没有指针、逻辑独立、有明确安全契约**的 unsafe 函数（比如字节序转换、边界检查、位操作），先用 Profile v1 跑通“规格 → 证明 → 收据”的完整闭环；
- 把工具链 pin 死，把 `request.json`、规格模块、收据一起入库，让验证结果可复现；
- 把 receipt 当作 code review 的材料，而不是 CI 的绿灯；
- 关注 Stage 0 → Stage 1 → Stage 2 的成熟度 issue（`#32`、`#27`、`#33`），等 TCB 审计和 Profile v2 的通用对应性证明落地，再考虑扩大范围。

## 十、结语：真正的产品是“信任的架构”

Anneal 现在能验证的 Rust 子集很小，小到很多宣传语会显得超前。但它给出的工程答案，比“我们能证明一切”有价值得多：

- 把验证对象锚定在 `rustc` 真正编译的 MIR 上，而不是另造一门语言；
- 把 TCB 拆成四个可审计组件，用 statement-origin separation 防止证明库改写命题；
- 用 Lean 内核做最后裁判，把自动化赶到不被信任的一侧；
- 用 `lean-miri`、`MiniRust`、`rustc`、Miri 做外部锚定，明确禁止内部自洽冒充证据；
- 用 fail-closed 的 profile 拒绝“近似语义”，宁可说“不支持”，也不说“大概对”；
- 用 receipt 把“证明了什么、假设了什么、没证什么”变成可交付物；
- 用 agent skills 把验证专家的纪律编码成可执行流程，而不是让 agent 自由发挥。

这套东西的组合，本质上是在回答一个 AI 时代越来越重要的问题：**当生成代码的成本趋近于零时，验证的成本就成了瓶颈；而验证本身如果也被生成，信任该建立在哪里？**

Anneal 的答案是：建立在小的、可审计的、被外部参照物锚定的信任基上，建立在“错了就拒绝”的失败模式上，建立在把假设写清楚的收据上。这个答案不一定最终胜出，但它是目前少见的、从头到尾自洽的工程方案。

对做 AI agent 和开发者工具的人来说，Anneal 最值得抄的不是 Lean 证明，而是它对“信任”的产品化处理：**不要承诺一个不会犯错的系统，承诺一个犯错时你能看见、能审计、能拒绝的系统。**

---

**参考与数据来源**

- Google Anneal 仓库与文档：<https://github.com/google/anneal>（README、`docs/alpha.md`、`docs/how-anneal-earns-trust.md`、`docs/design.md`、`PRINCIPLES.md`、`skills/spec-authoring/SKILL.md`）
- 仓库数据：截至 2026-12-10 08:05（北京时间），GitHub API 显示 2,681 stars、66 forks、530 open issues；创建于 2026-11-24；最新 release `anneal-v0.2.0-alpha.17`（2026-12-09 22:46 UTC）
- Hacker News 首页：抓取时 741 points
- 官方 CI 案例：`ci/verify_starnix_e2e.py`（Starnix `ebpf_core` 字节序转换验证）
