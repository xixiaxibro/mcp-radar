# MCP Radar · 2026-12-18 (UTC)

采集时间：2026-12-18T01:17:10+00:00 · 回看窗口：14 天。

这是公开来源的更新索引和选题素材，不是已经审读、复现的技术结论。标题和摘录来自上游；优先级由可见规则计算。

本次窗口内 2950 条记录；本日累计 387 个新增/变更版本；失败端点 0 个；覆盖警告 1 个。

## 覆盖与限制

PR merged 表示代码进入分支，不代表已发布；release 不自动证明符合某协议版本。初次运行只建立窗口基线。

仅跟踪 watchlist 中公开仓库的 PR、指定仓库 issue/commit、release、公开安全公告和订阅源。未提供 API 的社区讨论、社交媒体和完整标准文档变更不在覆盖保证内。RSS 仅提供源当前保留的条目。

- 覆盖提示：`modelcontextprotocol/agents-wg` / source — Repository renamed/redirected to modelcontextprotocol/agents-ig

## 重点 PR / 提案

显示 20 / 365 条；全部数据见当日 JSON。

### [fix(client): refetch cached results when the token changes](https://github.com/modelcontextprotocol/typescript-sdk/pull/3357)

`modelcontextprotocol/typescript-sdk` · **merged** · new · 分数 94 · 上游时间 2026-12-17T13:01:27Z

入选依据：T1 watchlist; breaking: breaking; security: token; merged implementation; verify release separately。

> 上游摘录（未审读）：Refetch cached results when the 'authProvider' token changes on a live connection. ## Motivation and Context Brings 'readResource()' and the list methods closer to the 2026-07-28 caching spec. ## How Has This Been Tested? New integration tests. ## Breaking Changes No API change. A cache hit now calls 'token()', and a token change (a refresh, for example) causes a refetch. If 'token()' stalls, the call can take up to

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Accept workload authorization grants on the OAuth proxy](https://github.com/PrefectHQ/fastmcp/pull/7517)

`PrefectHQ/fastmcp` · **open** · new · 分数 92 · 上游时间 2026-12-18T00:26:12Z

入选依据：T1 watchlist; security: oauth, authorization; protocol: protocol; proposal: specification。

> 上游摘录（未审读）：an unattended agent can now call a fastmcp server behind 'OAuthProxy' as itself. its platform signs a short-lived workload authorization grant (\[draft-carleton-workload-authz-grant\](https://datatracker.ietf.org/doc/draft-carleton-workload-authz-grant/), MCP's experimental \[workload identity federation\](https://github.com/modelcontextprotocol/ext-auth/blob/main/specification/experimental/workload-identity-federation.m

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Promote registry v1.8.36 in moderation preview mode](https://github.com/modelcontextprotocol/registry/pull/2020)

`modelcontextprotocol/registry` · **merged** · new · 分数 88 · 上游时间 2026-12-18T00:11:05Z

入选依据：T1 watchlist; breaking: migration; protocol: protocol; merged implementation; verify release separately。

> 上游摘录（未审读）：Promote \[v1.8.36\](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.36) from #2019. Only the production image tag changes. Keep the eight-hour schedule, signed preview delivery and existing disabled enforcement rules. Before merging, check the release images, staging rollout, production infrastructure preview and pull request checks. After rollout, verify the live image, migrations 026 and 027, signe

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Icon urls in http mode](https://github.com/github/github-mcp-server/pull/4118)

`github/github-mcp-server` · **merged** · updated · 分数 86 · 上游时间 2026-12-17T22:14:25Z

入选依据：T1 watchlist; security: security; protocol: schema; merged implementation; verify release separately。

> 上游摘录（未审读）：## Summary We currently serve icons as base64 in every response. This PR changes it by adding icon URLs that are returned in HTTP mode instead. ## Why Saving traffic on embedded PNGs. ## What changed ## MCP impact - \[ \] No tool or API changes - \[x\] Tool schema or behavior changed - \[ \] New tool added ## Prompts tested (tool changes only) - ## Security / limits - \[ \] No security or limits impact - \[ \] Auth / permissio

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(server): do not decompress request bodies in the SDK's Express parsers](https://github.com/modelcontextprotocol/typescript-sdk/pull/3355)

`modelcontextprotocol/typescript-sdk` · **merged** · new · 分数 86 · 上游时间 2026-12-17T13:01:06Z

入选依据：T1 watchlist; security: oauth; protocol: sse; merged implementation; verify release separately。

> 上游摘录（未审读）：The Express helper and OAuth handlers used body-parser's default, which decompresses request bodies. SDK clients do not compress request bodies, and the other adapters do not decompress them. Set 'inflate: false' for consistency. A request that these parsers handle and that has a 'Content-Encoding' other than 'identity' now gets 415. In 'createMcpExpressApp' this applies to all JSON routes of the app. To accept compr

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [\[v1.x\] fix(server): do not decompress request bodies in the SDK's Express parsers](https://github.com/modelcontextprotocol/typescript-sdk/pull/3356)

`modelcontextprotocol/typescript-sdk` · **merged** · new · 分数 86 · 上游时间 2026-12-17T13:01:16Z

入选依据：T1 watchlist; security: oauth; protocol: sse; merged implementation; verify release separately。

> 上游摘录（未审读）：The Express helper and OAuth handlers used body-parser's default, which decompresses request bodies. SDK clients do not compress request bodies, and the other adapters do not decompress them. Set 'inflate: false' for consistency. A request that these parsers handle and that has a 'Content-Encoding' other than 'identity' now gets 415. In 'createMcpExpressApp' this applies to all JSON routes of the app. To accept compr

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [search: fence call\_tool to searchable tools and annotate it](https://github.com/PrefectHQ/fastmcp/pull/5263)

`PrefectHQ/fastmcp` · **open** · updated · 分数 84 · 上游时间 2026-12-17T22:04:33Z

入选依据：T1 watchlist; breaking: breaking; security: security。

> 上游摘录（未审读）：the search transform's 'call\_tool' proxy now reaches only the tools search can return, and its annotations describe them. before, it listed with no annotations (so hosts read it as a destructive write) and could run 'always\_visible' tools too, so one approval of the proxy covered every tool on the server, including the ones pinned so they would be approved individually. '''python @mcp.tool(annotations={"readOnlyHint"

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Add mcp.client.oauth, a client OAuth API for scripts, services and multi-user apps](https://github.com/modelcontextprotocol/python-sdk/pull/4136)

`modelcontextprotocol/python-sdk` · **open** · new · 分数 84 · 上游时间 2026-12-18T01:05:40Z

入选依据：T1 watchlist; breaking: migration, deprecat; security: oauth。

> 上游摘录（未审读）：Fixes #1743 Adds the 'mcp.client.oauth' package and 'Client(url, auth=...)'. The providers in 'mcp.client.auth' work as before and raise no new warnings. Their docstrings now mark them deprecated and link to a new migration guide. '''python async with Client(url, auth=BrowserAuth("My CLI")) as client: ... ''' \| API \| Use it for \| \| --- \| --- \| \| 'BrowserAuth', 'ClientCredentialsAuth', 'BearerAuth' \| Scripts, CLIs and

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [feat(server): serve the Skills extension through extensions: \[skills\]](https://github.com/modelcontextprotocol/typescript-sdk/pull/3066)

`modelcontextprotocol/typescript-sdk` · **merged** · updated · 分数 84 · 上游时间 2026-12-17T11:42:39Z

入选依据：T1 watchlist; breaking: deprecat; proposal: extension; merged implementation; verify release separately。

> 上游摘录（未审读）：'SkillsExtension' is now a '{ id, setup(ctx) }' server extension, so 'new McpServer(info, { extensions: \[skills\] })' serves it. 'SkillsExtension.attach(server)' still works and is deprecated; it will be removed in a later minor release. '''ts const skills = await loadSkills('./skills'); const server = new McpServer(info, { extensions: \[skills\] }); ''' #2820 added 'extensions', which takes only '{ id, setup(ctx) }', a

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [ci: stop persisting checkout credentials in ci.yml](https://github.com/modelcontextprotocol/rust-sdk/pull/1664)

`modelcontextprotocol/rust-sdk` · **merged** · updated · 分数 82 · 上游时间 2026-12-17T15:40:53Z

入选依据：T2 watchlist; breaking: breaking; security: token; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #1611 ## Motivation and Context Sets 'persist-credentials: false' on every 'actions/checkout' step in 'ci.yml', so later steps and third-party actions can't access the job's 'GITHUB\_TOKEN' through '.git/config'. ## How Has This Been Tested? - \[ \] Automated unit / integration tests - \[ \] Tested manually - \[ \] Tested in a real application ## Breaking Changes None. ## Types of changes - \[ \] Bug fix (non-breaking

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Add pluggable identity assertion replay storage](https://github.com/PrefectHQ/fastmcp/pull/4879)

`PrefectHQ/fastmcp` · **open** · new · 分数 76 · 上游时间 2026-12-17T22:04:36Z

入选依据：T1 watchlist; security: security; protocol: sse。

> 上游摘录（未审读）：Identity assertion replay state currently lives in each process, so the same ID-JAG can be accepted once per replica. This routes consumed JTI state through py-key-value's 'AsyncKeyValue' contract, with a bounded 'MemoryStore' default and any shared backend accepted through 'IdentityAssertion(jti\_store=...)'. py-key-value 0.4.x does not yet expose a conditional insert. FastMCP serializes exchanges within one validato

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Allow JWTVerifier to accept multiple signing algorithms](https://github.com/PrefectHQ/fastmcp/pull/7229)

`PrefectHQ/fastmcp` · **open** · updated · 分数 76 · 上游时间 2026-12-17T21:29:12Z

入选依据：T1 watchlist; security: token; protocol: sse。

> 上游摘录（未审读）：## Description Lets 'JWTVerifier' accept more than one signing algorithm, as discussed in #7195. Closes #7195 \*\*What changed\*\* - Added 'algorithms: Sequence\[str\] \| None = None' to 'JWTVerifier', alongside 'algorithm: str \| None = None'. - 'verify\_token' checks the token header's 'alg' against the allowlist before fetching JWKS. - '\_refresh\_jwks' caches keys grouped by 'kty' for every key type the allowlist implies. '

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Docs: expose SQLite records with FastMCP resources and paginated tools (CON-275)](https://github.com/PrefectHQ/fastmcp/pull/7431)

`PrefectHQ/fastmcp` · **closed** · updated · 分数 76 · 上游时间 2026-12-17T19:15:38Z

入选依据：T1 watchlist; security: authorization; protocol: sse, pagination。

> 上游摘录（未审读）：A new SQLite guide shows how to read a single order by URI and page through a filtered result set with a tool. It covers read-only access and row-level authorization. The example ran against SQLite with FastMCP 4.2.8. Additional checks covered rejected writes and pagination across zero to eight rows. Related to \[CON-275\](https://linear.app/prefect/issue/CON-275) ## Verification All 70 docs tests passed. Mintlify foun

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Update minor npm and actions dependencies in /ui](https://github.com/github/github-mcp-server/pull/4094)

`github/github-mcp-server` · **open** · updated · 分数 76 · 上游时间 2026-12-17T02:55:22Z

入选依据：T1 watchlist; security: security, token; protocol: schema。

> 上游摘录（未审读）：## Summary ## Why Fixes # ## What changed - - ## MCP impact - \[✓\] No tool or API changes - \[✓\] Tool schema or behavior changed - \[✓\] New tool added ## Prompts tested (tool changes only) - ## Security / limits - \[✓\] No security or limits impact - \[✓\] Auth / permissions considered - \[✓\] Data exposure, filtering, or token/size limits considered ## Tool renaming - \[✓\] I am renaming tools as part of this PR (e.g. a part o

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(oauth): ignore late elicitation declines after flow completion](https://github.com/github/github-mcp-server/pull/4101)

`github/github-mcp-server` · **open** · updated · 分数 76 · 上游时间 2026-12-17T07:01:18Z

入选依据：T1 watchlist; security: oauth, authorization; protocol: protocol, cancel。

> 上游摘录（未审读）：Fixes #4100 ### Summary Fixes multi-round-trip OAuth handling when a client sends a non-'"accept"' elicitation response (such as '"decline"' or '"cancel"') after the authorization flow has already finished, failed, or timed out. ### Why In protocol '2026-07-28'+, 'Manager.complete' resets 'm.status = statusIdle' while retaining 'm.flowID' for 'outcomeAfterFlow'. Because 'Manager.Cancel' did not check 'm.status == sta

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Update README.md with latest changes](https://github.com/github/github-mcp-server/pull/4110)

`github/github-mcp-server` · **closed** · updated · 分数 76 · 上游时间 2026-12-17T11:46:47Z

入选依据：T1 watchlist; security: security, token; protocol: schema。

> 上游摘录（未审读）：#👌👌👌Behebt > # ## Summary ## Why Fixes # ## What changed - - ## MCP impact - \[x\] No tool or API changes - \[x\] Tool schema or behavior changed - \[x\] New tool added ## Prompts tested (tool changes only) - ## Security / limits - \[ \] No security or limits impact - \[x\] Auth / permissions considered - \[x\] Data exposure, filtering, or token/size limits considered ## Tool renaming - \[ \] I am renaming tools as part of this PR

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [\[Copilot Dreaming\] Avoid misleading tests and token setup; remove duplicate guidance](https://github.com/github/github-mcp-server/pull/4122)

`github/github-mcp-server` · **open** · new · 分数 76 · 上游时间 2026-12-17T05:54:55Z

入选依据：T1 watchlist; security: token; protocol: schema。

> 上游摘录（未审读）：## 🧠 How this helps Copilot Copilot can report a passing focused test without running 'get\_me', or start REST tests with a retired mock library. Correct development guidance avoids these false starts. Removing the unconditional snapshot-failure prediction also avoids a false expectation when a schema has not changed. Maintainers can have to keep repeated development and recovery rules in sync. Removing duplicate guid

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [MCP](https://github.com/github/github-mcp-server/pull/4123)

`github/github-mcp-server` · **open** · new · 分数 76 · 上游时间 2026-12-17T08:29:02Z

入选依据：T1 watchlist; security: security, token; protocol: schema。

> 上游摘录（未审读）：## Summary ## Why Fixes # ## What changed - - ## MCP impact - \[ \] No tool or API changes - \[ \] Tool schema or behavior changed - \[ \] New tool added ## Prompts tested (tool changes only) - ## Security / limits - \[ \] No security or limits impact - \[ \] Auth / permissions considered - \[ \] Data exposure, filtering, or token/size limits considered ## Tool renaming - \[ \] I am renaming tools as part of this PR (e.g. a part o

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Implement SDK extension points (SEP-3371)](https://github.com/modelcontextprotocol/python-sdk/pull/4137)

`modelcontextprotocol/python-sdk` · **merged** · new · 分数 76 · 上游时间 2026-12-18T00:44:48Z

入选依据：T1 watchlist; protocol: protocol; proposal: sep-, extension; merged implementation; verify release separately。

> 上游摘录（未审读）：Refs #3944, #3715 Implements the extension points from \[SEP-3371\](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3371) on the client and the server, so an extension can ship as its own package. - \*\*Custom methods:\*\* 'Method(name, Params, Result)' declares a request or notification once, and types both its handler and its caller. - \*\*Server middleware:\*\* 'MethodMiddleware' has typed hooks such as 'o

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(security): enforce strict ASCII port matching on wildcard Host/Origin allowlists](https://github.com/modelcontextprotocol/python-sdk/pull/4146)

`modelcontextprotocol/python-sdk` · **closed** · new · 分数 76 · 上游时间 2026-12-17T22:25:49Z

入选依据：T1 watchlist; security: security; protocol: transport。

> 上游摘录（未审读）：Fixes #4147 ### Summary Per @Kludex's guidance following our private hardening report, this PR tightens wildcard allowlist matching ('localhost:\*', '127.0.0.1:\*', '\[::1\]:\*') in 'TransportSecurityMiddleware'. ### Problem Wildcard entries previously matched via 'startswith(base + ":")' without validating that the suffix after ':' is a valid port. While mainstream HTTP clients and browsers normalize or reject malformed

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

## 发布与安全公告

显示 15 / 19 条；全部数据见当日 JSON。

### [2.6.0](https://github.com/modelcontextprotocol/typescript-sdk/releases/tag/v2.6.0)

`modelcontextprotocol/typescript-sdk` · **published** · new · 分数 119 · 上游时间 2026-12-17T19:00:23Z

入选依据：T1 watchlist; breaking: deprecat; protocol: protocol; proposal: sep-, extension; release。

> 上游摘录（未审读）：## New (experimental) - \*\*Events (SEP-3415):\*\* subscribe to server events by polling, push or webhook. (#3209) - \*\*Tasks:\*\* tools can return a task that the client polls. (#2782) - \*\*Skills:\*\* serve them with 'extensions: \[skills\]'. 'attach()' is deprecated. (#3066) See the \[server\](https://github.com/modelcontextprotocol/typescript-sdk/blob/v2.6.0/packages/server/CHANGELOG.md), \[client\](https://github.com/modelconte

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [@modelcontextprotocol/express@2.0.3](https://github.com/modelcontextprotocol/typescript-sdk/releases/tag/%40modelcontextprotocol/express%402.0.3)

`modelcontextprotocol/typescript-sdk` · **published** · new · 分数 101 · 上游时间 2026-12-17T18:51:04Z

入选依据：T1 watchlist; security: oauth; protocol: protocol, sse; release。

> 上游摘录（未审读）：### Patch Changes - \[#3355\](https://github.com/modelcontextprotocol/typescript-sdk/pull/3355) \['e22ae49'\](https://github.com/modelcontextprotocol/typescript-sdk/commit/e22ae497518559b113d40236c8232886920b10e5) Thanks \[@felixweinberger\](https://github.com/felixweinberger)! - The Express helper and OAuth handlers used body-parser's default, which decompresses request bodies. SDK clients do not compress request bodies,

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [@modelcontextprotocol/server-legacy@2.6.0](https://github.com/modelcontextprotocol/typescript-sdk/releases/tag/%40modelcontextprotocol/server-legacy%402.6.0)

`modelcontextprotocol/typescript-sdk` · **published** · new · 分数 101 · 上游时间 2026-12-17T18:50:55Z

入选依据：T1 watchlist; security: oauth; protocol: protocol, sse; release。

> 上游摘录（未审读）：### Patch Changes - \[#3355\](https://github.com/modelcontextprotocol/typescript-sdk/pull/3355) \['e22ae49'\](https://github.com/modelcontextprotocol/typescript-sdk/commit/e22ae497518559b113d40236c8232886920b10e5) Thanks \[@felixweinberger\](https://github.com/felixweinberger)! - The Express helper and OAuth handlers used body-parser's default, which decompresses request bodies. SDK clients do not compress request bodies,

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [1.32.3](https://github.com/modelcontextprotocol/typescript-sdk/releases/tag/1.32.3)

`modelcontextprotocol/typescript-sdk` · **published** · new · 分数 101 · 上游时间 2026-12-17T18:34:23Z

入选依据：T1 watchlist; security: oauth; protocol: sse; release。

> 上游摘录（未审读）：## Upgrade notes - Compressed request bodies get '415' on 'createMcpExpressApp''s JSON routes and in the OAuth handlers. To accept them, mount your own parser on an outer app, after the Host check. (#3356) - 'EventStore' stream IDs have changed, and a session's GET stream is no longer '\_GET\_stream'. A store must replay only the requested stream and return its ID unchanged. If you copied the example store, replay in s

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v0.2.0](https://github.com/modelcontextprotocol/conformance/releases/tag/v0.2.0)

`modelcontextprotocol/conformance` · **published** · new · 分数 99 · 上游时间 2026-12-17T14:41:24Z

入选依据：T1 watchlist; breaking: breaking; proposal: extension; release。

> 上游摘录（未审读）：Adds the 2026-07-28 spec revision and makes it the default. ## Breaking changes - \*\*Runs now test only 2026-07-28 by default\*\* (#495). Pass '--spec-version 2025-11-25' for the previous revision, and run once for each if you support both. - Checks are stricter, so review your expected-failures file. - '--suite draft' is empty for now. Use '--suite all'. - '--spec-version extension' is now 'client --suite extensions'.

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [@modelcontextprotocol/client@2.6.0](https://github.com/modelcontextprotocol/typescript-sdk/releases/tag/%40modelcontextprotocol/client%402.6.0)

`modelcontextprotocol/typescript-sdk` · **published** · new · 分数 91 · 上游时间 2026-12-17T18:51:10Z

入选依据：T1 watchlist; protocol: protocol; proposal: sep-, extension; release。

> 上游摘录（未审读）：### Minor Changes - \[#3209\](https://github.com/modelcontextprotocol/typescript-sdk/pull/3209) \['abf757e'\](https://github.com/modelcontextprotocol/typescript-sdk/commit/abf757e9914778291a167837c919cee97a7db75b) Thanks \[@KKonstantinov\](https://github.com/KKonstantinov)! - Add the Events extension (SEP-3415), reachable through new 'ext/events' subpaths; package root exports are unchanged. The whole Events API is experim

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [@modelcontextprotocol/core@2.6.0](https://github.com/modelcontextprotocol/typescript-sdk/releases/tag/%40modelcontextprotocol/core%402.6.0)

`modelcontextprotocol/typescript-sdk` · **published** · new · 分数 91 · 上游时间 2026-12-17T18:51:01Z

入选依据：T1 watchlist; protocol: protocol; proposal: sep-, extension; release。

> 上游摘录（未审读）：### Minor Changes - \[#3209\](https://github.com/modelcontextprotocol/typescript-sdk/pull/3209) \['abf757e'\](https://github.com/modelcontextprotocol/typescript-sdk/commit/abf757e9914778291a167837c919cee97a7db75b) Thanks \[@KKonstantinov\](https://github.com/KKonstantinov)! - Add the Events extension (SEP-3415), reachable through new 'ext/events' subpaths; package root exports are unchanged. The whole Events API is experim

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [@modelcontextprotocol/server@2.6.0](https://github.com/modelcontextprotocol/typescript-sdk/releases/tag/%40modelcontextprotocol/server%402.6.0)

`modelcontextprotocol/typescript-sdk` · **published** · new · 分数 91 · 上游时间 2026-12-17T18:50:52Z

入选依据：T1 watchlist; protocol: protocol; proposal: sep-, extension; release。

> 上游摘录（未审读）：### Minor Changes - \[#3209\](https://github.com/modelcontextprotocol/typescript-sdk/pull/3209) \['abf757e'\](https://github.com/modelcontextprotocol/typescript-sdk/commit/abf757e9914778291a167837c919cee97a7db75b) Thanks \[@KKonstantinov\](https://github.com/KKonstantinov)! - Add the Events extension (SEP-3415), reachable through new 'ext/events' subpaths; package root exports are unchanged. The whole Events API is experim

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [rmcp-v3.16.0](https://github.com/modelcontextprotocol/rust-sdk/releases/tag/rmcp-v3.16.0)

`modelcontextprotocol/rust-sdk` · **published** · new · 分数 89 · 上游时间 2026-12-17T20:06:47Z

入选依据：T2 watchlist; security: authorization, token; protocol: protocol; release。

> 上游摘录（未审读）：### Added - \*(auth)\* let callers set the expected authorization server issuer (\[#1678\](https://github.com/modelcontextprotocol/rust-sdk/pull/1678)) - \*(auth)\* discard stored tokens when the authorization server's issuer can't be confirmed (\[#1677\](https://github.com/modelcontextprotocol/rust-sdk/pull/1677)) ### Fixed - \*(client)\* reject server-to-client requests on 2026-07-28 (\[#1665\](https://github.com/modelcontextp

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v1.5.0](https://github.com/cloudflare/workers-oauth-provider/releases/tag/v1.5.0)

`cloudflare/workers-oauth-provider` · **published** · new · 分数 81 · 上游时间 2026-12-17T18:04:01Z

入选依据：T1 watchlist; security: oauth, authorization; release。

> 上游摘录（未审读）：### Minor Changes - \[#427\](https://github.com/cloudflare/workers-oauth-provider/pull/427) \['b9f2b68'\](https://github.com/cloudflare/workers-oauth-provider/commit/b9f2b6877bb306c7c9f07cba199dee48900ba239) Thanks \[@mattzcarey\](https://github.com/mattzcarey)! - Enterprise-Managed Authorization (experimental) is ready for a multi-tenant authorization server: - A jwt-bearer request that omits 'resource' is bound to the re

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v2.5.0](https://github.com/modelcontextprotocol/csharp-sdk/releases/tag/v2.5.0)

`modelcontextprotocol/csharp-sdk` · **published** · new · 分数 81 · 上游时间 2026-12-18T01:12:43Z

入选依据：T3 watchlist; breaking: breaking; protocol: protocol; release。

> 上游摘录（未审读）：2.5.0 moves the 2.x SDK to the currently supported .NET versions: it adds 'net11.0' and retires the out-of-support 'net8.0' and 'net9.0' targets. It also includes protocol robustness and interop fixes, and a new experimental API that lets hosts control what 'McpClientTool.InvokeAsync' returns. ## Breaking Changes Refer to the \[C# SDK Versioning\](https://csharp.sdk.modelcontextprotocol.io/v2/versioning.html) documenta

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [GitHub MCP Server 2.4.1](https://github.com/github/github-mcp-server/releases/tag/v2.4.1)

`github/github-mcp-server` · **published** · new · 分数 75 · 上游时间 2026-12-17T13:32:37Z

入选依据：T1 watchlist; protocol: sse; release。

> 上游摘录（未审读）：## Changelog ## What's Changed \* Add list\_code\_quality\_findings tool to code\_quality toolset by @carogalvin in https://github.com/github/github-mcp-server/pull/3564 \* Fix PR triage labeling and skip previously assessed PRs by @JoannaaKL in https://github.com/github/github-mcp-server/pull/3996 \* Group minor and patch Dependabot updates per ecosystem by @JoannaaKL in https://github.com/github/github-mcp-server/pull/399

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v1.8.35](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.35)

`modelcontextprotocol/registry` · **published** · new · 分数 75 · 上游时间 2026-12-17T21:06:01Z

入选依据：T1 watchlist; protocol: protocol; release。

> 上游摘录（未审读）：## What's Changed \* Promote registry v1.8.34 in moderation preview mode by @rdimitrov in https://github.com/modelcontextprotocol/registry/pull/2010 \* Keep hosted registry malware and moderation alerts in production by @rdimitrov in https://github.com/modelcontextprotocol/registry/pull/2011 \* Verify approved hosted MCP endpoints before proposing package removal by @rdimitrov in https://github.com/modelcontextprotocol/

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v1.8.36](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.36)

`modelcontextprotocol/registry` · **published** · new · 分数 75 · 上游时间 2026-12-17T23:38:38Z

入选依据：T1 watchlist; protocol: protocol; release。

> 上游摘录（未审读）：## What's Changed \* Promote registry v1.8.35 in moderation preview mode by @rdimitrov in https://github.com/modelcontextprotocol/registry/pull/2018 \* Preview package availability and integrity across six ecosystems and add a coverage dashboard by @rdimitrov in https://github.com/modelcontextprotocol/registry/pull/2019 \*\*Full Changelog\*\*: https://github.com/modelcontextprotocol/registry/compare/v1.8.35...v1.8.36

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [@modelcontextprotocol/codemod@2.6.0](https://github.com/modelcontextprotocol/typescript-sdk/releases/tag/%40modelcontextprotocol/codemod%402.6.0)

`modelcontextprotocol/typescript-sdk` · **published** · new · 分数 75 · 上游时间 2026-12-17T18:51:07Z

入选依据：T1 watchlist; protocol: protocol; release。

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

## 协议 / 工作组提交

显示 2 / 2 条；全部数据见当日 JSON。

### [docs(schema): add examples for ToolAnnotations, Prompt and ResourceTemplate (#3640)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/8c5d07c80753556fa05e3f0445da224241a0c094)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 55 · 上游时间 2026-12-17T05:32:31Z

入选依据：T1 watchlist; protocol: schema。

> 上游摘录（未审读）：docs(schema): add examples for ToolAnnotations, Prompt and ResourceTemplate (#3640) Closes #3621. Opened from @amila-t-kumarasekara's branch, since non-members can't open PRs here. Adds schema reference examples for three core types that had none: - 'ToolAnnotations': a read-only, open-world tool and a destructive, idempotent tool - 'Prompt': a code review prompt with one required and one optional argument - 'Resourc

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs(blog): The Official Swift SDK for MCP Reaches Tier 1 (#3663)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/22b2c1a040990fbc07743a758002a72a278d3c33)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 35 · 上游时间 2026-12-17T21:03:12Z

入选依据：T1 watchlist。

> 上游摘录（未审读）：docs(blog): The Official Swift SDK for MCP Reaches Tier 1 (#3663) Adds the header animation to the Swift SDK post from #3660 and sets the publish date. Goes out on December 17 at 1 PM PT, together with the \[Swift.org post\](https://github.com/swiftlang/swift-org-website/pull/1621). Claude made the animation with Blender scripts. --- \_Generated by \[Claude Code\](https://claude.ai/code)\_ --------- Co-authored-by: Andrey

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

## 文章与技术解释

显示 1 / 1 条；全部数据见当日 JSON。

### [The Official Swift SDK for MCP Reaches Tier 1](https://blog.modelcontextprotocol.io/posts/swift-sdk-tier-1/)

`mcp-official-blog` · **published** · new · 分数 50 · 上游时间 2026-12-17T09:00:00+00:00

入选依据：T1 watchlist; protocol: conformance。

> 上游摘录（未审读）：The Swift SDK for MCP is now a Tier 1 SDK , as defined in our SDK tiering system. That puts Swift in good company, alongside the TypeScript, Python, C#, Go, Rust, and Ruby SDKs. For anyone building MCP servers or clients in Swift, Tier 1 means full support. The SDK covers every feature of the spec that isn’t experimental and has a 100% pass rate in our conformance tests. This also means that we’ll support each new sp

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

## 博客选题工作台

从上面的重点项挑选，不自动把提案写成已实现功能：

- 协议问题：规范原文、提案状态、旧行为与新行为。
- 实现证据：PR diff、回归测试、客户端/服务端版本。
- 复现：最小实验、消息/HTTP trace、失败与成功条件。
- 结论边界：事实、维护者解释、个人判断分别记录。

模板：[知识库写作模板](https://github.com/xixiaxibro/mcp-knowledge-base/tree/main/templates)。
