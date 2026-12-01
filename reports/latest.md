# MCP Radar · 2026-12-01 (UTC)

采集时间：2026-12-01T01:22:06+00:00 · 回看窗口：14 天。

这是公开来源的更新索引和选题素材，不是已经审读、复现的技术结论。标题和摘录来自上游；优先级由可见规则计算。

本次窗口内 373 条记录；本日累计 92 个新增/变更版本；失败端点 49 个；覆盖警告 1 个。

## 覆盖与限制

PR merged 表示代码进入分支，不代表已发布；release 不自动证明符合某协议版本。初次运行只建立窗口基线。

仅跟踪 watchlist 中公开仓库的 PR、指定仓库 issue/commit、release、公开安全公告和订阅源。未提供 API 的社区讨论、社交媒体和完整标准文档变更不在覆盖保证内。RSS 仅提供源当前保留的条目。

- 采集失败：`IBM/mcp-context-forge` / pulls — The read operation timed out
- 采集失败：`IBM/mcp-context-forge` / releases — The read operation timed out
- 采集失败：`IBM/mcp-context-forge` / security-advisories — The read operation timed out
- 采集失败：`PrefectHQ/fastmcp` / pulls — The read operation timed out
- 采集失败：`PrefectHQ/fastmcp` / releases — The read operation timed out
- 采集失败：`Tencent/AI-Infra-Guard` / source — The read operation timed out
- 采集失败：`awslabs/mcp` / source — The read operation timed out
- 采集失败：`cloudflare/agents` / source — The read operation timed out
- 采集失败：`cloudflare/workers-oauth-provider` / pulls — The read operation timed out
- 采集失败：`cloudflare/workers-sdk` / pulls — The read operation timed out
- 采集失败：`getsentry/toolkit` / pulls — The read operation timed out
- 采集失败：`github/github-mcp-server` / pulls — The read operation timed out
- 采集失败：`github/github-mcp-server` / releases — The read operation timed out
- 采集失败：`lastmile-ai/mcp-agent` / pulls — The read operation timed out
- 采集失败：`microsoft/playwright-mcp` / source — The read operation timed out
- 采集失败：`modelcontextprotocol/agents-wg` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/conformance` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/csharp-sdk` / releases — The read operation timed out
- 采集失败：`modelcontextprotocol/ext-apps` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/ext-apps` / releases — The read operation timed out
- 采集失败：`modelcontextprotocol/ext-auth` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/ext-skills` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/ext-tasks` / issues — Remote end closed connection without response
- 采集失败：`modelcontextprotocol/inspector` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/inspector` / releases — The read operation timed out
- 采集失败：`modelcontextprotocol/inspector` / security-advisories — The read operation timed out
- 采集失败：`modelcontextprotocol/java-sdk` / releases — The read operation timed out
- 采集失败：`modelcontextprotocol/mcpb` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/mcpb` / security-advisories — The read operation timed out
- 采集失败：`modelcontextprotocol/modelcontextprotocol` / issues — The read operation timed out
- 采集失败：`modelcontextprotocol/modelcontextprotocol` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/php-sdk` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/python-sdk` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/python-sdk` / releases — The read operation timed out
- 采集失败：`modelcontextprotocol/python-sdk` / security-advisories — The read operation timed out
- 采集失败：`modelcontextprotocol/registry` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/registry` / releases — The read operation timed out
- 采集失败：`modelcontextprotocol/registry` / security-advisories — The read operation timed out
- 采集失败：`modelcontextprotocol/ruby-sdk` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/swift-sdk` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/transports-wg` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/typescript-sdk` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/typescript-sdk` / releases — The read operation timed out
- 采集失败：`modelcontextprotocol/typescript-sdk` / security-advisories — The read operation timed out
- 采集失败：`snyk/agent-scan` / pulls — The read operation timed out
- 采集失败：`snyk/agent-scan` / releases — The read operation timed out
- 采集失败：`sparfenyuk/mcp-proxy` / pulls — The read operation timed out
- 采集失败：`stacklok/toolhive` / pulls — The read operation timed out
- 采集失败：`stacklok/toolhive` / releases — The read operation timed out
- 覆盖提示：`modelcontextprotocol/agents-wg` / source — Repository renamed/redirected to modelcontextprotocol/agents-ig

## 重点 PR / 提案

显示 20 / 81 条；全部数据见当日 JSON。

### [docs(ci): use versioned MCP spec links](https://github.com/modelcontextprotocol/rust-sdk/pull/1529)

`modelcontextprotocol/rust-sdk` · **open** · new · 分数 56 · 上游时间 2026-12-01T00:58:15Z

入选依据：T2 watchlist; breaking: compatib; protocol: negotiat; draft PR。

> 上游摘录（未审读）：Issue: There is documentation drift because the CI grabs instructions from a pinned spec. This PR replaces the hardcoded date in all 22 spec links with '{revision}' and instructs CI to use the negotiated revision for compatibility questions and the SDK README’s stable revision for current behavior.

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [feat(aspnetcore): add OAuth proxy for non-DCR providers](https://github.com/modelcontextprotocol/csharp-sdk/pull/1905)

`modelcontextprotocol/csharp-sdk` · **open** · new · 分数 54 · 上游时间 2026-11-29T06:37:15Z

入选依据：T3 watchlist; security: oauth, authorization, pkce; protocol: protocol。

> 上游摘录（未审读）：## Summary Add an OAuth 2.1 proxy and Dynamic Client Registration facade to 'ModelContextProtocol.AspNetCore' for identity providers that do not support DCR. ## What changed - Add authorization-server metadata, protected-resource metadata, client registration, authorization, callback, and token endpoints. - Discover upstream OAuth endpoints through OIDC metadata. - Use separate S256 PKCE flows for the client-to-proxy

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(auth): honor explicitly configured OAuth resource indicators](https://github.com/modelcontextprotocol/rust-sdk/pull/1113)

`modelcontextprotocol/rust-sdk` · **closed** · new · 分数 54 · 上游时间 2026-12-01T02:05:54Z

入选依据：T2 watchlist; security: oauth, authorization, audience; protocol: transport; draft PR。

> 上游摘录（未审读）：## Summary - Add 'AuthorizationManager::set\_resource(Option )' for applications that need to configure an explicit OAuth 2.0 resource indicator. - Use the configured audience consistently in the authorization URL, authorization-code exchange, and refresh-token requests. - Give explicit configuration precedence over protected-resource metadata while preserving the existing discovered-resource and MCP-endpoint fallback

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(service): keep peer messaging active during response drain](https://github.com/modelcontextprotocol/rust-sdk/pull/1524)

`modelcontextprotocol/rust-sdk` · **merged** · new · 分数 54 · 上游时间 2026-12-01T01:26:54Z

入选依据：T2 watchlist; security: token; merged implementation; verify release separately。

> 上游摘录（未审读）：An in-flight handler that reports progress after input EOF can block the response drain and lose its reply. The drain added in #759 waits for handler responses but stops polling peer messages and notification-send completions. This change keeps those paths running while output is still writable, without changing the public API. For an incoming ping with ID '1', a handler can now send progress token '7' and then retur

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [test(everything): pin that error paths carry no credential value](https://github.com/modelcontextprotocol/servers/pull/5702)

`modelcontextprotocol/servers` · **merged** · new · 分数 48 · 上游时间 2026-11-30T10:30:49Z

入选依据：T2 watchlist; protocol: sse; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #5646 ## Description Adds one new test file, 'src/everything/\_\_tests\_\_/error-path-secret-hygiene.test.ts', with the three characterization cases from #5646. Each plants a credential-like 'OPENAI\_API\_KEY' and asserts that the value appears nowhere in the whole serialized 'tools/call' result of: 1. the input-validation errors of 'get-structured-content' ('location: "Paris"') and 'get-annotated-message' ('message

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(everything): fall back to the default on an unusable gzip limit](https://github.com/modelcontextprotocol/servers/pull/5703)

`modelcontextprotocol/servers` · **merged** · new · 分数 48 · 上游时间 2026-11-30T09:56:16Z

入选依据：T2 watchlist; protocol: timeout; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #5642 ## Description 'GZIP\_MAX\_FETCH\_SIZE' and 'GZIP\_MAX\_FETCH\_TIME\_MILLIS' were parsed with 'Number(...)' at module load, so a value such as '10MB', '30s' or an empty string became 'NaN' (or '0'). Against 'NaN' the size cap never applies, and 'setTimeout(…, NaN)' fires after 1 ms, aborting every fetch. Following the maintainer decision on the issue (option a), a value that cannot be used as a limit now falls

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(filesystem): describe edit\_file's oldText matching rule in its schema](https://github.com/modelcontextprotocol/servers/pull/5704)

`modelcontextprotocol/servers` · **merged** · new · 分数 48 · 上游时间 2026-11-30T08:38:31Z

入选依据：T2 watchlist; protocol: schema; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #5688 ## Description 'edit\_file''s 'edits\[\].oldText' parameter description said '"Text to search for - must match exactly"', which contradicts the tool's own description (updated in #5379) and what the tool does. It now states the same rule: exact match, except line endings (LF or CRLF) never matter; with no exact match, a run of whole lines matches when each line is equal ignoring leading and trailing whitesp

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [test(memory): pin a save's behavior when the graph file path is a symlink](https://github.com/modelcontextprotocol/servers/pull/5705)

`modelcontextprotocol/servers` · **merged** · new · 分数 48 · 上游时间 2026-11-30T11:23:51Z

入选依据：T2 watchlist; protocol: transport; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #5644 ## Description Adds characterization tests for a memory graph file path that is itself a symlink, in a new file, 'src/memory/\_\_tests\_\_/graph-path-symlink.test.ts'. They pin two current behaviors, driven through an SDK 'Client' over the in-memory transport (the shared 'helpers.ts' harness): 1. \*\*Reads follow the link\*\*: a graph written at the link's target is read back through the link path by 'read\_graph

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [git: name the --repository in the server's instructions](https://github.com/modelcontextprotocol/servers/pull/5710)

`modelcontextprotocol/servers` · **merged** · new · 分数 48 · 上游时间 2026-11-30T10:42:39Z

入选依据：T2 watchlist; protocol: schema; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #5610 ## Description Implements the decision on #5610: when the git server is started with '--repository', its 'instructions' name the allowed repository, so a model has the exact 'repo\_path' string before its first call. 'repo\_path' stays required, with one input schema in every configuration. - 'server\_instructions(repository)' builds the text. It names the repository root as 'validate\_repo\_path' compares it

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(filesystem): ship the root LICENSE in the npm package and correct the README license section](https://github.com/modelcontextprotocol/servers/pull/5712)

`modelcontextprotocol/servers` · **merged** · new · 分数 48 · 上游时间 2026-11-30T08:38:44Z

入选依据：T2 watchlist; protocol: protocol; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #5639 ## Description '@modelcontextprotocol/server-filesystem''s 'package.json' says '"license": "SEE LICENSE IN LICENSE"', but the published tarball contains no 'LICENSE' (its 'files' allowlist is '\["dist"\]' and the package directory had none), and the README's license section said MIT only, contradicting the root 'LICENSE''s MIT → Apache-2.0 transition terms. This PR: - \*\*Ships the license.\*\* 'src/filesystem

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [chore: ship the root LICENSE in the everything, memory and sequential-thinking npm packages](https://github.com/modelcontextprotocol/servers/pull/5714)

`modelcontextprotocol/servers` · **merged** · new · 分数 48 · 上游时间 2026-11-30T09:07:20Z

入选依据：T2 watchlist; protocol: protocol; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #5700 > \*\*Stacked on #5712\*\* (#5639, the same fix for 'filesystem'). This PR's base is 'v2/fix/5639-filesystem-license-packaging'; once #5712 merges it is retargeted to 'v2/main' and caught up. ## Description '@modelcontextprotocol/server-everything', 'server-memory' and 'server-sequential-thinking' each declare '"license": "SEE LICENSE IN LICENSE"', but their tarballs ('files: \["dist"\]') shipped no 'LICENSE',

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [test(fetch): run Readability.js subprocesses under stretched budgets in tests](https://github.com/modelcontextprotocol/servers/pull/5721)

`modelcontextprotocol/servers` · **merged** · new · 分数 48 · 上游时间 2026-11-30T10:03:13Z

入选依据：T2 watchlist; protocol: sse, timeout; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #5658 Part of #5699 (Tracker: Fetch v2.7.0); #5658 is its only sub-issue. ## Description The fetch tests ran the Readability.js subprocesses (the 'node -v' probe, 'npm install' and the extraction) under their production timeouts (10 s, 120 s, 30 s). On a saturated machine a slow but healthy child outlasted them and was killed, so tests of something else entirely (stderr routing, simplification) failed on the w

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(docker): end every image on docker stop instead of killing it at the timeout](https://github.com/modelcontextprotocol/servers/pull/5725)

`modelcontextprotocol/servers` · **merged** · new · 分数 48 · 上游时间 2026-11-30T11:03:37Z

入选依据：T2 watchlist; protocol: streamable, stdio, timeout; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #5611 ## Description 'docker stop' now ends every image at once instead of being killed at the timeout (exit 137). Two fixes, chosen per image as the issue's "To decide" asks: - \*\*filesystem, sequentialthinking\*\* (TypeScript): the existing SIGINT/SIGTERM handlers (close the server, 'process.exit') were installed only on the Streamable HTTP path. They are now installed for stdio too, which is what the images ru

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Add client JSON-RPC message filters and custom request handlers](https://github.com/modelcontextprotocol/csharp-sdk/pull/2055)

`modelcontextprotocol/csharp-sdk` · **open** · new · 分数 44 · 上游时间 2026-11-29T21:38:12Z

入选依据：T3 watchlist; protocol: sse; proposal: sep-。

> 上游摘录（未审读）：Part of #2051 (addresses two of the SEP-3371 extensibility gaps for 'McpClient'). ## Summary ### 1. Client JSON-RPC message filters (stable) Adds incoming and outgoing JSON-RPC message filtering on 'McpClientOptions.Filters.Message', mirroring the server-side 'McpMessageFilters' / 'MessageContext' middleware pattern: - \*\*'McpClientFilters' / 'McpClientMessageFilters'\*\* ('McpClientOptions.Filters.Message.IncomingFilte

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [feat: Add support for SEP-2640 Skills extension](https://github.com/modelcontextprotocol/java-sdk/pull/1141)

`modelcontextprotocol/java-sdk` · **closed** · new · 分数 44 · 上游时间 2026-11-29T20:59:41Z

入选依据：T3 watchlist; protocol: schema; proposal: sep-, extension。

> 上游摘录（未审读）：Closes #1140 ## Motivation and Context Adds support for the SEP-2640 Skills extension. This enables Java MCP clients to discover and retrieve Agent Skills, and stateless Java MCP servers to advertise and serve them. The implementation adds the extension schema and endpoints ('skills/list', 'skills/get', and optional 'resources/directory/read'), client APIs, server registration APIs, manifest validation, documentation

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [feat!: implement SEP-2575 stateless MCP](https://github.com/modelcontextprotocol/kotlin-sdk/pull/985)

`modelcontextprotocol/kotlin-sdk` · **open** · updated · 分数 44 · 上游时间 2026-11-30T15:40:47Z

入选依据：T3 watchlist; protocol: streamable, sse; proposal: sep-。

> 上游摘录（未审读）：Implements SEP-2575 alongside the legacy handshake era. Closes #815 Closes #814 Closes #1047 Closes #1048 - Per-request '\_meta' envelope; 'resultType' on every result, cache hints ('ttlMs'/'cacheScope') - Error codes '-32020'/'-32021'/'-32022'; '-32002' no longer emitted - 'server/discover' (auto-registered); era-gated method registry - Modern Streamable HTTP: POST-only, sessionless, deferred SSE commit - Client vers

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [mcp: retire an ended listen when UnsubscribeHandler fails](https://github.com/modelcontextprotocol/go-sdk/pull/1558)

`modelcontextprotocol/go-sdk` · **open** · new · 分数 38 · 上游时间 2026-11-30T14:00:03Z

入选依据：T2 watchlist; protocol: cancel。

> 上游摘录（未审读）：When a 'subscriptions/listen' ends, its deferred 'endSubscription' call ran 'UnsubscribeHandler' with the listen's already-cancelled context and returned on the handler's error before removing the registration. A handler returning 'ctx.Err()' was enough to leave the listen registered, so 'ResourceUpdated' kept notifying it and stale entries accumulated across subscribe/unsubscribe cycles until the session disconnecte

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix: name speedPriority in its validation error](https://github.com/modelcontextprotocol/kotlin-sdk/pull/1149)

`modelcontextprotocol/kotlin-sdk` · **merged** · updated · 分数 38 · 上游时间 2026-11-30T12:13:12Z

入选依据：T3 watchlist; protocol: sse; merged implementation; verify release separately。

> 上游摘录（未审读）：Fixes #1081 'ModelPreferences' checks 'speedPriority' against the 0.0..1.0 range, but the error message names 'costPriority' (it was copied from the check above). A caller who passes a bad 'speedPriority' is told to fix the wrong field. Changes: - The 'speedPriority' check now says 'speedPriority must be in 0.0 <= x <= 1.0 value range'. - 'should reject ModelPreferences with invalid priority' now checks the message f

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(server): refuse request-scoped POSTs with unsupported media types](https://github.com/modelcontextprotocol/kotlin-sdk/pull/1220)

`modelcontextprotocol/kotlin-sdk` · **merged** · updated · 分数 38 · 上游时间 2026-11-30T15:32:19Z

入选依据：T3 watchlist; protocol: transport, streamable; merged implementation; verify release separately。

> 上游摘录（未审读）：## Why Follow-up to #985. Closes round-2 finding N3: 'mcpDualEraStreamableHttpEndpoint' reads, parses and routes the body before any header check. Legacy POSTs still get 406/415 from 'StreamableHttpServerTransport.handlePostRequest', but request-scoped (2026-07-28) POSTs skip that check. A 'prompts/list' with 'Accept: text/plain' and 'Content-Type: text/plain' gets 200 OK. ## What changed - The Accept/Content-Type ch

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(client): deliver JSON-RPC errors answered on HTTP 4xx to the caller](https://github.com/modelcontextprotocol/kotlin-sdk/pull/1222)

`modelcontextprotocol/kotlin-sdk` · **merged** · updated · 分数 38 · 上游时间 2026-11-30T15:12:49Z

入选依据：T3 watchlist; protocol: transport, streamable; merged implementation; verify release separately。

> 上游摘录（未审读）：## Why Follow-up to #985. Closes round-2 finding \*\*N2\*\*: after settling on '2026-07-28', every JSON-RPC error a server answers on HTTP 4xx ('400 / -32021 -32020 -32022', '404 / -32601') reached the caller as 'McpException(-32603, "Error while sending message: …")'. #1195 parsed the body only inside the 'server/discover' probe. ## What changed - 'StreamableHttpClientTransport.performSend': a 4xx whose body is a 'JSONR

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

## 发布与安全公告

显示 8 / 8 条；全部数据见当日 JSON。

### [Unbounded response\_types in DCR lets unauthenticated callers OOM vMCP](https://github.com/stacklok/toolhive/security/advisories/GHSA-5qvc-p8pv-v4rr)

`stacklok/toolhive` · **published** · new · 分数 69 · 上游时间 2026-11-30T14:53:49Z

入选依据：T2 watchlist; security: oauth, authorization; advisory。

> 上游摘录（未审读）：### Summary The embedded OAuth authorization server's dynamic client registration endpoint ('POST /oauth/register') accepted any number of repeated 'grant\_types' and 'response\_types' values and stored every repetition with the client. Registration needs no credentials, so a caller could fill each request body with repeated values and register clients until the hosting process ran out of memory. Found by Anthropic's O

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Uncapped pending authorizations let anyone exhaust authserver memory](https://github.com/stacklok/toolhive/security/advisories/GHSA-9g36-v347-4qg8)

`stacklok/toolhive` · **published** · new · 分数 69 · 上游时间 2026-11-30T14:53:48Z

入选依据：T2 watchlist; security: oauth, authorization; advisory。

> 上游摘录（未审读）：### Summary When the embedded OAuth authorization server is enabled, every 'GET /oauth/authorize' that names a registered client and redirect URI stores a pending authorization for 10 minutes, before any login or consent. The endpoint had no rate limit, and the stored values (such as 'state' and 'code\_challenge') were limited only by the HTTP server's 1 MiB request-line limit. Because a public client can register its

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Unauthenticated DCR requests exhaust CPU via RSA private keys in jwks](https://github.com/stacklok/toolhive/security/advisories/GHSA-w35h-j57v-qf63)

`stacklok/toolhive` · **published** · new · 分数 69 · 上游时间 2026-11-30T14:53:51Z

入选依据：T2 watchlist; security: oauth, authorization; advisory。

> 上游摘录（未审读）：### Summary A dynamic client registration request ('POST /oauth/register') to the embedded OAuth authorization server may carry an inline 'jwks'. The server decoded the whole key set with go-jose before rejecting private keys, and decoding a private RSA key validates and precomputes it, which is expensive. A caller with no credentials could send registrations with large private keys to burn the hosting process's CPU.

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v1.9.0](https://github.com/modelcontextprotocol/go-sdk/releases/tag/v1.9.0)

`modelcontextprotocol/go-sdk` · **published** · new · 分数 63 · 上游时间 2026-11-30T13:31:37Z

入选依据：T2 watchlist; protocol: protocol, negotiat; release。

> 上游摘录（未审读）：\_\*\*This release is equivalent to v1.9.0-pre.1. Thank you to those who tested the pre-release.\*\*\_ In this release we introduce fixes, hardening, and small API additions on top of \[v1.8.0\](https://github.com/modelcontextprotocol/go-sdk/releases/tag/v1.8.0). It adds no new protocol revision: '2026-07-28' remains the newest version the SDK negotiates. Most changes tighten spec compliance (standard JSON-RPC error codes, e

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v1.12.0](https://github.com/modelcontextprotocol/ruby-sdk/releases/tag/v1.12.0)

`modelcontextprotocol/ruby-sdk` · **published** · new · 分数 53 · 上游时间 2026-11-28T06:10:16Z

入选依据：T3 watchlist; protocol: transport, streamable; release。

> 上游摘录（未审读）：This release adds 'tools\_list\_handler', a block that returns the tools for a request, so the visible tools can depend on the caller. With 'stream\_request\_notifications: true', the Streamable HTTP transport delivers the notifications of an MCP 2026-07-28 request as they are emitted. The Changed entry rejects what earlier releases accepted under the exceptions described in \[VERSIONING.md\](VERSIONING.md): registering a

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Nested parallel() calls reset the step budget and the concurrency cap](https://github.com/stacklok/toolhive/security/advisories/GHSA-89h5-vjr4-wf8p)

`stacklok/toolhive` · **published** · new · 分数 43 · 上游时间 2026-11-30T14:53:46Z

入选依据：T2 watchlist; advisory。

> 上游摘录（未审读）：### Summary vMCP code mode limits each script with a step limit ('stepLimit'), Starlark's recursion check, a per-call concurrency cap for 'parallel()' ('parallelMaxConcurrency') and a 60-second deadline. 'parallel()' ran each callable on a new Starlark thread with an empty call stack and a fresh step budget derived from the full 'stepLimit', and the steps the children used were never charged back to the script. Calli

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Unrecovered panic in code mode parallel() worker crashes vMCP](https://github.com/stacklok/toolhive/security/advisories/GHSA-p48f-v9pv-x8vm)

`stacklok/toolhive` · **published** · new · 分数 43 · 上游时间 2026-11-30T14:53:47Z

入选依据：T2 watchlist; advisory。

> 上游摘录（未审读）：### Summary vMCP code mode runs the callables of a script's 'parallel()' call on worker goroutines. vMCP's panic recovery covers only the goroutine that handles the request, so a panic on one of these workers ended the whole vMCP process, and every client's requests with it. Code mode is off by default. Found by Anthropic's OSS scanner (finding 'ANT-2026-IFG1Y5YV'). ### Patches Fixed in \*\*v0.71.0\*\*. A panic in a 'par

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [parallel() runs callables concurrently over shared unfrozen Starlark state](https://github.com/stacklok/toolhive/security/advisories/GHSA-r2fh-h8qq-x5pf)

`stacklok/toolhive` · **published** · new · 分数 43 · 上游时间 2026-11-30T14:53:45Z

入选依据：T2 watchlist; advisory。

> 上游摘录（未审读）：### Summary vMCP code mode lets an MCP client run a Starlark script through the 'execute\_tool\_script' tool. The script's 'parallel()' builtin ran its callables on separate goroutines, but the callables could still read and write the same lists, dicts and data arguments, which were neither frozen nor locked. Starlark values are only safe to share between threads once they are frozen. A client could use this data race

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

## 协议 / 工作组提交

显示 3 / 3 条；全部数据见当日 JSON。

### [ci: run the bot jobs in environments (#3607)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/ee0965e9addda4975645f98aee5fbadfac3c9d8b)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 71 · 上游时间 2026-11-30T21:24:27Z

入选依据：T1 watchlist; protocol: lifecycle; proposal: sep-。

> 上游摘录（未审读）：ci: run the bot jobs in environments (#3607) Runs the two bot jobs in environments, so their keys can live there. - 'slash-commands.yml' uses a new 'mcp-commander' environment. - 'sep-lifecycle.yml' uses 'sep-automation - production', like 'sep-lifecycle-manual.yml' already does. 'deployment: false' keeps these jobs from adding a deployment record for every comment or label. It can't be combined with custom deploymen

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [build(deps-dev): bump mint from 4.3.75 to 4.3.96 (#3605)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/d0a2822daf2abd9b22c822a1e28af938b1a93320)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 59 · 上游时间 2026-11-30T21:25:08Z

入选依据：T1 watchlist; breaking: compatib; security: security; routine maintenance penalty。

> 上游摘录（未审读）：build(deps-dev): bump mint from 4.3.75 to 4.3.96 (#3605) Bumps \[mint\](https://github.com/orgs/mintlify) from 4.3.75 to 4.3.96. Commits See full diff in compare view \[!\[Dependabot compatibility score\](https://dependabot-badges.githubapp.com/badges/compatibility\_score?dependency-name=mint&package-manager=npm\_and\_yarn&previous-version=4.3.75&new-version=4.3.96)\](https://docs.github.com/en/github/managing-security-vulner

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [build(deps-dev): bump typescript-eslint from 8.73.0 to 8.74.0 (#3606)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/acc40cab59cd3ec98926b2e40fbcc18d9986c051)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 5 · 上游时间 2026-11-30T21:24:57Z

入选依据：T1 watchlist; routine maintenance penalty。

> 上游摘录（未审读）：build(deps-dev): bump typescript-eslint from 8.73.0 to 8.74.0 (#3606) Bumps \[typescript-eslint\](https://github.com/typescript-eslint/typescript-eslint/tree/HEAD/packages/typescript-eslint) from 8.73.0 to 8.74.0. Release notes Sourced from typescript-eslint's releases . v8.74.0 8.74.0 (2026-11-23) 🚀 Features ast-spec: tighten types of MethodDefinition ( #13075 ) ast-spec: tighten types of Property ( #13074 ) eslint-pl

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
