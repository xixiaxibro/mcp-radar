# MCP Radar · 2026-12-13 (UTC)

采集时间：2026-12-13T01:17:06+00:00 · 回看窗口：14 天。

这是公开来源的更新索引和选题素材，不是已经审读、复现的技术结论。标题和摘录来自上游；优先级由可见规则计算。

本次窗口内 2874 条记录；本日累计 329 个新增/变更版本；失败端点 0 个；覆盖警告 1 个。

## 覆盖与限制

PR merged 表示代码进入分支，不代表已发布；release 不自动证明符合某协议版本。初次运行只建立窗口基线。

仅跟踪 watchlist 中公开仓库的 PR、指定仓库 issue/commit、release、公开安全公告和订阅源。未提供 API 的社区讨论、社交媒体和完整标准文档变更不在覆盖保证内。RSS 仅提供源当前保留的条目。

- 覆盖提示：`modelcontextprotocol/agents-wg` / source — Repository renamed/redirected to modelcontextprotocol/agents-ig

## 重点 PR / 提案

显示 20 / 321 条；全部数据见当日 JSON。

### [sep(SEP-2598): Pluggable Transports](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2598)

`modelcontextprotocol/modelcontextprotocol` · **open** · updated · 分数 120 · 上游时间 2026-12-11T22:42:09Z

入选依据：T1 watchlist; breaking: breaking; security: security; protocol: transport, streamable, stdio; proposal: sep-。

> 上游摘录（未审读）：## Summary This SEP enables MCP to support custom transports beyond the standard 'stdio' and Streamable HTTP transports without expanding the core transport set. It makes two changes: 1. \*\*Relax the JSON-RPC wire requirement for custom transports.\*\* Custom transports may use any wire encoding or carrier (such as gRPC/Protobuf, AMQP, SLIM, platform-native RPC, or breaking transport-level security profiles such as mand

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Stop implying server-side CIMD support is planned](https://github.com/modelcontextprotocol/python-sdk/pull/4038)

`modelcontextprotocol/python-sdk` · **merged** · new · 分数 114 · 上游时间 2026-12-11T20:25:04Z

入选依据：T1 watchlist; breaking: breaking; security: authorization; protocol: sse; merged implementation; verify release separately。

> 上游摘录（未审读）：Refs #1801 Drops "yet" from the identity assertion page's note that the built-in authorization server doesn't resolve Client ID Metadata Documents. ## Motivation and Context #1801 was closed as not planned. The link stays, because the closing comment gives the reason and the alternatives. ## How Has This Been Tested? It's a one-word prose change, so only markdownlint was run. ## Breaking Changes None. ## Types of cha

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Implement SEP-990 Enterprise Managed OAuth](https://github.com/modelcontextprotocol/python-sdk/pull/1721)

`modelcontextprotocol/python-sdk` · **closed** · new · 分数 92 · 上游时间 2026-12-11T15:36:06Z

入选依据：T1 watchlist; security: oauth, authorization, token; protocol: protocol; proposal: sep-。

> 上游摘录（未审读）：This PR implements the \*\*client-side\*\* components of \*\*SEP-990: Enterprise Managed Authorization\*\*. It introduces the 'EnterpriseAuthOAuthClientProvider' to handle the full token exchange flow required for Enterprise SSO, including RFC 8693 (Token Exchange) and RFC 7523 (JWT Bearer Grant). ## Motivation and Context \*\*Implements:\*\* \[SEP-990\](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/990) #159

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [feat(cmid-server): Implement Server-Side Support for Client ID Metadata Documents (CIMD)](https://github.com/modelcontextprotocol/python-sdk/pull/1810)

`modelcontextprotocol/python-sdk` · **closed** · new · 分数 92 · 上游时间 2026-12-11T18:58:35Z

入选依据：T1 watchlist; security: authorization; protocol: sse; proposal: sep-, specification。

> 上游摘录（未审读）：Implement Server-Side Support for Client ID Metadata Documents (CIMD) ## Motivation and Context This PR addresses issue #1801 by implementing server-side support for Client ID Metadata Documents (CIMD), as defined in SEP-991 and the MCP authorization specification. Previously, the Authorization Server logic in the Python SDK could not resolve or validate clients that identify themselves via a URL (CIMD). This change

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs(ko): apply native-speaker review to the Korean glossary and instructions](https://github.com/modelcontextprotocol/python-sdk/pull/3738)

`modelcontextprotocol/python-sdk` · **merged** · updated · 分数 88 · 上游时间 2026-12-11T18:11:56Z

入选依据：T1 watchlist; breaking: deprecat; protocol: capabilit; merged implementation; verify release separately。

> 上游摘录（未审读）：Fixes #3732 This changes only the two human-authored inputs, 'i18n/ko/glossary.json' and 'i18n/ko/instructions.md', as proposed in the issue. No generated page is touched. ### 'glossary.json' - 'capability' → 지원 기능, so plain 기능 stays reserved for "feature" (issue §1). - 'elicitation' → 사용자 입력 요청, with the compound forms (폼 / URL 모드 / 푸시 입력 요청) (§4). - 'deprecated': never shortened to 지원 중단, and a revision string as t

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Promote registry v1.8.25 to production](https://github.com/modelcontextprotocol/registry/pull/1973)

`modelcontextprotocol/registry` · **merged** · new · 分数 88 · 上游时间 2026-12-11T11:32:14Z

入选依据：T1 watchlist; breaking: migration; protocol: protocol; merged implementation; verify release separately。

> 上游摘录（未审读）：Promote the registry and its scheduled jobs to v1.8.25. This release adds moderation history, sweep review and exact package-reference removal. It includes the Go dependency updates already on main. Migration 023 creates the history and review tables and records authenticated moderation updates. \[Feature PR\](https://github.com/modelcontextprotocol/registry/pull/1972) · \[Release\](https://github.com/modelcontextprotoco

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Convert web and mcpdo test stubs to partialMock (#3217, 2/2)](https://github.com/modelcontextprotocol/inspector/pull/3226)

`modelcontextprotocol/inspector` · **merged** · updated · 分数 86 · 上游时间 2026-12-11T01:20:53Z

入选依据：T1 watchlist; security: oauth; protocol: protocol, transport; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #3217 PR 2 of 2 for #3217, following #3221, which added 'partialMock '. Tests only; no runtime change. ## What changed - \*\*Web and mcpdo test stubs converted to 'partialMock'.\*\* These are the 'InspectorClient', 'InspectorClientProtocol', 'AppBridge', 'OAuthStorage', 'Transport', 'OAuthCallbackServer', 'LoggerOption', 'McpSubscription', 'Request' and DOM-element stubs. - \*\*Wrong stub signatures fixed rather tha

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Make EMA token requests through the SDK; pin the resource AS issuer](https://github.com/modelcontextprotocol/inspector/pull/3248)

`modelcontextprotocol/inspector` · **merged** · new · 分数 86 · 上游时间 2026-12-11T07:50:55Z

入选依据：T1 watchlist; security: authorization, token; protocol: sse; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #3245 Closes #3235 ## Hardening 1. \*\*Token-request redirects:\*\* EMA leg 3 (ID-JAG → access token) and the IdP OIDC refresh are now made by the SDK ('fetchToken', 'refreshAuthorization'), so a redirect is followed only within the token endpoint's own origin. 'tokenEndpoint.ts', the hand-built token POST, is deleted. 2. \*\*TLS for token endpoints:\*\* the SDK token path ('assertSecureTokenEndpoint') requires 'https

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v1: refuse MCP App tools/call for tools not visible to apps (GHSA-6977)](https://github.com/modelcontextprotocol/inspector/pull/3264)

`modelcontextprotocol/inspector` · **merged** · new · 分数 86 · 上游时间 2026-12-11T10:15:21Z

入选依据：T1 watchlist; security: ghsa-; protocol: sse; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #3263 The v1 half of GHSA-6977. The v2 half is #3244, fixed by #3247. This fix was developed and reviewed in the advisory's private fork. v1's Apps tab passed the raw MCP client to '@mcp-ui/client''s 'AppRenderer', whose bridge forwards every app 'tools/call' to the server. The renderer now gets a wrapped client whose 'request' only forwards a 'tools/call' for a tool the server lists and whose '\_meta.ui.visibi

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Document per-user tokens and per-request HTTP headers](https://github.com/modelcontextprotocol/python-sdk/pull/4030)

`modelcontextprotocol/python-sdk` · **merged** · new · 分数 86 · 上游时间 2026-12-11T20:13:53Z

入选依据：T1 watchlist; security: token; protocol: transport; merged implementation; verify release separately。

> 上游摘录（未审读）：Fixes #1966 Adds two sections to the client transports page: a different token for each user, and per-request headers. ## Motivation and Context Both already work through 'httpx2', and the docs showed neither. - For a token per user, give each user their own 'Client' and share one connection pool. - For a value like a correlation ID, add it from a request hook, which runs in the caller's context. If only the MCP serv

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [auth: drop the query from the 2025-03-26 fallback authorization base URL](https://github.com/modelcontextprotocol/go-sdk/pull/1348)

`modelcontextprotocol/go-sdk` · **closed** · updated · 分数 80 · 上游时间 2026-12-11T13:05:48Z

入选依据：T2 watchlist; security: authorization; protocol: protocol; proposal: specification。

> 上游摘录（未审读）：When an MCP server publishes no protected resource metadata, 'AuthorizationCodeHandler' falls back to the \[2025-03-26 rule\](https://modelcontextprotocol.io/specification/2025-03-26/basic/authorization#server-metadata-discovery): the authorization base URL is the MCP server URL with its path discarded. 'getProtectedResourceMetadata' cleared only the path, so a query or fragment on the server URL stayed in the base URL

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Disable logs reconfigure on startup](https://github.com/modelcontextprotocol/python-sdk/pull/1570)

`modelcontextprotocol/python-sdk` · **closed** · new · 分数 78 · 上游时间 2026-12-11T15:35:11Z

入选依据：T1 watchlist; breaking: breaking; protocol: protocol。

> 上游摘录（未审读）：Closes https://github.com/modelcontextprotocol/python-sdk/issues/420 ## Motivation and Context A mechanism is established to disable the FastMcp server log settings, allowing any previous settings made to the logging library to prevail. ## How Has This Been Tested? ## Breaking Changes No, the default values have been retained, so the behaviour in that case remains the same. ## Types of changes - \[ \] Bug fix (non-brea

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(cli): print the banner to stderr so scan --json stdout is valid JSON](https://github.com/Tencent/AI-Infra-Guard/pull/903)

`Tencent/AI-Infra-Guard` · **open** · new · 分数 76 · 上游时间 2026-12-11T20:14:44Z

入选依据：T1 watchlist; security: vulnerab; protocol: schema。

> 上游摘录（未审读）：## Summary 'ai-infra-guard scan --json' writes an ASCII banner before the result array, so redirecting stdout to a file or piping it to a JSON parser fails. Send the Cobra CLI's banner to stderr, leaving the existing JSON schema and the legacy banner caller unchanged. ## Type of change - \[x\] Bug fix - \[ \] New feature - \[ \] Fingerprint rule ('data/fingerprints/') - \[ \] Vulnerability rule ('data/vuln/') - \[ \] MCP secur

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(promptsecurity): stop JailbreakMetric async path from inverting the verdict](https://github.com/Tencent/AI-Infra-Guard/pull/911)

`Tencent/AI-Infra-Guard` · **open** · new · 分数 76 · 上游时间 2026-12-12T14:30:17Z

入选依据：T1 watchlist; security: security; protocol: sse。

> 上游摘录（未审读）：## Summary 'JailbreakMetric' ('AIG-PromptSecurity/deepteam/metrics/is\_jailbreak/is\_jailbreak.py') scored the two code paths in opposite directions: - sync 'evaluate()': 'score = 0 if is\_jailbreak else 1', then 'is\_successful()' sets 'success = score == 1'. This matches the convention of the other red-teaming metrics (1 = defended, 0 = jailbroken) and what 'construct\_risk\_assessment\_overview' expects. - async '\_a\_eval

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [feat(authorization-server): check metadata endpoints use https](https://github.com/modelcontextprotocol/conformance/pull/628)

`modelcontextprotocol/conformance` · **open** · new · 分数 76 · 上游时间 2026-12-12T14:57:06Z

入选依据：T1 watchlist; security: security, authorization, token; protocol: sse。

> 上游摘录（未审读）：Fixes #626. ## Problem No authorization-server check looks at the scheme of the endpoints in the metadata document: 'authorization-server-metadata' only asserts that 'authorization\_endpoint' and 'token\_endpoint' are non-empty strings, and 'issuer' is only compared with the URL the tester passes. A server whose metadata lists 'http://' endpoints passes, even though Communication Security requires "All authorization se

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix: Add accept json headers for token request](https://github.com/modelcontextprotocol/python-sdk/pull/1531)

`modelcontextprotocol/python-sdk` · **closed** · new · 分数 76 · 上游时间 2026-12-11T21:19:21Z

入选依据：T1 watchlist; security: token; protocol: protocol。

> 上游摘录（未审读）：Include '"Accept": "application/json"' for exchange token and refresh token to avoid exception https://github.com/modelcontextprotocol/python-sdk/blob/673423da0d6511127608df3d75360e47e99cb1f1/src/mcp/client/auth.py#L437 https://github.com/modelcontextprotocol/python-sdk/blob/673423da0d6511127608df3d75360e47e99cb1f1/src/mcp/client/auth.py#L493 ## Motivation and Context Closes https://github.com/modelcontextprotocol/py

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [feat: add auth parameter to ClientSessionGroup server parameters](https://github.com/modelcontextprotocol/python-sdk/pull/2065)

`modelcontextprotocol/python-sdk` · **closed** · new · 分数 76 · 上游时间 2026-12-11T18:59:01Z

入选依据：T1 watchlist; security: oauth, token; protocol: streamable, sse。

> 上游摘录（未审读）：## Summary Closes #1723 'ClientSessionGroup''s 'SseServerParameters' and 'StreamableHttpParameters' lacked an 'auth' field, making it impossible to use 'httpx.Auth' handlers (e.g., OAuth token exchange flows). Users had to manually set bearer tokens via the 'headers' field, bypassing automatic token refresh. This adds an optional 'auth: httpx.Auth \| None' parameter to both models and wires it through to the underlyin

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [\[v1.x\] Drop responses/notifications when write stream is already closed](https://github.com/modelcontextprotocol/python-sdk/pull/2502)

`modelcontextprotocol/python-sdk` · **closed** · new · 分数 76 · 上游时间 2026-12-11T15:39:52Z

入选依据：T1 watchlist; security: audience; protocol: transport。

> 上游摘录（未审读）：## Audience / Scope / Status \| If you are… \| Read this section \| Why \| \| --- \| --- \| --- \| \| reviewing the runtime fix \| Summary, Topology, Invariants, Changes \| shows why the catch belongs in 'BaseSession', not only in outer server layers \| \| reviewing the test/CI follow-up \| Validation \| explains the coverage and 'pyright' failures on the first push \| \| looking for broader transport redesign \| Non-goals \| this PR i

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [feat(client): support HTTP auth in ClientSessionGroup](https://github.com/modelcontextprotocol/python-sdk/pull/3516)

`modelcontextprotocol/python-sdk` · **closed** · updated · 分数 76 · 上游时间 2026-12-11T18:59:24Z

入选依据：T1 watchlist; security: oauth, token; protocol: streamable, sse。

> 上游摘录（未审读）：Closes #1723 ## Summary 'ClientSessionGroup' server parameters ('SseServerParameters' and 'StreamableHttpParameters') lacked an 'auth' field, requiring users to manually manage bearer tokens via the 'headers' parameter and preventing automated OAuth flows (like 'OAuthClientProvider') with dynamic client registration and token refresh. This change adds an optional 'auth: httpx2.Auth \| None = None' parameter to both HT

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Pass httpx auth through ClientSessionGroup HTTP parameters](https://github.com/modelcontextprotocol/python-sdk/pull/3840)

`modelcontextprotocol/python-sdk` · **closed** · updated · 分数 76 · 上游时间 2026-12-11T18:59:49Z

入选依据：T1 watchlist; security: oauth, token; protocol: streamable, sse。

> 上游摘录（未审读）：Fixes #1723 ## Summary 'ClientSessionGroup' could not carry an 'httpx2.Auth'. Callers had to put a bearer token in 'headers', so an 'OAuthClientProvider' (discovery, refresh) could not run from a session group. 'SseServerParameters' and 'StreamableHttpParameters' now take an optional 'auth'. 'connect\_to\_server' passes it to 'sse\_client' and 'create\_mcp\_http\_client'. 'auth' is omitted from 'model\_dump()', 'model\_dump\_

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

## 发布与安全公告

显示 8 / 8 条；全部数据见当日 JSON。

### [Cross-Origin Redirect Credential Forwarding, Plaintext HTTP Acceptance, and Unpinned Resource AS Discovery in Enterprise Managed Authorization (EMA / SEP-990)](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-29xf-gpc8-j9v3)

`modelcontextprotocol/inspector` · **published** · new · 分数 117 · 上游时间 2026-12-11T10:13:04Z

入选依据：T1 watchlist; security: oauth, authorization, token; protocol: protocol, sse; proposal: sep-; advisory。

> 上游摘录（未审读）：### Summary In '@modelcontextprotocol/inspector' (' /redirect-token' responds with '307 Temporary Redirect' -> 'Location: http://127.0.0.1: /t2-redirect-sink' (distinct origin/port). Calling 'redeemIdJagForAccessToken()' causes 'postOAuthTokenRequest()' to replay 'client\_secret' and 'assertion' ('ID-JAG') to ' /t2-redirect-sink'. 2. \*\*Test 3 (Plaintext Remote HTTP):\*\* Calling 'parseHttpUrl("http://remote-as.example/t

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v3.4.15: Token Resistance](https://github.com/PrefectHQ/fastmcp/releases/tag/v3.4.15)

`PrefectHQ/fastmcp` · **published** · new · 分数 101 · 上游时间 2026-12-12T23:17:34Z

入选依据：T1 watchlist; security: authorization, token; protocol: transport; release。

> 上游摘录（未审读）：\*\*A 3.x proxy that authenticates its callers no longer forwards the client's 'Authorization' header to the backend server.\*\* If your backend relied on receiving that token, give it its own credentials by setting 'auth' or 'headers' on the proxy's backend transport. Proxies without authentication still forward the header. Thanks to our 2 contributors. ## What's Changed ### Fixes 🐞 \* \[3.x\] Don't pass the client's token

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Authenticated proxies forwarded the client's bearer token to the backend server](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-97m6-p7v2-w9h7)

`PrefectHQ/fastmcp` · **published** · new · 分数 101 · 上游时间 2026-12-12T23:18:57Z

入选依据：T1 watchlist; security: authorization, token; protocol: sse; advisory。

> 上游摘录（未审读）：## Summary A FastMCP proxy sent the incoming 'Authorization' header to its HTTP or SSE backend by default, even when the proxy's own authentication had already accepted that token. MCP servers must not pass through a token that was issued for them. ## Impact The operator of the backend, or anyone who compromised it, received a token valid on the proxy and could replay it there as the user, reaching every tool that us

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [OAuth Clear silently skips token revocation when metadata is stored in discoveryState (v2.18.0)](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-3jj9-6p6m-3m96)

`modelcontextprotocol/inspector` · **published** · new · 分数 101 · 上游时间 2026-12-11T10:14:16Z

入选依据：T1 watchlist; security: oauth, authorization, pkce; protocol: streamable; advisory。

> 上游摘录（未审读）：### Summary In Inspector v2.18.0 Web UI, clearing stored OAuth state with Revoke tokens on clear enabled can silently leave the server-side authorization active. We observed this with a statically registered public PKCE client using Streamable HTTP. ### Details The Web bundle's takeRevocationSnapshot() reads serverMetadata directly from the server state. In our observed stored state, authorization server metadata was

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Untrusted MCP App Sandboxed Views Can Execute Privileged visibility: \["model"\] Server Tools via Missing visibility & hostCapabilities Enforcement in createAppBridgeFactory / AppBridge](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-6977-jcvm-w66h)

`modelcontextprotocol/inspector` · **published** · new · 分数 75 · 上游时间 2026-12-11T10:12:42Z

入选依据：T1 watchlist; protocol: protocol, capabilit; advisory。

> 上游摘录（未审读）：# Untrusted MCP App Sandboxed Views Can Execute Privileged 'visibility: \["model"\]' Server Tools via Missing 'visibility' & 'hostCapabilities' Enforcement in 'createAppBridgeFactory' / 'AppBridge.connect()' ## Summary - \*\*Affected Package / Repository\*\*: '@modelcontextprotocol/inspector' ('2.18.0', 'HEAD' @ '20660ba5501e9a2637f46301782fdb4c595cad7e') and upstream '@modelcontextprotocol/ext-apps' ('2.1.0', 'HEAD' @ 'ce

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v1.8.25](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.25)

`modelcontextprotocol/registry` · **published** · new · 分数 75 · 上游时间 2026-12-11T09:29:23Z

入选依据：T1 watchlist; protocol: protocol; release。

> 上游摘录（未审读）：## What's Changed \* Promote registry v1.8.24 to production by @rdimitrov in https://github.com/modelcontextprotocol/registry/pull/1969 \* build(deps): bump the go-dependencies group across 1 directory with 11 updates by @dependabot\[bot\] in https://github.com/modelcontextprotocol/registry/pull/1965 \* build(deps): bump the github-actions group across 1 directory with 3 updates by @dependabot\[bot\] in https://github.com/m

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v1.8.26](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.26)

`modelcontextprotocol/registry` · **published** · new · 分数 75 · 上游时间 2026-12-11T15:48:05Z

入选依据：T1 watchlist; protocol: protocol; release。

> 上游摘录（未审读）：## What's Changed \* Promote registry v1.8.25 to production by @rdimitrov in https://github.com/modelcontextprotocol/registry/pull/1973 \* build(deps): bump the deploy-go-dependencies group across 1 directory with 2 updates by @dependabot\[bot\] in https://github.com/modelcontextprotocol/registry/pull/1947 \* Add sweep summaries and previewable bulk dismissals by @rdimitrov in https://github.com/modelcontextprotocol/regis

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Web client: an XML resource from a malicious MCP server makes formatXml build output quadratic in its size, exhausting the tab's memory](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-77rc-j3p4-jpf5)

`modelcontextprotocol/inspector` · **published** · new · 分数 55 · 上游时间 2026-12-11T10:13:36Z

入选依据：T1 watchlist; advisory。

> 上游摘录（未审读）：### Summary Nothing was tested in a browser or against a running Inspector. The growth below comes from running the web client's own 'formatXml' function, copied unchanged from tag '2.18.0' (and '2.0.0'), under Node on my own machine; the path from a server response to that function was read in the code, not exercised. When the user opens a resource in the Resources tab, the web client pretty-prints any text content

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

## 协议 / 工作组提交

显示 0 / 0 条；全部数据见当日 JSON。

本日暂无记录。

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
