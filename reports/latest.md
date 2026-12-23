# MCP Radar · 2026-12-23 (UTC)

采集时间：2026-12-23T01:18:02+00:00 · 回看窗口：14 天。

这是公开来源的更新索引和选题素材，不是已经审读、复现的技术结论。标题和摘录来自上游；优先级由可见规则计算。

本次窗口内 1153 条记录；本日累计 350 个新增/变更版本；失败端点 31 个；覆盖警告 1 个。

## 覆盖与限制

PR merged 表示代码进入分支，不代表已发布；release 不自动证明符合某协议版本。初次运行只建立窗口基线。

仅跟踪 watchlist 中公开仓库的 PR、指定仓库 issue/commit、release、公开安全公告和订阅源。未提供 API 的社区讨论、社交媒体和完整标准文档变更不在覆盖保证内。RSS 仅提供源当前保留的条目。

- 采集失败：`IBM/mcp-context-forge` / pulls — The read operation timed out
- 采集失败：`PrefectHQ/fastmcp` / pulls — The read operation timed out
- 采集失败：`PrefectHQ/fastmcp` / releases — The read operation timed out
- 采集失败：`awslabs/mcp` / releases — Unterminated string starting at: line 1 column 52188 (char 52187)
- 采集失败：`awslabs/mcp` / security-advisories — The read operation timed out
- 采集失败：`cloudflare/agents` / releases — The read operation timed out
- 采集失败：`cloudflare/workers-sdk` / pulls — The read operation timed out
- 采集失败：`getsentry/toolkit` / pulls — The read operation timed out
- 采集失败：`getsentry/toolkit` / releases — Unterminated string starting at: line 1 column 549154 (char 549153)
- 采集失败：`github/github-mcp-server` / pulls — The read operation timed out
- 采集失败：`github/github-mcp-server` / releases — The read operation timed out
- 采集失败：`lastmile-ai/mcp-agent` / source — The read operation timed out
- 采集失败：`microsoft/playwright-mcp` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/agents-wg` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/conformance` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/ext-apps` / security-advisories — The read operation timed out
- 采集失败：`modelcontextprotocol/ext-auth` / issues — The read operation timed out
- 采集失败：`modelcontextprotocol/ext-auth` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/ext-tasks` / source — The read operation timed out
- 采集失败：`modelcontextprotocol/inspector` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/modelcontextprotocol` / commits — The read operation timed out
- 采集失败：`modelcontextprotocol/modelcontextprotocol` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/python-sdk` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/registry` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/registry` / releases — The read operation timed out
- 采集失败：`modelcontextprotocol/transports-wg` / releases — The read operation timed out
- 采集失败：`modelcontextprotocol/typescript-sdk` / pulls — The read operation timed out
- 采集失败：`snyk/agent-scan` / releases — The read operation timed out
- 采集失败：`sparfenyuk/mcp-proxy` / pulls — The read operation timed out
- 采集失败：`stacklok/toolhive` / pulls — The read operation timed out
- 采集失败：`stacklok/toolhive` / releases — The read operation timed out
- 覆盖提示：`modelcontextprotocol/agents-wg` / source — Repository renamed/redirected to modelcontextprotocol/agents-ig

## 重点 PR / 提案

显示 20 / 333 条；全部数据见当日 JSON。

### [fix(auth): stop a token endpoint from matching a recorded issuer](https://github.com/modelcontextprotocol/rust-sdk/pull/1709)

`modelcontextprotocol/rust-sdk` · **merged** · new · 分数 102 · 上游时间 2026-12-20T20:05:52Z

入选依据：T2 watchlist; breaking: breaking; security: authorization, token; protocol: transport; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #1708 ## Motivation and Context Stored credentials now match an authorization server by its 'issuer', or by its token endpoint only when its metadata has no 'issuer'. ## How Has This Been Tested? - \[x\] Automated unit / integration tests - \[x\] Tested manually - \[ \] Tested in a real application ## Breaking Changes None ## Types of changes - \[x\] Bug fix (non-breaking change which fixes an issue) - \[ \] New feature

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [(implementation): SEP-2207 - OIDC-flavored refresh token guidance](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/2874)

`modelcontextprotocol/modelcontextprotocol` · **closed** · new · 分数 92 · 上游时间 2026-12-19T14:02:20Z

入选依据：T1 watchlist; security: token; protocol: protocol; proposal: sep-。

> 上游摘录（未审读）：### Where was this agreed? https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2207 ### Description Implement \[SEP-2207\](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2207). - \[x\] modelcontextprotocol/typescript-sdk#2199 - \[x\] modelcontextprotocol/csharp-sdk#1632 - \[x\] modelcontextprotocol/go-sdk#940 - \[x\] modelcontextprotocol/java-sdk#1002 - \[ \] modelcontextprotocol/kotlin-sdk#806 -

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [SEP-991: dead link to the MCP authorization spec](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/3675)

`modelcontextprotocol/modelcontextprotocol` · **open** · new · 分数 92 · 上游时间 2026-12-21T10:49:54Z

入选依据：T1 watchlist; security: oauth, authorization; protocol: protocol; proposal: sep-, specification。

> 上游摘录（未审读）：The References section of SEP-991 ('seps/991-enable-url-based-client-registration-using-oauth-c.md', line 277, and the rendered 'docs/seps/991-\*.mdx') links "MCP Specification - Authorization" to 'https://modelcontextprotocol.org/docs/spec/authorization', which returns 404. A working target that keeps the original meaning is 'https://modelcontextprotocol.io/specification/2025-06-18/basic/authorization', the stable au

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix: harden OAuth DCR rejection cooldown, secret expiry, and relaunch refresh](https://github.com/modelcontextprotocol/swift-sdk/pull/500)

`modelcontextprotocol/swift-sdk` · **merged** · new · 分数 92 · 上游时间 2026-12-20T15:55:13Z

入选依据：T3 watchlist; breaking: breaking; security: oauth, token; protocol: negotiat, lifecycle; merged implementation; verify release separately。

> 上游摘录（未审读）：## Summary Follow-up hardening addressing post-merge review feedback on #486 (RFC 7591 dynamic client registration 'token\_endpoint\_auth\_method' negotiation and credential lifecycle). Zero breaking public API changes. ### Changes - \*\*Typed registration outcome & rejection cooldown ('OAuthClientRegistrar.swift', 'OAuthAuthorizer.swift')\*\*: - Replaced 'oauthError.detail != nil' caching heuristic with an internal 'OAuthC

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix: accept a resource path under a bare-origin resource](https://github.com/cloudflare/workers-oauth-provider/pull/450)

`cloudflare/workers-oauth-provider` · **open** · new · 分数 84 · 上游时间 2026-12-21T20:15:37Z

入选依据：T1 watchlist; breaking: migration; security: oauth, token。

> 上游摘录（未审读）：## Summary Fixes #430. A client that sends the URL it connects to ('https://example.com/mcp') as its RFC 8707 'resource' is no longer refused with 'invalid\_target' when the configured 'resourceMetadata.resource' is the bare origin 'https://example.com'. ## Problem The migration guide says a bare origin "covers every path", and protected routes under it are accepted. But '/authorize' and '/oauth/token' compared the re

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [spec(draft): allow blob: in the default img-src and media-src](https://github.com/modelcontextprotocol/ext-apps/pull/906)

`modelcontextprotocol/ext-apps` · **open** · updated · 分数 80 · 上游时间 2026-12-20T02:15:14Z

入选依据：T2 watchlist; security: security; protocol: protocol; proposal: specification。

> 上游摘录（未审读）：> \[!NOTE\] > Spec-only PR against the draft. No SDK or host code changes. ## What this changes Adds 'blob:' to the default 'img-src' and 'media-src', in both places the draft states them: - the restrictive default a host uses when 'ui.csp' is omitted (\[§Host Behavior\](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/draft/apps.mdx#host-behavior)) - the template in \[§4. Content Security Policy E

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [test(scan): pin the push-key machine identifier fallback order](https://github.com/snyk/agent-scan/pull/605)

`snyk/agent-scan` · **open** · new · 分数 78 · 上游时间 2026-12-21T11:22:49Z

入选依据：T1 watchlist; breaking: deprecat; protocol: sse。

> 上游摘录（未审读）：Pins the identifier a push-key scan sends: --machine-id, else the deprecated --control-identifier, else none (no hostname fallback; that is machine auth only). The backend's serial switch (invariant-mcp-scan-backend#928) relies on this order. --- > \[!NOTE\] > \*\*Low Risk\*\* > Test-only change that asserts existing CLI identifier resolution; no runtime behavior modified. > > \*\*Overview\*\* > Adds \*\*'test\_push\_key\_scan\_iden

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(vulstruct): evaluate rules when version is empty so is\_internal still applies](https://github.com/Tencent/AI-Infra-Guard/pull/930)

`Tencent/AI-Infra-Guard` · **closed** · new · 分数 76 · 上游时间 2026-12-22T03:51:41Z

入选依据：T1 watchlist; security: security; protocol: sse。

> 上游摘录（未审读）：## Summary 'AdvisoryEngine.GetAdvisories' skipped 'AdvisoryEval' whenever 'version == ""', so the 'is\_internal' check was dead code for any fingerprint without a version extractor ('Clawdbot Gateway', 'mcp sse') and for products whose version extraction fails ('ollama', 'vllm', 'ray', 'Xinference', 'llmstudio'). Those 'is\_internal=="true"' deployment security tips fired even on loopback scans. Fix: rules are now alwa

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [MRTR url-mode: standardize the "still waiting" response (state-only InputRequiredResult) + retry/cancel guidance](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/2920)

`modelcontextprotocol/modelcontextprotocol` · **open** · new · 分数 76 · 上游时间 2026-12-21T09:29:44Z

入选依据：T1 watchlist; security: oauth; protocol: cancel, timeout, mrtr。

> 上游摘录（未审读）：## Summary For 'url'-mode elicitation under MRTR, the spec notes that a round-2 retry "may need to block until the request is fulfilled," but it does not define a bounded, non-blocking idiom for "not done yet," nor a timeout/cancel verb. ## Problem A server that brokers an out-of-band flow (OAuth consent, credential entry, payment, external approval) often should \*\*not\*\* hold the round-2 request open until the user f

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [chore: release v3.17.0](https://github.com/modelcontextprotocol/rust-sdk/pull/1710)

`modelcontextprotocol/rust-sdk` · **merged** · new · 分数 76 · 上游时间 2026-12-22T13:44:08Z

入选依据：T2 watchlist; breaking: compatib; protocol: protocol; merged implementation; verify release separately。

> 上游摘录（未审读）：## 🤖 New release \* 'rmcp-macros': 3.16.0 -> 3.17.0 \* 'rmcp': 3.16.0 -> 3.17.0 (✓ API compatible changes) Changelog ## 'rmcp-macros' ## \[3.17.0\](https://github.com/modelcontextprotocol/rust-sdk/compare/rmcp-macros-v3.16.0...rmcp-macros-v3.17.0) - 2026-12-22 ### Fixed - \*(macros)\* default server info to the caller's crate (\[#1711\](https://github.com/modelcontextprotocol/rust-sdk/pull/1711)) - \*(macros)\* honor cfg on to

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [SEP-1814: Caniuse-style Compatibility Matrix for MCP Clients (canimcp)](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/1814)

`modelcontextprotocol/modelcontextprotocol` · **open** · new · 分数 74 · 上游时间 2026-12-20T16:23:39Z

入选依据：T1 watchlist; breaking: compatib; proposal: sep-, proposal。

> 上游摘录（未审读）：\*\*Authors:\*\* Adam Jones (@domdomegg) \*\*Sponsor:\*\* TBD \*\*Type:\*\* Process \*\*Created:\*\* 2025-11-14 ## Abstract This SEP proposes creating a comprehensive, publicly accessible compatibility matrix for MCP client implementations, inspired by caniuse.com. The matrix would document which MCP features are supported by each major client, enabling server developers to make informed decisions and creating visibility that encour

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(auth): honor redirect\_uri in OAuthState::request\_scope\_upgrade](https://github.com/modelcontextprotocol/rust-sdk/pull/1652)

`modelcontextprotocol/rust-sdk` · **merged** · updated · 分数 74 · 上游时间 2026-12-21T19:45:14Z

入选依据：T2 watchlist; security: oauth, authorization, token; protocol: transport; merged implementation; verify release separately。

> 上游摘录（未审读）：## Summary Fixes #1627. 'OAuthState::request\_scope\_upgrade' validated the supplied 'redirect\_uri' and stored it on 'OAuthState::Session(AuthorizationSession)', but both 'AuthorizationManager::request\_scope\_upgrade' and 'AuthorizationManager::exchange\_code\_for\_token' continued to use the base client metadata redirect URI rather than overriding it per authorization round. As a result, an upgraded consent flow on a diff

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [feat(auth): complete a code exchange only for the server the authorization started with](https://github.com/modelcontextprotocol/rust-sdk/pull/1703)

`modelcontextprotocol/rust-sdk` · **merged** · updated · 分数 74 · 上游时间 2026-12-20T18:16:37Z

入选依据：T2 watchlist; security: authorization, token; protocol: transport; merged implementation; verify release separately。

> 上游摘录（未审读）：Follows #1677. That PR recorded which authorization server stored credentials came from. This one does the same for a pending authorization, so the tokens from a code exchange are always saved for the server the authorization URL was built for. ## A callback is completed by the client that started it 'get\_authorization\_url' now records the configured client's token endpoint and issuer in 'StoredAuthorizationState'. '

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [feat(auth): require the callback issuer when authorization is on another origin](https://github.com/modelcontextprotocol/rust-sdk/pull/1717)

`modelcontextprotocol/rust-sdk` · **merged** · new · 分数 74 · 上游时间 2026-12-21T22:17:26Z

入选依据：T2 watchlist; security: authorization; protocol: transport; merged implementation; verify release separately。

> 上游摘录（未审读）：Follows #1703. That PR completes a code exchange only for the client the authorization started with. This one makes sure that client checks the callback 'iss' whenever the authorization endpoint is on another origin than the issuer. ## When the callback must carry 'iss' 'configure\_client' now sets 'client\_requires\_issuer' when either: - the metadata advertises 'authorization\_response\_iss\_parameter\_supported', as befo

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(everything): bind a 2025-era HTTP session to the principal that initialized it](https://github.com/modelcontextprotocol/servers/pull/5999)

`modelcontextprotocol/servers` · **merged** · new · 分数 74 · 上游时间 2026-12-20T06:15:31Z

入选依据：T2 watchlist; security: token; protocol: transport, streamable; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #5988 ## Description With 'MCP\_AUTH\_TOKENS' set, 'everything''s 2025-era Streamable HTTP sessions were selected by 'Mcp-Session-Id' alone, so any authenticated principal holding another's session ID could call on that session, open its stream or end it. Each session now records the principal that initialized it. 'POST', 'GET' and 'DELETE' on '/mcp' all find a session through one lookup ('ownTransport'), which

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [chore: release v3.17.1](https://github.com/modelcontextprotocol/rust-sdk/pull/1737)

`modelcontextprotocol/rust-sdk` · **open** · new · 分数 66 · 上游时间 2026-12-22T14:13:55Z

入选依据：T2 watchlist; breaking: compatib; protocol: protocol。

> 上游摘录（未审读）：## 🤖 New release \* 'rmcp-macros': 3.17.0 -> 3.17.1 \* 'rmcp': 3.17.0 -> 3.17.1 (✓ API compatible changes) Changelog ## 'rmcp-macros' ## \[3.17.0\](https://github.com/modelcontextprotocol/rust-sdk/compare/rmcp-macros-v3.16.0...rmcp-macros-v3.17.0) - 2026-12-22 ### Fixed - \*(macros)\* default server info to the caller's crate (\[#1711\](https://github.com/modelcontextprotocol/rust-sdk/pull/1711)) - \*(macros)\* honor cfg on to

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [feat(guard): recognise hooks that read their values from config file](https://github.com/snyk/agent-scan/pull/581)

`snyk/agent-scan` · **merged** · updated · 分数 66 · 上游时间 2026-12-21T12:34:55Z

入选依据：T1 watchlist; security: token; merged implementation; verify release separately。

> 上游摘录（未审读）：## Summary This prepares the way for #564. It lets a release cut from main handle hooks written by #564, so it's safe to roll back to after #564 ships. #564 moves the hook values into 'snyk-agent-guard.conf' next to the scripts and writes hook commands without them ('bash ' /snyk-agent-guard.sh' --client claude-code'). Today's detection only matches commands carrying 'PUSH\_KEY=' / 'ADS\_TOKEN\_COMMAND=' / '-PushKey' /

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(aws-network-mcp-server): pass NextToken when paginating TGW route tables](https://github.com/awslabs/mcp/pull/5225)

`awslabs/mcp` · **closed** · updated · 分数 64 · 上游时间 2026-12-20T01:09:33Z

入选依据：T2 watchlist; security: token; protocol: sse, pagination。

> 上游摘录（未审读）：Fixes #4692 ## Summary ### Changes In 'get\_all\_tgw\_routes', the loop that follows 'NextToken' for 'DescribeTransitGatewayRouteTables' re-sent the first request without the token. With a paginated response it would ask for page one forever. It now passes 'NextToken=tg\_rt\_resp\['NextToken'\]' on each follow-up call. The existing 'test\_get\_all\_tgw\_routes\_pagination' didn't catch this, because its mock returned page two on

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix: report transport failures through the server configuration](https://github.com/modelcontextprotocol/ruby-sdk/pull/821)

`modelcontextprotocol/ruby-sdk` · **merged** · updated · 分数 64 · 上游时间 2026-12-19T06:14:53Z

入选依据：T3 watchlist; security: token; protocol: transport, streamable, stdio; merged implementation; verify release separately。

> 上游摘录（未审读）：## Motivation and Context A server built with its own 'configuration:' never saw the exceptions that the bundled transports catch. 'StdioTransport', 'StreamableHTTPTransport' and 'ServerSession#send\_peer\_cancellation' reported them to the global 'MCP.configuration.exception\_reporter', so with per-server configuration, as the configuration page describes for apps hosting several servers, failures such as a token verif

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [auth: restrict StoredCredentials::recorded\_for token\_endpoint fallback to missing issuer](https://github.com/modelcontextprotocol/rust-sdk/pull/1712)

`modelcontextprotocol/rust-sdk` · **closed** · new · 分数 64 · 上游时间 2026-12-20T18:00:39Z

入选依据：T2 watchlist; security: authorization, token; protocol: transport。

> 上游摘录（未审读）：Fixes #1708 ### Summary 'StoredCredentials::recorded\_for' currently checks 'issuer == Some(recorded) \|\| recorded == token\_endpoint'. When authorization server metadata includes an 'issuer', falling back to 'recorded == token\_endpoint' allows a different authorization server to restore or refresh stored credentials simply by setting its 'token\_endpoint' to a previously recorded issuer. ### Changes - Match 'recorded' a

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

## 发布与安全公告

显示 15 / 17 条；全部数据见当日 JSON。

### [v2.4.0 - New OAuth client, Skills, extensions API, and middleware](https://github.com/modelcontextprotocol/python-sdk/releases/tag/v2.4.0)

`modelcontextprotocol/python-sdk` · **published** · updated · 分数 117 · 上游时间 2026-12-19T12:58:27Z

入选依据：T1 watchlist; security: oauth; protocol: protocol; proposal: extension; release。

> 上游摘录（未审读）：## 🔐 New OAuth client, Skills, extensions API, and middleware 'mcp' 2.4.0 introduces a batteries-included OAuth client ('mcp.client.oauth'), provisional Agent Skills support, public extension points for custom protocol methods and middleware, and Python 3.15 support while dropping Python 3.10. '''console pip install --upgrade mcp==2.4.0 ''' - \*\*Batteries-included client OAuth in 'mcp.client.oauth'\*\* (\[#4136\](https://

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Malicious MCP server can make the FastMCP client call the wrong function, leading to code execution](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-c2xp-w798-5c6j)

`PrefectHQ/fastmcp` · **published** · new · 分数 101 · 上游时间 2026-12-22T05:13:50Z

入选依据：T1 watchlist; security: ghsa-; protocol: sse, schema; advisory。

> 上游摘录（未审读）：### Summary A malicious or compromised MCP server can send a JSON schema that makes the FastMCP client call one of its own internal functions with data the server chose. On 4.1.8 and later this was shown to lead to code execution in the client process. This bypasses the fix for GHSA-gpgx-58w2-xwwf. ### Details The client turns server-supplied JSON schemas into Python types. A reference back to the root schema ('"$ref

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v1.30.1 - Validation, OAuth, logging, and error handling fixes](https://github.com/modelcontextprotocol/python-sdk/releases/tag/v1.30.1)

`modelcontextprotocol/python-sdk` · **published** · new · 分数 101 · 上游时间 2026-12-21T13:21:10Z

入选依据：T1 watchlist; security: oauth, authorization, token; protocol: protocol; release。

> 上游摘录（未审读）：## ⚡ Maintenance fixes for validation, OAuth, logging, and error handling 'mcp' 1.30.1 is a maintenance release of the '1.x' line ('2.x' is the current stable line; '1.x' docs live at https://py.sdk.modelcontextprotocol.io/v1/). It speeds up Pydantic and OAuth scope validation, binds stored OAuth tokens to their issuing authorization server, avoids leaking unhandled server exception messages on the wire, and hardens

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [0.17.0](https://github.com/modelcontextprotocol/kotlin-sdk/releases/tag/0.17.0)

`modelcontextprotocol/kotlin-sdk` · **published** · new · 分数 97 · 上游时间 2026-12-22T16:59:43Z

入选依据：T3 watchlist; breaking: breaking; protocol: protocol; proposal: sep-, extension; release。

> 上游摘录（未审读）：## Description This release implements the stateless protocol of MCP 2026-07-28 (SEP-2575) next to the 'initialize' handshake, adds the experimental Skills extension (SEP-2640), reports unknown tools and resources as protocol errors, and requires Kotlin 2.3. ### Breaking Changes \*\*Result '\_meta' is a 'ResultMeta', and results gain 'resultType'\*\* by @devcrocod in \[#985\](https://github.com/modelcontextprotocol/kotlin-s

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [rmcp-v3.17.0](https://github.com/modelcontextprotocol/rust-sdk/releases/tag/rmcp-v3.17.0)

`modelcontextprotocol/rust-sdk` · **published** · new · 分数 89 · 上游时间 2026-12-22T13:53:18Z

入选依据：T2 watchlist; security: oauth, authorization; protocol: protocol; release。

> 上游摘录（未审读）：### Added - \*(auth)\* require the callback issuer when authorization is on another origin (\[#1717\](https://github.com/modelcontextprotocol/rust-sdk/pull/1717)) - \*(auth)\* complete a code exchange only for the server the authorization started with (\[#1703\](https://github.com/modelcontextprotocol/rust-sdk/pull/1703)) ### Fixed - \*(auth)\* honor redirect\_uri in OAuthState::request\_scope\_upgrade (\[#1652\](https://github.com

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [OAuth client can send its refresh token to the MCP server instead of the authorization server](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-7mhg-vrpr-rxvq)

`PrefectHQ/fastmcp` · **published** · new · 分数 81 · 上游时间 2026-12-22T05:14:00Z

入选依据：T1 watchlist; security: oauth, authorization, token; advisory。

> 上游摘录（未审读）：### Summary The FastMCP OAuth client could send its stored refresh token to the MCP server instead of the authorization server that issued it. ### Details When a client started with saved tokens, it did not yet know the authorization server's token endpoint. If the access token had expired, or expired before the client had discovered that endpoint, the client sent the refresh request to '/token' on the MCP server's o

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [OAuth routes accept request bodies of unlimited size](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-qj57-rjw3-rgx3)

`PrefectHQ/fastmcp` · **published** · new · 分数 81 · 上游时间 2026-12-22T05:13:57Z

入选依据：T1 watchlist; security: oauth, token; advisory。

> 上游摘录（未审读）：### Summary The OAuth routes that FastMCP builds itself did not limit the size of request bodies. An unauthenticated client could send very large requests and exhaust the server's memory or disk. ### Details FastMCP replaces some of the MCP SDK's OAuth routes with its own. The affected routes are '/token', '/authorize', '/register' and '/consent', depending on the auth provider and version. They read the request body

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fastmcp-ts: OpenAPI tool arguments can override configured headers, cookies and query parameters](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-wvqg-vchc-9hx9)

`PrefectHQ/fastmcp` · **published** · new · 分数 81 · 上游时间 2026-12-22T06:47:15Z

入选依据：T1 watchlist; security: authorization; advisory。

> 上游摘录（未审读）：## Summary 'createOpenAPIServer' in '@prefecthq/fastmcp-ts' let a tool caller set parts of the upstream HTTP request that the OpenAPI operation doesn't declare, including headers, cookies and query parameters configured by the server's author. - On an operation with no parameters and no body, an argument such as 'authorization\_\_header' set that header, replacing the value configured in 'client.headers' or 'client.aut

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Client-supplied Mcp-Session-Id header can select another user's session data](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-6hqr-xhrp-282v)

`PrefectHQ/fastmcp` · **published** · new · 分数 75 · 上游时间 2026-12-22T05:13:53Z

入选依据：T1 watchlist; protocol: sse; advisory。

> 上游摘录（未审读）：### Summary On servers that use authentication together with stateless HTTP or SSE, an authenticated user could send a chosen 'Mcp-Session-Id' header and work in another user's session data, including files stored by the 'FileUpload' app. ### Details When a connection had no session id issued by the server, FastMCP used the 'Mcp-Session-Id' request header as the session id without tying it to the caller. Per-user dat

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v2.4.1 - Bounded JSON decoding, elicitation lists, and Rich logging](https://github.com/modelcontextprotocol/python-sdk/releases/tag/v2.4.1)

`modelcontextprotocol/python-sdk` · **published** · new · 分数 75 · 上游时间 2026-12-21T13:21:11Z

入选依据：T1 watchlist; protocol: protocol, streamable; release。

> 上游摘录（未审读）：## ⚡ Bounded JSON decoding, elicitation lists, and Rich logging 'mcp' 2.4.1 tightens request parsing and logging bounds on the '2.x' line and refreshes the getting-started documentation. '''console pip install --upgrade mcp==2.4.1 ''' - \*\*Decode '2026-07-28' Streamable HTTP bodies with 'pydantic\_core.from\_json()'\*\* (\[#4170\](https://github.com/modelcontextprotocol/python-sdk/pull/4170)). Modern Streamable HTTP request

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v1.1.4 - A2A Task Creator Scoping, Virtual Server Visibility, Session Revocation Cache Invalidation, and Security Hardening](https://github.com/IBM/mcp-context-forge/releases/tag/v1.1.4)

`IBM/mcp-context-forge` · **published** · new · 分数 69 · 上游时间 2026-12-22T17:17:37Z

入选依据：T2 watchlist; security: security, token; release。

> 上游摘录（未审读）：## \[1.1.4\] - A2A Task Creator Scoping, Virtual Server Visibility, Session Revocation Cache Invalidation, and Security Hardening ### Overview Release 1.1.4 adds \*\*A2A task scoping to creators, per-state task counts, and typed task responses\*\*. It tightens \*\*virtual-server component visibility and completion scoping\*\*, hardens \*\*session token revocation with cache eviction\*\*, and strengthens \*\*outbound connection pinni

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [mcp-server-git: git\_remote leaks credentials in ext:: remote-helper commands](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-3vc8-qc33-7g2j)

`modelcontextprotocol/servers` · **published** · new · 分数 69 · 上游时间 2026-12-18T07:27:43Z

入选依据：T2 watchlist; security: token; advisory。

> 上游摘录（未审读）：### Summary 'git\_remote' runs remote URLs through 'redact\_url()', which strips ' ::' prefixes and redacts the remainder as a URL. When a remote uses an 'ext::' shell command (for example 'ext::sh -c '... --token %S''), no URL pattern matches, so the full command and any credential arguments are returned in plain text to the model. ### Details In 'src/git/src/mcp\_server\_git/server.py', 'redact\_url()' handles 'scheme:/

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [rmcp-macros-v3.17.0](https://github.com/modelcontextprotocol/rust-sdk/releases/tag/rmcp-macros-v3.17.0)

`modelcontextprotocol/rust-sdk` · **published** · new · 分数 63 · 上游时间 2026-12-22T13:52:49Z

入选依据：T2 watchlist; protocol: protocol; release。

> 上游摘录（未审读）：### Fixed - \*(macros)\* default server info to the caller's crate (\[#1711\](https://github.com/modelcontextprotocol/rust-sdk/pull/1711)) - \*(macros)\* honor cfg on tool and prompt routes (\[#1607\](https://github.com/modelcontextprotocol/rust-sdk/pull/1607)) ### Other - move the contribution guide to the repository root (\[#1718\](https://github.com/modelcontextprotocol/rust-sdk/pull/1718))

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [server-filesystem: read\_text\_file with head or tail takes time quadratic in the file size](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-rppc-7pwm-qf4p)

`modelcontextprotocol/servers` · **published** · new · 分数 63 · 上游时间 2026-12-18T07:27:25Z

入选依据：T2 watchlist; protocol: protocol; advisory。

> 上游摘录（未审读）：### Summary In '@modelcontextprotocol/server-filesystem' through 2.4.3, 'read\_text\_file' with 'head' or 'tail' took time quadratic in the size of the file it read. On a file with very long lines, or no line break at all, one call held the server at 100% CPU for tens of seconds to minutes: 'head: 3' on an 8 MiB file with no line break took about 35 seconds. The arguments are the model's output, so content the model ha

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v0.15.3](https://github.com/sparfenyuk/mcp-proxy/releases/tag/v0.15.3)

`sparfenyuk/mcp-proxy` · **published** · new · 分数 63 · 上游时间 2026-12-21T21:40:18Z

入选依据：T2 watchlist; protocol: transport, streamable; release。

> 上游摘录（未审读）：## Fixes - Recover a reverse StreamableHTTP connection after its transport streams close. Later explicit operations can establish a replacement session; interrupted tool calls are never automatically replayed. Recovery is refused when upstream session state or the handshake cannot be preserved. (#350) - Redact remaining outbound HTTP log metadata, including sensitive URL and transport details. (#309) - Let 'API\_ACCES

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
