# MCP Radar · 2026-12-06 (UTC)

采集时间：2026-12-06T01:17:23+00:00 · 回看窗口：14 天。

这是公开来源的更新索引和选题素材，不是已经审读、复现的技术结论。标题和摘录来自上游；优先级由可见规则计算。

本次窗口内 2847 条记录；本日累计 987 个新增/变更版本；失败端点 1 个；覆盖警告 3 个。

## 覆盖与限制

PR merged 表示代码进入分支，不代表已发布；release 不自动证明符合某协议版本。初次运行只建立窗口基线。

仅跟踪 watchlist 中公开仓库的 PR、指定仓库 issue/commit、release、公开安全公告和订阅源。未提供 API 的社区讨论、社交媒体和完整标准文档变更不在覆盖保证内。RSS 仅提供源当前保留的条目。

- 采集失败：`stacklok/toolhive` / releases — The read operation timed out
- 覆盖提示：`cloudflare/agents` / pulls — Pagination cap reached; coverage may be incomplete. Increase limits or narrow the window.
- 覆盖提示：`cloudflare/workers-sdk` / pulls — Pagination cap reached; coverage may be incomplete. Increase limits or narrow the window.
- 覆盖提示：`modelcontextprotocol/agents-wg` / source — Repository renamed/redirected to modelcontextprotocol/agents-ig

## 重点 PR / 提案

显示 20 / 893 条；全部数据见当日 JSON。

### [fix(sandbox): relay host messages only to the proxy's own origin (GHSA-v2hc-926m-x3hr)](https://github.com/modelcontextprotocol/inspector/pull/3119)

`modelcontextprotocol/inspector` · **merged** · new · 分数 94 · 上游时间 2026-12-04T22:36:00Z

入选依据：T1 watchlist; breaking: compatib; security: security, ghsa-; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #3118 Security fix for GHSA-v2hc-926m-x3hr (v1 line). Developed and reviewed in the advisory's private fork. The MCP Apps sandbox proxy ('server/static/sandbox\_proxy.html') now relays host→app messages to its own origin ('OWN\_ORIGIN') instead of '"\*"', so a frame that has left the proxy's origin no longer receives them. No compatibility impact: working v1 apps already run on the proxy's origin, which the exist

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [(implementation): SEP-2577 - Deprecate Roots, Sampling, and Logging](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/2885)

`modelcontextprotocol/modelcontextprotocol` · **closed** · updated · 分数 94 · 上游时间 2026-12-05T19:42:32Z

入选依据：T1 watchlist; breaking: deprecat; protocol: protocol; proposal: sep-。

> 上游摘录（未审读）：### Where was this agreed? https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2577 ### Description Implement \[SEP-2577\](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2577). - \[x\] modelcontextprotocol/typescript-sdk#2195 - \[x\] modelcontextprotocol/csharp-sdk#1588 - \[x\] modelcontextprotocol/go-sdk#995 - \[x\] modelcontextprotocol/java-sdk#1012 - \[ \] modelcontextprotocol/kotlin-sdk#816 -

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [WIP: Workload Identity Federation as an experimental extension](https://github.com/modelcontextprotocol/ext-auth/pull/40)

`modelcontextprotocol/ext-auth` · **merged** · updated · 分数 92 · 上游时间 2026-12-04T14:48:05Z

入选依据：T1 watchlist; security: authorization; protocol: protocol, sse; proposal: specification, extension; merged implementation; verify release separately; draft PR。

> 上游摘录（未审读）：This brings in Pieter Kasselman's initial Workload Identity Federation draft as it stands, under 'specification/experimental/', with his commits kept. ## TODO - \[ \] Revise the text in light of the \[Workload Authorization Grant\](https://github.com/pcarleton/draft-carleton-workload-authz-grant) draft before merging as experimental. ( a very minimal version is \[here\](https://github.com/modelcontextprotocol/ext-auth/comp

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [(implementation): SEP-837 - Update authorization spec to clarify client type requirements](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/2869)

`modelcontextprotocol/modelcontextprotocol` · **closed** · new · 分数 92 · 上游时间 2026-12-05T19:42:10Z

入选依据：T1 watchlist; security: authorization; protocol: protocol; proposal: sep-。

> 上游摘录（未审读）：### Where was this agreed? https://github.com/modelcontextprotocol/modelcontextprotocol/pull/837 ### Description Implement \[SEP-837\](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/837). - \[x\] modelcontextprotocol/typescript-sdk#2198 - \[x\] modelcontextprotocol/csharp-sdk#1545 - \[x\] modelcontextprotocol/go-sdk#903 - \[x\] modelcontextprotocol/java-sdk#998 - \[ \] modelcontextprotocol/kotlin-sdk#801 - \[x\]

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [(implementation): SEP-2350 - Clarify client-side scope accumulation in step-up authorization](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/2878)

`modelcontextprotocol/modelcontextprotocol` · **closed** · new · 分数 92 · 上游时间 2026-12-05T19:43:25Z

入选依据：T1 watchlist; security: authorization; protocol: protocol; proposal: sep-。

> 上游摘录（未审读）：### Where was this agreed? https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2350 ### Description Implement \[SEP-2350\](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2350). - \[x\] modelcontextprotocol/typescript-sdk#2200 - \[x\] modelcontextprotocol/csharp-sdk#1547 - \[x\] modelcontextprotocol/go-sdk#943 - \[x\] modelcontextprotocol/java-sdk#1005 - \[ \] modelcontextprotocol/kotlin-sdk#809 -

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [chore(conformance): run the enterprise-managed-authorization client scenario](https://github.com/modelcontextprotocol/rust-sdk/pull/1565)

`modelcontextprotocol/rust-sdk` · **merged** · new · 分数 90 · 上游时间 2026-12-03T22:54:52Z

入选依据：T2 watchlist; security: authorization, token; protocol: conformance; proposal: sep-, extension; merged implementation; verify release separately。

> 上游摘录（未审读）：Handles the 'auth/enterprise-managed-authorization' client scenario in the conformance client, removes it from the extension baseline, and marks it passing in 'ROADMAP.md'. ## Motivation and Context 'expected-failures-extensions.yaml' lists 'auth/enterprise-managed-authorization' as a known failure. The scenario is the SEP-990 flow with an OIDC ID token as the subject: token exchange at the IdP for an ID-JAG, then th

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Agent: one migration of a previous release's storage, run once inside one transaction](https://github.com/cloudflare/agents/pull/3867)

`cloudflare/agents` · **merged** · new · 分数 88 · 上游时间 2026-12-03T17:44:06Z

入选依据：T1 watchlist; breaking: migration; protocol: schema; merged implementation; verify release separately。

> 上游摘录（未审读）：The frame for the upgrade from the previous release (agents 0.34, with ai-chat 0.12 and think 0.24 on it). It adds no reshape itself: each table's is its own PR after this one. When a start finds the previous release's schema key, the migration's steps run together in one transaction, before anything of this version reads or makes a table: the Agent's own steps first, then its subclass's (Think's). A step is synchron

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs: what a Think trace shows beside the GenAI spans](https://github.com/cloudflare/agents/pull/3921)

`cloudflare/agents` · **merged** · new · 分数 86 · 上游时间 2026-12-04T04:32:06Z

入选依据：T1 watchlist; security: token; protocol: sse; merged implementation; verify release separately。

> 上游摘录（未审读）：Docs only, no changeset. 'docs/agents/observability.md' gets a section "What a Think trace shows", after the paragraph on Think's GenAI spans. It names the spans that #3915 put back or added, each as that PR's tests assert it: - \*\*A turn:\*\* 'prepare\_agent' before the turn's 'invoke\_agent' span; 'cloudflare.agents.tool.count' and the summed token details on 'invoke\_agent'; a stopped turn's span ends at the stop. - \*\*A

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [feat(auth): add GitHub App server-to-server authentication for stdio](https://github.com/github/github-mcp-server/pull/2797)

`github/github-mcp-server` · **merged** · new · 分数 86 · 上游时间 2026-12-02T04:51:57Z

入选依据：T1 watchlist; security: oauth; protocol: stdio; merged implementation; verify release separately。

> 上游摘录（未审读）：## Summary Adds non-interactive \*\*GitHub App installation\*\* authentication to the \*\*stdio\*\* server, so headless deployments (CI, background agents, the Claude Agent SDK, a self-hosted image spawned by Copilot's cloud agent) can authenticate with \*\*no browser, device code, or elicitation\*\*. This is the outstanding follow-up tracked in #1333: stdio OAuth (#2704) shipped the interactive \*user-to-server\* flows, but PEM-b

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(cli): escape terminal control characters in server output (GHSA-2mr9-588x-f57x)](https://github.com/modelcontextprotocol/inspector/pull/3120)

`modelcontextprotocol/inspector` · **merged** · new · 分数 86 · 上游时间 2026-12-04T22:35:04Z

入选依据：T1 watchlist; security: security, ghsa-; protocol: sse; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #3117 Security fix for GHSA-2mr9-588x-f57x (v1 line). Developed and reviewed in the advisory's private fork. v2 counterpart: #3116. Escapes terminal control characters (C0 and 8-bit C1) in the v1 CLI's result output and error output — the two places server-controlled text reaches the terminal. JSON output still parses to the identical value; text from U+00A0 upward passes through untouched; output without cont

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Think docs: the extensions upgrade note no longer shows a method that does not exist](https://github.com/cloudflare/agents/pull/3620)

`cloudflare/agents` · **merged** · new · 分数 84 · 上游时间 2026-12-02T23:02:03Z

入选依据：T1 watchlist; breaking: migration; proposal: extension; merged implementation; verify release separately。

> 上游摘录（未审读）：Docs only: 'docs/think/tools.md', "Upgrading extensions from Think 0.24". The note for 'createBridgeProvider' showed an "After" sample that built a provider with 'entrypoint.contextGet("notes")'. No such method exists on an extension's Worker ('git grep contextGet -- packages' on main: nothing), so a reader who followed it got a type error or a runtime failure. The migration is to delete the provider. Think registers

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [feat(amazon-qindex-mcp-server): deprecate in favor of the AWS MCP Server](https://github.com/awslabs/mcp/pull/5072)

`awslabs/mcp` · **merged** · updated · 分数 82 · 上游时间 2026-12-02T06:52:35Z

入选依据：T2 watchlist; breaking: deprecat; security: token; merged implementation; verify release separately。

> 上游摘录（未审读）：Fixes ## Summary ### Changes Deprecates 'amazon-qindex-mcp-server' in favor of the \[AWS MCP Server\](https://github.com/aws/agent-toolkit-for-aws) (Agent Toolkit for AWS), whose 'run\_script' tool makes the same Amazon Q Business 'SearchRelevantContent' call through 'call\_boto3'. The sign-in token exchange moves to a short script in the guide that saves the user's credentials as a named profile, which the proxy signs w

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [SEP-2848: Out-of-Band Approval for Tool Calls](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2848)

`modelcontextprotocol/modelcontextprotocol` · **open** · updated · 分数 82 · 上游时间 2026-12-04T19:09:53Z

入选依据：T1 watchlist; security: authorization; protocol: protocol; proposal: sep-, proposal, extension; draft PR。

> 上游摘录（未审读）：## Summary Draft \*\*Extensions Track\*\* SEP proposing \*\*out-of-band approval\*\* as an optional interaction of the Actionable Denials extension proposed by \[SEP-2643\](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2643). It lets an MCP server gate a tool call on an out-of-band approval without holding the original request open. When the server's authorization decision is a \*requestable\* denial (somethi

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [sep(SEP-3602): require HTTPS for protected MCP server endpoints](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3602)

`modelcontextprotocol/modelcontextprotocol` · **open** · updated · 分数 82 · 上游时间 2026-12-02T19:39:34Z

入选依据：T1 watchlist; security: oauth, authorization, token; protocol: conformance; proposal: sep-; draft PR。

> 上游摘录（未审读）：Proposes HTTPS for MCP server endpoints that accept access tokens or serve Protected Resource Metadata. OAuth 2.1 Section 1.5 already requires it, but our list only names authorization server endpoints and redirect URIs. No loopback exception. Needs conformance coverage, will create separate PRs for that.

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [feat: cap the includeContext a sampling handler sees](https://github.com/modelcontextprotocol/swift-sdk/pull/411)

`modelcontextprotocol/swift-sdk` · **merged** · new · 分数 82 · 上游时间 2026-11-30T18:39:49Z

入选依据：T3 watchlist; breaking: deprecat; protocol: sse; proposal: sep-, specification; merged implementation; verify release separately。

> 上游摘录（未审读）：## Summary A server can request 'includeContext: allServers' in 'sampling/createMessage', which asks the client to share context from every connected MCP server with that one server. The 2025-11-25 specification soft-deprecates 'thisServer' and 'allServers' (servers should use them only when the client declares 'sampling.context'), and SEP-2596 deprecates them. This PR lets the app cap what a sampling handler sees. #

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs: add primitive versioning problem statement](https://github.com/modelcontextprotocol/transports-wg/pull/74)

`modelcontextprotocol/transports-wg` · **open** · updated · 分数 78 · 上游时间 2026-12-04T18:49:56Z

入选依据：T1 watchlist; breaking: compatib; protocol: pagination。

> 上游摘录（未审读）：Clients can prepare calls from definitions that change before execution, and refreshing can return another incompatible catalog during a rollout. This problem statement covers tool, prompt, resource-template, and skill-content changes, along with paused calls, gateways, pagination, and requests that omit definition references. It records the required behavior and leaves tag scope, adoption, and enforcement open. The

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Honor CLI auth overrides for configured HTTP transports](https://github.com/PrefectHQ/fastmcp/pull/6970)

`PrefectHQ/fastmcp` · **closed** · new · 分数 76 · 上游时间 2026-12-02T15:07:02Z

入选依据：T1 watchlist; security: oauth, token; protocol: transport, sse。

> 上游摘录（未审读）：## Description CLI auth overrides are lost when a discovered server already has an HTTP/SSE transport: '--auth none' still sends its configured bearer auth, while omitting '--auth' replaces that bearer with default OAuth. Clear the transport's auth handler for an explicit disable, and preserve configured non-OAuth auth when no override is supplied. Configured OAuth keeps the CLI's encrypted token storage behavior. Fo

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Disable the Streamable HTTP read timeout so timed-out calls stop poisoning the session](https://github.com/PrefectHQ/fastmcp/pull/7042)

`PrefectHQ/fastmcp` · **closed** · new · 分数 76 · 上游时间 2026-12-04T01:05:29Z

入选依据：T1 watchlist; security: poison; protocol: transport, streamable, timeout。

> 上游摘录（未审读）：Over Streamable HTTP, a tool call that runs past 300 seconds leaves the client unusable. The transport set the httpx read timeout to 'max(300, read\_timeout\_seconds)', so with 'Client(timeout=300)' the session timeout and httpx's 'ReadTimeout' fired together, and a per-call timeout above 300 seconds never even reached the session — httpx fired first at 300. Either way the ended response stream reads as a dead connecti

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(agent): keep scanner credentials out of logs, task params, and argv](https://github.com/Tencent/AI-Infra-Guard/pull/848)

`Tencent/AI-Infra-Guard` · **open** · new · 分数 76 · 上游时间 2026-12-02T22:44:38Z

入选依据：T1 watchlist; security: security, authorization; protocol: sse。

> 上游摘录（未审读）：## Summary Scanner credentials (model API keys and MCP custom headers, which are usually 'Authorization' / 'X-Api-Key') leaked through four separate channels: 1. \*\*Command log.\*\* 'utils.RunCmdWithContext' logged the whole command at Info level, and the MCP / Skill / Agent / Prompt-Security tasks passed '--api\_key', '--eval\_api\_key', '-k' and '--header K:V' in argv. 2. \*\*Dispatch log.\*\* 'dispatchTask' logged the whole

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(oauth): make stdio token refresh waits cancellable](https://github.com/github/github-mcp-server/pull/3893)

`github/github-mcp-server` · **open** · updated · 分数 76 · 上游时间 2026-12-04T22:26:34Z

入选依据：T1 watchlist; security: oauth, authorization, token; protocol: stdio, cancel。

> 上游摘录（未审读）：## Summary Let canceled stdio MCP requests stop waiting for an OAuth token refresh. Concurrent requests can still receive the result of the same refresh and reuse the rotated credentials. ## Why When the session token expired, the stdio tool guard called 'HasToken', which synchronously called 'oauth2.TokenSource.Token'. Authorization resume and the outbound bearer provider could enter the same path. The source uses a

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

## 发布与安全公告

显示 15 / 81 条；全部数据见当日 JSON。

### [1.0.8](https://github.com/modelcontextprotocol/inspector/releases/tag/1.0.8)

`modelcontextprotocol/inspector` · **published** · new · 分数 129 · 上游时间 2026-12-05T06:25:29Z

入选依据：T1 watchlist; breaking: deprecat; security: security, ghsa-; protocol: protocol; release。

> 上游摘录（未审读）：## What's Changed ### v1.x security fixes 1.0.8 is a security release for the deprecated v1 line. Upgrade with 'npx @modelcontextprotocol/inspector@v1-latest', or move to v2 ('@latest'). \* \*\*The MCP App sandbox proxy delivers host messages only to a frame on its own origin.\*\* It previously forwarded them to the app frame whatever page that frame was showing. (\[GHSA-v2hc-926m-x3hr\](https://github.com/modelcontextproto

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Auth providers drop required\_scopes when a custom token\_verifier is passed](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-cvvj-vqcj-pr6v)

`PrefectHQ/fastmcp` · **published** · new · 分数 101 · 上游时间 2026-12-02T16:28:03Z

入选依据：T1 watchlist; security: token; protocol: sse; advisory。

> 上游摘录（未审读）：## Summary Several FastMCP auth providers accept both 'required\_scopes' and a custom 'token\_verifier': 'AuthKitProvider' (WorkOS), 'SupabaseProvider', 'KeycloakAuthProvider', 'ScalekitProvider', 'DescopeProvider' and 'Auth0MCPProvider'. When a custom 'token\_verifier' was passed, 'RemoteAuthProvider' took its required scopes from the verifier alone. The provider's own 'required\_scopes' was silently dropped, so it was

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [cli@4.0.0](https://github.com/getsentry/toolkit/releases/tag/cli%404.0.0)

`getsentry/toolkit` · **published** · new · 分数 89 · 上游时间 2026-12-04T06:32:42Z

入选依据：T2 watchlist; security: security; protocol: transport; release。

> 上游摘录（未审读）：The release tightens CLI security and targeting, changes authentication and upload workflows, expands documentation, and updates transport and upgrade behavior. ### New Features ✨ CLI, documentation, HTTP, Local, MCP, and installation updates expand setup, caching, privacy controls, developer integrations, and platform guidance. #### CLI CLI wizards add setup choices and non-interactive controls across Apple, Android

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [mcp-server-git: a filter defined in an include file that a git command creates is run by that command's own child processes (git\_commit autostash, git\_merge with pull.twohead=resolve)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-vv37-2wgg-9rq6)

`modelcontextprotocol/servers` · **published** · new · 分数 89 · 上游时间 2026-12-05T09:39:02Z

入选依据：T2 watchlist; security: ghsa-; protocol: sse; advisory。

> 上游摘录（未审读）：### Summary This is a residual of GHSA-9vjp-x34c-xg6v, at 2026.11.27 (tag v2.6.0, commit b502fd9f, which was also 'main' when it was verified on 2026-11-28). 'harden\_repo' lists the drivers a repository's configuration defines and empties each by name in the environment. Since 2026.11.18, '\_rewrite\_tree' lists them again after a git command that writes the working tree, because that command may have created a file th

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Cedar list filtering skipped for results delivered on the SSE event stream](https://github.com/stacklok/toolhive/security/advisories/GHSA-frcx-r7g4-25m6)

`stacklok/toolhive` · **published** · new · 分数 89 · 上游时间 2026-12-02T16:12:30Z

入选依据：T2 watchlist; security: authorization; protocol: transport, sse; advisory。

> 上游摘录（未审读）：### Summary With Cedar authorization, ToolHive filters the results of 'tools/list', 'prompts/list', 'resources/list', 'resources/templates/list' and 'skills/list', so a client sees only the entries its policy lets it use. On the legacy HTTP+SSE transport, the server answers each POST with '202 Accepted' and sends the result on the event stream the client opened with a GET. The authorization middleware filtered only P

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Integer arguments from vMCP code mode bypass Cedar decimal forbid rules](https://github.com/stacklok/toolhive/security/advisories/GHSA-ph3p-52h9-v9vc)

`stacklok/toolhive` · **published** · new · 分数 89 · 上游时间 2026-12-04T10:26:07Z

入选依据：T2 watchlist; security: authorization; protocol: sse; advisory。

> 上游摘录（未审读）：### Summary vMCP code mode ('codeMode', opt-in) lets a client run a Starlark script that calls the backend tools it can see. When a tool argument arrives as a JSON number over HTTP, ToolHive gives it to Cedar as a 'decimal'. docs/authz.md recommends comparing numeric arguments with 'decimal(...)' for that reason. A script, however, passed integers to authorization as Go 'int64', which Cedar receives as a 'Long'. A 'L

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Case-variant argument names in vMCP code mode bypass Cedar forbid rules](https://github.com/stacklok/toolhive/security/advisories/GHSA-rc59-8pgw-8cg5)

`stacklok/toolhive` · **published** · new · 分数 89 · 上游时间 2026-12-04T10:26:06Z

入选依据：T2 watchlist; security: authorization; protocol: sse; advisory。

> 上游摘录（未审读）：### Summary vMCP code mode ('codeMode', opt-in) lets a client run a Starlark script that calls the backend tools it can see. Arguments a script passed to a tool reached Cedar authorization without the check the HTTP 'tools/call' path applies to member names. A script could pass two arguments whose names differ only in letter case, such as 'path' and 'Path'. Cedar evaluated one of them as 'context.arg\_path', while a b

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v3.4.12: Old Faithful](https://github.com/PrefectHQ/fastmcp/releases/tag/v3.4.12)

`PrefectHQ/fastmcp` · **published** · new · 分数 81 · 上游时间 2026-12-02T02:10:39Z

入选依据：T1 watchlist; security: oauth, authorization, token; release。

> 上游摘录（未审读）：This release backports three fixes to the 3.x line. Tool names and descriptions are now quoted safely in generated SKILL.md files, provider 'required\_scopes' are kept when you pass a custom token verifier, and 'OAuth' clients with a pre-registered 'client\_id' can pass 'issuer' so their credentials are only sent to that authorization server; set 'issuer' to get this protection, since upgrading alone does not turn it o

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v3.4.13: Spelling Bee](https://github.com/PrefectHQ/fastmcp/releases/tag/v3.4.13)

`PrefectHQ/fastmcp` · **published** · new · 分数 81 · 上游时间 2026-12-04T18:14:26Z

入选依据：T1 watchlist; security: authorization; release。

> 上游摘录（未审读）：This release backports one fix to the 3.x line. Resource reads through a mount or proxy now resolve other spellings of a URI, such as 'docs://reports/q%33', to the URI the template forwards before authorization, so that resource's visibility, 'auth' and 'AuthMiddleware' rules apply. All 3.x users who mount or proxy servers with gated resources are encouraged to upgrade. Thanks to our 2 contributors, including 1 first

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [A percent-encoded or fragment-suffixed URI reads a resource the gateway denies (resource authorization and the GHSA-7xgj shadow guard compare the raw URI string)](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-53cj-f5h2-r9x2)

`PrefectHQ/fastmcp` · **published** · new · 分数 81 · 上游时间 2026-12-04T18:17:40Z

入选依据：T1 watchlist; security: ghsa-, authorization; advisory。

> 上游摘录（未审读）：\*\*Affected:\*\* 'fastmcp' 4.1.8 (latest stable); also reproduced on 4.2.0a5. 'main' at 3083fd50 has the same code. A server that mounts or proxies a backend; a single server with no mount or proxy is not affected. ### Summary On a gateway that 'mount's a backend (with or without a namespace) or wraps it with 'create\_proxy', a caller who is refused a concrete resource can still read it by changing the spelling of the UR

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Interactive 'OAuth' client sends a pre-registered 'client\_secret' to the authorization server chosen by the MCP server (sibling of GHSA-vqqp-x5qm-5qp4)](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-cj55-7cfm-qvf5)

`PrefectHQ/fastmcp` · **published** · new · 分数 81 · 上游时间 2026-12-02T16:28:01Z

入选依据：T1 watchlist; security: ghsa-, oauth, authorization; advisory。

> 上游摘录（未审读）：### Summary GHSA-vqqp-x5qm-5qp4 was fixed in 4.1.2 by adding 'issuer' to 'ClientCredentialsOAuthProvider' and 'PrivateKeyJWTOAuthProvider'. The interactive 'fastmcp.client.auth.OAuth' class also accepts pre-registered credentials ('OAuth(client\_id=..., client\_secret=...)'), but it has no 'issuer' parameter. The client record it builds therefore has 'issuer=None', and the MCP SDK reuses such a record with any authoriz

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [2.18.0](https://github.com/modelcontextprotocol/inspector/releases/tag/2.18.0)

`modelcontextprotocol/inspector` · **published** · new · 分数 81 · 上游时间 2026-12-05T03:12:16Z

入选依据：T1 watchlist; security: security, ghsa-; release。

> 上游摘录（未审读）：## What's Changed ### Security fixes \* \*\*The CLI, 'mcpdo' and the TUI now escape server-controlled terminal control characters\*\* (C0 escape sequences and C1 controls such as '\\x9b') in everything they print from a server: tool and server names, descriptions, results, resources and error messages. They are shown as visible escapes rather than sent to the terminal. (\[GHSA-2mr9-588x-f57x\](https://github.com/modelcontext

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [@cloudflare/codemode@0.5.7](https://github.com/cloudflare/agents/releases/tag/%40cloudflare/codemode%400.5.7)

`cloudflare/agents` · **published** · new · 分数 75 · 上游时间 2026-12-04T16:02:11Z

入选依据：T1 watchlist; protocol: schema; release。

> 上游摘录（未审读）：### Patch Changes - \[#3988\](https://github.com/cloudflare/agents/pull/3988) \['17862ac'\](https://github.com/cloudflare/agents/commit/17862ac99e4d9a9c73d1b48adfca68ca655c46c9) Thanks \[@mattzcarey\](https://github.com/mattzcarey)! - - 'codeMcpServer' no longer throws on Workers when an upstream tool declares an 'outputSchema'. - Types generated from JSON Schema group unions correctly, and a 'type' list such as '\["array",

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [agents@0.35.0](https://github.com/cloudflare/agents/releases/tag/agents%400.35.0)

`cloudflare/agents` · **published** · new · 分数 75 · 上游时间 2026-12-04T17:54:21Z

入选依据：T1 watchlist; protocol: sse; release。

> 上游摘录（未审读）：This release moves '@cloudflare/ai-chat' and '@cloudflare/think' onto a shared durable chat engine, raises the SQLite row limit to 8 MB, and replaces 'AiSdkHarness' with 'ThinkHarness' (including Code Mode support). It also adds typed CDP browser automation, multi-instance Tasks, Sessions and Streams, OpenTelemetry tracing for Pi, and updates to the Pi and OpenCode harnesses. ### Highlights - \*\*'ThinkHarness' and Cod

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [CLI and TUI print server-controlled C1 controls to the terminal](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-2mr9-588x-f57x)

`modelcontextprotocol/inspector` · **published** · new · 分数 75 · 上游时间 2026-12-05T05:06:25Z

入选依据：T1 watchlist; protocol: protocol; advisory。

> 上游摘录（未审读）：Our code review of modelcontextprotocol/inspector at commit 2069a1a4d8c777360621f4c90c04017012bd5fae (tag 2.17.0, current main HEAD, ahead\_by 0) found that the CLI and several TUI paths print server-controlled C1 control characters to the terminal. This is source review only; nothing was compiled or run. The Inspector writes tool names, descriptions, results, resource and prompt output, and other server text to the d

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

## 协议 / 工作组提交

显示 10 / 13 条；全部数据见当日 JSON。

### [Merge pull request #42 from modelcontextprotocol/paulc/sep3392-wif-wag-minimal](https://github.com/modelcontextprotocol/ext-auth/commit/f5f610f4db6440a6136747e146c1721d38df31c6)

`modelcontextprotocol/ext-auth` · **committed** · new · 分数 71 · 上游时间 2026-12-04T14:47:58Z

入选依据：T1 watchlist; protocol: protocol; proposal: extension。

> 上游摘录（未审读）：Merge pull request #42 from modelcontextprotocol/paulc/sep3392-wif-wag-minimal Add WIF extension based on WAG as experimental

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [chore: update who SEP automation counts as sponsors (#3610)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/0a263dea207861ac2366860090f035dfc834b2ca)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 71 · 上游时间 2026-12-01T20:45:12Z

入选依据：T1 watchlist; protocol: protocol; proposal: sep-。

> 上游摘录（未审读）：chore: update who SEP automation counts as sponsors (#3610) SEP automation decides who can sponsor by walking every team under 'steering-committee'. This lists the root teams explicitly: 'steering-committee', 'maintainers' and 'working-groups'. Working groups then count however the teams nest. Who can sponsor changes to fit the \[sponsor rules\](https://modelcontextprotocol.io/community/sep-guidelines#sponsors) better:

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Advertise WAG grant profile and fix security considerations reference](https://github.com/modelcontextprotocol/ext-auth/commit/8791a35e6738dda6b5d4671a445b5e998d503e6f)

`modelcontextprotocol/ext-auth` · **committed** · new · 分数 61 · 上游时间 2026-11-24T16:16:23Z

入选依据：T1 watchlist; security: security, oauth, authorization。

> 上游摘录（未审读）：Advertise WAG grant profile and fix security considerations reference Require the authorization server to include urn:ietf:params:oauth:grant-profile:wag in authorization\_grant\_profiles\_supported (WAG Section 8) alongside the jwt-bearer grant type, since the grant type alone does not identify WAG. Point the security considerations reference at WAG Section 10 using a stable anchor. Co-Authored-By: Claude Fable 5.1 Cla

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs: clarify opaque token validation in the authorization tutorial (#3537)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/e1effa02221f6406a7ae04940df16801c9e16351)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 61 · 上游时间 2026-12-03T17:43:05Z

入选依据：T1 watchlist; security: authorization, token。

> 上游摘录（未审读）：docs: clarify opaque token validation in the authorization tutorial (#3537) Updates the Opaque Tokens section of the authorization tutorial in both the 2026-07-28 and draft docs. - Recommends the authorization server's SDK or validation API first, and describes token introspection as an option instead of a requirement. - Moves the caveats about introspection credentials and optional response fields into notes. - List

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs: add agentgateway to the extension client matrix (#3617)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/123a3b3615887ae3d7694fda8adf49eba006b722)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 51 · 上游时间 2026-12-03T17:38:46Z

入选依据：T1 watchlist; proposal: extension。

> 上游摘录（未审读）：docs: add agentgateway to the extension client matrix (#3617) Adds \[agentgateway\](https://agentgateway.dev/) under Platforms and gateways, with MCP Apps, Enterprise Auth, Skills and Tasks. - MCP Apps: \[examples/mcp-apps\](https://github.com/agentgateway/agentgateway/tree/v1.8.1/examples/mcp-apps) - Enterprise Auth: the 'backendAuth.crossAppAccess' policy, \[examples/traffic-cross-app-access\](https://github.com/agentgat

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs: mark Events support for Postman in the client matrix (#3612)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/18d06a49c3adba764a6c4405b3464c63a6e944b8)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 51 · 上游时间 2026-12-02T00:29:32Z

入选依据：T1 watchlist; proposal: extension。

> 上游摘录（未审读）：docs: mark Events support for Postman in the client matrix (#3612) Postman announced that Postman App 12.39.0 and Postman CLI 1.95.0 support the Events extension with poll, push and webhook delivery, in MCP requests, Agent Mode and the CLI. Postman CLI 1.96.0 received events by push and by poll from the \[MCP Events Test Kitchen\](https://olaservo-mcp-events-test-kitchen.hf.space/), including a poll subscription resume

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs: fit the extension support matrix without horizontal scrolling (#3615)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/273df8106b3850e69649afc33730ce8da70d0a15)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 51 · 上游时间 2026-12-02T19:12:29Z

入选依据：T1 watchlist; proposal: extension。

> 上游摘录（未审读）：docs: fit the extension support matrix without horizontal scrolling (#3615) On a laptop the Events column of the extension support matrix is off screen. The horizontal scrollbar sits at the bottom of a long table, so it is easy to miss that the table continues (raised on Discord). Mintlify gives each table cell a 150px minimum width, so the seven columns need about 1090px in a content area about 640px wide. This PR:

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs: group the extension support matrix by kind of client (#3616)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/a9a45238191648195b4ebff61afe88d9dfdc0a8b)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 51 · 上游时间 2026-12-02T19:18:23Z

入选依据：T1 watchlist; proposal: extension。

> 上游摘录（未审读）：docs: group the extension support matrix by kind of client (#3616) Splits the extension support matrix into four tables with the same columns: - Host applications - Developer tools: Postman, MCPJam, MCP Inspector, mcpc - Frameworks and SDKs: fast-agent, mcp-use, Eve - Platforms and gateways: Archestra.AI Server authors usually want to know which apps their users run. Client builders want to know which frameworks they

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Fix markdown formatting](https://github.com/modelcontextprotocol/ext-auth/commit/1e987fe45e209ce8261a06007bb4dd679599fd14)

`modelcontextprotocol/ext-auth` · **committed** · new · 分数 41 · 上游时间 2026-11-24T16:16:23Z

入选依据：T1 watchlist; protocol: sse; proposal: extension; routine maintenance penalty。

> 上游摘录（未审读）：Fix markdown formatting Run prettier on the WIF extension document: collapse a double space and remove trailing whitespace so check:docs:format passes. Co-Authored-By: Claude Fable 5.1 Claude-Session: https://claude.ai/code/session\_01D8KpzWFaFSSDy53KgDEKFH

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Merge origin/main into paulc/sep3392-wif-wag-minimal](https://github.com/modelcontextprotocol/ext-auth/commit/16fc47ff5f36b5061c2aa7093296f40553cf8b46)

`modelcontextprotocol/ext-auth` · **committed** · new · 分数 35 · 上游时间 2026-12-04T14:05:40Z

入选依据：T1 watchlist。

> 上游摘录（未审读）：Merge origin/main into paulc/sep3392-wif-wag-minimal Resolve README.md conflict: keep both the DPoP Profile entry from main and the Workload Identity Federation entry from this branch under the Experimental list. Co-Authored-By: Claude Fable 5.1 Claude-Session: https://claude.ai/code/session\_01D8KpzWFaFSSDy53KgDEKFH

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
