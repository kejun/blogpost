# 87 MB 的 Hello World：Go 链接器、反射与 LLM SDK 的体积账

2026 年 12 月 15 日，Joseph Liu 发在个人博客上的《The Anthropic and OpenAI SDKs blew up my Go binary size by 75 MB》登上 Hacker News 首页（截至我写作时的 12 月 16 日上午，154 分、96 条评论）。他的故事很简单：一个只做基础 LLM 调用的小 Go 项目，编译产物超过 100 MB，其中 75 MB 来自 Anthropic 和 OpenAI 的官方 Go SDK。

比帖子本身更值得记一笔的是后续：OpenAI 的 API 工程师 justinblat 当天就在 HN 评论区露面，承认"你说得对"，并甩出两个提交——先砍掉 20%，再说"这里还有 10%"（[PR #1411](https://github.com/openai/openai-go/pull/1411)，12 月 15 日 21:44 UTC 合并）。一个前端时代的老话题（"你的 bundle 为什么这么大"）换了个语言重新上演，而且是在 AI 基础设施这个最不应该忽视分发的场景里。

HN 上吵得最凶的其实不是技术，是态度：有人贴出"我用 4,331 行代码直接调 7 家 API，只增加 0.2 MB"，有人说"这就是 vibecoding 文化不在乎体积的又一个例证"。但真正有意思的是技术层的问题——**为什么 Go 的死代码消除（DCE）救不了它**。这个问题在帖子里被解释了一半，另一半我花了几个小时动手测，结果和我想的不太一样。

本文做三件事：

1. 把帖子的数字放到我自己的机器上复现，给出一组可核对的构建对照表；
2. 把体积来源拆成三层机制，并指出一个我没料到的事实：**"你把什么对象传给模板"在很多情况下根本不重要，重要的是你有没有把模板引擎链接进来**；
3. 给出可落地的处置顺序——包括为什么 `-ldflags="-s -w"` 只是把问题砍掉三分之一。

所有实验环境：Go 1.24.5 linux/amd64，2 vCPU / 7 GB 内存，`CGO_ENABLED` 默认，无 `-trimpath`，模块 `github.com/anthropics/anthropic-sdk-go v1.84.0`、`github.com/openai/openai-go/v4 v4.9.0`（v1 分支对照用 `v1.12.0`），构建日期 2026-12-16。所有数字都是我这台机器上的单次构建实测，不是文档抄录。

## 先把坐标系立起来

"75 MB"这个数字如果没有锚点，很容易被当成博主的机器问题。所以我先从最小的东西开始，一级一级往上堆，每一步只加一个变量：

| 构建内容 | 默认构建 | `-ldflags="-s -w"` |
| --- | ---: | ---: |
| `fmt.Println("hi")` | 2.20 MB | 1.43 MB |
| `net/http` 直接 POST `/v1/messages` | 8.59 MB | 5.82 MB |
| + `anthropic-sdk-go v1.84.0`（一次 `Messages.New`） | 17.28 MB | 11.57 MB |
| 只用 `openai-go v4.9.0`（一次 Chat Completions） | 32.19 MB | 21.56 MB |
| 两个 SDK 都在（各一次调用） | 43.67 MB | — |
| 两个 SDK + `html/template` 渲染一个页面 | **87.49 MB** | 59.94 MB |
| 只用 `aws-sdk-go-v2` 的 S3 `ListBuckets` | 14.52 MB | 9.86 MB |

几个立刻能读出来的结论：

- **SDK 的成本已经超过 HTTP 客户端本身**。裸 `net/http` 的 8.59 MB 里有大约 6 MB 是 TLS + HTTP/2 + 证书池，而这些 SDK 在它之上又叠了 8.7 MB（Anthropic）和 23.6 MB（OpenAI v4）。
- **`-s -w` 不是答案**。它剥掉的是符号表和 DWARF，87.49 MB 变 59.94 MB——只减少了 31%，剩下接近 60 MB 全是真代码。人们习惯性把它当"瘦身开关"，但在这个量级上它只是把症状从"能看懂的臃肿"变成"看不懂的臃肿"。
- **AWS SDK 并不无辜，只是小一号**。作者的帖子里说 AWS 的 Go SDK "也很大，但为基础功能拉进来的没这么多"。在我的测试里，S3 一个 `ListBuckets` 就 14.52 MB，和 Anthropic SDK 的 17.28 MB 同一量级。所以这不是"LLM 厂商特别烂"，而是**大而全的生成式 SDK + Go 的链接模型**共同制造的必然结果，只是 OpenAI v4 把这个必然性推到了极端（32.19 MB 一个文件）。

顺带确认一下帖子的"构建要 2 GB"这条：我这里两个 SDK 合计的模块缓存 519 MB、构建缓存 446 MB，冷构建 Anthropic-only 用了 80 秒。数字和他的 2 GB 不同，但性质一致——为了编译一个 hello world，你机器上悄无声息地多了一 GB 的东西。

## 机制一：链接器对反射的"保守投降"

Go 的链接器确实会做死代码消除：从 `main.main` 出发标记可达符号，删掉没人引用的函数和数据。这套机制在纯静态调用的代码里工作得很好——上面的表里，`anthropic-sdk-go` 有 148,023 行、227 个文件，只调用了一次 `Messages.New`，最终只增加了 8.7 MB，说明 99% 的服务类型都被正常丢掉了。

问题出在反射。`reflect.Value.MethodByName` 允许你用**运行时的字符串**拿到一个方法：

```go
func (v Value) MethodByName(name string) Value
```

字符串一进参数，编译器就无从知道你到底会调哪个方法。链接器于是只能做最保守的假设：**凡是导出方法，一律保留**。博文作者说这条限制"写在 MethodByName 的文档里"；我在 Go 1.24.5 的 `src/reflect/value.go` 注释和 `go doc reflect.Value.MethodByName` 里都没有找到对应文字，所以这条我不当作"官方承诺"引用，只以实测为准（下面的对照实验会给出具体数字）。可以确认的是社区共识：HN 评论区里 masklinn 的总结很到位——"只要有任何一处反射，你的 DCE 就完了。"

也就是说，SDK 的体积不是"用多少拿多少"，而是**由链接器是否愿意相信你的程序决定的**。一旦程序里出现一个运行时可变的 `MethodByName`，整个可达类型集合上的导出方法就都变成了"可能被调用"。这是 Go 版本的、更粗暴的 tree-shaking 失效。

## 机制二：`html/template` 是那个把闸门打开的人

帖子里最精彩的观察在这里：作者的项目根本没有直接 import `reflect`，他用的是标准库的 `html/template` 写静态页面。而 `text/template/exec.go` 第 704 行是这么取模板字段/方法的：

```go
// text/template/exec.go:704（Go 1.24.5 源码）
if method := ptr.MethodByName(fieldName); method.IsValid() {
    return s.evalCall(dot, method, false, node, fieldName, args, final)
}
```

`fieldName` 来自模板文本（`{{.Foo}}`），编译期完全未知。于是**任何链接了 `html/template` 或 `text/template` 的二进制，全局都背上这条约束**。这是典型的"依赖的传递性代价"：你没有选择反射，你的依赖替你选了。

我把它做成一个干净的对照：同一份代码，模板里只渲染字符串，链接结果 49.04 MB 和 49.05 MB——**几乎没有差别**（这是 v1.12.0 SDK 下的数据）。也就是说，我在这个方向上最初的假设——"只要不把 `*openai.Client` 传进模板数据就没问题"——在那种配置下是错的。原因不在模板，在"链接进了模板引擎"。

## 机制三：谁让类型变成可达的？`init()` 里的 union 注册

但是换成 `openai-go v4.9.0` 之后，同一组对照出现了不同结果：

| 配置（v4.9.0 + anthropic v1.84.0） | 体积 |
| --- | ---: |
| 两个 SDK，不用模板 | 43.67 MB |
| 两个 SDK + 模板，但模板只渲染字符串 | 50.48 MB |
| 两个 SDK + 模板，把 `*Client` 传进模板数据 | **87.49 MB** |

这次差出了 37 MB。为什么 v1 和 v4 的答案不一样？答案是**"可达类型"的集合有多大**。

看 OpenAI SDK 的生成代码，`chatcompletion.go:438` 有这么一段：

```go
func init() {
	apijson.RegisterUnion[ChatCompletionAssistantMessageParamContentArrayOfContentPartUnion](
		"type",
		apijson.Discriminator[ChatCompletionContentPartTextParam]("text"),
		apijson.Discriminator[ChatCompletionContentPartRefusalParam]("refusal"),
	)
}
```

这是为了 JSON 反序列化时按 `type` 字段分派而生成的注册代码。`func init()` 是 Go 的魔法函数，**包被导入就一定会执行**。它在运行时把类型参数、判别器和变体类型登记进全局表——这意味着这些类型在运行时是"活"的，链接器不能删。我在 v1.12.0 里数了 24 处 `RegisterUnion` 调用、16 个文件里带 `init()`：**整个 SDK 的类型体系在程序启动时就已经全部可达**，模板的 `MethodByName` 只是把这条可达性兑现成了方法表。

v4 里这层注册的形态变了，类型不再天然全局可达，于是"你把 `*Client` 塞进模板数据"这件事才真正开始起作用：模板能反射到 `openai.Client` 上的任何导出方法，从而把一大片服务类型拖成可达，连同它们的导出方法一起。实测符号数：v4-only 时 `openai-go/v4` 相关符号 35,736 个，加上模板后 67,626 个；Anthropic 从 16,342 涨到 36,577。两个 SDK 的 562 个 `(*XxxService).*` 服务方法（如 `BatchService.Cancel`、`AudioSpeechService.New`）全部在列——实际只调用了其中一个。

## SDK 侧的那笔账：生成代码把"共享"写成了"复制"

把体积全归给链接器，对 SDK 作者不公平；但反过来，把责任全推给"生成器"也不对。OpenAI 那位工程师给出的修复很说明问题。

[PR #1411](https://github.com/openai/openai-go/pull/1411) 的标题是《fix(api): reduce binary size when encoding request objects》，描述只有一段话值得抄下来：请求类型改为把**共享的元数据**传给 `param.MarshalObject`，让 Go 能跨请求类型复用同一个编码器。我的 `openai-go v4.9.0` 基线已包含第一轮体积优化 [#1410](https://github.com/openai/openai-go/releases/tag/v4.9.0)。#1411 的数据来自维护者用 Go 1.26.8 / 1.27.0、禁用 CGO 并剥离符号和调试信息后编译的 Responses 示例，对照版本也是 v4.9.0：Go 1.26.8 下从 21,938,338 字节降到 19,828,898 字节（−9.62%），Go 1.27.0 下减少 8.86%。这两个比例不能直接套到我的双 SDK 构建。

注意这里的关键词：**"复用同一个编码器"**。生成式 SDK 的默认写法是"每个请求类型生成一套自己的序列化逻辑/元数据"，因为生成器只看单个类型，不看全局。于是 N 个请求类型就产生 N 份几乎相同的元数据，而且每一份都在 `init` 或包级变量里被引用——**既是体积，又是可达性**。这不是 LLM SDK 独有的病，但 LLM API 的类型宇宙（工具调用、多模态、流式事件、批处理、agent session、视频缓存断点……）长得离谱：Anthropic v1.84.0 有 227 个非测试 `.go` 文件、148,023 行，OpenAI v1.12.0 有 94 个文件、50,060 行。在这种规模下，"每个类型复制一份"就变成了几十兆。

同一方向上还有 Anthropic 侧的一个开放问题：PR [#373](https://github.com/anthropics/anthropic-sdk-go/pull/373)（2026-06-19 创建，截至 12-16 仍是 open），讲的是每层嵌套类型都自己实现 `MarshalJSON`、逐层整棵子树复制 buffer，导致 8 MiB 的 base64 附件实际分配约 58 MB。这是**运行时内存**的问题，不是二进制体积，但根因是同一个：生成的类型各自为政，共享不了。

所以把这三层串起来看：

> 可达类型多（`init` 注册 + 模板反射）× 每个类型的方法与元数据多（生成器不共享）= 二进制体积。

任何单一变量下降一点，效果都很有限；三个一起作用于同一个方向，才有 87 MB 这种结果。

## 那怎么办：按"代价/收益"排序的处置表

我把能想到的手段按实测收益从高到低排了一遍。所有数字都来自上面的同一台机器。

**1. 别把 SDK Client 传给模板（同一二进制减 37.01 MB）**

我保留了两个 SDK 和模板引擎，只把传给模板的 `*Client` 换成字符串数据。同一个二进制从 87.49 MB 降到 50.48 MB，仍高于不使用模板的 43.67 MB。如果还要隔离模板引擎与 SDK，可以考虑拆成两个构建产物；这次没有测量拆分后的总体积。拆分时，渲染 HTML 的二进制不要 import SDK；调 LLM 的二进制不要 import `html/template`（也不要用任何"通用反射"框架：`text/template`、表单绑定库、部分 ORM/DI 容器、某些校验库都有同样效果；我实测 `text/template` 与 `html/template` 的 v1 结果分别是 48.70 MB 和 49.04 MB，差别可以忽略）。

如果你必须在一个进程里同时提供页面和 LLM 调用，用代码生成型模板（如 `templ` 这类把模板编译成静态方法调用的方案），它是普通函数调用，不破坏 DCE。

**2. 直接用 `net/http`（−35 MB，但要自己付工程费）**

8.59 MB 对 43.67 MB。HN 上 Alexander9 说他的 agent harness 用 4,331 行手写 HTTP 支持了 7 家 provider、只增加 0.2 MB。这条路在"只做 chat completion"的场景里非常划算；代价是你得自己处理那些 OpenAI 工程师在评论里点名的麻烦：SSE 流在中途中断并返回 200 之后要如何续、multipart 混着 JSON 和二进制与多种 MIME 怎么拼、并行 tool call 的增量参数怎么拼接、WebSocket 上用户打断模型输出时怎么收尾。这些不是"多写点 if/else"，是各自都值得一篇 type-safe 设计文档的状态机。**如果一家厂商的 API 里你只用了 3% 的字段，别为 97% 的类型付费**——这是判断该不该用 SDK 的真正标尺，而不是"官方 SDK 更可靠"这种口号。

**3. 推动 SDK 瘦身（这一轮实测收益 10%–20%）**

OpenAI 的两次优化说明这条路能走。第一轮已包含在我的 v4.9.0 基线中，第二轮的缩减比例来自上面的 Responses 示例。他们的工程师还提到一个方向："只做 Responses API 的独立包，让它非常小"。这种"按端点拆包"的思路比"每个请求类型共享编码器"更根治，因为它解决的是可达性问题：**导入的包越小，被 `init` 和类型宇宙绑住的东西就越少**。作为使用者，能做的就是保持依赖更新——以及像帖子作者那样，把可复现的数字发出来。

**4. `-ldflags="-s -w"`（−31%，但别指望它）**

87.49 → 59.94 MB。可以叠加，但它只是剥调试信息；如果目标是"下载体积"，它在 CI 里是免费的一步，如果目标是"理解为什么大"，它只会让问题更难诊断（符号没了，`go tool nm` 也看不到谁在贡献体积）。

**5. 换思路：把消耗翻译成"你的用户下载了多少"**

HN 上有一条评论值得所有做桌面工具的人抄进设计文档：Juggler 的作者说他同时装了 OpenAI、Anthropic、Gemini 和若干臃肿依赖，全平台下载体积仍压到 30 MB 左右。这说明**体积预算是一个可以被当作需求管理的指标**，和 bundle size budget 一样：在 CI 里设阈值、超过就失败，比事后写博客有效得多。

## 为什么值得认真对待：这不是"抠门"

HN 上有一条略带嘲讽的评论意外地说到了点子上：安卓/Node 生态里，75 MB 的增量不会有人写博客；一个 Go 开发者却为此写了长文。这个反应本身揭示了 Go 社区长期持有的一个默认契约——**单个二进制应该小、可静态分发、没有运行时依赖**。Go 之所以被大量用于 CLI、agent、边缘和开发者工具，恰恰是这个契约支撑的。

LLM SDK 正在单方面撕毁这个契约。而且它发生在最不该发生的产品上：**如果你在写一个 agent/CLI，你的二进制很可能要放进别人的容器里、塞进 CI 的缓存层、被桌面应用一起打包**。体积从"品味问题"变成"分发成本问题"，再变成"别人是否愿意用你"的问题。OpenAI 工程师在评论里讲的另一面也很中肯：SDK 的价值在于处理 SSE 半截流、并行 tool call 的增量拼接、multipart 混合类型这些"协议里的脏活"，以及提供一份**带类型的领域知识**（类型 + 文档字符串 + 示例，对 agent 尤其重要——agent 读类型就是读 Spec）。这是真实的、不该被"我手写 4000 行"轻易抹平的收益。

所以他给的解法方向并不是"别用 SDK"，而是"让 SDK 的体积与其收益相称"。这个立场我很认同，但我还想补一句：**如果一份 SDK 的默认构建会让导入者的产物翻倍，那这个 SDK 还没有达到"可以推荐给别人"的工程标准**。类型安全是优点，包体积是义务。

还有一层容易被忽略：这次事件里，双方在同一个下午完成了"发现问题→回应→修复→给出下一步方向"的完整闭环，全部发生在公开的 HN 评论区和 GitHub PR 上。对一个 12 月 15 日发布的 SDK（v4.9.0 就是当天 20:29 UTC 发出来的）来说，这种响应速度是加分项。相比"我的 SDK 很干净"的自我描述，**可观测、可复现、可被外部提交数值的证据链**才是 AI 基础设施时代真正的信任来源。

## 动手检查清单

如果你怀疑自己的 Go 二进制也中了同样的招，按下面顺序查，一条命令能拿到答案：

```bash
# 1. 体积构成：谁在贡献符号数（大数字通常一眼可见）
go tool nm -size ./app | sort -k2 -nr | head -20

# 2. 某个 SDK 被链接了多少符号；以及方法表里有多少 Service 方法
go tool nm ./app | grep -c 'openai-go'
go tool nm ./app | grep -oE '\(\*[A-Za-z0-9_]+Service\)\.[A-Za-z0-9_]+' | sort -u | wc -l

# 3. 确认反射是否被链接（html/template、text/template、校验库…）
go tool nm ./app | grep -c 'text/template'

# 4. 检查 init 是否大面积注册类型（在模块缓存里搜）
grep -rc 'func init()' $(go env GOMODCACHE)/github.com/openai/openai-go/v4@v4.9.0 --include='*.go' | grep -v ':0'

# 5. 做对照构建：临时把模板调用注释掉，比较体积差
go build -o /tmp/a ./cmd/app && go build -tags=notemplates -o /tmp/b ./cmd/app && ls -l /tmp/a /tmp/b
```

第 5 步是整个方法论的核心：**不要猜，做差**。我上面所有结论都是"同一份代码、只改一个变量、比两次 `ls -l`"得来的；帖子里作者也是先怀疑到 SDK，再临时移除 `html/template` 观察 25→8 MB、51→25 MB 的变化。体积问题和性能问题一样，只有 ablation 才算证据。顺手记住两个给别人复现时必备的变量：Go 版本（`go version`）、`CGO_ENABLED`、模块版本与 commit、以及是否带 `-s -w`——没有这四项，两个数字不可比。我和 OpenAI 的 PR 数字就对不齐（他们 21.9 MB / 我 32.19 MB，Go 1.26/1.27 vs 我的 1.24.5、他们用 Responses 示例、我用 Chat Completions），这不是谁在撒谎，只是环境不同。

## 一个更一般的问题

最后跳出 Go。这次事件的结构是普遍的：**语言的静态优化边界 + 库的动态灵活性**。Python 里是 import 时间和内存（一个 `import anthropic` 拉进来多少依赖）；JS 里是 package 的默认出口；Rust 里是 serde 派生出的每个类型一份 impl 带来的编译时间和代码量；Go 里是反射杀死 DCE。只要"类型宇宙"以生成代码的方式线性增长，而链接器只能在"相信静态信息"和"保守保留"之间二选一，这类账就会以不同形态反复出现。

对 SDK 作者，三句话总结这次教训：

- **类型可以被共享就不要被复制**（PR #1411 的 Responses 示例缩小了约 9%–10%）；
- **`init()` 是体积的黑洞**，它能 undo 链接器一年的努力——别在 init 里为"也许用不到"的类型注册元数据，改成按需/惰性；
- **把"导入后的增量体积"当作 SDK 的公开指标**，像延迟、吞吐一样进 README（Anthropic 的 Go SDK 在 GitHub issue 里搜"binary size"只有 3 条结果、均非官方回应，截至 2026-12-16 08:00 CST 没有看到与本次帖子相关的公开答复；OpenAI 至少公开给出了 PR 数字）。

对使用者，只有一句：**体积预算和复杂度预算是同一件事的两面**。你为 97% 用不到的类型付的 35 MB，和你为它带来的间接复杂性付的时间，是同一笔钱。

---

### 实验材料与口径

- 环境：Go 1.24.5 linux/amd64，2 vCPU / 7 GB，`CGO_ENABLED` 默认（除非另行标注），无 `-trimpath`；构建时间 2026-12-16 08:00–08:15 CST。
- 模块版本：`anthropics/anthropic-sdk-go v1.84.0`、`openai/openai-go v4.9.0`（§机制三 的 v1 对照为 `v1.12.0`）、`aws/aws-sdk-go-v2` service/s3 与 config 最新版。
- 各数字为同一台机器上的单次 `ls -l` 实测，非文档抄录；不同环境下（Go 版本、SDK 版本、是否 `-s -w`、示例程序调用面）不可直接比较。
- 外部事实：博客帖子与 HN 讨论（2026-12-15）；OpenAI 工程师 justinblat 的 HN 评论（给出 20% 修复链接与"再看 10%"）；PR #1411 合并时间 2026-12-15 21:44 UTC，其自报数据为 Go 1.26.8 / 1.27.0、CGO disabled、Responses 示例；Anthropic PR #373 于 2026-06-19 创建，写作时仍 open。
- 未验证项（明确标注）：帖子作者所述"Anthropic SDK 需要 2 GB 才能构建"我无法在其环境中复现（我这边两 SDK 合计模块缓存 519 MB + 构建缓存 446 MB，冷构建 80 秒）；v4 内部 union 注册的形态变化我未能读到源码级解释，只给出了"类型可达性不同"的实测差异；v4.9.0 单 SDK 32.19 MB 与 OpenAI 官方示例 21.9 MB 的差距未能归因到单一变量。
