# MCP Radar · 2026-12-17 (UTC)

采集时间：2026-12-17T01:17:11+00:00 · 回看窗口：14 天。

这是公开来源的更新索引和选题素材，不是已经审读、复现的技术结论。标题和摘录来自上游；优先级由可见规则计算。

本次窗口内 2931 条记录；本日累计 247 个新增/变更版本；失败端点 0 个；覆盖警告 1 个。

## 覆盖与限制

PR merged 表示代码进入分支，不代表已发布；release 不自动证明符合某协议版本。初次运行只建立窗口基线。

仅跟踪 watchlist 中公开仓库的 PR、指定仓库 issue/commit、release、公开安全公告和订阅源。未提供 API 的社区讨论、社交媒体和完整标准文档变更不在覆盖保证内。RSS 仅提供源当前保留的条目。

- 覆盖提示：`modelcontextprotocol/agents-wg` / source — Repository renamed/redirected to modelcontextprotocol/agents-ig

## 重点 PR / 提案

显示 20 / 240 条；全部数据见当日 JSON。

### [feat(server): add SEP-2350 scope challenge scenario](https://github.com/modelcontextprotocol/conformance/pull/481)

`modelcontextprotocol/conformance` · **open** · updated · 分数 92 · 上游时间 2026-12-16T15:22:51Z

入选依据：T1 watchlist; security: oauth, token; protocol: sse, conformance; proposal: sep-。

> 上游摘录（未审读）：## Summary - add a language-neutral server conformance scenario for request-time OAuth 'insufficient\_scope' challenges - exercise 'tools/call', static and templated 'resources/read', and 'prompts/get' with a fixed cross-SDK fixture contract - assert HTTP 403, \*\*\*\*\*\* parameters, the complete required scope set in one challenge, and successful upgraded-token retries - restore 'sep-2350-server-single-challenge' traceabi

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs: add Plurnk to the extension support matrix](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/3653)

`modelcontextprotocol/modelcontextprotocol` · **closed** · new · 分数 92 · 上游时间 2026-12-16T05:56:03Z

入选依据：T1 watchlist; security: oauth; protocol: protocol; proposal: extension。

> 上游摘录（未审读）：### Where in the spec or docs? 'docs/extensions/client-matrix.mdx' (under \*\*Host applications\*\*) ### What should happen? Add \[Plurnk\](https://github.com/plurnk/plurnk-service) (open-source, Apache-2.0, v13.0.0) under \*\*Host applications\*\* with the following official MCP extensions checked: - \*\*OAuth Client Credentials\*\* ('io.modelcontextprotocol/oauth-client-credentials'): implemented in \['plurnk-mcp/src/oauth.ts'\](h

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [sep(SEP-3602): require HTTPS for protected MCP server endpoints](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3602)

`modelcontextprotocol/modelcontextprotocol` · **open** · updated · 分数 92 · 上游时间 2026-12-16T05:15:57Z

入选依据：T1 watchlist; security: oauth, authorization, token; protocol: conformance; proposal: sep-。

> 上游摘录（未审读）：Proposes HTTPS for MCP server endpoints that accept access tokens or serve Protected Resource Metadata. OAuth 2.1 Section 1.5 already requires it, but our list only names authorization server endpoints and redirect URIs. No loopback exception. Needs conformance coverage, will create separate PRs for that.

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [feat: add SEP-3609 HTTP request security checks and traceability](https://github.com/modelcontextprotocol/conformance/pull/633)

`modelcontextprotocol/conformance` · **open** · new · 分数 82 · 上游时间 2026-12-16T15:55:40Z

入选依据：T1 watchlist; security: security; protocol: protocol; proposal: sep-; draft PR。

> 上游摘录（未审读）：\_Requested by \*\*Paul Carleton\*\* · \[Slack thread\](https://ant-mcp-oss.slack.com/archives/C0CGRF2U6GN/p1797435175535249?thread\_ts=1797435175.535249&cid=C0CGRF2U6GN)\_ \*\*Before:\*\* The suite had no checks for \[SEP-3609\](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3609). 'dns-rebinding-protection' forges 'Host' and 'Origin' in one request and accepts any 4xx, so a server that validates only 'Origin' p

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [backport: Tier-1 conformance and OAuth/SSE/elicitation fixes to release-1.0](https://github.com/modelcontextprotocol/swift-sdk/pull/488)

`modelcontextprotocol/swift-sdk` · **merged** · new · 分数 80 · 上游时间 2026-12-16T15:15:56Z

入选依据：T3 watchlist; security: oauth; protocol: sse, schema, conformance; proposal: sep-; merged implementation; verify release separately。

> 上游摘录（未审读）：## Summary Backports six Tier-1 conformance, documentation, and SDK fixes from 'main' to 'release-1.0': 1. 'b4043a11' (#484) — 'feat: add Elicitation.RequestedSchema.defaultValues and use it in conformance client' - Adds additive 'Elicitation.RequestedSchema.defaultValues' (SEP-1034) extracting valid elicitation content defaults ('string', 'number', 'boolean', or 'string\[\]') and updates 'elicitation-sep1034-client-de

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(tools): fill in only ArgTransform defaults in TransformedTool.run](https://github.com/PrefectHQ/fastmcp/pull/6500)

`PrefectHQ/fastmcp` · **closed** · updated · 分数 76 · 上游时间 2026-12-16T06:45:56Z

入选依据：T1 watchlist; security: token; protocol: schema。

> 上游摘录（未审读）：## Description A copy made with 'Tool.from\_tool' should behave like the original tool when a caller leaves out an optional argument. Today it doesn't. 'TransformedTool.run' fills in every omitted argument with its default from the JSON schema, and the schema holds the JSON form of each default. A 'SecretStr' default reaches the function as '"\*\*\*\*\*\*\*\*\*\*"'. '''python @tool def connect(token: SecretStr = SecretStr("s3cr

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Ok](https://github.com/github/github-mcp-server/pull/3557)

`github/github-mcp-server` · **closed** · updated · 分数 76 · 上游时间 2026-12-16T06:06:33Z

入选依据：T1 watchlist; security: security, token; protocol: schema。

> 上游摘录（未审读）：## Summary ## Why Fixes # ## What changed - - ## MCP impact - \[x\] No tool or API changes - \[x\] Tool schema or behavior changed - \[x\] New tool added ## Prompts tested (tool changes only) - ## Security / limits - \[x\] No security or limits impact - \[x\] Auth / permissions considered - \[x\] Data exposure, filtering, or token/size limits considered ## Tool renaming - \[x\] I am renaming tools as part of this PR (e.g. a part o

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(oauth): ignore late elicitation declines after flow completion](https://github.com/github/github-mcp-server/pull/4101)

`github/github-mcp-server` · **open** · updated · 分数 76 · 上游时间 2026-12-16T07:23:25Z

入选依据：T1 watchlist; security: oauth, authorization; protocol: protocol, cancel。

> 上游摘录（未审读）：Fixes #4100 ### Summary Fixes multi-round-trip OAuth handling when a client sends a non-'"accept"' elicitation response (such as '"decline"' or '"cancel"') after the authorization flow has already finished, failed, or timed out. ### Why In protocol '2026-07-28'+, 'Manager.complete' resets 'm.status = statusIdle' while retaining 'm.flowID' for 'outcomeAfterFlow'. Because 'Manager.Cancel' did not check 'm.status == sta

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Add CI workflow for building Docker images](https://github.com/github/github-mcp-server/pull/4111)

`github/github-mcp-server` · **closed** · updated · 分数 76 · 上游时间 2026-12-16T15:05:36Z

入选依据：T1 watchlist; security: security, token; protocol: schema。

> 上游摘录（未审读）：## Summary ## Why Fixes # ## What changed - - ## MCP impact - \[x\] No tool or API changes - \[x\] Tool schema or behavior changed - \[x\] New tool added ## Prompts tested (tool changes only) - ## Security / limits - \[x\] No security or limits impact - \[x\] Auth / permissions considered - \[x\] Data exposure, filtering, or token/size limits considered ## Tool renaming - \[x\] I am renaming tools as part of this PR (e.g. a part o

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Icon urls in http mode](https://github.com/github/github-mcp-server/pull/4118)

`github/github-mcp-server` · **open** · new · 分数 76 · 上游时间 2026-12-16T22:13:10Z

入选依据：T1 watchlist; security: security; protocol: schema。

> 上游摘录（未审读）：## Summary We currently serve icons as base64 in every response. This PR changes it by adding icon URLs that are returned in HTTP mode instead. ## Why Saving traffic on embedded PNGs. ## What changed ## MCP impact - \[ \] No tool or API changes - \[x\] Tool schema or behavior changed - \[ \] New tool added ## Prompts tested (tool changes only) - ## Security / limits - \[ \] No security or limits impact - \[ \] Auth / permissio

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs(inspector): bring the Inspector docs and screenshots up to 2.19.0; stop table code wrapping mid-word](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3656)

`modelcontextprotocol/modelcontextprotocol` · **merged** · new · 分数 76 · 上游时间 2026-12-16T20:28:20Z

入选依据：T1 watchlist; protocol: protocol; proposal: extension; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #3655 ## Motivation and Context The Inspector docs were last brought up to date for Inspector 2.13.0, and the Inspector is now at \[2.19.0\](https://github.com/modelcontextprotocol/inspector/releases/tag/2.19.0). This PR brings them up to date in three parts. ### 1. Extension Support Matrix The MCP Inspector row was "Partial" for Apps and Skills and blank for everything else. It now reads: - \*\*MCP Apps\*\* ✓: the

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix: detect context on callable tool instances](https://github.com/modelcontextprotocol/python-sdk/pull/2623)

`modelcontextprotocol/python-sdk` · **open** · new · 分数 76 · 上游时间 2026-12-16T22:09:09Z

入选依据：T1 watchlist; security: injection; protocol: schema。

> 上游摘录（未审读）：## Summary - Fix 'find\_context\_parameter()' so callable object instances are inspected through their bound '\_\_call\_\_' method. - Prevent callable tool instance 'Context' parameters from appearing in generated tool input schemas. - Add a regression test that verifies schema omission and runtime context injection for an async callable object tool. Fixes #1974. ## Validation - 'uv run pytest tests/server/mcpserver/test\_t

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(client): keep the resumption token when a resumed stream ends before any event with an id](https://github.com/modelcontextprotocol/typescript-sdk/pull/3245)

`modelcontextprotocol/typescript-sdk` · **open** · updated · 分数 76 · 上游时间 2026-12-16T18:13:30Z

入选依据：T1 watchlist; security: token; protocol: sse, timeout。

> 上游摘录（未审读）：Fixes #2499. ## Problem '\_handleSseStream()' tracks the newest SSE event id in a local that starts at 'undefined', and both reconnect paths hand it back as 'resumptionToken'. A stream opened with a resumption token that disconnects before any id-bearing event arrives (load-balancer idle timeout, server restart) therefore schedules its reconnect with no 'Last-Event-ID'. The server treats that GET as a brand-new standa

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [feat(server): serve the Skills extension through extensions: \[skills\]](https://github.com/modelcontextprotocol/typescript-sdk/pull/3066)

`modelcontextprotocol/typescript-sdk` · **open** · updated · 分数 74 · 上游时间 2026-12-16T23:15:59Z

入选依据：T1 watchlist; breaking: deprecat; proposal: extension。

> 上游摘录（未审读）：'SkillsExtension' is now a '{ id, setup(ctx) }' server extension, so 'new McpServer(info, { extensions: \[skills\] })' serves it. 'SkillsExtension.attach(server)' still works and is deprecated; it will be removed in a later minor release. '''ts const skills = await loadSkills('./skills'); const server = new McpServer(info, { extensions: \[skills\] }); ''' #2820 added 'extensions', which takes only '{ id, setup(ctx) }', a

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Isolate transparent proxy upstream transport](https://github.com/stacklok/toolhive/pull/7667)

`stacklok/toolhive` · **merged** · new · 分数 74 · 上游时间 2026-12-16T20:40:46Z

入选依据：T2 watchlist; security: token; protocol: transport, sse; merged implementation; verify release separately。

> 上游摘录（未审读）：## Summary - 'TransparentProxy' shared the process-global 'http.DefaultTransport' for upstream requests whenever no ingress token was configured. When a parallel test called 'httptest.Server.Close()', Go's 'httptest' invoked 'http.DefaultTransport.CloseIdleConnections()'. For bodyless '202 Accepted' responses (such as legacy SSE 'POST /messages'), Go's 'net/http' 'persistConn.readLoop' returns the connection to the i

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Fall back to subject for audit user field](https://github.com/stacklok/toolhive/pull/7677)

`stacklok/toolhive` · **merged** · new · 分数 74 · 上游时间 2026-12-16T20:37:55Z

入选依据：T2 watchlist; security: token; protocol: sse; merged implementation; verify release separately。

> 上游摘录（未审读）：## Summary Tokens that carry only a 'sub' claim, such as WAGs, ID-JAGs, plain RFC 7523 JWT-bearer assertions and SPIFFE 'client\_credentials' tokens, have no 'name', 'preferred\_username' or 'email'. In identity mode, the audit middleware logged these authenticated calls with 'subjects.user: "anonymous"' next to a populated 'user\_id'. That is misleading in SIEM and OTel pipelines that filter on 'subjects.user'. - 'extr

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [sep(SEP-3602): add TLS version floor and Standards Compliance link](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3654)

`modelcontextprotocol/modelcontextprotocol` · **closed** · new · 分数 72 · 上游时间 2026-12-16T05:19:04Z

入选依据：T1 watchlist; security: security, authorization; proposal: sep-。

> 上游摘录（未审读）：Applies the two suggestions from my review comments on #3602: 1. Adds a Communication Security item: implementations \*\*MUST NOT\*\* use TLS 1.0 or 1.1, and \*\*SHOULD\*\* support and prefer TLS 1.3, in line with BCP 195. 2. Adds a sentence to the Authorization overview's Standards Compliance section linking to the Communication Security requirements, so readers starting there see them. Also adds a sentence to Rationale for

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Authorize and audit MCP Events requests](https://github.com/stacklok/toolhive/pull/7666)

`stacklok/toolhive` · **open** · new · 分数 70 · 上游时间 2026-12-16T14:30:02Z

入选依据：T2 watchlist; security: authorization; protocol: protocol; proposal: sep-, extension; draft PR。

> 上游摘录（未审读）：## Summary With authorization enabled, a server that offers the MCP Events extension ('io.modelcontextprotocol/events', SEP-3415) cannot be used through ToolHive. Every 'events/\*' request falls into the "unknown method, deny by default" branch, so no Cedar policy can permit it, while 'server/discover' still advertises the extension. The parser also ignores 'events/\*', so audit records carry no event name. And vMCP an

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix: proxy answers ping when the backend negotiated 2026-07-28](https://github.com/PrefectHQ/fastmcp/pull/7141)

`PrefectHQ/fastmcp` · **closed** · updated · 分数 66 · 上游时间 2026-12-16T16:21:34Z

入选依据：T1 watchlist; protocol: negotiat; proposal: sep-。

> 上游摘录（未审读）：Closes #7082 ## Problem 'FastMCPProxy' installs a 'ping' handler that answers the front client by forwarding a 'ping' to the backend. The 2026-07-28 revision removed the 'ping' request (SEP-2575), so once the backend negotiates the modern era the forwarded 'ping' comes back as '-32601 Method not found', and a front client that pings the proxy gets an error even though the backend is perfectly healthy. ## Fix In the p

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Fix proxy ping for 2025-11-25 clients against a modern backend (#7082)](https://github.com/PrefectHQ/fastmcp/pull/7454)

`PrefectHQ/fastmcp` · **open** · new · 分数 66 · 上游时间 2026-12-16T11:14:56Z

入选依据：T1 watchlist; protocol: negotiat; proposal: sep-。

> 上游摘录（未审读）：## Description The FastMCP proxy forwards a front-end 'ping' to the backend via 'client.ping()'. When the backend negotiated MCP 2026-07-28, that era no longer defines 'ping' (SEP-2322), so the backend returns -32601 and the proxy relays "Method not found" to the front. For a 2025-11-25 client the proxy is the server, and the spec requires it to answer 'ping' with an empty result. This probes a modern backend with 's

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

## 发布与安全公告

显示 4 / 4 条；全部数据见当日 JSON。

### [v1.8.34](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.34)

`modelcontextprotocol/registry` · **published** · new · 分数 75 · 上游时间 2026-12-16T16:18:57Z

入选依据：T1 watchlist; protocol: protocol; release。

> 上游摘录（未审读）：## What's Changed \* Promote registry v1.8.33 in moderation preview mode by @rdimitrov in https://github.com/modelcontextprotocol/registry/pull/2006 \* Run complete production registry sweeps every eight hours by @rdimitrov in https://github.com/modelcontextprotocol/registry/pull/2007 \* Isolate oversized sweep groups for admin approval and batch package rechecks by @rdimitrov in https://github.com/modelcontextprotocol/

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [2026.12.20261216105624](https://github.com/awslabs/mcp/releases/tag/2026.12.20261216105624)

`awslabs/mcp` · **published** · new · 分数 63 · 上游时间 2026-12-16T12:05:44Z

入选依据：T2 watchlist; protocol: stdio; release。

> 上游摘录（未审读）：# 2026.12.20261216105624 ## What's Changed \* fix(healthomics): Confine stdio local file paths to allowed folders by @jacobmu0614 in https://github.com/awslabs/mcp/pull/5270 \* fix(healthomics): Check ZIP entry names and escape SVG line breaks by @jacobmu0614 in https://github.com/awslabs/mcp/pull/5268 \* fix(healthomics): Load only submitted files during workflow lint by @jacobmu0614 in https://github.com/awslabs/mcp/p

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [1.0.0](https://github.com/modelcontextprotocol/swift-sdk/releases/tag/1.0.0)

`modelcontextprotocol/swift-sdk` · **published** · new · 分数 53 · 上游时间 2026-12-16T23:40:33Z

入选依据：T3 watchlist; protocol: protocol; release。

> 上游摘录（未审读）：First stable major release of \*\*MCP Swift SDK\*\* (\*\*1.0.0\*\*). ### Installation '''swift dependencies: \[ .package(url: "https://github.com/modelcontextprotocol/swift-sdk.git", .upToNextMajor(from: "1.0.0")) \], targets: \[ .target(name: "MyTarget", dependencies: \[.product(name: "MCP", package: "swift-sdk")\]) \] ''' ### Documentation Explore the \[API documentation and DocC tutorials\](https://swiftpackageindex.com/modelcont

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v2.2.0](https://github.com/modelcontextprotocol/ext-apps/releases/tag/v2.2.0)

`modelcontextprotocol/ext-apps` · **published** · new · 分数 43 · 上游时间 2026-12-16T20:08:48Z

入选依据：T2 watchlist; release。

> 上游摘录（未审读）：## What's Changed Minor release: Views can save their state with the Host, tools can declare entrypoints, and UI resources can declare their display modes. ### Features - \*\*View state persistence\*\* — a View can save its state with 'ui/set-view-state' and get it back when the Host shows it again. Adds 'App.setViewState', 'AppBridge.onsetviewstate' and the React hook 'useViewState'. In \[#844\](https://github.com/modelco

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

## 协议 / 工作组提交

显示 3 / 3 条；全部数据见当日 JSON。

### [docs(inspector): bring the Inspector docs up to 2.19.0 and stop table code wrapping mid-word (#3656)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/f6120005eec1d8ed89f09d343434b6073564286b)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 71 · 上游时间 2026-12-16T18:50:40Z

入选依据：T1 watchlist; protocol: protocol; proposal: extension。

> 上游摘录（未审读）：docs(inspector): bring the Inspector docs up to 2.19.0 and stop table code wrapping mid-word (#3656) Closes #3655 ## Motivation and Context The Inspector docs were last brought up to date for Inspector 2.13.0, and the Inspector is now at \[2.19.0\](https://github.com/modelcontextprotocol/inspector/releases/tag/2.19.0). This PR brings them up to date in three parts. ### 1. Extension Support Matrix The MCP Inspector row

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs: Promote Swift MCP SDK to Tier 1 (#3658)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/3fac618e402f5cf56abd9f33a2a0efa0ca1c5896)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 55 · 上游时间 2026-12-16T23:54:26Z

入选依据：T1 watchlist; protocol: protocol, sse。

> 上游摘录（未审读）：docs: Promote Swift MCP SDK to Tier 1 (#3658) Promote Swift MCP SDK to Tier 1! 🚀 Here is the corresponding issue with the assessment: https://github.com/modelcontextprotocol/modelcontextprotocol/issues/3652 Thanks everyone for your hard work! cc @modelcontextprotocol/swift-sdk @felixweinberger @pcarleton

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs: update Matt Carey's affiliation (#3659)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/d1660be320f1427615b820956a82f85c8206d00c)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 55 · 上游时间 2026-12-16T23:59:11Z

入选依据：T1 watchlist; protocol: sse。

> 上游摘录（未审读）：docs: update Matt Carey's affiliation (#3659) Changes Matt Carey's organization from Cloudflare to Anthropic in the Tool Annotations Interest Group membership table. Prettier passes on the changed file. 'npm run prep' was not run locally. AI disclosure: this change and description were written with Claude Code. --- \_Generated by \[Claude Code\](https://claude.ai/code)\_

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

## 文章与技术解释

显示 0 / 0 条；全部数据见当日 JSON。

本日暂无记录。

## 博客选题工作台

从上面的重点项挑选，不自动把提案写成已实现功能：

- 协议问题：规范原文、提案状态、旧行为与新行为。
- 实现证据：PR diff、回归测试、客户端/服务端版本。
- 复现：最小实验、消息/HTTP trace、失败与成功条件。
- 结论边界：事实、维护者解释、个人判断分别记录。

模板：[知识库写作模板](https://github.com/xixiaxibro/mcp-knowledge-base/tree/main/templates)。
