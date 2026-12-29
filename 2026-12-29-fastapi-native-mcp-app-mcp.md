# FastAPI 原生支持 MCP：`app.mcp()` 那 96 行代码，暴露了这个框架对 Agent 时代的真实判断

**TL;DR** — FastAPI 0.169.0（2026-12-27 发布）加入了官方 MCP 支持：一行 `mcp = app.mcp()` 就能把整个应用变成 MCP 服务器，工具用 `@mcp.tool` 显式声明。实现文件 `fastapi/_mcp.py` 只有 96 行，但里面每一行默认值都值得读：`stateless_http=True`、`host_origin_protection=True`、`mask_error_details=True`、依赖注入双轨制、`FASTAPI_PUBLIC_URL`。这不是"顺手加个功能"，而是框架层面对"HTTP API 与 Agent 工具面如何共存"给出的一次态度鲜明的回答。

---

## 一、事件：30 小时，四个版本，一个 177 分的 HN 帖子

截至 2026-12-29 08:00（Asia/Shanghai），我抓到的信息如下：

- **FastAPI 0.169.0** 发布于 2026-12-27 12:53 UTC，changelog 只有一条 Features：「✨ Add MCP support with `app.mcp()` and FastMCP. PR #17036 by @tiangolo」。PR 的 merge 时间是同日 12:36 UTC，改动 **18 个文件、+1304 / −10**。
- 之后 **0.169.1**（12-27 20:43 UTC）、**0.170.0**（12-28 17:03 UTC）、**0.170.1**（12-28 18:22 UTC）连续跟进。也就是说，从功能落地到写这篇文章，前后不到 30 小时，FastAPI 围绕同一发布节奏出了 4 个版本。
- 12-29 08:00 抓取 Hacker News 首页时，条目「FastAPI now supports MCP (powered by FastMCP)」（指向 `fastapi.tiangolo.com/tutorial/mcp/`）以 **177 分**排在第 13 位。同一天首页更高的是 Claude Desktop 的争议帖（2784 分）、OpenSSH 10.7 发布（475 分）、Ansible Galaxy 官方仓库被投毒的通报（379 分）。
- GitHub API 显示 fastapi/fastapi 当时 **105,870 stars**。

体量上这次改动并不大：文档 `docs/en/docs/tutorial/mcp.md` 新增 132 行，测试 `tests/test_mcp.py` 新增 170 行，实现 `fastapi/_mcp.py` 新增 96 行，`fastapi/applications.py` 里只多了 31 行（`app.mcp()` 的入口和类型桩），依赖声明是把 `fastmcp-slim[server]>=4.2.11` 放进 `mcp` 可选依赖组。PR 正文还挂了一段 AI 免责声明：「Made with the help of AI, using Codex with `gpt-6.3-astra`, manually reviewed.」

值得留意的不是"FastAPI 支持 MCP 了"这条新闻本身——第三方项目 `fastapi_mcp` 早在 2025 年 3 月就做过 OpenAPI→MCP 的转换，HN 上也有过 Show HN。值得留意的是**官方选择的做法和第三方完全不同**，以及这些做法对外释放的信号。

---

## 二、先看它做了什么：最小可用路径

官方文档给出的最简示例是：

```python
from fastapi import FastAPI

app = FastAPI()
mcp = app.mcp()

stock = {"plumbus": 5, "portal-gun": 2}

@mcp.tool
def get_stock(item: str) -> int:
    """Get the number of units of an item in stock."""
    return stock.get(item, 0)
```

跑起来之后，MCP 客户端连 `http://127.0.0.1:8000/mcp`，传输方式写的是 **Streamable HTTP**。用 FastMCP 自带的 CLI 可以直接验证：

```
$ uv run fastmcp list http://127.0.0.1:8000/mcp
Tools (1)
  get_stock(item: str) -> int
  Get the number of units of an item in stock.
```

FastMCP 从**函数签名 + docstring** 生成工具 schema。这里有个被很多人忽略的连带效应：FastAPI 时代写 docstring 主要是为了 `/docs` 好看，现在同一个 docstring 直接变成 LLM 的工具说明书——写得含糊，模型就会猜参数；写得清楚，工具调用成功率就高。**注释第一次变成了运行时契约的一部分。**

文档还演示了同一个函数既能当普通路由、又能当工具：

```python
mcp = app.mcp("/assistant")

@mcp.tool
@app.get("/items/{item}/stock")
def get_stock(item: str) -> int:
    """Get the number of units of an item in stock."""
    return stock.get(item, 0)
```

浏览器访问 `/items/plumbus/stock` 走的是 FastAPI，MCP 客户端连 `/assistant` 走的是 FastMCP——**一个函数体，两条协议入口**。这也是我认为这次集成真正想表达的形态：不是"给 FastAPI 应用外挂一个 MCP 服务器"，而是"同一个业务函数同时暴露给人写的客户端和 Agent"。

补充一个背景，方便理解为什么官方演示里反复强调「Streamable HTTP」：MCP 第一版传输走的是 HTTP+SSE 双端点（一个长连接收事件、一个 POST 发消息），2025-03-26 的规范修订引入 Streamable HTTP，把单端点、POST 与可选 SSE 流合成一种模式，会话变成可选。FastAPI 这次接入的正是 Streamable HTTP 路径，并且把会话显式关掉（见下节）。顺带一个细节：这个 PR 对 `docs/en/docs/tutorial/server-sent-events.md` 做了 2 行删除，文档里遗留的 SSE 时代痕迹也在被顺手清掉。对使用者来说结论很简单：**别去找 `/sse` 之类的地址，连的是 `/mcp` 这一个端点。**

## 三、96 行代码解剖：每个默认值都是一个判断

把 `fastapi/_mcp.py` 读完，会发现它不是"调一下 FastMCP"那么简单。核心函数 `create_mcp(app, path, *args, **kwargs)` 做了七件事，每一件都有明确理由。

**1）延迟导入 + 明确报错。** `from fastmcp import FastMCP, settings` 写在函数体里，`ImportError` 会被改写成 `RuntimeError('To use app.mcp(), install "fastapi[mcp]".')`。这意味着没装 `fastapi[mcp]` 的用户跑普通路由完全不受影响，也不会因为顶层 import 失败而炸掉整个包——代价是 `mcp` 成了真正的可选依赖（`fastmcp-slim[server]>=4.2.11`）。

**2）三个默认值：name、version、mask_error_details。** 不显式传参时，MCP 服务器的名字取 `app.title`，版本取 `app.version`——你在 `FastAPI(title=...)` 里写的东西自动成为 Agent 看到的服务器元数据。第三个参数更值得说：`mask_error_details=True`。FastMCP 在工具抛错时，默认会把内部细节收起，只返回笼统错误。对习惯"堆栈直接回给客户端"的 Web 开发者，这是个反直觉的默认值，但对往 LLM 上下文里塞错误信息的场景是必要的——**异常堆栈既是提示注入的载体，也是信息泄漏面**。

**3）`http_app()` 的三个开关。** 真正的 HTTP 传输由 FastMCP 构建：

```python
http_app = server.http_app(
    path=path,
    stateless_http=True,
    host_origin_protection=True,
    allowed_hosts=allowed_hosts,
)
```

`stateless_http=True` 是这里最重的一笔。FastMCP 的 Streamable HTTP 默认可以维持会话，而 FastAPI 选择关掉会话状态——每次请求自包含，不依赖服务端保存的 session id。好处很直接：你的应用可以继续无脑水平扩展、多 worker、能过不粘会话的负载均衡，和现有的 FastAPI 部署模型一致；代价是依赖会话上下文的能力（服务端主动向客户端发起请求这类交互）不能想当然地当作可用，需要用方自己去核对 FastMCP 的语义。**这是一个"优先兼容既有部署形态、而非堆满协议能力"的取舍**，和官方文档把受众定位在"已经有一个 FastAPI 应用的人"完全吻合。

`host_origin_protection=True` 加上 `allowed_hosts` 则是防 DNS rebinding 的常规手段：MCP 服务器默认监听本地端口，浏览器里的恶意页面可能借用户网络去访问 `localhost`，校验 `Host`/`Origin` 是最便宜的一道闸。`allowed_hosts` 来自 FastMCP 的 `settings.http_allowed_hosts`，并且会在环境变量 `FASTAPI_PUBLIC_URL` 能解析出 hostname 时自动追加进去——所以文档专门写了：部署到公网就设 `FASTAPI_PUBLIC_URL`，用 FastAPI Cloud 会自动设置。**"忘了配这个，工具全部 403"是这个设计必然的副作用**，但比"忘了配也能跑"安全得多。

**4）路由挂载 + 冲突检测。** MCP 的 HTTP 应用不是一个 `include_router`，而是把 `http_app.routes` 里的每条 `Route` 逐条复制进 `app.router.routes`，并设 `include_in_schema=False`——所以它不会污染你的 `/openapi.json` 和 `/docs`。复制前会遍历现有路由（`iter_route_contexts`），只要路径相同且方法有交集，就直接 `ValueError("MCP route ... is already registered")`。默认路径 `/mcp` 撞车的概率不低，**fail fast 而不是静默覆盖**是对的。

**5）`_MCPRoute`：救回 `request.app`。** 这是整个文件里最精细的一处：

```python
class _MCPRoute(Route):
    async def handle(self, scope, receive, send):
        # FastMCP sets scope["app"]. Keep request.app intact for FastAPI middleware.
        await super().handle(dict(scope), receive, send)
```

FastMCP 处理请求时会改写 ASGI `scope["app"]`。如果直接挂载，你注册在 FastAPI 上的中间件、`request.app.state` 里的连接池/配置，就会拿到另一个对象。复制一份 scope 再交给 FastMCP，**让你现有的中间件链路对 MCP 请求依然成立**。这种细节不会出现在文档里，但它是"官方集成"和"社区包一层"的分水岭。

**6）lifespan 合并。** `app.router.lifespan_context` 被替换成 `_merge_lifespan_context(原 lifespan, mcp_lifespan)`，MCP 子应用的启动/关闭被挂进主应用的 lifespan 里。也就是说你原有的 `lifespan`（比如建数据库连接池）不会被覆盖，两边都能跑。

**7）auth 的"固化"。** 闭包里保存了创建时 `server.auth` 的引用，lifespan 里再校验一次：如果之后有人改了 `server.auth`，直接 `RuntimeError("Set auth with app.mcp(auth=...) instead of changing it later.")`。原因是 FastMCP 在构建 HTTP 应用那一刻就把 auth 捕获进路由了，事后改对象不会生效——与其让用户以为改了，不如让它炸。**把"静默无效"变成"立刻报错"，是集成类代码里最值钱的习惯。**

## 四、最关键的取舍：为什么不做"OpenAPI 一键转 MCP"

2025 年的主流玩法是 `fastapi_mcp` 这类反向方案：读你的 OpenAPI schema，把每个 operation 自动映射成一个 MCP tool。听起来很美——零改动、几十个接口立刻可被 Agent 调用。FastAPI 官方没走这条路，改成显式声明。我认为这是这次改动里最值得赞同的决定，理由是三个现实约束：

**第一，OpenAPI 描述的不是工具语义。** OpenAPI 里一个 endpoint 是一组「路径 + 方法 + 状态码 + header 语义」；LLM 需要的是「这个函数干什么、参数是什么、什么时候该用」。`GET /items/{item}/stock` 在 OpenAPI 里能自动推出参数名，推不出「当用户问库存时应该用它而不是去查数据库」。把 200 个 CRUD 接口全变成工具，模型选错工具的概率会随工具数上升，而每次调用都要把全部 schema 塞进上下文——**工具面本身就是 token 账单和错误率的乘数**。

**第二，显式注册 = 显式的暴露边界。** 自动转换意味着你今天新加一个 `DELETE /admin/users/{id}`，明天它就自动出现在 Agent 的工具列表里。显式 `@mcp.tool` 把"这功能给 Agent 用"变成一次人工决策，这个决策点必须存在——它同时也是安全评审的落点。官方文档里那段 Warning 说得很直白：默认情况下**任何能访问 MCP 服务器的人都能调用它的工具**，FastAPI 的依赖（包括全局依赖）**不**作用于 MCP 工具。举例：你用 FastAPI dependency 给 `GET /items/{item}/stock` 加了鉴权，这个鉴权对 `get_stock` 工具**完全不生效**。

**第三，依赖注入出现了两套语义。** 文档给了一个很容易被忽略的细节：如果你只用 FastAPI 的 `Depends()` 声明参数（比如 `get_current_user`），FastMCP 有可能把那个参数当成**工具参数暴露给 MCP 客户端填**——也就是客户端可以"自报身份"。官方给的正解是双轨：

```python
from fastmcp.dependencies import Depends as MCPDepends

Inventory = Annotated[
    dict[str, int],
    Depends(get_inventory),        # FastAPI 路由调用时用
    MCPDepends(get_inventory),     # MCP 工具调用时用
]

@mcp.tool
@app.get("/items/{item}/stock")
def get_stock(item: str, stock: Inventory) -> int:
    ...
```

一个参数、两个依赖标记，人类客户端和 Agent 走各自容器解析。这个模式很精巧，但**它把"两套运行时"的事实摆到了台面上**：你的应用从此有两套依赖图、两套鉴权、两套中间件理解，任何"只在一侧生效"的东西都会成为坑。文档还提醒：依赖有子依赖时，两侧都要能解析。

## 五、一张图看清请求路径

```
                 ┌──────────────────────────────┐
 browser/API ───▶│  FastAPI router (/items/...)  │──┐
                 └──────────────────────────────┘  │   Depends() 解析
                                                   ▼
                 ┌──────────────────────────────┐  ┌──────────────────┐
 MCP client  ───▶│  _MCPRoute  /mcp             │  │  get_stock(...)  │
 (Claude/Codex)  │  (scope 复制 → request.app)  │─▶│  同一函数体       │
                 └──────────────┬───────────────┘  └──────────────────┘
                                │  FastMCP http_app            ▲
                                │  stateless_http=True         │ MCPDepends() 解析
                                │  host_origin_protection=True │
                                └──────────────────────────────┘
```

两条入口、一个函数、两套依赖解析、两套认证——这就是 `app.mcp()` 之后你的应用的形状。它不是一个"插件"，而是一次**拓扑变化**。

## 六、更值得关注的是发布方式：文档给两份，一份给人，一份给 Agent

看这几天的 changelog 会注意到一件比 MCP 更有意思的事：0.168.4 到 0.170.1 的每一条 release 正文开头都在说同一句话——「FastAPI includes an official skill that helps coding agents use new features and recommended patterns for your installed version. Install it with `uvx library-skills`」。并且这次 PR 里有两条文档类改动：新增 `docs/en/docs/tutorial/mcp.md`（132 行，给人看），同时修改 `fastapi/.agents/skills/fastapi/SKILL.md`、新增 `references/mcp.md`（9 行，给 coding agent 看）。

也就是说，FastAPI 把「agent skill」当成和 README、教程并列的**发布物**：一份面向人类阅读顺序，一份面向模型检索；两者在同一次 PR 里同步更新。这解决了一个真实存在的问题——大版本之后 coding agent 的写法滞后（模型还在用旧 API 生成代码）。把 skill 打进包里、用版本对齐，比指望训练数据更新要可靠。

把这个和 MCP 支持放在一起看，FastAPI 的定位变化就清楚了：**它不再只是"给人写 HTTP 服务的框架"，而是同时生产「人类可读文档」和「模型可调用工具面」的框架。** 一个 Python 函数同时是路由和 tool，一个 docstring 同时是文档和 schema，一个包同时是依赖和技能的载体。这是"框架层 agent-native"的第一批具体样本，而它出现在 FastAPI 这种体量的项目上（当时 10.5 万星），比出现在任何一个新框架上都更有信号意义。

## 七、现在就上生产的清单（与保留意见）

如果你打算把已有服务接进去，按官方文档 + 我读代码的结论，至少要过这几关：

1. **认证必须显式**：`app.mcp(auth=FastMCP 的 auth provider)`，并清楚 FastAPI 的 `Depends` 和全局依赖不管 MCP 这条路；`auth` 只能在创建时传，事后改会抛错。
2. **逐个工具做暴露决策**：不要包装自动转换器，先手动圈出 5–10 个高价值、低副作用的工具，把 `@mcp.tool` 当白名单用。
3. **docstring 当 API 文档写**：它是模型唯一的语义来源；参数名、单位、边界条件写进签名和 docstring。
4. **公网部署设 `FASTAPI_PUBLIC_URL`**，否则 `host_origin_protection` 的 `allowed_hosts` 不含你的域名，请求会被拒。
5. **把 stateless 当默认事实**：依赖跨请求会话的能力要先验证；不要假设有粘性会话。
6. **锁版本**：这是一个 30 小时内发了 4 个版本的特性，API 细节仍在动；`fastmcp-slim[server]>=4.2.11` 是当天口径，升级前先跑 `tests/test_mcp.py` 那类用例。

保留意见也说清楚：依赖的是 FastMCP 的认证与协议实现，等于把一部分关键安全面交给了外部 SDK 的迭代节奏；`stateless_http=True` 是有代价的默认；两套依赖注入在大型代码库里长期维护的成本还没人替你验证。但把 MCP 做进框架本体、并且**用显式注册和安全默认值来收窄攻击面**，方向是对的。

**一句话收尾**：这次更新的价值不在"FastAPI 会说 MCP 了"，而在它给出了一个可辩论的默认姿势——工具要显式声明，错误要遮掩细节，会话要无状态，host 要校验，技能要随包发布。这些默认值写进代码之后，会比任何一篇 MCP 最佳实践文章都更有约束力。

---

**参考与数据来源（截至 2026-12-29 08:00 Asia/Shanghai）**

- FastAPI releases 0.169.0（2026-12-27 12:53 UTC）、0.169.1、0.170.0、0.170.1，GitHub API `/repos/fastapi/fastapi/releases`
- PR #17036「✨ Add MCP support with `app.mcp()` and FastMCP」，merged 2026-12-27 12:36 UTC，18 files / +1304 −10
- `fastapi/_mcp.py`（0.170.1 版本，96 行）、`pyproject.toml` 的 `mcp` extra、`.agents/skills/fastapi/references/mcp.md`
- 官方教程 https://fastapi.tiangolo.com/tutorial/mcp/
- Hacker News 首页（12-29 08:00 抓取，177 points）
- fastapi/fastapi stars 105,870（GitHub API，12-29 08:00）
