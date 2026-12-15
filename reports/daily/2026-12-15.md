# MCP Radar · 2026-12-15 (UTC)

采集时间：2026-12-15T01:17:09+00:00 · 回看窗口：14 天。

这是公开来源的更新索引和选题素材，不是已经审读、复现的技术结论。标题和摘录来自上游；优先级由可见规则计算。

本次窗口内 3016 条记录；本日累计 456 个新增/变更版本；失败端点 0 个；覆盖警告 1 个。

## 覆盖与限制

PR merged 表示代码进入分支，不代表已发布；release 不自动证明符合某协议版本。初次运行只建立窗口基线。

仅跟踪 watchlist 中公开仓库的 PR、指定仓库 issue/commit、release、公开安全公告和订阅源。未提供 API 的社区讨论、社交媒体和完整标准文档变更不在覆盖保证内。RSS 仅提供源当前保留的条目。

- 覆盖提示：`modelcontextprotocol/agents-wg` / source — Repository renamed/redirected to modelcontextprotocol/agents-ig

## 重点 PR / 提案

显示 20 / 434 条；全部数据见当日 JSON。

### [Mark the Skills API as provisional](https://github.com/modelcontextprotocol/python-sdk/pull/4085)

`modelcontextprotocol/python-sdk` · **merged** · new · 分数 104 · 上游时间 2026-12-14T18:11:33Z

入选依据：T1 watchlist; breaking: breaking; protocol: protocol, lifecycle; proposal: sep-, specification, extension; merged implementation; verify release separately。

> 上游摘录（未审读）：Labels the Skills API provisional before its first release. Docs and docstrings only. ## Motivation and Context SEP-3392 classifies the Skills extension as \[Beta\](https://modelcontextprotocol.io/extensions/overview#extension-lifecycle), so its specification can still make breaking changes under the same identifier. Without a label, 'VERSIONING.md' fixes the Skills types and signatures for the rest of 2.x. ## How Has

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Add separate Host and Origin switches and scheme wildcards for allowed origins](https://github.com/modelcontextprotocol/python-sdk/pull/4088)

`modelcontextprotocol/python-sdk` · **merged** · new · 分数 102 · 上游时间 2026-12-14T18:14:39Z

入选依据：T1 watchlist; security: security; protocol: transport; proposal: extension; merged implementation; verify release separately。

> 上游摘录（未审读）：Part of #3576 'TransportSecuritySettings' gains 'validate\_host' and 'validate\_origin', both 'True' by default, and 'allowed\_origins' accepts scheme wildcards such as 'moz-extension://\*'. ## Motivation and Context One switch controlled both checks, so a server that validates Host elsewhere had to give up the Origin check too. There was also no documented way to allow a Firefox extension, whose origin differs on every

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Add select\_scopes to the OAuth client and deprecate the all-scopes fallback](https://github.com/modelcontextprotocol/python-sdk/pull/4077)

`modelcontextprotocol/python-sdk` · **merged** · new · 分数 94 · 上游时间 2026-12-14T18:53:12Z

入选依据：T1 watchlist; breaking: deprecat; security: oauth, authorization; merged implementation; verify release separately。

> 上游摘录（未审读）：Fixes #2317 Adds a 'select\_scopes' callback to 'OAuthClientProvider', 'ClientCredentialsOAuthProvider' and 'PrivateKeyJWTOAuthProvider'. It receives the scopes the client is about to request and returns the ones to use, at first authorization and at step-up. '''python async def read\_only(scopes: list\[str\]) -> list\[str\]: return \[scope for scope in scopes if scope.endswith(":read") or scope == "offline\_access"\] oauth =

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Warn about handler parameters that cannot be passed by name](https://github.com/modelcontextprotocol/python-sdk/pull/4099)

`modelcontextprotocol/python-sdk` · **merged** · new · 分数 88 · 上游时间 2026-12-14T19:07:25Z

入选依据：T1 watchlist; breaking: deprecat; protocol: sse; merged implementation; verify release separately。

> 上游摘录（未审读）：Part of #3514 Registering a tool, prompt or resource template with '\*args' or a positional-only parameter, or a tool or prompt with '\*\*kwargs', now emits 'MCPDeprecationWarning'. ## Motivation and Context Handlers are called by keyword. '\*args' and '\*\*kwargs' are published as required arguments named 'args' and 'kwargs', and a positional-only parameter can never be filled. Nothing said so until a call failed. A decor

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Release fastmcp-ts 1.19.0](https://github.com/PrefectHQ/fastmcp/pull/7360)

`PrefectHQ/fastmcp` · **merged** · new · 分数 86 · 上游时间 2026-12-14T20:30:30Z

入选依据：T1 watchlist; security: security, oauth, token; protocol: sse; merged implementation; verify release separately。

> 上游摘录（未审读）：\_Requested by \*\*nate\*\* · \[project thread\](https://claude.ai/code/project/chan\_01EkwKAptPX4vtXECnAMud7W?thread=cmsg\_01EkwKAptPX4vtXECnAMud7WD7p4hrC2D2rgN8SXXdacWB)\_ Publishes '@prefecthq/fastmcp-ts' 1.19.0 to npm: five security fixes (GenerativeUI now runs expressions in QuickJS/WebAssembly, OAuth 'issuer' pinning for pre-registered clients, Windows OAuth URL launch, OpenAPI path-value checks, 'staticTokenVerifier' ow

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [ts: open OAuth URLs on Windows through the URL handler](https://github.com/PrefectHQ/fastmcp/pull/7367)

`PrefectHQ/fastmcp` · **merged** · new · 分数 86 · 上游时间 2026-12-14T20:20:39Z

入选依据：T1 watchlist; security: oauth; protocol: protocol; merged implementation; verify release separately。

> 上游摘录（未审读）：\_Requested by \*\*nate\*\* · \[project thread\](https://claude.ai/code/project/chan\_01EkwKAptPX4vtXECnAMud7W?thread=cmsg\_01EkwKAptPX4vtXECnAMud7WPue9KaQT7RPojJxeNBUT3n)\_ On Windows, 'OAuth' opens the browser with 'rundll32.exe url.dll,FileProtocolHandler' instead of 'cmd /c start', so the URL arrives unchanged. The tests check the command that is built; it hasn't been run on Windows. Co-authored-by: TonyCrane 🤖 Generated w

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Show the protocol era advice when the reconnect after an OAuth callback is refused](https://github.com/modelcontextprotocol/inspector/pull/3314)

`modelcontextprotocol/inspector` · **merged** · updated · 分数 86 · 上游时间 2026-12-14T02:07:55Z

入选依据：T1 watchlist; security: oauth; protocol: protocol, sse; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #3305 When a server refuses the protocol version ('-32022') on the reconnect that follows an OAuth sign-in, the server's card now shows the error and the Protocol Era advice from #3274, with its Server Settings link. The "Re-authenticate" banner no longer appears for this failure, because authorizing again cannot fix it. \*\*Before\*\* !\[before\](https://github.com/user-attachments/assets/feb0bcfb-8ea4-4e4d-a0d2-ed

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [End an Events subscription on an auth challenge (#3293)](https://github.com/modelcontextprotocol/inspector/pull/3316)

`modelcontextprotocol/inspector` · **merged** · new · 分数 86 · 上游时间 2026-12-14T03:14:14Z

入选依据：T1 watchlist; security: oauth, token; protocol: transport; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #3293 ## Problem An Events subscription whose request was refused for a missing scope or a bad token was treated as a transport failure: it sat at 'reconnecting' and sent the same refused request forever. Reproduced first, against a real OAuth-protected test server, for push, poll and webhook, on both the direct and the web-backend transport (8 of 8 cases stuck at 'reconnecting' before the fix). ## Change - \*\*

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Present only the grant a server's EMA setting calls for (#3307)](https://github.com/modelcontextprotocol/inspector/pull/3318)

`modelcontextprotocol/inspector` · **merged** · new · 分数 86 · 上游时间 2026-12-14T02:50:40Z

入选依据：T1 watchlist; security: oauth, token; protocol: transport; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #3307 A server whose enterprise-managed (EMA) setting was changed can hold two grants: one from an ordinary OAuth sign-in and one minted through EMA. A token read did not say which it wanted, so a connection could present the wrong one. Reproduced on live connections, through both the Node transport and the web backend: \| Change, without clearing OAuth state \| Before \| Now \| \| --- \| --- \| --- \| \| Ordinary → EM

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Keep the session across a silent token refresh on direct transports (#3317)](https://github.com/modelcontextprotocol/inspector/pull/3324)

`modelcontextprotocol/inspector` · **merged** · new · 分数 86 · 上游时间 2026-12-14T04:48:24Z

入选依据：T1 watchlist; security: token; protocol: transport; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #3317 On the direct transports (TUI, 'mcpdo'), a silent token refresh disconnected and reconnected. Every Events subscription, its cursor and its log went with it, as did resource subscriptions, the message log and any other request in flight. The connection read 'connected' afterwards, so nothing showed the loss. In 'mcpdo', an open 'events/stream' simply ended. ## What changed \*\*The session is kept.\*\* The SD

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Make the web vite.config.ts load under Vite's native configLoader (#3298)](https://github.com/modelcontextprotocol/inspector/pull/3313)

`modelcontextprotocol/inspector` · **merged** · updated · 分数 84 · 上游时间 2026-12-14T02:14:05Z

入选依据：T1 watchlist; breaking: compatib; proposal: extension; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #3298 'clients/web/vite.config.ts' now loads under 'configLoader: 'native'' for both 'vite build' and the dev server, and the build no longer prints Vite's compatibility warning. The warning is fixed, not silenced, and no import in 'core/' was respelled. \*\*What native loading rejected.\*\* The config reached 89 modules. Walking the graph found 4 extensionless imports (all in the config itself) and 159 relative i

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [server: make declined and cancelled elicitation results falsy](https://github.com/PrefectHQ/fastmcp/pull/4989)

`PrefectHQ/fastmcp` · **closed** · new · 分数 78 · 上游时间 2026-12-14T19:03:37Z

入选依据：T1 watchlist; breaking: breaking; protocol: cancel。

> 上游摘录（未审读）：'DeclinedElicitation' and 'CancelledElicitation' are now falsy, so the obvious guard around a destructive action refuses when the user does. before this, all three 'ctx.elicit()' results were truthy and 'if result: delete()' ran on a decline or cancel with 'is\_error=False', which is the exact case elicitation exists for. '''python result = await ctx.elicit("Delete the project?", response\_type=bool) if not result or n

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Document the shape FastMCP's extensions follow](https://github.com/PrefectHQ/fastmcp/pull/7201)

`PrefectHQ/fastmcp` · **merged** · updated · 分数 76 · 上游时间 2026-12-14T19:47:41Z

入选依据：T1 watchlist; protocol: protocol; proposal: extension; merged implementation; verify release separately。

> 上游摘录（未审读）：Tasks, Events and Skills are FastMCP's three protocol extensions, and each grew its own shape: skills registers itself and adds methods to 'Client', while tasks and events need 'add\_extension()' and ship client helpers as free functions in their own packages. Nothing written down says which of those is the pattern, so the next extension author has to guess. This adds a "Packaging an extension" section to the extensio

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Allow JWTVerifier to accept multiple signing algorithms](https://github.com/PrefectHQ/fastmcp/pull/7229)

`PrefectHQ/fastmcp` · **open** · updated · 分数 76 · 上游时间 2026-12-15T00:56:33Z

入选依据：T1 watchlist; security: token; protocol: sse。

> 上游摘录（未审读）：## Description Lets 'JWTVerifier' accept more than one signing algorithm, as discussed in #7195. Closes #7195 \*\*What changed\*\* - Added 'algorithms: Sequence\[str\] \| None = None' to 'JWTVerifier', alongside 'algorithm: str \| None = None'. - 'verify\_token' checks the token header's 'alg' against the allowlist before fetching JWKS. - '\_refresh\_jwks' caches keys grouped by 'kty' for every key type the allowlist implies. '

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Update minor npm and actions dependencies in /ui](https://github.com/github/github-mcp-server/pull/4094)

`github/github-mcp-server` · **open** · updated · 分数 76 · 上游时间 2026-12-14T05:49:47Z

入选依据：T1 watchlist; security: security, token; protocol: schema。

> 上游摘录（未审读）：## Summary ## Why Fixes # ## What changed - - ## MCP impact - \[✓\] No tool or API changes - \[✓\] Tool schema or behavior changed - \[✓\] New tool added ## Prompts tested (tool changes only) - ## Security / limits - \[✓\] No security or limits impact - \[✓\] Auth / permissions considered - \[✓\] Data exposure, filtering, or token/size limits considered ## Tool renaming - \[✓\] I am renaming tools as part of this PR (e.g. a part o

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Circleci project setup](https://github.com/github/github-mcp-server/pull/4099)

`github/github-mcp-server` · **closed** · new · 分数 76 · 上游时间 2026-12-14T08:06:32Z

入选依据：T1 watchlist; security: security, token; protocol: schema。

> 上游摘录（未审读）：## Summary ## Why Fixes # ## What changed - - ## MCP impact - \[ \] No tool or API changes - \[ \] Tool schema or behavior changed - \[ \] New tool added ## Prompts tested (tool changes only) - ## Security / limits - \[ \] No security or limits impact - \[ \] Auth / permissions considered - \[ \] Data exposure, filtering, or token/size limits considered ## Tool renaming - \[ \] I am renaming tools as part of this PR (e.g. a part o

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(oauth): ignore late elicitation declines after flow completion](https://github.com/github/github-mcp-server/pull/4101)

`github/github-mcp-server` · **open** · new · 分数 76 · 上游时间 2026-12-14T09:20:45Z

入选依据：T1 watchlist; security: oauth, authorization; protocol: protocol, cancel。

> 上游摘录（未审读）：Fixes #4100 ### Summary Fixes multi-round-trip OAuth handling when a client sends a non-'"accept"' elicitation response (such as '"decline"' or '"cancel"') after the authorization flow has already finished, failed, or timed out. ### Why In protocol '2026-07-28'+, 'Manager.complete' resets 'm.status = statusIdle' while retaining 'm.flowID' for 'outcomeAfterFlow'. Because 'Manager.Cancel' did not check 'm.status == sta

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [feat(authorization-server): check code\_challenge\_methods\_supported in the OIDC discovery document](https://github.com/modelcontextprotocol/conformance/pull/618)

`modelcontextprotocol/conformance` · **open** · updated · 分数 76 · 上游时间 2026-12-14T23:28:27Z

入选依据：T1 watchlist; security: authorization; protocol: sse。

> 上游摘录（未审读）：Fixes #612. ## Problem 'authorization-server-metadata-endpoint' stops at the first well-known URL that returns 200 and validates only that document. A server that publishes both RFC 8414 metadata and an OpenID Connect Discovery document only ever has the first one examined: the discovery document can omit 'code\_challenge\_methods\_supported' and the server still passes, even though MCP (2025-11-25 and 2026-07-28, "Auth

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs(auth): state HTTPS and TLS requirements for MCP servers](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3636)

`modelcontextprotocol/modelcontextprotocol` · **closed** · updated · 分数 76 · 上游时间 2026-12-14T22:02:34Z

入选依据：T1 watchlist; security: security, authorization; protocol: transport。

> 上游摘录（未审读）：## Genesis Where this came from: - 2026-12-07 auth WG meeting: https://discord.com/channels/1358869848138059966/1576036273259282432/1580244425806848163 - Follow-up thread: https://discord.com/channels/1358869848138059966/1579919929698951228/1579919932982824974 ## Summary Clarifying (\*not\* strengthening... yet) the transport security requirements for MCP. The Security Considerations and Authorization > Standards pages

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Fix 'token\_expiry\_time' upon context initialization for stored tokens.](https://github.com/modelcontextprotocol/python-sdk/pull/1784)

`modelcontextprotocol/python-sdk` · **closed** · new · 分数 76 · 上游时间 2026-12-14T18:22:01Z

入选依据：T1 watchlist; security: oauth, token; protocol: protocol。

> 上游摘录（未审读）：Partial fix for https://github.com/modelcontextprotocol/python-sdk/issues/1318. ## Motivation and Context When storing OAuth tokens in a persistent storage, the OAuthClientProvider context would never refresh tokens, because it would consider tokens valid (by 'is\_token\_valid()') and proceed with the expired 'access\_token' until it meets a 401 response from the MCP server, forcing users to start a new OAuth flow. The

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

## 发布与安全公告

显示 15 / 20 条；全部数据见当日 JSON。

### [v1.8.27](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.27)

`modelcontextprotocol/registry` · **published** · new · 分数 101 · 上游时间 2026-12-13T14:25:15Z

入选依据：T1 watchlist; security: token; protocol: protocol; release。

> 上游摘录（未审读）：The registry now returns structured publishing errors and field-level validation feedback. The publisher checks token expiry, handles missing package versions with bounded retries, and supports --skip-existing for identical active versions. Duplicate submissions still fail by default. ## What's Changed \* Promote registry v1.8.26 to production by @rdimitrov in https://github.com/modelcontextprotocol/registry/pull/1976

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [rmcp-v3.14.0](https://github.com/modelcontextprotocol/rust-sdk/releases/tag/rmcp-v3.14.0)

`modelcontextprotocol/rust-sdk` · **published** · new · 分数 89 · 上游时间 2026-12-14T15:00:21Z

入选依据：T2 watchlist; security: oauth; protocol: protocol, transport, streamable; release。

> 上游摘录（未审读）：### Added - \*(transport)\* re-export process-wrap for child processes (\[#1568\](https://github.com/modelcontextprotocol/rust-sdk/pull/1568)) - \*(client)\* report typed response decode errors (\[#1473\](https://github.com/modelcontextprotocol/rust-sdk/pull/1473)) - \*(auth)\* expose the OAuth address policy for custom HTTP clients (\[#1633\](https://github.com/modelcontextprotocol/rust-sdk/pull/1633)) ### Fixed - \*(streamable-

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Proxy with OIDC relays the backend's WWW-Authenticate challenge to its clients](https://github.com/stacklok/toolhive/security/advisories/GHSA-6mhr-q7v5-2vvh)

`stacklok/toolhive` · **published** · new · 分数 89 · 上游时间 2026-12-14T18:22:36Z

入选依据：T2 watchlist; security: oauth, authorization, token; protocol: transport, streamable, sse; advisory。

> 上游摘录（未审读）：### Summary When ToolHive's proxy validates client tokens with OIDC, it is the OAuth protected resource: it sends its own 'WWW-Authenticate' challenge and serves its own protected resource metadata, which name its authorization server. The transparent proxy, used for MCP servers with the SSE or streamable HTTP transport and for remote MCP servers, still copied the backend's 'WWW-Authenticate' header onto backend 401

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v1.8.28](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.28)

`modelcontextprotocol/registry` · **published** · new · 分数 75 · 上游时间 2026-12-13T20:53:21Z

入选依据：T1 watchlist; protocol: protocol; release。

> 上游摘录（未审读）：This release identifies publisher versions in publish requests, improves guidance for CI reruns and classifies OCI and MCPB validation errors. It also adds validation recovery counts to Grafana and a registry pod drain period for coordinated deployments. ## What's Changed \* Promote registry v1.8.27 to production by @rdimitrov in https://github.com/modelcontextprotocol/registry/pull/1983 \* Identify publisher releases

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v1.8.29](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.29)

`modelcontextprotocol/registry` · **published** · new · 分数 75 · 上游时间 2026-12-13T22:36:07Z

入选依据：T1 watchlist; protocol: protocol; release。

> 上游摘录（未审读）：## What's Changed \* Promote registry v1.8.28 to production by @rdimitrov in https://github.com/modelcontextprotocol/registry/pull/1987 \* Check server.json npm releases before registry login in CI by @rdimitrov in https://github.com/modelcontextprotocol/registry/pull/1990 \* Wait for exact npm releases before login and honor longer publish retry windows by @rdimitrov in https://github.com/modelcontextprotocol/registry/

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v1.8.30](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.30)

`modelcontextprotocol/registry` · **published** · new · 分数 75 · 上游时间 2026-12-13T22:59:08Z

入选依据：T1 watchlist; protocol: protocol; release。

> 上游摘录（未审读）：## What's Changed \* Provision per-stack sweep signing keys and enable staging previews by @rdimitrov in https://github.com/modelcontextprotocol/registry/pull/1992 \* Promote registry v1.8.29 to production by @rdimitrov in https://github.com/modelcontextprotocol/registry/pull/1993 \* Isolate the sweep signing key from registry credentials by @rdimitrov in https://github.com/modelcontextprotocol/registry/pull/1995 \* Serv

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v1.8.31](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.31)

`modelcontextprotocol/registry` · **published** · new · 分数 75 · 上游时间 2026-12-14T10:57:49Z

入选依据：T1 watchlist; protocol: protocol; release。

> 上游摘录（未审读）：## What's Changed \* Enable production sweep previews for seven days of observation by @rdimitrov in https://github.com/modelcontextprotocol/registry/pull/1994 \* Promote registry v1.8.30 and enable the AI Catalog in production by @rdimitrov in https://github.com/modelcontextprotocol/registry/pull/1998 \* Fix PostgreSQL test template races across parallel packages by @rdimitrov in https://github.com/modelcontextprotocol

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Carriage returns let code mode scripts bypass the parallel() freeze and run commands as the vMCP user](https://github.com/stacklok/toolhive/security/advisories/GHSA-334m-3rf4-h39h)

`stacklok/toolhive` · **published** · new · 分数 69 · 上游时间 2026-12-14T18:22:29Z

入选依据：T2 watchlist; security: ghsa-; advisory。

> 上游摘录（未审读）：### Summary vMCP code mode lets an MCP client run a Starlark script through the 'execute\_tool\_script' tool. vMCP wraps the script in a function before running it, and since the fix for GHSA-r2fh-h8qq-x5pf, 'parallel()' freezes every value its callables can reach before it runs them on separate goroutines. Two gaps let a script get around that freeze. The wrapper indented the script line by line but split it only at '

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Embedded auth server keeps large request data alive in stored clients and authorizations](https://github.com/stacklok/toolhive/security/advisories/GHSA-55fx-7mrm-8gj6)

`stacklok/toolhive` · **published** · new · 分数 69 · 上游时间 2026-12-14T18:22:30Z

入选依据：T2 watchlist; security: authorization; advisory。

> 上游摘录（未审读）：### Summary The embedded authorization server's default memory storage kept references into request memory, so a small stored value could keep a much larger allocation alive for as long as the record lived. This happened in three places: - A dynamically registered client kept its 'redirect\_uris' list. That list could hold many more strings than its visible length when the member was repeated in the request. - A dynam

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Proxies and vMCP with OIDC authentication parse bearer tokens of any size before checking them](https://github.com/stacklok/toolhive/security/advisories/GHSA-c845-h686-jqcp)

`stacklok/toolhive` · **published** · new · 分数 69 · 上游时间 2026-12-14T18:22:32Z

入选依据：T2 watchlist; security: token; advisory。

> 上游摘录（未审读）：### Summary When a workload or vMCP uses OIDC for incoming authentication, ToolHive validates each request's bearer token. A JWT's header and claims were decoded into maps before its signature was checked, and the only limit on the token's length was the HTTP server's 1 MiB header limit. Decoded JSON takes far more memory than its size, so each request with a long, unsigned token made the process allocate a large amo

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Member names that backend decoders merge bypass Cedar authorization rules](https://github.com/stacklok/toolhive/security/advisories/GHSA-c89h-8mj7-9g5p)

`stacklok/toolhive` · **published** · new · 分数 69 · 上游时间 2026-12-14T18:22:38Z

入选依据：T2 watchlist; security: authorization; advisory。

> 上游摘录（未审读）：### Summary ToolHive's authorization reads MCP request members by their exact spelling, but several backend JSON decoders also accept other spellings of the same name. Go's 'encoding/json', used by common MCP server libraries, binds a field tagged 'arguments' to 'Arguments', 'ARGUMENTS' or 'argumentſ', and 'encoding/json/v2' also ignores '\_' and '-'. A 'tools/call' whose params held a lone 'Arguments' therefore reach

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [vMCP composite tools convert arguments after Cedar authorization, bypassing forbid rules](https://github.com/stacklok/toolhive/security/advisories/GHSA-h5ff-rgg3-qvhr)

`stacklok/toolhive` · **published** · new · 分数 69 · 上游时间 2026-12-14T18:22:40Z

入选依据：T2 watchlist; security: authorization; advisory。

> 上游摘录（未审读）：### Summary vMCP authorized a call to a composite tool on the arguments as the client sent them. Only afterwards did the workflow fill in the parameter defaults and convert each step argument to the type the backend tool declares. A Cedar policy could therefore decide on a different value than the one the backend received. A string such as '"0"' or '"false"' is not equal to the number '0' or the boolean 'false', so a

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Auth server TLS listener keeps oversized client certificate chains in memory](https://github.com/stacklok/toolhive/security/advisories/GHSA-xw4c-2vqc-7hx6)

`stacklok/toolhive` · **published** · new · 分数 69 · 上游时间 2026-12-14T18:22:33Z

入选依据：T2 watchlist; security: authorization; advisory。

> 上游摘录（未审读）：### Summary The embedded authorization server can serve its routes on an extra TLS listener (port 8443). When an association enables 'spiffe\_x509' client authentication, the listener asks clients for a certificate but leaves verification to the client-authentication step. The handshake therefore accepted any chain the client sent, up to the TLS library's 256 KiB message limit, and the connection kept the parsed chain

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [rmcp-macros-v3.14.0](https://github.com/modelcontextprotocol/rust-sdk/releases/tag/rmcp-macros-v3.14.0)

`modelcontextprotocol/rust-sdk` · **published** · new · 分数 63 · 上游时间 2026-12-14T14:59:50Z

入选依据：T2 watchlist; protocol: protocol; release。

> 上游摘录（未审读）：### Fixed - \*(client)\* reject elicitation requests for undeclared modes with -32602 (\[#1597\](https://github.com/modelcontextprotocol/rust-sdk/pull/1597)) - \*(macros)\* drop the r# prefix from default tool and prompt names (\[#1619\](https://github.com/modelcontextprotocol/rust-sdk/pull/1619)) ### Other - add rmcp-codemode to related projects (\[#1632\](https://github.com/modelcontextprotocol/rust-sdk/pull/1632))

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v0.80.0](https://github.com/stacklok/toolhive/releases/tag/v0.80.0)

`stacklok/toolhive` · **published** · new · 分数 63 · 上游时间 2026-12-14T18:36:34Z

入选依据：T2 watchlist; protocol: transport; release。

> 上游摘录（未审读）：## What's Changed \* Add direct admission route for embedders by @jhrozek in https://github.com/stacklok/toolhive/pull/7575 \* Isolate the DCR consent test from shared transport by @jhrozek in https://github.com/stacklok/toolhive/pull/7562 \* Fix flaky client response POST test by @jhrozek in https://github.com/stacklok/toolhive/pull/7603 \* Propagate InsecureAllowHTTP in buildUpstreams by @pcbeingused33 in https://githu

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

## 协议 / 工作组提交

显示 2 / 2 条；全部数据见当日 JSON。

### [docs: use jsonc for code blocks that contain comments (#3641)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/e913a6032fb7dcb9862ddf25953f07cbc6f2c563)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 55 · 上游时间 2026-12-14T07:58:11Z

入选依据：T1 watchlist; protocol: capabilit, mrtr。

> 上游摘录（未审读）：docs: use jsonc for code blocks that contain comments (#3641) Closes #3622. Opened from @amila-t-kumarasekara's branch, since non-members can't open PRs here. Four code blocks in the draft spec are labelled 'json' but contain '//' comments. This labels them 'jsonc', like the commented capabilities example in 'client/elicitation.mdx': - 'basic/patterns/mrtr.mdx': the 'InputRequiredResult' example - 'client/elicitation

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs: move Mattt Zmuda to Swift SDK emeritus (#3651)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/583690ba12fa3fd1c30a316495151226ac37f090)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 35 · 上游时间 2026-12-14T12:13:27Z

入选依据：T1 watchlist。

> 上游摘录（未审读）：docs: move Mattt Zmuda to Swift SDK emeritus (#3651) \_Requested by \*\*David Soria Parra\*\* · \[Slack thread\](https://ant-mcp-oss.slack.com/archives/C0BDGKP4PC6/p1797247677987079)\_ \*\*Before:\*\* 'MAINTAINERS.md' listed Mattt Zmuda (GitHub handle 'mattt') as a current Swift SDK maintainer, with his first name spelled "Matt". \*\*After:\*\* He is listed under a new "Swift SDK Emeritus" subsection directly below the Swift SDK mai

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
