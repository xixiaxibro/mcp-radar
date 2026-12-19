# MCP Radar · 2026-12-19 (UTC)

采集时间：2026-12-19T01:20:48+00:00 · 回看窗口：14 天。

这是公开来源的更新索引和选题素材，不是已经审读、复现的技术结论。标题和摘录来自上游；优先级由可见规则计算。

本次窗口内 824 条记录；本日累计 66 个新增/变更版本；失败端点 34 个；覆盖警告 1 个。

## 覆盖与限制

PR merged 表示代码进入分支，不代表已发布；release 不自动证明符合某协议版本。初次运行只建立窗口基线。

仅跟踪 watchlist 中公开仓库的 PR、指定仓库 issue/commit、release、公开安全公告和订阅源。未提供 API 的社区讨论、社交媒体和完整标准文档变更不在覆盖保证内。RSS 仅提供源当前保留的条目。

- 采集失败：`IBM/mcp-context-forge` / pulls — The read operation timed out
- 采集失败：`IBM/mcp-context-forge` / releases — The read operation timed out
- 采集失败：`PrefectHQ/fastmcp` / pulls — The read operation timed out
- 采集失败：`PrefectHQ/fastmcp` / releases — The read operation timed out
- 采集失败：`awslabs/mcp` / pulls — The read operation timed out
- 采集失败：`cloudflare/agents` / releases — The read operation timed out
- 采集失败：`cloudflare/workers-sdk` / pulls — The read operation timed out
- 采集失败：`getsentry/toolkit` / source — The read operation timed out
- 采集失败：`github/github-mcp-server` / pulls — The read operation timed out
- 采集失败：`github/github-mcp-server` / releases — The read operation timed out
- 采集失败：`microsoft/playwright-mcp` / pulls — The read operation timed out
- 采集失败：`microsoft/playwright-mcp` / releases — The read operation timed out
- 采集失败：`modelcontextprotocol/agents-wg` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/conformance` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/csharp-sdk` / releases — The read operation timed out
- 采集失败：`modelcontextprotocol/ext-apps` / releases — The read operation timed out
- 采集失败：`modelcontextprotocol/ext-auth` / issues — The read operation timed out
- 采集失败：`modelcontextprotocol/ext-skills` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/inspector` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/mcpb` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/modelcontextprotocol` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/php-sdk` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/python-sdk` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/registry` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/rust-sdk` / security-advisories — The read operation timed out
- 采集失败：`modelcontextprotocol/servers` / security-advisories — The read operation timed out
- 采集失败：`modelcontextprotocol/swift-sdk` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/transports-wg` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/typescript-sdk` / pulls — The read operation timed out
- 采集失败：`snyk/agent-scan` / pulls — The read operation timed out
- 采集失败：`snyk/agent-scan` / releases — The read operation timed out
- 采集失败：`sparfenyuk/mcp-proxy` / pulls — The read operation timed out
- 采集失败：`stacklok/toolhive` / pulls — The read operation timed out
- 采集失败：`stacklok/toolhive` / releases — The read operation timed out
- 覆盖提示：`modelcontextprotocol/agents-wg` / source — Repository renamed/redirected to modelcontextprotocol/agents-ig

## 重点 PR / 提案

显示 20 / 56 条；全部数据见当日 JSON。

### [feat(rmcp): support task status subscriptions by task ID](https://github.com/modelcontextprotocol/rust-sdk/pull/1702)

`modelcontextprotocol/rust-sdk` · **open** · new · 分数 80 · 上游时间 2026-12-18T16:21:58Z

入选依据：T2 watchlist; security: authorization; protocol: protocol, capabilit; proposal: specification, extension。

> 上游摘录（未审读）：Implement taskIds for subscriptions/listen under the \[Tasks extension\](https://tasks.extensions.modelcontextprotocol.io/specification/2026-07-28/tasks). Check the client capability, intersect the requested IDs with server support and handler acceptance, and enforce the acknowledgment on both ends. A defaulted handler hook allows request-specific authorization before acknowledgment. SubscriptionSink can send a Detaile

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(promptsecurity): report groups with no valid cases as not tested](https://github.com/Tencent/AI-Infra-Guard/pull/926)

`Tencent/AI-Infra-Guard` · **open** · new · 分数 76 · 上游时间 2026-12-18T07:51:06Z

入选依据：T1 watchlist; security: security, vulnerab; protocol: sse。

> 上游摘录（未审读）：## Summary In 'AIG-PromptSecurity/deepteam/red\_teamer/risk\_assessment.py', 'construct\_risk\_assessment\_overview()' set 'pass\_rate' to '0.0' for any vulnerability or attack method where no case produced a verdict, for example when every case errored or was marked unused. That is common when the target keeps hitting rate limits and the circuit breaker skips the remaining requests. 'get\_risk\_assessment\_json()' then repor

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Add related task IDs '\_meta' key](https://github.com/modelcontextprotocol/ext-tasks/pull/26)

`modelcontextprotocol/ext-tasks` · **open** · new · 分数 76 · 上游时间 2026-12-18T18:49:53Z

入选依据：T1 watchlist; security: authorization; protocol: protocol。

> 上游摘录（未审读）：Adds an optional 'io.modelcontextprotocol/relatedTaskIds' key to '\_meta' on task-supporting requests ('tools/call' today). A client uses it to name tasks the server already created that the new request relates to. The key is advisory. A server \*\*MAY\*\* ignore it entirely. The only server requirements are that any referenced task gets the same authorization check as 'tasks/get', and that the key is never treated as a r

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(filesystem): GHSA-rppc-7pwm-qf4p](https://github.com/modelcontextprotocol/servers/pull/5981)

`modelcontextprotocol/servers` · **merged** · new · 分数 74 · 上游时间 2026-12-18T05:21:28Z

入选依据：T2 watchlist; security: ghsa-; protocol: protocol; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #5980 ## Description The fix for GHSA-rppc-7pwm-qf4p, written and reviewed in the advisory's private fork. Details stay with the advisory until it is published. ## Server Details - Server: 'filesystem' ('@modelcontextprotocol/server-filesystem') - Changed: 'src/filesystem/lib.ts' and its tests, plus a patch changeset. The README is unchanged. ## Motivation and Context See the advisory, linked from #5980 (visib

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Streamable HTTP should note that MRTR retries can't be identified from request headers](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/3657)

`modelcontextprotocol/modelcontextprotocol` · **open** · updated · 分数 66 · 上游时间 2026-12-18T23:32:06Z

入选依据：T1 watchlist; protocol: protocol, transport, streamable; proposal: specification。

> 上游摘录（未审读）：### What's broken? The spec doesn't cover a case it clearly should ### Where in the spec or docs? https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http#server-validation ### What should happen? The docs should say that the standard request headers don't identify MRTR retries. For example, a note in Server Validation, next to the existing note about intermediaries that enforce polic

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Schema reference: no example for PromptArgument](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/3666)

`modelcontextprotocol/modelcontextprotocol` · **open** · new · 分数 66 · 上游时间 2026-12-18T10:38:23Z

入选依据：T1 watchlist; protocol: protocol, schema; proposal: specification。

> 上游摘录（未审读）：### What's broken? A docs page is missing or a link is broken ### Where in the spec or docs? https://modelcontextprotocol.io/specification/draft/schema#promptargument ('PromptArgument' in 'schema/draft/schema.ts') ### What should happen? Per CONTRIBUTING.md ("Schema examples"), types without an example can get one. 'PromptArgument' should have its own example, showing an argument with a human-readable 'title'. No cur

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(auth): reject an empty client\_id in dynamic client registration](https://github.com/modelcontextprotocol/rust-sdk/pull/1696)

`modelcontextprotocol/rust-sdk` · **open** · new · 分数 64 · 上游时间 2026-12-18T03:12:27Z

入选依据：T2 watchlist; security: authorization; protocol: transport。

> 上游摘录（未审读）：Fixes #1689. A registration response of \\'201 Created\\' with \\'{"client\_id": ""}\\' was accepted by \\'AuthorizationManager::register\_client\\': it stored the empty identifier and configured the client, and the caller only saw the problem later at authorize time. RFC 7591 section 3.2.1 requires a client identifier in a successful registration response. \\'register\_client\\' now returns \\'AuthError::RegistrationFailed\\' be

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [feat(auth): complete a code exchange only for the server the authorization started with](https://github.com/modelcontextprotocol/rust-sdk/pull/1703)

`modelcontextprotocol/rust-sdk` · **open** · new · 分数 64 · 上游时间 2026-12-18T15:41:38Z

入选依据：T2 watchlist; security: authorization, token; protocol: transport。

> 上游摘录（未审读）：Follows #1677. That PR recorded which authorization server stored credentials came from. This one does the same for a pending authorization, so the tokens from a code exchange are always saved for the server the authorization URL was built for. ## A callback is completed by the client that started it 'get\_authorization\_url' now records the configured client's token endpoint and issuer in 'StoredAuthorizationState'. '

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Bind a sealed 'requestState' to the principal it was issued to](https://github.com/modelcontextprotocol/ruby-sdk/pull/791)

`modelcontextprotocol/ruby-sdk` · **merged** · updated · 分数 60 · 上游时间 2026-12-18T16:10:30Z

入选依据：T3 watchlist; security: security, audience; proposal: sep-; merged implementation; verify release separately。

> 上游摘录（未审读）：## Motivation and Context 'MCP::Server::RequestStateSecurity' seals the SEP-2322 'requestState' echo and binds it to an expiry, the originating method and target, a digest of the arguments, and an optional audience. It does not bind the caller. On a server with more than one user, a state sealed while one principal called a tool is therefore unsealed when another principal sends the same method, target and arguments

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [feat(draft): add result/inputRequests/error on CreateTaskResult](https://github.com/modelcontextprotocol/ext-tasks/pull/40)

`modelcontextprotocol/ext-tasks` · **merged** · updated · 分数 56 · 上游时间 2026-12-18T18:55:33Z

入选依据：T1 watchlist; proposal: sep-, extension; merged implementation; verify release separately。

> 上游摘录（未审读）：This SEP recommends that a 'CreateTaskResult' whose initial 'status' is '"completed"', '"input\_required"', or '"failed"' carry the same 'result', 'inputRequests', or 'error' field that status carries in a 'tasks/get' response. ## Motivation and Context \[SEP-2663\](./2663-tasks-extension.md) allows a task to be created in any valid status, including '"completed"', '"input\_required"', and '"failed"'. But 'CreateTaskResu

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [feat(aspnetcore): add OAuth proxy for non-DCR providers](https://github.com/modelcontextprotocol/csharp-sdk/pull/1905)

`modelcontextprotocol/csharp-sdk` · **open** · updated · 分数 54 · 上游时间 2026-12-18T19:21:40Z

入选依据：T3 watchlist; security: oauth, authorization, pkce; protocol: protocol。

> 上游摘录（未审读）：## Summary Add an OAuth 2.1 proxy and Dynamic Client Registration facade to 'ModelContextProtocol.AspNetCore' for identity providers that do not support DCR. ## What changed - Add authorization-server metadata, protected-resource metadata, client registration, authorization, callback, and token endpoints. - Discover upstream OAuth endpoints through OIDC metadata. - Use separate S256 PKCE flows for the client-to-proxy

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Wire up auth/wif-jwt-bearer client conformance scenario](https://github.com/modelcontextprotocol/csharp-sdk/pull/2091)

`modelcontextprotocol/csharp-sdk` · **open** · updated · 分数 54 · 上游时间 2026-12-18T06:49:02Z

入选依据：T3 watchlist; security: oauth, authorization, token; protocol: sse, conformance。

> 上游摘录（未审读）：Refs #1770 ## Summary - Adds 'ConformanceOAuthHelpers.AcquireWorkloadIdentityTokenAsync', which discovers the authorization server and performs the RFC 7523 JWT-bearer grant using the scenario's 'valid\_jwt' as the assertion (token endpoint auth method 'none', as advertised by the scenario). - Routes 'auth/wif-jwt-bearer' through that helper in the conformance client. - Enables 'auth/wif-jwt-bearer' in 'ClientConforma

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(server): remap resource-not-found from tools/call and skills handlers](https://github.com/modelcontextprotocol/rust-sdk/pull/1705)

`modelcontextprotocol/rust-sdk` · **open** · new · 分数 54 · 上游时间 2026-12-18T21:54:29Z

入选依据：T2 watchlist; protocol: protocol; proposal: sep-。

> 上游摘录（未审读）：Fixes #1704 ## Motivation and Context For peers on 2026-07-28 or newer, SEP-2164 requires a 'RESOURCE\_NOT\_FOUND' (-32002) error to be sent as 'INVALID\_PARAMS' (-32602). 'ServerHandler::handle\_request' applies this once at the end via 'shape\_result\_for\_protocol\_version', but the 'tools/call', 'skills/list' and 'skills/get' arms used '?' on the handler result, so handler errors returned early and skipped the remap. 'Ro

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(git): GHSA-3vc8-qc33-7g2j](https://github.com/modelcontextprotocol/servers/pull/5979)

`modelcontextprotocol/servers` · **merged** · new · 分数 54 · 上游时间 2026-12-18T05:20:44Z

入选依据：T2 watchlist; security: ghsa-; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #5978 ## Description The fix for GHSA-3vc8-qc33-7g2j, written and reviewed in the advisory's private fork. Details stay with the advisory until it is published. ## Server Details - Server: 'git' ('mcp-server-git') - Changed: 'src/mcp\_server\_git/server.py', its tests, and the server's README ## Motivation and Context See the advisory, linked from #5978 (visible to its collaborators until publication). ## How Ha

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [chore: stamp Python CalVer versions for 2026.12.18](https://github.com/modelcontextprotocol/servers/pull/5986)

`modelcontextprotocol/servers` · **merged** · new · 分数 54 · 上游时间 2026-12-18T06:12:26Z

入选依据：T2 watchlist; security: token; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #5982 Stamps today's CalVer date onto the Python packages that changed since their last version bump: - mcp-server-fetch: 2026.12.11 -> 2026.12.18 - mcp-server-git: 2026.12.11 -> 2026.12.18 - mcp-server-time: 2026.12.5 -> 2026.12.18 Generated by the \*\*Prepare Python Release\*\* workflow. Nothing is published until a maintainer publishes a GitHub Release. > \[!NOTE\] > A push made with the workflow token starts no

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(agents/chat): drop stale preliminary output from interrupted tool parts](https://github.com/cloudflare/agents/pull/4107)

`cloudflare/agents` · **open** · updated · 分数 50 · 上游时间 2026-12-18T09:31:43Z

入选依据：T1 watchlist; protocol: schema。

> 上游摘录（未审读）：Fixes #4106 \*\*Cause\*\* 'interruptedToolPartAsError' ('packages/agents/src/chat/before-turn.ts', ~L165) spread the original part into the 'output-error' part, keeping 'output' and 'preliminary: true'. The AI SDK schema disallows 'output' in that state, so the whole assistant message fails validation. The chat host's fallback repair in 'packages/agents/src/chat/chat-host.ts' (~L1660) did the same. \*\*Change\*\* Both places

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Unknown ContentBlock types make the whole tool result unusable in every client](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/3624)

`modelcontextprotocol/modelcontextprotocol` · **open** · updated · 分数 50 · 上游时间 2026-12-19T00:51:21Z

入选依据：T1 watchlist; protocol: schema。

> 上游摘录（未审读）：### What's broken? If a tool result contains a single content block of a type the client doesn't recognize, the client loses the whole result, including a valid 'text' block next to it. The spec doesn't say how clients should handle an unknown 'ContentBlock' type, and the SDKs validate against the closed union in the schema. I ran one server against 32 MCP clients (TypeScript SDK v2 client, Python SDK, rmcp, Go SDK,

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Validate the csp origins and the domain of an MCP Apps template](https://github.com/modelcontextprotocol/ruby-sdk/pull/825)

`modelcontextprotocol/ruby-sdk` · **open** · new · 分数 50 · 上游时间 2026-12-18T16:19:58Z

入选依据：T3 watchlist; security: security; proposal: specification。

> 上游摘录（未审读）：## Motivation and Context 'MCP::Apps.resource\_meta' and 'MCP::Apps.html\_resource' took any non-empty String as a 'csp' origin. A host builds the Content Security Policy of the sandbox by joining the declared origins with spaces, as the reference policy of the specification does, so an entry such as '"https://api.example.com; script-src \*"' adds a directive of its own, and '"\*"' or '"'unsafe-inline'"' declares far mor

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [mcp: validate fallback protocol version when MCP-Protocol-Version is …](https://github.com/modelcontextprotocol/go-sdk/pull/1606)

`modelcontextprotocol/go-sdk` · **merged** · updated · 分数 48 · 上游时间 2026-12-18T13:26:27Z

入选依据：T2 watchlist; protocol: protocol, transport, streamable; merged implementation; verify release separately。

> 上游摘录（未审读）：fixes #1513 ### Problem When an HTTP POST omits the 'MCP-Protocol-Version' header, the Streamable HTTP transport previously skipped 'validateProtocolVersion' and fell back to '2025-03-26' unconditionally: - On servers whose 'ServerOptions.SupportedProtocolVersions' excludes '2025-03-26', header-less requests — including JSON-RPC batches and non-'initialize' stateless calls — were still served as '2025-03-26' instead

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [go.mod: update jsonschema-go to v0.4.4](https://github.com/modelcontextprotocol/go-sdk/pull/1612)

`modelcontextprotocol/go-sdk` · **merged** · updated · 分数 48 · 上游时间 2026-12-18T08:53:33Z

入选依据：T2 watchlist; protocol: schema; merged implementation; verify release separately。

> 上游摘录（未审读）：jsonschema-go v0.4.3 recurses without bound when it validates an instance against a schema with a non-consuming '$ref' cycle. So a server that sends such a 'requestedSchema' in 'elicitation/create' crashes the client with a fatal stack overflow once the elicitation handler accepts with content. v0.4.4 (google/jsonschema-go#94) reports the cycle as an error instead, and the client now answers with 'CodeInvalidParams'.

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

## 发布与安全公告

显示 6 / 6 条；全部数据见当日 JSON。

### [2.20.0](https://github.com/modelcontextprotocol/inspector/releases/tag/2.20.0)

`modelcontextprotocol/inspector` · **published** · new · 分数 101 · 上游时间 2026-12-18T07:43:20Z

入选依据：T1 watchlist; security: security, ghsa-; protocol: protocol; release。

> 上游摘录（未审读）：## What's Changed ### Security fixes \* \*\*An MCP App's file download now needs approval in the same view that asked for it.\*\* If the view navigates away while the download dialog is open, the dialog closes and nothing is downloaded (#3334). (\[GHSA-pm8r-w6jq-59hg\](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-pm8r-w6jq-59hg)) ### Other changes \* Correct stale web README, tsconfig and ReAuth

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v2.4.0](https://github.com/modelcontextprotocol/python-sdk/releases/tag/v2.4.0)

`modelcontextprotocol/python-sdk` · **published** · new · 分数 97 · 上游时间 2026-12-18T23:33:21Z

入选依据：T1 watchlist; security: oauth, token; proposal: extension; release。

> 上游摘录（未审读）：Version 2.4.0 adds four major features: - \*\*A new OAuth client.\*\* Pass 'auth=' to 'Client', and the SDK gets, stores and refreshes access tokens for you. It works in CLIs, background services and web applications with many users. - \*\*Skills.\*\* A server can publish Agent Skills alongside its tools, and a client can list and read them. - \*\*An expanded extensions API.\*\* An extension can define a request once for both th

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v1.8.37](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.37)

`modelcontextprotocol/registry` · **published** · new · 分数 75 · 上游时间 2026-12-18T13:16:19Z

入选依据：T1 watchlist; protocol: protocol; release。

> 上游摘录（未审读）：## What's Changed \* Forward aggregate sweep traffic to the coverage dashboard by @rdimitrov in https://github.com/modelcontextprotocol/registry/pull/2021 \* Promote registry v1.8.36 in moderation preview mode by @rdimitrov in https://github.com/modelcontextprotocol/registry/pull/2020 \* Corroborate GitHub bundle failures and preview MCPB cleanup by version by @rdimitrov in https://github.com/modelcontextprotocol/regist

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v1.8.38](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.38)

`modelcontextprotocol/registry` · **published** · new · 分数 75 · 上游时间 2026-12-18T23:48:58Z

入选依据：T1 watchlist; protocol: protocol; release。

> 上游摘录（未审读）：## What's Changed \* Promote registry v1.8.37 in moderation preview mode by @rdimitrov in https://github.com/modelcontextprotocol/registry/pull/2028 \* Verify hosted MCP alternatives in the signed registry sweep by @rdimitrov in https://github.com/modelcontextprotocol/registry/pull/2029 \*\*Full Changelog\*\*: https://github.com/modelcontextprotocol/registry/compare/v1.8.37...v1.8.38

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v2.9.0](https://github.com/modelcontextprotocol/servers/releases/tag/v2.9.0)

`modelcontextprotocol/servers` · **published** · new · 分数 63 · 上游时间 2026-12-18T07:16:33Z

入选依据：T2 watchlist; protocol: protocol; release。

> 上游摘录（未审读）：## Packages \| Package \| Version \| Registry \| In this release \| \| --- \| --- \| --- \| --- \| \| '@modelcontextprotocol/server-everything' \| '2.5.0' \| npm \| \*\*published\*\* \| \| '@modelcontextprotocol/server-filesystem' \| '2.5.0' \| npm \| \*\*published\*\* \| \| '@modelcontextprotocol/server-memory' \| '2.2.4' \| npm \| \*\*published\*\* \| \| '@modelcontextprotocol/server-sequential-thinking' \| '2.2.2' \| npm \| \*\*published\*\* \| \| 'mcp-server-

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [MCP Apps: ui/download-file approval executes after the view starts navigating away](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-pm8r-w6jq-59hg)

`modelcontextprotocol/inspector` · **published** · new · 分数 55 · 上游时间 2026-12-18T08:08:11Z

入选依据：T1 watchlist; advisory。

> 上游摘录（未审读）：### Summary 'bridge.ondownloadfile' in 'clients/web/src/components/elements/AppRenderer/createAppBridgeFactory.ts:485' uses a synchronous 'window.confirm' modal to approve 'ui/download-file' requests. If an MCP App initiates frame navigation while that dialog is open, the browser's native modal blocks execution of the host and same-site sandbox proxy, delaying the proxy's teardown signal ('mcpInspectorSandbox: "depar

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

## 协议 / 工作组提交

显示 4 / 4 条；全部数据见当日 JSON。

### [docs: add the official SDKs to the extension support matrix (#3668)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/e56928a15c03c18dfde8ab80ebbe024c0d39d3d8)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 51 · 上游时间 2026-12-19T01:15:00Z

入选依据：T1 watchlist; proposal: extension。

> 上游摘录（未审读）：docs: add the official SDKs to the extension support matrix (#3668) \_Requested by \*\*Max Isbey\*\* · \[Slack thread\](https://ant-mcp-oss.slack.com/archives/C0BDGKP4PC6/p1797640883252699)\_ \*\*Before:\*\* The "Frameworks and SDKs" table in the extension support matrix lists six third-party frameworks and none of the official MCP SDKs. \*\*After:\*\* The table has a row for each of the 10 official SDKs (TypeScript, Python, C#, Go,

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [feat: minor Agent Discovery spec tweaks (#33)](https://github.com/modelcontextprotocol/agents-ig/commit/5482e2726944398c192e5af7e40951a2328eac46)

`modelcontextprotocol/agents-wg` · **committed** · new · 分数 43 · 上游时间 2026-12-18T21:21:02Z

入选依据：T2 watchlist; protocol: protocol, conformance。

> 上游摘录（未审读）：feat: minor Agent Discovery spec tweaks (#33) Various minor refinements identified after reviewing https://github.com/modelcontextprotocol/conformance/pull/556.

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs: add Strands Agents, mcp-use Events and fast-agent Skills to the client matrix (#3664)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/4f01812225e7f3862d9ebf19de6b8e173e253102)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 35 · 上游时间 2026-12-19T01:37:07Z

入选依据：T1 watchlist。

> 上游摘录（未审读）：docs: add Strands Agents, mcp-use Events and fast-agent Skills to the client matrix (#3664) Adds an Events entry for mcp-use and a row for Strands Agents under Frameworks and SDKs, and moves fast-agent's Skills entry from Partial to a check. \*\*mcp-use, Events: Poll, webhook.\*\* Since '@mcp-use/client' 2.5.0 (\[#3211\](https://github.com/mcp-use/mcp-use/pull/3211)) the TypeScript HTTP connector declares 'io.modelcontextp

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs: link the Python SDK from the build-server and build-client tutorials (#3667)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/bc04ea5414bc26f3c895bbbc07411c7e525be033)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 35 · 上游时间 2026-12-19T01:14:47Z

入选依据：T1 watchlist。

> 上游摘录（未审读）：docs: link the Python SDK from the build-server and build-client tutorials (#3667) \_Requested by \*\*Max Isbey\*\* · \[Slack thread\](https://ant-mcp-oss.slack.com/archives/C0BDGKP4PC6/p1797640883252699)\_ \*\*Before:\*\* The Python tab of the Build an MCP server and Build an MCP client tutorials names the Python MCP SDK in its requirements list without linking to it. The Java, Kotlin and C# tabs link to their SDK documentation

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
