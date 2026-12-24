# MCP Radar · 2026-12-24 (UTC)

采集时间：2026-12-24T01:17:10+00:00 · 回看窗口：14 天。

这是公开来源的更新索引和选题素材，不是已经审读、复现的技术结论。标题和摘录来自上游；优先级由可见规则计算。

本次窗口内 3254 条记录；本日累计 1087 个新增/变更版本；失败端点 0 个；覆盖警告 1 个。

## 覆盖与限制

PR merged 表示代码进入分支，不代表已发布；release 不自动证明符合某协议版本。初次运行只建立窗口基线。

仅跟踪 watchlist 中公开仓库的 PR、指定仓库 issue/commit、release、公开安全公告和订阅源。未提供 API 的社区讨论、社交媒体和完整标准文档变更不在覆盖保证内。RSS 仅提供源当前保留的条目。

- 覆盖提示：`modelcontextprotocol/agents-wg` / source — Repository renamed/redirected to modelcontextprotocol/agents-ig

## 重点 PR / 提案

显示 20 / 1063 条；全部数据见当日 JSON。

### [test(oauth): verify refresh token rotation compatibility](https://github.com/github/github-mcp-server/pull/4174)

`github/github-mcp-server` · **merged** · new · 分数 114 · 上游时间 2026-12-22T12:24:31Z

入选依据：T1 watchlist; breaking: compatib; security: oauth, authorization, token; protocol: stdio; merged implementation; verify release separately。

> 上游摘录（未审读）：## Summary Add focused regression coverage for repeated OAuth refresh-token rotation and clarify restart behavior in the stdio OAuth guide. ## Why Tracks https://github.com/github/mcp-agent-factory/issues/115. Existing stdio OAuth keeps access and refresh tokens in process memory; documenting that a restart requires authorization again distinguishes existing behavior from refresh support during a running session. ##

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Derive the token verifier from the provider in the low-level HTTP app](https://github.com/modelcontextprotocol/python-sdk/pull/4125)

`modelcontextprotocol/python-sdk` · **open** · updated · 分数 104 · 上游时间 2026-12-18T22:25:15Z

入选依据：T1 watchlist; breaking: deprecat; security: oauth, token; protocol: streamable。

> 上游摘录（未审读）：'Server.streamable\_http\_app()' now builds its token verifier from 'auth\_server\_provider' when 'token\_verifier' isn't given. Passing 'auth=' with neither still works, and now emits an 'MCPDeprecationWarning'. ## Motivation and Context 'MCPServer' already does this. Low-level callers had to wrap the provider in 'ProviderTokenVerifier' themselves. ## How Has This Been Tested? The OAuth interaction tests now pass only th

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(client): throw typed error when dynamic client registration is unsupported](https://github.com/modelcontextprotocol/typescript-sdk/pull/3396)

`modelcontextprotocol/typescript-sdk` · **open** · new · 分数 104 · 上游时间 2026-12-22T08:08:43Z

入选依据：T1 watchlist; breaking: compatib; security: oauth, authorization; protocol: sse。

> 上游摘录（未审读）：## Summary When 'registerClient()' receives authorization server metadata without a 'registration\_endpoint', it threw a plain 'Error('Incompatible auth server: does not support dynamic client registration')'. The other OAuth client flow failures use dedicated error classes in 'authErrors.ts', so callers could only detect this case by matching the message string. The message also did not mention the alternatives. This

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Accept workload authorization grants on the OAuth proxy](https://github.com/PrefectHQ/fastmcp/pull/7517)

`PrefectHQ/fastmcp` · **merged** · updated · 分数 102 · 上游时间 2026-12-19T23:42:25Z

入选依据：T1 watchlist; security: oauth, authorization; protocol: protocol; proposal: specification; merged implementation; verify release separately。

> 上游摘录（未审读）：an unattended agent can now call a fastmcp server behind 'OAuthProxy' as itself. its platform signs a short-lived workload authorization grant (\[draft-carleton-workload-authz-grant\](https://datatracker.ietf.org/doc/draft-carleton-workload-authz-grant/), MCP's experimental \[workload identity federation\](https://github.com/modelcontextprotocol/ext-auth/blob/main/specification/experimental/workload-identity-federation.m

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [SEP-2293: Add Support for Completions Metadata](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2293)

`modelcontextprotocol/modelcontextprotocol` · **open** · updated · 分数 94 · 上游时间 2026-12-22T00:16:07Z

入选依据：T1 watchlist; breaking: breaking; protocol: protocol; proposal: sep-。

> 上游摘录（未审读）：This supercedes #589 authored by @kentcdodds to bring it to the new SEP format. The text below is broadly the same. This adds (non-breaking) support for 'title' and 'description' in the completions server response which clients can use to display something different for a value than the value itself. : https://github.com/modelcontextprotocol/modelcontextprotocol/issues/1440 ## Motivation and Context @connor4312 \[demo

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Add AuthSettings.validate\_token\_resource to check a bearer token's resource](https://github.com/modelcontextprotocol/python-sdk/pull/3447)

`modelcontextprotocol/python-sdk` · **merged** · new · 分数 94 · 上游时间 2026-12-18T07:14:45Z

入选依据：T1 watchlist; breaking: deprecat; security: token; merged implementation; verify release separately。

> 上游摘录（未审读）：Adds an opt-in 'AuthSettings.validate\_token\_resource'. When set, the bearer gate only accepts a token that the 'TokenVerifier' reports as issued for 'resource\_server\_url' (via 'AccessToken.resource'); a token reporting another resource, or none, gets the same 401 as an unrecognized token. Leaving it unset on a resource server emits an 'MCPDeprecationWarning' and behaves as off; 3.0 makes it the default there. ## Moti

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Add mcp.client.oauth, a client OAuth API for scripts, services and multi-user apps](https://github.com/modelcontextprotocol/python-sdk/pull/4136)

`modelcontextprotocol/python-sdk` · **merged** · updated · 分数 94 · 上游时间 2026-12-18T22:18:06Z

入选依据：T1 watchlist; breaking: migration, deprecat; security: oauth; merged implementation; verify release separately。

> 上游摘录（未审读）：Fixes #1743 Adds the 'mcp.client.oauth' package and 'Client(url, auth=...)'. The providers in 'mcp.client.auth' work as before and raise no new warnings. Their docstrings now mark them deprecated and link to a new migration guide. '''python async with Client(url, auth=BrowserAuth("My CLI")) as client: ... ''' \| API \| Use it for \| \| --- \| --- \| \| 'BrowserAuth', 'ClientCredentialsAuth', 'BearerAuth' \| Scripts, CLIs and

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(client): refetch cached results when the token changes](https://github.com/modelcontextprotocol/typescript-sdk/pull/3357)

`modelcontextprotocol/typescript-sdk` · **merged** · updated · 分数 94 · 上游时间 2026-12-18T08:09:26Z

入选依据：T1 watchlist; breaking: breaking; security: token; merged implementation; verify release separately。

> 上游摘录（未审读）：Refetch cached results when the 'authProvider' token changes on a live connection. ## Motivation and Context Brings 'readResource()' and the list methods closer to the 2026-07-28 caching spec. ## How Has This Been Tested? New integration tests. ## Breaking Changes No API change. A cache hit now calls 'token()', and a token change (a refresh, for example) causes a refetch. If 'token()' stalls, the call can take up to

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [sep(SEP-3543): make the MCP project a CVE Numbering Authority](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3543)

`modelcontextprotocol/modelcontextprotocol` · **open** · updated · 分数 92 · 上游时间 2026-12-18T09:28:17Z

入选依据：T1 watchlist; security: security; protocol: protocol; proposal: sep-, specification。

> 上游摘录（未审读）：Proposes that the MCP project applies to the CVE Program to become a CVE Numbering Authority (CNA), so that maintainers assign CVE IDs and publish CVE records for the specification and the 'modelcontextprotocol' repositories without waiting on GitHub's CNA queue. Reports still arrive through GitHub Security Advisories. Only the party that assigns the ID and publishes the record changes. The SEP is in 'seps/0000-mcp-a

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs(auth): clarify HTTPS requirement for MCP servers in 2026-07-28](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3665)

`modelcontextprotocol/modelcontextprotocol` · **open** · new · 分数 92 · 上游时间 2026-12-19T02:03:02Z

入选依据：T1 watchlist; security: security; protocol: protocol; proposal: sep-。

> 上游摘录（未审读）：Follow-up to \[this comment\](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3602#issuecomment-7760097329) on SEP-3602: make the existing HTTPS requirement easier to find in 2026-07-28, without a SEP. No normative changes to requirements, this is just helpful clarification. ## Changes (2026-07-28 only) - \*\*Security Considerations → Communication Security:\*\* adds a list item saying MCP server endpoint

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Authorize and audit MCP Events requests](https://github.com/stacklok/toolhive/pull/7666)

`stacklok/toolhive` · **merged** · updated · 分数 90 · 上游时间 2026-12-21T18:06:13Z

入选依据：T2 watchlist; security: authorization; protocol: protocol; proposal: sep-, extension; merged implementation; verify release separately。

> 上游摘录（未审读）：## Summary With authorization enabled, a server that offers the MCP Events extension ('io.modelcontextprotocol/events', SEP-3415) cannot be used through ToolHive. Every 'events/\*' request falls into the "unknown method, deny by default" branch, so no Cedar policy can permit it, while 'server/discover' still advertises the extension. The parser also ignores 'events/\*', so audit records carry no event name. And vMCP an

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Resolve deprecated aliases in tool exclusions](https://github.com/github/github-mcp-server/pull/4138)

`github/github-mcp-server` · **merged** · new · 分数 88 · 上游时间 2026-12-22T10:38:29Z

入选依据：T1 watchlist; breaking: deprecat; protocol: stdio; merged implementation; verify release separately。

> 上游摘录（未审读）：## Summary Resolve deprecated tool aliases in exclusion filters and HTTP static inventory configuration. ## Why Fixes #4124 ## What changed - Resolve excluded aliases to canonical tool names independent of builder call order. - Register aliases when building HTTP static inventories and accept aliases in static tool allowlists. - Verify positive controls, both builder call orders, and the stdio MCP server and HTTP 'to

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Limit request bodies on every OAuth route](https://github.com/PrefectHQ/fastmcp/pull/7615)

`PrefectHQ/fastmcp` · **merged** · new · 分数 86 · 上游时间 2026-12-22T04:43:50Z

入选依据：T1 watchlist; security: oauth, authorization, token; protocol: sse; merged implementation; verify release separately。

> 上游摘录（未审读）：The '/token', '/authorize', '/register' and '/consent' routes that FastMCP builds itself now use the MCP SDK's 4 MiB limit and answer larger bodies with 413, like the routes the SDK builds. The replay check for 'private\_key\_jwt' assertions now counts entries per client, so one busy client can't use up the room of the others. Authorization codes no longer appear in log messages. Co-authored-by: visionxstack Co-authore

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [\[3.x\] Refresh stored OAuth tokens at the server that issued them](https://github.com/PrefectHQ/fastmcp/pull/7619)

`PrefectHQ/fastmcp` · **merged** · new · 分数 86 · 上游时间 2026-12-22T04:52:08Z

入选依据：T1 watchlist; security: oauth, authorization, token; protocol: conformance; merged implementation; verify release separately。

> 上游摘录（未审读）：After a restart, the OAuth client now refreshes a stored token at the authorization server that issued it. It used to fall back to '/token' on the MCP server's own address until discovery had run again. The issuer is saved with the token. If the token's server can't be discovered, the client starts a new login instead of refreshing. This also pins the MCP conformance suite to 0.1.16, because 0.2.0 fails on this line

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [\[3.x\] Limit request bodies on every OAuth route](https://github.com/PrefectHQ/fastmcp/pull/7620)

`PrefectHQ/fastmcp` · **merged** · new · 分数 86 · 上游时间 2026-12-22T04:43:57Z

入选依据：T1 watchlist; security: oauth; protocol: conformance; merged implementation; verify release separately。

> 上游摘录（未审读）：The OAuth routes FastMCP serves now answer request bodies over 4 MiB with 413. The middleware is adapted from the MCP SDK, which includes it from 1.29.1, because this line supports older releases. This also pins the MCP conformance suite to 0.1.16, because 0.2.0 fails on this line with no change here. Co-authored-by: visionxstack --- \_Generated by \[Claude Code\](https://claude.ai/code)\_

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [\[3.x\] Look components up again before serving cached results](https://github.com/PrefectHQ/fastmcp/pull/7622)

`PrefectHQ/fastmcp` · **merged** · new · 分数 86 · 上游时间 2026-12-22T04:46:31Z

入选依据：T1 watchlist; security: token; protocol: conformance; merged implementation; verify release separately。

> 上游摘录（未审读）：'ResponseCachingMiddleware' now looks a tool, resource or prompt up again before serving its cached result, so disabling or hiding it takes effect immediately. Its cache key also includes the token's client, scopes and claims. Generative UI code now runs in a separate sandbox per call, with a time limit. This also pins the MCP conformance suite to 0.1.16, because 0.2.0 fails on this line with no change here. Co-autho

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Fix the TypeScript release workflow failing on main](https://github.com/PrefectHQ/fastmcp/pull/7672)

`PrefectHQ/fastmcp` · **merged** · new · 分数 86 · 上游时间 2026-12-22T20:06:41Z

入选依据：T1 watchlist; security: token; protocol: schema; merged implementation; verify release separately。

> 上游摘录（未审读）：## Description The TypeScript release workflow goes red on 'main' whenever a merge carries a changeset, because the built-in Actions token can't open the "Release fastmcp-ts" PR. It now opens that PR with the Marvin app token, as the SDK docs and config schema workflows already do, and CI will run on it. ''' Creating pull request ##\[error\]GitHub Actions is not permitted to create or approve pull requests. ''' What st

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(oauth): ignore late elicitation declines after flow completion](https://github.com/github/github-mcp-server/pull/4101)

`github/github-mcp-server` · **merged** · updated · 分数 86 · 上游时间 2026-12-19T10:06:03Z

入选依据：T1 watchlist; security: oauth, authorization; protocol: protocol, cancel; merged implementation; verify release separately。

> 上游摘录（未审读）：Fixes #4100 ### Summary Fixes multi-round-trip OAuth handling when a client sends a non-'"accept"' elicitation response (such as '"decline"' or '"cancel"') after the authorization flow has already finished, failed, or timed out. ### Why In protocol '2026-07-28'+, 'Manager.complete' resets 'm.status = statusIdle' while retaining 'm.flowID' for 'outcomeAfterFlow'. Because 'Manager.Cancel' did not check 'm.status == sta

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Remove retired Go Report Card badge](https://github.com/github/github-mcp-server/pull/4148)

`github/github-mcp-server` · **merged** · new · 分数 86 · 上游时间 2026-12-19T09:21:23Z

入选依据：T1 watchlist; security: security; protocol: schema; merged implementation; verify release separately。

> 上游摘录（未审读）：## Summary Removes the retired Go Report Card badge from the README. ## Why Fixes #4146 ## What changed - Removed the Go Report Card badge link from the top of 'README.md'. - Preserved all other README content. ## MCP impact - \[x\] No tool or API changes - \[ \] Tool schema or behavior changed - \[ \] New tool added ## Prompts tested (tool changes only) - Not applicable; no tool changes. ## Security / limits - \[x\] No secu

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Allow configuring anonymous file download transport](https://github.com/github/github-mcp-server/pull/4214)

`github/github-mcp-server` · **merged** · new · 分数 86 · 上游时间 2026-12-22T15:41:33Z

入选依据：T1 watchlist; security: authorization; protocol: transport; merged implementation; verify release separately。

> 上游摘录（未审读）：## Summary - Expose an optional dependency interface for instrumenting anonymous public raw-content requests. - Keep the transport separate from authenticated GitHub traffic; requests have no Authorization, Cookie, or Accept headers, and redirects remain rejected. - Preserve the existing canonical https://api.github.com/ restriction and public repository visibility check. Noncanonical and enterprise API hosts remain

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

## 发布与安全公告

显示 15 / 17 条；全部数据见当日 JSON。

### [cli@4.9.0](https://github.com/getsentry/toolkit/releases/tag/cli%404.9.0)

`getsentry/toolkit` · **published** · new · 分数 117 · 上游时间 2026-12-18T22:52:17Z

入选依据：T2 watchlist; breaking: breaking; security: security; protocol: capabilit; release。

> 上游摘录（未审读）：Breaking CLI syntax and JSON changes require script updates, while new workflows, integrations, simulator handling, and a Vite dev-server security fix expand capabilities. ### New Features ✨ The CLI adds richer data workflows, broader structured output, new integrations, and several command syntax changes requiring script updates. #### CLI The CLI adds filtered, paginated snapshots, Explore time series, structured JS

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v0.82.0](https://github.com/stacklok/toolhive/releases/tag/v0.82.0)

`stacklok/toolhive` · **published** · new · 分数 105 · 上游时间 2026-12-23T19:41:04Z

入选依据：T2 watchlist; security: authorization; protocol: stdio; proposal: extension; release。

> 上游摘录（未审读）：# 🚀 \*\*Toolhive v0.82.0 is live!\*\* This release adds support for Apple's native 'container' runtime on macOS, so MCP servers can run in per-container Linux microVMs without Docker Desktop. It also makes the MCP Events extension work end to end through ToolHive, with authorization, audit, rate limiting, push delivery over stdio, and refusal of webhooks the server cannot attribute to a caller. Other changes include secu

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [@prefecthq/fastmcp-ts@1.20.0](https://github.com/PrefectHQ/fastmcp/releases/tag/%40prefecthq/fastmcp-ts%401.20.0)

`PrefectHQ/fastmcp` · **published** · new · 分数 91 · 上游时间 2026-12-21T01:00:21Z

入选依据：T1 watchlist; protocol: capabilit; proposal: sep-, extension; release。

> 上游摘录（未审读）：### Minor Changes - 9c298d4: 'Client' supports the MCP Events extension (SEP-3415). Opt in with 'capabilities.extensions\[EVENTS\_EXTENSION\_ID\]', then call 'listEvents()' to see a server's event types and 'subscribeEvents()' to receive their events. The subscription picks push or poll delivery, tracks the cursor, drops repeated events, and recovers from transient failures. The MCP SDK marks Events experimental, so thes

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Template injection in the web application deployment tool of AWS Serverless MCP Server](https://github.com/awslabs/mcp/security/advisories/GHSA-55vw-9v3p-3p7g)

`awslabs/mcp` · **published** · new · 分数 89 · 上游时间 2026-12-21T19:52:36Z

入选依据：T2 watchlist; security: injection; protocol: protocol; advisory。

> 上游摘录（未审读）：### Summary AWS Serverless MCP Server is an open-source Model Context Protocol (MCP) server that AI agents use to build and deploy serverless applications on AWS. An issue exists where, under certain circumstances, the web application deployment tool in AWS Serverless MCP Server writes deployment request values into the generated deployment template without neutralizing them. ### Impact This issue might allow an acto

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [@prefecthq/fastmcp-ts@1.20.1](https://github.com/PrefectHQ/fastmcp/releases/tag/%40prefecthq/fastmcp-ts%401.20.1)

`PrefectHQ/fastmcp` · **published** · new · 分数 81 · 上游时间 2026-12-22T06:16:41Z

入选依据：T1 watchlist; security: token; release。

> 上游摘录（未审读）：### Patch Changes - 1086c69: 'AnthropicSamplingAdapter' now keeps the tools and sends 'tool\_choice: { type: "none" }' when a sampling request asks for 'toolChoice: { mode: "none" }'. It used to drop 'tools', so a follow-up after a tool loop, with tool\_use and tool\_result blocks in its messages, was rejected by Anthropic with a 400. - dd0b64e: 'CachingMiddleware' now leaves '\_meta.progressToken' out of its default cac

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v3.4.17: Special Delivery](https://github.com/PrefectHQ/fastmcp/releases/tag/v3.4.17)

`PrefectHQ/fastmcp` · **published** · new · 分数 81 · 上游时间 2026-12-22T05:09:55Z

入选依据：T1 watchlist; security: security, oauth, token; release。

> 上游摘录（未审读）：This release ships security fixes for the client, OAuth servers, background tasks, resource templates and response caching. FastMCP's OAuth routes answer request bodies over 4 MiB with 413. The client refreshes a stored token only at the server that issued it, and starts a new login when it can't discover that server after a restart. 'ResponseCachingMiddleware' looks a component up again before serving its cached res

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v4.2.11: Mistaken Identity](https://github.com/PrefectHQ/fastmcp/releases/tag/v4.2.11)

`PrefectHQ/fastmcp` · **published** · new · 分数 81 · 上游时间 2026-12-22T05:09:57Z

入选依据：T1 watchlist; security: security, oauth; release。

> 上游摘录（未审读）：This release ships security fixes for the client, background tasks, OAuth servers, resource templates and response caching. Upgrade 'fastmcp-tasks' along with 'fastmcp' if you run tools as tasks. FastMCP 3.x users should upgrade to 3.4.17. \*\*Background tasks on mounted servers\*\* now go through the same middleware, tool version and name lookup as a direct call. Two setups are refused as tasks and still work as direct

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [GitHub MCP Server 2.4.2](https://github.com/github/github-mcp-server/releases/tag/v2.4.2)

`github/github-mcp-server` · **published** · new · 分数 81 · 上游时间 2026-12-22T14:37:36Z

入选依据：T1 watchlist; security: security; release。

> 上游摘录（未审读）：## Highlights - \*\*Trace code history:\*\* 'get\_file\_blame' is now available without Insiders mode. \[#3914\](https://github.com/github/github-mcp-server/pull/3914) - \*\*Triage security alerts with less noise:\*\* Choose the fields returned for Dependabot, code scanning, and secret scanning alerts. \[#4201\](https://github.com/github/github-mcp-server/pull/4201) - \*\*Try file downloads:\*\* Opt in to experimental \[MCP File Downlo

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [@prefecthq/fastmcp-ts@1.21.0](https://github.com/PrefectHQ/fastmcp/releases/tag/%40prefecthq/fastmcp-ts%401.21.0)

`PrefectHQ/fastmcp` · **published** · new · 分数 75 · 上游时间 2026-12-23T15:17:02Z

入选依据：T1 watchlist; protocol: protocol, schema; release。

> 上游摘录（未审读）：### Minor Changes - d37548b: Tool arguments that fail the 'input' schema now return an 'isError' result that names each bad field, so the model can see what to fix and retry. Before, the call failed with a JSON-RPC '-32602' error that didn't say which field was wrong. Code that catches that 'ProtocolError' from 'client.callTool()' now gets a 'ToolCallError', the same as for any other failed tool call. Three more plac

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v4.2.11a1: Event Horizon](https://github.com/PrefectHQ/fastmcp/releases/tag/v4.2.11a1)

`PrefectHQ/fastmcp` · **prerelease** · new · 分数 75 · 上游时间 2026-12-21T19:21:49Z

入选依据：T1 watchlist; protocol: sse, schema; release。

> 上游摘录（未审读）：Events can now span processes. 'RemoteEventLog' points 'emit()' and 'events/poll' at one HTTP service, so a client resumes from its cursor whichever replica answers and across restarts. Set 'FASTMCP\_EVENTS\_REMOTE\_URL' to select it without changing server code; an explicit 'log=' still wins. Events without subscription parameters now advertise an empty 'inputSchema', which the TypeScript client requires, and the Pytho

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [@cloudflare/codemode@0.5.11](https://github.com/cloudflare/agents/releases/tag/%40cloudflare/codemode%400.5.11)

`cloudflare/agents` · **published** · new · 分数 75 · 上游时间 2026-12-22T11:12:15Z

入选依据：T1 watchlist; protocol: timeout; release。

> 上游摘录（未审读）：'DynamicWorkerExecutor' can now cap a sandbox's CPU time and subrequests: 'new DynamicWorkerExecutor({ loader, limits: { cpuMs, subRequests } })'. Unlike 'timeout', 'cpuMs' also stops code that never yields, such as 'while (true) {}'. A run or tool call that throws an empty error message is now reported as failed. There's nothing you need to change. This is '@cloudflare/codemode', not Pi's code mode. ### Patch Change

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v1.8.39](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.39)

`modelcontextprotocol/registry` · **published** · new · 分数 75 · 上游时间 2026-12-19T09:26:41Z

入选依据：T1 watchlist; protocol: protocol; release。

> 上游摘录（未审读）：## What's Changed \* Promote registry v1.8.38 with hosted MCP discovery in preview mode by @rdimitrov in https://github.com/modelcontextprotocol/registry/pull/2030 \* Allow admins to approve verified findings through sweep enforcement by @rdimitrov in https://github.com/modelcontextprotocol/registry/pull/2031 \*\*Full Changelog\*\*: https://github.com/modelcontextprotocol/registry/compare/v1.8.38...v1.8.39

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v1.8.40](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.40)

`modelcontextprotocol/registry` · **published** · new · 分数 75 · 上游时间 2026-12-19T14:12:32Z

入选依据：T1 watchlist; protocol: protocol; release。

> 上游摘录（未审读）：## What's Changed \* Promote registry v1.8.39 with explicit sweep approvals by @rdimitrov in https://github.com/modelcontextprotocol/registry/pull/2032 \* Review website setup options before recommending broken-package holds by @rdimitrov in https://github.com/modelcontextprotocol/registry/pull/2035 \*\*Full Changelog\*\*: https://github.com/modelcontextprotocol/registry/compare/v1.8.39...v1.8.40

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v1.8.41](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.41)

`modelcontextprotocol/registry` · **published** · new · 分数 75 · 上游时间 2026-12-19T18:04:34Z

入选依据：T1 watchlist; protocol: protocol; release。

> 上游摘录（未审读）：## What's Changed \* Promote registry v1.8.40 with website setup checks in preview mode by @rdimitrov in https://github.com/modelcontextprotocol/registry/pull/2036 \* Flag website setup references to known malware for manual review by @rdimitrov in https://github.com/modelcontextprotocol/registry/pull/2038 \*\*Full Changelog\*\*: https://github.com/modelcontextprotocol/registry/compare/v1.8.40...v1.8.41

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [agents@0.38.1](https://github.com/cloudflare/agents/releases/tag/agents%400.38.1)

`cloudflare/agents` · **published** · new · 分数 71 · 上游时间 2026-12-22T17:05:15Z

入选依据：T1 watchlist; proposal: extension; release。

> 上游摘录（未审读）：### Patch Changes - \[#4139\](https://github.com/cloudflare/agents/pull/4139) \['4b8e9df'\](https://github.com/cloudflare/agents/commit/4b8e9dff7357f40879674e0696b1f67ce26d140b) Thanks \[@msmps\](https://github.com/msmps)! - 'execute\_tool' spans describe the MCP call a tool makes: the server, client, outcome and response size. Their 'gen\_ai.tool.type' is now 'extension', not 'function'. With the AI SDK and Think, 'error.ty

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

## 协议 / 工作组提交

显示 7 / 7 条；全部数据见当日 JSON。

### [docs: mark Events support for Claude Code in the extension matrix (#3669)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/43e2083f8df5ee10b3d07ead4b63a358d4b84200)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 51 · 上游时间 2026-12-21T23:05:41Z

入选依据：T1 watchlist; proposal: extension。

> 上游摘录（未审读）：docs: mark Events support for Claude Code in the extension matrix (#3669) \_Requested by \*\*Den Delimarsky\*\* · \[Slack thread\](https://ant-mcp-oss.slack.com/archives/C0BDGKP4PC6/p1797640883252699)\_ \*\*Before:\*\* The Claude Code row in the Host applications table has an empty Events cell, so the matrix reads as if Claude Code has no Events support. \*\*After:\*\* The Events cell of the Claude Code row reads "Poll, push" and li

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [ci: open the release PR with git and gh (#3679)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/49de6d89bab9c4ab920fa613c419f6bc0a6d7770)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 35 · 上游时间 2026-12-21T23:22:08Z

入选依据：T1 watchlist。

> 上游摘录（未审读）：ci: open the release PR with git and gh (#3679) Replaces 'peter-evans/create-pull-request' in 'cut-release.yml' with 'git' and 'gh', so cutting a release no longer depends on a third-party action. Makes #3674 unnecessary. --- \_Generated by \[Claude Code\](https://claude.ai/code)\_

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs: reconcile CONTRIBUTING.md and README.md with current project policy (#3661)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/5f5e4866c9c211552904c14ea60fe2b33dd83a31)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 35 · 上游时间 2026-12-22T03:09:02Z

入选依据：T1 watchlist。

> 上游摘录（未审读）：docs: reconcile CONTRIBUTING.md and README.md with current project policy (#3661) Reconciles 'CONTRIBUTING.md' and 'README.md' with the community pages, 'LICENSE' and the repository's settings. It introduces no new policy. ## Motivation and Context \| File \| It says \| Current rule \| \| --- \| --- \| --- \| \| 'CONTRIBUTING.md' \| Every change needs working group approval first \| Bug fixes, clarifications, editorial changes,

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [build(deps-dev): bump prettier from 3.10.1 to 3.10.2 (#3630)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/90cada62f1fdd7b7e7ab3b1c9b05722abf597626)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 25 · 上游时间 2026-12-22T03:09:38Z

入选依据：T1 watchlist; protocol: sse; routine maintenance penalty。

> 上游摘录（未审读）：build(deps-dev): bump prettier from 3.10.1 to 3.10.2 (#3630) Bumps \[prettier\](https://github.com/prettier/prettier) from 3.10.1 to 3.10.2. Release notes Sourced from prettier's releases . 3.10.2 Flow: Support definite assignment assertions in Flow ( prettier/prettier#20657 by @​noschiff ) JavaScript: Fix missing semicolon after prettier-ignored class property ( prettier/prettier#20557 by @​kovsu ) Miscellaneous: Do n

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [build(deps-dev): bump vite from 8.3.5 to 8.4.5 in /tools/sep-automation in the npm\_and\_yarn group across 1 directory (#3680)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/81df4299bfa6f8b7c218832946a88d373767ee91)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 21 · 上游时间 2026-12-22T03:08:05Z

入选依据：T1 watchlist; proposal: sep-; routine maintenance penalty。

> 上游摘录（未审读）：build(deps-dev): bump vite from 8.3.5 to 8.4.5 in /tools/sep-automation in the npm\_and\_yarn group across 1 directory (#3680) Bumps the npm\_and\_yarn group with 1 update in the /tools/sep-automation directory: \[vite\](https://github.com/vitejs/vite/tree/HEAD/packages/vite). Updates 'vite' from 8.3.5 to 8.4.5 Release notes Sourced from vite's releases . v8.4.5 Features css: support es2026 build target for lightningcss (

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [build(deps-dev): bump eslint from 10.15.0 to 10.16.0 (#3631)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/c31c3b78c8d9346460a41e9ed394dee67bc9175e)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 5 · 上游时间 2026-12-22T03:09:20Z

入选依据：T1 watchlist; routine maintenance penalty。

> 上游摘录（未审读）：build(deps-dev): bump eslint from 10.15.0 to 10.16.0 (#3631) Bumps \[eslint\](https://github.com/eslint/eslint) from 10.15.0 to 10.16.0. Release notes Sourced from eslint's releases . v10.16.0 Features 7fff57a feat: add suggestions to no-new-native-nonconstructor ( #21576 ) (Pixel) 14e3533 feat: suggest comparing with both null and undefined in eqeqeq ( #21577 ) (Pixel) 0e2a431 feat: handle TSImportEqualsDeclaration ty

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [build(deps-dev): bump cross-spawn from 7.0.6 to 7.1.2 in the npm\_and\_yarn group across 1 directory (#3626)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/fb2bcf7ed6be7c262d60b4323690b08d08b8c1ad)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 5 · 上游时间 2026-12-22T03:10:08Z

入选依据：T1 watchlist; routine maintenance penalty。

> 上游摘录（未审读）：build(deps-dev): bump cross-spawn from 7.0.6 to 7.1.2 in the npm\_and\_yarn group across 1 directory (#3626) Bumps the npm\_and\_yarn group with 1 update in the / directory: \[cross-spawn\](https://github.com/moxystudio/node-cross-spawn). Updates 'cross-spawn' from 7.0.6 to 7.1.2 Release notes Sourced from cross-spawn's releases . v7.1.2 Bug fixes Batch files found in PATH see their own directory again ( #203 , #204 ). Sin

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
