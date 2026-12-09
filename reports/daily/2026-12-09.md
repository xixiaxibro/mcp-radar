# MCP Radar · 2026-12-09 (UTC)

采集时间：2026-12-09T01:17:11+00:00 · 回看窗口：14 天。

这是公开来源的更新索引和选题素材，不是已经审读、复现的技术结论。标题和摘录来自上游；优先级由可见规则计算。

本次窗口内 2763 条记录；本日累计 326 个新增/变更版本；失败端点 1 个；覆盖警告 3 个。

## 覆盖与限制

PR merged 表示代码进入分支，不代表已发布；release 不自动证明符合某协议版本。初次运行只建立窗口基线。

仅跟踪 watchlist 中公开仓库的 PR、指定仓库 issue/commit、release、公开安全公告和订阅源。未提供 API 的社区讨论、社交媒体和完整标准文档变更不在覆盖保证内。RSS 仅提供源当前保留的条目。

- 采集失败：`modelcontextprotocol/ruby-sdk` / pulls — Unterminated string starting at: line 1 column 1875670 (char 1875669)
- 覆盖提示：`cloudflare/agents` / pulls — Pagination cap reached; coverage may be incomplete. Increase limits or narrow the window.
- 覆盖提示：`cloudflare/workers-sdk` / pulls — Pagination cap reached; coverage may be incomplete. Increase limits or narrow the window.
- 覆盖提示：`modelcontextprotocol/agents-wg` / source — Repository renamed/redirected to modelcontextprotocol/agents-ig

## 重点 PR / 提案

显示 20 / 303 条；全部数据见当日 JSON。

### [State the v1.x end-of-life date (2027-01-01) in SECURITY.md](https://github.com/modelcontextprotocol/inspector/pull/3158)

`modelcontextprotocol/inspector` · **merged** · new · 分数 94 · 上游时间 2026-12-08T04:31:29Z

入选依据：T1 watchlist; breaking: migration, deprecat; security: security; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #3156 Part of #3128 (step 2 of its plan), v1 side. Adds a \*\*Supported Versions\*\* section to 'v1/main''s 'SECURITY.md', which had none: v1.x is deprecated, gets security fixes only until its \*\*end of life on January 1, 2027\*\*, and gets no fixes of any kind, including security, after that date. It points users to v2 and the migration guide. The matching change to the Supported Versions table on 'v2/main' (the co

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Mark the 1.x line end of life on 2027-01-01 in SECURITY.md](https://github.com/modelcontextprotocol/inspector/pull/3159)

`modelcontextprotocol/inspector` · **merged** · new · 分数 94 · 上游时间 2026-12-08T04:44:21Z

入选依据：T1 watchlist; breaking: migration; security: security; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #3157 Part of #3128 (step 2 of its plan), v2 side. - The four 1.x rows of the \*\*Supported Versions\*\* table now read "security fixes only until end of life on January 1, 2027". - A new \*\*v1 end of life\*\* section states that from that date v1.x gets no fixes of any kind, including security, that reports against v1 alone are out of scope, and points to the v1 to v2 migration guide. This is the copy GitHub serves

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [State the 2027-01-01 end-of-life date in v1's deprecation notices](https://github.com/modelcontextprotocol/inspector/pull/3164)

`modelcontextprotocol/inspector` · **merged** · new · 分数 94 · 上游时间 2026-12-08T05:48:31Z

入选依据：T1 watchlist; breaking: deprecat; security: security; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #3161 Part of #3128 (step 1: publish the end date in the next v1 release). v1's built-in notices said "v1 receives security fixes only" with no end date. They now say v1 is deprecated and \*\*reaches end of life on 2027-01-01\*\*: security fixes only until then, no fixes of any kind after. The wording is future tense, matching the npm deprecation messages (#3160), so it stays true after the date. - 'cli/src/cli.ts

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [sep(SEP-3602): require HTTPS for protected MCP server endpoints](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3602)

`modelcontextprotocol/modelcontextprotocol` · **open** · updated · 分数 92 · 上游时间 2026-12-08T13:18:17Z

入选依据：T1 watchlist; security: oauth, authorization, token; protocol: conformance; proposal: sep-。

> 上游摘录（未审读）：Proposes HTTPS for MCP server endpoints that accept access tokens or serve Protected Resource Metadata. OAuth 2.1 Section 1.5 already requires it, but our list only names authorization server endpoints and redirect URIs. No loopback exception. Needs conformance coverage, will create separate PRs for that.

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [feat(client): add opt-in client timeouts and retry policies](https://github.com/modelcontextprotocol/swift-sdk/pull/427)

`modelcontextprotocol/swift-sdk` · **merged** · new · 分数 92 · 上游时间 2026-12-07T21:43:56Z

入选依据：T3 watchlist; breaking: breaking; security: authorization; protocol: transport, sse, timeout; merged implementation; verify release separately。

> 上游摘录（未审读）：## Summary Addresses #93: adds opt-in client timeout and retry support across 'Client.Configuration', 'RequestHandle', and structured static helpers without breaking '1.0.0' defaults or 'MCPError' enum stability. '''text Sources/MCP/ ├── Base/ │ ├── Transport.swift # 7th defaulted hook: authorizationDuration(of:since:) -> Duration? │ ├── TransportWrapper.swift # forwards authorizationDuration(of:since:) automatically

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Honor CLI auth overrides for configured HTTP transports](https://github.com/PrefectHQ/fastmcp/pull/6970)

`PrefectHQ/fastmcp` · **merged** · updated · 分数 86 · 上游时间 2026-12-08T02:13:53Z

入选依据：T1 watchlist; security: oauth, token; protocol: transport, sse; merged implementation; verify release separately。

> 上游摘录（未审读）：## Description CLI auth overrides are lost when a discovered server already has an HTTP/SSE transport: '--auth none' still sends its configured bearer auth, while omitting '--auth' replaces that bearer with default OAuth. Clear the transport's auth handler for an explicit disable, and preserve configured non-OAuth auth when no override is supplied. Configured OAuth keeps the CLI's encrypted token storage behavior. Fo

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs(community): add Content Provenance and Attribution IG charter](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3639)

`modelcontextprotocol/modelcontextprotocol` · **open** · new · 分数 82 · 上游时间 2026-12-09T00:46:51Z

入选依据：T1 watchlist; security: security; protocol: protocol; proposal: proposal; draft PR。

> 上游摘录（未审读）：## Summary Proposes a charter for a Content Provenance and Attribution Interest Group. It follows the \[charter template\](https://modelcontextprotocol.io/community/charter-template) and the problem-first wording in the Security IG and Financial Services IG charters. The group is not sponsored yet. I opened this as a draft so the proposal can be read and commented on. It stays a draft until two Core Maintainers or one

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [feat: prepare 1.0.0 public API and \_meta preservation for SEP-3371](https://github.com/modelcontextprotocol/swift-sdk/pull/428)

`modelcontextprotocol/swift-sdk` · **merged** · new · 分数 82 · 上游时间 2026-12-07T21:51:19Z

入选依据：T3 watchlist; breaking: breaking; protocol: protocol; proposal: sep-, extension; merged implementation; verify release separately。

> 上游摘录（未审读）：## Summary Pre-1.0 public API and '\_meta' preservation changes required so that \[SEP-3371 (Consistent SDK Extension Points)\](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3371) ('#399') can ship additively in '1.1.0' without violating 'VERSIONING.md' or triggering 'swift package diagnose-api-breaking-changes'. '''diff Sources/MCP/ ├── Client/ │ ├── Client.swift -│ │ public nonisolated let capabili

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs: add primitive versioning problem statement](https://github.com/modelcontextprotocol/transports-wg/pull/74)

`modelcontextprotocol/transports-wg` · **open** · updated · 分数 78 · 上游时间 2026-12-07T21:53:14Z

入选依据：T1 watchlist; breaking: compatib; protocol: pagination。

> 上游摘录（未审读）：Clients can prepare calls from definitions that change before execution, and refreshing can return another incompatible catalog during a rollout. This problem statement covers tool, prompt, resource-template, and skill-content changes, along with paused calls, gateways, pagination, and requests that omit definition references. It records the required behavior and leaves tag scope, adoption, and enforcement open. The

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Add regression tests for refresh-token reuse revocation and limiter pruning](https://github.com/PrefectHQ/fastmcp/pull/7134)

`PrefectHQ/fastmcp` · **closed** · new · 分数 76 · 上游时间 2026-12-08T11:18:42Z

入选依据：T1 watchlist; security: token; protocol: sse。

> 上游摘录（未审读）：Two behaviours landed without test cover, and each can be broken by a one-line change while the suite stays green: reusing a rotated refresh token after the grace period should also revoke the upstream refresh token (#6706), and a client with two overlapping requests should have its limiter freed once both end (#6247). This adds a test for each — the first asserts '\_revoke\_upstream' is awaited with the stored upstrea

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [mcp: mark legacy 2024-11-05 HTTP+SSE transport as deprecated](https://github.com/modelcontextprotocol/go-sdk/pull/1576)

`modelcontextprotocol/go-sdk` · **merged** · new · 分数 76 · 上游时间 2026-12-08T12:57:35Z

入选依据：T2 watchlist; breaking: deprecat, backward, compatib; protocol: protocol, transport, streamable; merged implementation; verify release separately。

> 上游摘录（未审读）：The 2024-11-05 HTTP+SSE transport was superseded by Streamable HTTP in protocol version 2025-03-26 and removed in 2026-07-28, and is retained only for backwards compatibility with older peers.

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs(auth): state HTTPS and TLS requirements for MCP servers](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3636)

`modelcontextprotocol/modelcontextprotocol` · **open** · new · 分数 76 · 上游时间 2026-12-08T18:04:54Z

入选依据：T1 watchlist; security: security, authorization; protocol: transport。

> 上游摘录（未审读）：## Summary Clarifying (\*not\* strengthening... yet) the transport security requirements for MCP. The Security Considerations and Authorization > Standards pages already link out to specs that MCP builds upon, but they do not plainly say up front what those specs transitively require for MCP's TLS compliance. This PR, in both '2026-07-28' and 'draft': - Adds the MCP server, including its Protected Resource Metadata end

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(client): keep the resumption token when a resumed stream ends before any event with an id](https://github.com/modelcontextprotocol/typescript-sdk/pull/3245)

`modelcontextprotocol/typescript-sdk` · **open** · updated · 分数 76 · 上游时间 2026-12-08T18:46:04Z

入选依据：T1 watchlist; security: token; protocol: sse, timeout。

> 上游摘录（未审读）：Fixes #2499. ## Problem '\_handleSseStream()' tracks the newest SSE event id in a local that starts at 'undefined', and both reconnect paths hand it back as 'resumptionToken'. A stream opened with a resumption token that disconnects before any id-bearing event arrives (load-balancer idle timeout, server restart) therefore schedules its reconnect with no 'Last-Event-ID'. The server treats that GET as a brand-new standa

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(handler): keep RequestContext meta on extract](https://github.com/modelcontextprotocol/rust-sdk/pull/1583)

`modelcontextprotocol/rust-sdk` · **merged** · updated · 分数 74 · 上游时间 2026-12-08T18:33:39Z

入选依据：T2 watchlist; security: token; protocol: capabilit; merged implementation; verify release separately。

> 上游摘录（未审读）：Fixes #1580 A tool or prompt handler that takes 'RequestMetaObject' before 'RequestContext' sees empty 'ctx.meta': no progress token, and no client info or capabilities on sessionless requests. ## Motivation and Context The 'RequestMetaObject' extractor 'mem::swap's the meta out of the 'RequestContext', so every extractor that runs after it reads a default meta. The fix clones it, as the other 'RequestContext'-derive

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(transport): make one-role transport features enable their role](https://github.com/modelcontextprotocol/rust-sdk/pull/1600)

`modelcontextprotocol/rust-sdk` · **merged** · new · 分数 74 · 上游时间 2026-12-09T00:54:26Z

入选依据：T2 watchlist; security: oauth; protocol: transport, streamable; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #1567 ## Motivation and Context The client transports use client-only types, while the HTTP server transport uses server-only types, but none of these features enabled their respective roles. For example, the dependency line in the OAuth guide, 'features = \["auth", "transport-streamable-http-client-reqwest"\]', failed with an unresolved import in 'rmcp' because the default features enable 'server' but not 'clie

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [examples: add think-tool-search, which changes a Think agent's tools per turn without breaking the prompt cache](https://github.com/cloudflare/agents/pull/4011)

`cloudflare/agents` · **merged** · new · 分数 68 · 上游时间 2026-12-07T16:25:06Z

入选依据：T1 watchlist; breaking: breaking; merged implementation; verify release separately。

> 上游摘录（未审读）：When the tools a user may use change between turns (they connect an app, their role changes), the obvious move is to change the tools sent to the model. But tool definitions come first in the cached prompt prefix, so every such turn pays full price for the whole conversation again (see #4000). This example keeps the model's tool list fixed at 'search\_tools' and 'call\_tool', and lets 'beforeTurn' decide which of 30 ap

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Document the v1 end-of-life date in the release skill, migration guide and issue forms](https://github.com/modelcontextprotocol/inspector/pull/3165)

`modelcontextprotocol/inspector` · **merged** · new · 分数 68 · 上游时间 2026-12-08T05:56:16Z

入选依据：T1 watchlist; breaking: migration, deprecat; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #3162 Part of #3128. These are 'v2/main' changes needed now that the v1 end of life (2027-01-01) is set. - \*\*'.claude/skills/release/SKILL.md', step v1-6.\*\* It hardcoded the old npm deprecation message, and every 1.x version stopped carrying that message after #3160. A v1 release following the skill would have put the old text on the newest version. All five copies now carry the current message. The exact-vers

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix: proxy answers ping when the backend negotiated 2026-07-28](https://github.com/PrefectHQ/fastmcp/pull/7141)

`PrefectHQ/fastmcp` · **open** · new · 分数 66 · 上游时间 2026-12-08T17:55:41Z

入选依据：T1 watchlist; protocol: negotiat; proposal: sep-。

> 上游摘录（未审读）：Closes #7082 ## Problem 'FastMCPProxy' installs a 'ping' handler that answers the front client by forwarding a 'ping' to the backend. The 2026-07-28 revision removed the 'ping' request (SEP-2575), so once the backend negotiates the modern era the forwarded 'ping' comes back as '-32601 Method not found', and a front client that pings the proxy gets an error even though the backend is perfectly healthy. ## Fix In the p

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(mcp): include firstRelease and lastRelease in get\_issue\_details](https://github.com/getsentry/toolkit/pull/2906)

`getsentry/toolkit` · **open** · updated · 分数 66 · 上游时间 2026-12-07T11:33:46Z

入选依据：T2 watchlist; breaking: compatib; protocol: schema。

> 上游摘录（未审读）：'get\_issue\_details' dropped 'firstRelease' and 'lastRelease' from Sentry's issue details response. That endpoint includes both unless 'collapse=release' is set. A release that no longer exists is only '{ version }'. The tool now returns those as nullable version strings, beside 'firstSeen' and 'lastSeen' in the compatibility JSON. Ids, projects, and other release fields stay off the payload. 'IssueSchema' accepts the

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs: extension matrix is missing mcp-use's Events support](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/3638)

`modelcontextprotocol/modelcontextprotocol` · **open** · new · 分数 66 · 上游时间 2026-12-08T19:06:06Z

入选依据：T1 watchlist; protocol: protocol; proposal: extension。

> 上游摘录（未审读）：### What's broken? The documentation is wrong or misleading ### Where in the spec or docs? https://modelcontextprotocol.io/extensions/client-matrix#frameworks-and-sdks ### What should happen? The mcp-use row in "Frameworks and SDKs" should show Events support for the poll and webhook delivery modes: '\[Poll, webhook\](https://docs.mcp-use.com/typescript/server/events)' The mcp-use TypeScript client implements 'io.model

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

## 发布与安全公告

显示 15 / 22 条；全部数据见当日 JSON。

### [cli@4.0.0](https://github.com/getsentry/toolkit/releases/tag/cli%404.0.0)

`getsentry/toolkit` · **published** · updated · 分数 117 · 上游时间 2026-12-08T17:17:23Z

入选依据：T2 watchlist; breaking: breaking; security: security; protocol: transport; release。

> 上游摘录（未审读）：The release tightens CLI security and targeting, changes authentication and upload workflows, expands documentation, and updates transport and upgrade behavior. ### Breaking Changes 🛠 The 'getsentry/sentry-cli' Docker image is now v4, including its 'latest' tag. It is built on distroless instead of Alpine, so it has no shell, and its binary moved from '/bin/sentry-cli' to '/usr/local/bin/sentry'. CI jobs that run a s

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v0.78.0](https://github.com/stacklok/toolhive/releases/tag/v0.78.0)

`stacklok/toolhive` · **published** · new · 分数 117 · 上游时间 2026-12-08T17:38:05Z

入选依据：T2 watchlist; breaking: breaking; security: authorization; protocol: schema; release。

> 上游摘录（未审读）：This release tightens how ToolHive handles network-isolated workloads, remote server authentication, authorization of numeric arguments, and Virtual MCP (vMCP) composite tools, schemas and code mode. Several inputs that were accepted before are now refused, and some setups need a configuration change or a restart. Read the section below before upgrading. ## ⚠️ Breaking and behaviour changes ### Network-isolated workl

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [@modelcontextprotocol/client@2.5.0](https://github.com/modelcontextprotocol/typescript-sdk/releases/tag/%40modelcontextprotocol/client%402.5.0)

`modelcontextprotocol/typescript-sdk` · **published** · new · 分数 101 · 上游时间 2026-12-08T15:38:56Z

入选依据：T1 watchlist; security: oauth; protocol: protocol; release。

> 上游摘录（未审读）：### Minor Changes - \[#2370\](https://github.com/modelcontextprotocol/typescript-sdk/pull/2370) \['2ada652'\](https://github.com/modelcontextprotocol/typescript-sdk/commit/2ada652d0faf540f312faf8d85060c52ff76651d) Thanks \[@mattzcarey\](https://github.com/mattzcarey)! - Add a 'logger' option to 'Client', 'McpServer', 'createMcpHandler' and the built-in OAuth providers such as 'ClientCredentialsProvider', and an optional 's

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [@modelcontextprotocol/server@2.5.0](https://github.com/modelcontextprotocol/typescript-sdk/releases/tag/%40modelcontextprotocol/server%402.5.0)

`modelcontextprotocol/typescript-sdk` · **published** · new · 分数 101 · 上游时间 2026-12-08T15:38:47Z

入选依据：T1 watchlist; security: oauth; protocol: protocol; release。

> 上游摘录（未审读）：### Minor Changes - \[#2370\](https://github.com/modelcontextprotocol/typescript-sdk/pull/2370) \['2ada652'\](https://github.com/modelcontextprotocol/typescript-sdk/commit/2ada652d0faf540f312faf8d85060c52ff76651d) Thanks \[@mattzcarey\](https://github.com/mattzcarey)! - Add a 'logger' option to 'Client', 'McpServer', 'createMcpHandler' and the built-in OAuth providers such as 'ClientCredentialsProvider', and an optional 's

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [HTTP client transports and OAuth requests followed cross-origin redirects, forwarding headers and request bodies](https://github.com/modelcontextprotocol/go-sdk/security/advisories/GHSA-gmc3-mcxv-gqgv)

`modelcontextprotocol/go-sdk` · **published** · new · 分数 89 · 上游时间 2026-12-08T14:42:23Z

入选依据：T2 watchlist; security: oauth, authorization; protocol: protocol, transport; advisory。

> 上游摘录（未审读）：### Summary In github.com/modelcontextprotocol/go-sdk (v1.8.0 and earlier), the HTTP client transports and OAuth client flows use Go's default net/http redirect policy whenever the caller does not configure a custom CheckRedirect on the http.Client. Because net/http follows redirects to arbitrary origins by default, a server or authorization endpoint that responds with an HTTP redirect causes the client to forward MC

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v0.10.6](https://github.com/cloudflare/workers-oauth-provider/releases/tag/v0.10.6)

`cloudflare/workers-oauth-provider` · **published** · new · 分数 81 · 上游时间 2026-12-08T15:08:13Z

入选依据：T1 watchlist; security: oauth; release。

> 上游摘录（未审读）：### Patch Changes - \[#439\](https://github.com/cloudflare/workers-oauth-provider/pull/439) \['7b1fb02'\](https://github.com/cloudflare/workers-oauth-provider/commit/7b1fb0234e761967508b8b9392449f8b96e34d14) Thanks \[@sam-huckaby\](https://github.com/sam-huckaby)! - Harden Client ID Metadata Document handling. Client metadata documents are now fetched without following HTTP redirects, and a client ID URL that redirects is

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v1.4.1](https://github.com/cloudflare/workers-oauth-provider/releases/tag/v1.4.1)

`cloudflare/workers-oauth-provider` · **published** · new · 分数 81 · 上游时间 2026-12-08T15:17:09Z

入选依据：T1 watchlist; security: oauth; release。

> 上游摘录（未审读）：### Patch Changes - \[#438\](https://github.com/cloudflare/workers-oauth-provider/pull/438) \['64c5e8d'\](https://github.com/cloudflare/workers-oauth-provider/commit/64c5e8dafe811e0dd5f05f712a57c93b9ef6c09f) Thanks \[@sam-huckaby\](https://github.com/sam-huckaby)! - Harden Client ID Metadata Document handling. Client metadata documents and a 'private\_key\_jwt' client's 'jwks\_uri' are now fetched without following HTTP redir

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [@modelcontextprotocol/codemod@2.5.0](https://github.com/modelcontextprotocol/typescript-sdk/releases/tag/%40modelcontextprotocol/codemod%402.5.0)

`modelcontextprotocol/typescript-sdk` · **published** · new · 分数 75 · 上游时间 2026-12-08T15:38:50Z

入选依据：T1 watchlist; protocol: protocol; release。

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [@modelcontextprotocol/core@2.5.0](https://github.com/modelcontextprotocol/typescript-sdk/releases/tag/%40modelcontextprotocol/core%402.5.0)

`modelcontextprotocol/typescript-sdk` · **published** · new · 分数 75 · 上游时间 2026-12-08T15:38:53Z

入选依据：T1 watchlist; protocol: protocol; release。

> 上游摘录（未审读）：### Patch Changes - \[#3254\](https://github.com/modelcontextprotocol/typescript-sdk/pull/3254) \['bb3111f'\](https://github.com/modelcontextprotocol/typescript-sdk/commit/bb3111ff469c167e4ca1c770e9699714ce2dd6c1) Thanks \[@ochafik\](https://github.com/ochafik)! - The package manifests now declare 'sideEffects', so bundlers can leave out the modules an app does not use. The Cloudflare Workers shim is listed as having side

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [@modelcontextprotocol/server-legacy@2.5.0](https://github.com/modelcontextprotocol/typescript-sdk/releases/tag/%40modelcontextprotocol/server-legacy%402.5.0)

`modelcontextprotocol/typescript-sdk` · **published** · new · 分数 75 · 上游时间 2026-12-08T15:38:59Z

入选依据：T1 watchlist; protocol: protocol; release。

> 上游摘录（未审读）：### Patch Changes - Updated dependencies \[\['bb3111f'\](https://github.com/modelcontextprotocol/typescript-sdk/commit/bb3111ff469c167e4ca1c770e9699714ce2dd6c1)\]: - @modelcontextprotocol/core@2.5.0

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [2.5.0](https://github.com/modelcontextprotocol/typescript-sdk/releases/tag/v2.5.0)

`modelcontextprotocol/typescript-sdk` · **published** · new · 分数 75 · 上游时间 2026-12-08T15:44:59Z

入选依据：T1 watchlist; protocol: protocol; release。

> 上游摘录（未审读）：\| Package \| Version \| \|---\|---\| \| '@modelcontextprotocol/client' \| 2.5.0 \| \| '@modelcontextprotocol/server' \| 2.5.0 \| \| '@modelcontextprotocol/core' \| 2.5.0 \| \| '@modelcontextprotocol/server-legacy' \| 2.5.0 \| \| '@modelcontextprotocol/codemod' \| 2.5.0 \| \| '@modelcontextprotocol/node', 'express', 'hono', 'fastify' \| unchanged \| ## Upgrade notes - \*\*'@opentelemetry/api' ('~1.9.0') is a new dependency\*\* of the client and

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Authorization view differs from execution view for integers above 2^53 in the HTTP PDP authorizer path](https://github.com/stacklok/toolhive/security/advisories/GHSA-2w8r-47vp-qpqc)

`stacklok/toolhive` · **published** · new · 分数 69 · 上游时间 2026-12-08T17:25:34Z

入选依据：T2 watchlist; security: authorization; advisory。

> 上游摘录（未审读）：### Summary ## Summary ToolHive's MCP parsing middleware decodes 'tools/call' parameters with Go's 'encoding/json' into 'interface{}' values without 'UseNumber', so every JSON number becomes a 'float64'. The HTTP authorizer ('httpv1') marshals those float64 arguments to the external policy decision point (PDP). The middleware then restores the original request body, and the backend MCP server re-parses the raw bytes.

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Static OAuth client secret is sent to a token endpoint the remote server chooses](https://github.com/stacklok/toolhive/security/advisories/GHSA-r8r8-2857-6wcq)

`stacklok/toolhive` · **published** · new · 分数 69 · 上游时间 2026-12-08T17:25:37Z

入选依据：T2 watchlist; security: oauth, authorization, pkce; advisory。

> 上游摘录（未审读）：### Summary When the operator sets a client ID and secret but no issuer, ToolHive takes the authorization and token endpoints from discovery. The remote MCP server controls discovery through its 'WWW-Authenticate' header and resource metadata. 'buildOAuthFlowConfig' attaches the operator's secret unconditionally, and 'handleCallback' posts the secret, authorization code and PKCE 'code\_verifier' to the discovered toke

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Remote server's DNS records disable the private-IP guard](https://github.com/stacklok/toolhive/security/advisories/GHSA-vp25-q49w-jjfq)

`stacklok/toolhive` · **published** · new · 分数 69 · 上游时间 2026-12-08T17:25:36Z

入选依据：T2 watchlist; security: authorization; advisory。

> 上游摘录（未审读）：### Summary 'TargetIsPrivate' resolves the configured remote host and returns true if any one resolved address is private. The owner of that host controls those DNS answers. Callers use a true result to remove the private-IP dial guard from fetches of 'resource\_metadata', the realm issuer, 'authorization\_servers' and DCR registration. The same server supplies those URLs, and secret renewal uses the same check. ### De

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Backend elicitation schema with a $ref cycle crashes vMCP](https://github.com/stacklok/toolhive/security/advisories/GHSA-27mw-6f83-6mh2)

`stacklok/toolhive` · **published** · new · 分数 63 · 上游时间 2026-12-08T17:25:41Z

入选依据：T2 watchlist; protocol: schema; advisory。

> 上游摘录（未审读）：### Summary A backend MCP server can crash vMCP for every session by sending an 'elicitation/create' request whose 'requestedSchema' contains a '$ref' cycle at the root, for example '{"type":"object","allOf":\[{"$ref":"#"}\]}'. vMCP forwards the schema to the downstream client unchanged. When the client accepts, the go-sdk validates the response against the schema (google/jsonschema-go 'Resolve' then 'Validate'), which

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

## 协议 / 工作组提交

显示 1 / 1 条；全部数据见当日 JSON。

### [docs: add seven clients to the extension matrix (#3634)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/8ac6f19d8ba53dde4860021ab9e7f3e1187f120f)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 51 · 上游时间 2026-12-08T12:43:07Z

入选依据：T1 watchlist; proposal: extension。

> 上游摘录（未审读）：docs: add seven clients to the extension matrix (#3634) Adds Paperclip, Cherry Studio and Docker Agent to host applications, Mastra, FastMCP and Microsoft Agent Framework to frameworks and SDKs, and ToolHive to platforms and gateways, with their Apps, Client Credentials, Skills, Tasks and Events support. Co-authored-by: Claude Opus 5.5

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
