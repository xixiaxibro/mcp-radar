# MCP Radar · 2026-12-08 (UTC)

采集时间：2026-12-08T01:18:29+00:00 · 回看窗口：14 天。

这是公开来源的更新索引和选题素材，不是已经审读、复现的技术结论。标题和摘录来自上游；优先级由可见规则计算。

本次窗口内 1715 条记录；本日累计 239 个新增/变更版本；失败端点 13 个；覆盖警告 1 个。

## 覆盖与限制

PR merged 表示代码进入分支，不代表已发布；release 不自动证明符合某协议版本。初次运行只建立窗口基线。

仅跟踪 watchlist 中公开仓库的 PR、指定仓库 issue/commit、release、公开安全公告和订阅源。未提供 API 的社区讨论、社交媒体和完整标准文档变更不在覆盖保证内。RSS 仅提供源当前保留的条目。

- 采集失败：`cloudflare/agents` / pulls — Unterminated string starting at: line 1 column 1250019 (char 1250018)
- 采集失败：`cloudflare/workers-sdk` / pulls — Unterminated string starting at: line 1 column 400542 (char 400541)
- 采集失败：`getsentry/toolkit` / pulls — Unterminated string starting at: line 1 column 660540 (char 660539)
- 采集失败：`github/github-mcp-server` / pulls — Unterminated string starting at: line 1 column 2051139 (char 2051138)
- 采集失败：`modelcontextprotocol/kotlin-sdk` / releases — The read operation timed out
- 采集失败：`modelcontextprotocol/php-sdk` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/registry` / releases — The read operation timed out
- 采集失败：`modelcontextprotocol/ruby-sdk` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/rust-sdk` / releases — The read operation timed out
- 采集失败：`modelcontextprotocol/servers` / source — The read operation timed out
- 采集失败：`modelcontextprotocol/swift-sdk` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/transports-wg` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/typescript-sdk` / releases — The read operation timed out
- 覆盖提示：`modelcontextprotocol/agents-wg` / source — Repository renamed/redirected to modelcontextprotocol/agents-ig

## 重点 PR / 提案

显示 20 / 222 条；全部数据见当日 JSON。

### [Harmonizing requriements across documents and the conformance suite](https://github.com/modelcontextprotocol/ext-auth/pull/36)

`modelcontextprotocol/ext-auth` · **closed** · updated · 分数 104 · 上游时间 2026-12-07T18:58:37Z

入选依据：T1 watchlist; breaking: breaking; security: security; protocol: conformance。

> 上游摘录（未审读）：Clarified DPoP proof validation requirements and replay protection mechanisms for MCP servers, emphasizing the rejection of invalid 'iat' claims and the use of nonces for enhanced security. ## Motivation and Context ## How Has This Been Tested? ## Breaking Changes ## Types of changes - \[ \] Bug fix (non-breaking change which fixes an issue) - \[ \] New feature (non-breaking change which adds functionality) - \[ \] Breakin

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [feat(resource-as/ema): Add types, options schema and registry for EMA 2026-07-28 conformance test for Resource AS](https://github.com/modelcontextprotocol/conformance/pull/592)

`modelcontextprotocol/conformance` · **open** · updated · 分数 78 · 上游时间 2026-12-08T01:01:37Z

入选依据：T1 watchlist; breaking: breaking; protocol: sse, schema, conformance。

> 上游摘录（未审读）：closes #591 ## Motivation and Context described in #591 ## How Has This Been Tested? - npm test Test Files 48 passed (48) Tests 641 passed (641) ## Breaking Changes nothing ## Types of changes - \[ \] Bug fix (non-breaking change which fixes an issue) - \[x\] New feature (non-breaking change which adds functionality) - \[ \] Breaking change (fix or feature that would cause existing functionality to change) - \[ \] Documentat

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(tools): fill in only ArgTransform defaults in TransformedTool.run](https://github.com/PrefectHQ/fastmcp/pull/6500)

`PrefectHQ/fastmcp` · **open** · updated · 分数 76 · 上游时间 2026-12-07T08:05:43Z

入选依据：T1 watchlist; security: token; protocol: schema。

> 上游摘录（未审读）：## Description A copy made with 'Tool.from\_tool' should behave like the original tool when a caller leaves out an optional argument. Today it doesn't. 'TransformedTool.run' fills in every omitted argument with its default from the JSON schema, and the schema holds the JSON form of each default. A 'SecretStr' default reaches the function as '"\*\*\*\*\*\*\*\*\*\*"'. '''python @tool def connect(token: SecretStr = SecretStr("s3cr

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [feat(authorization-server): check code\_challenge\_methods\_supported in the OIDC discovery document](https://github.com/modelcontextprotocol/conformance/pull/618)

`modelcontextprotocol/conformance` · **open** · updated · 分数 76 · 上游时间 2026-12-07T13:19:38Z

入选依据：T1 watchlist; security: authorization; protocol: sse。

> 上游摘录（未审读）：Fixes #612. ## Problem 'authorization-server-metadata-endpoint' stops at the first well-known URL that returns 200 and validates only that document. A server that publishes both RFC 8414 metadata and an OpenID Connect Discovery document only ever has the first one examined: the discovery document can omit 'code\_challenge\_methods\_supported' and the server still passes, even though MCP (2025-11-25 and 2026-07-28, "Auth

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [DPoP: Add authorization code binding recommendation (dpop\_jkt)](https://github.com/modelcontextprotocol/ext-auth/pull/35)

`modelcontextprotocol/ext-auth` · **closed** · updated · 分数 76 · 上游时间 2026-12-07T18:58:23Z

入选依据：T1 watchlist; security: authorization, pkce; protocol: protocol, sse, conformance。

> 上游摘录（未审读）：Adds a SHOULD for MCP clients to bind the authorization code to their DPoP key per RFC 9449 Section 10. RFC 9449 makes this OPTIONAL; this profile recommends it as defense in depth alongside MCP’s mandatory PKCE. Surfaced by the conformance work in modelcontextprotocol/conformance#523; kept separate from #33 so the two can be discussed and merged independently. ## Motivation and Context ## How Has This Been Tested? #

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(tokens): harden API token update behavior to match the issued bearer](https://github.com/IBM/mcp-context-forge/pull/7712)

`IBM/mcp-context-forge` · **merged** · updated · 分数 74 · 上游时间 2026-12-07T14:33:55Z

入选依据：T2 watchlist; security: security, token; protocol: lifecycle; merged implementation; verify release separately。

> 上游摘录（未审读）：# Pull Request ## 🔗 Related Issue Refs internal#1244 --- ## 📝 Summary Security hardening of the API token lifecycle. An issued API token is a signed bearer. It carries its scope and stays valid until its JTI is revoked. The update and create paths did not follow that model, so this PR aligns them with it. '''text PUT /tokens/{id} is\_active=false -> revoke JTI + invalidate auth cache (was: flag only) also requires tok

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(auth): preserve OAuthState on failed and wrong-state transitions](https://github.com/modelcontextprotocol/rust-sdk/pull/1586)

`modelcontextprotocol/rust-sdk` · **merged** · new · 分数 74 · 上游时间 2026-12-08T00:32:07Z

入选依据：T2 watchlist; security: oauth, authorization; protocol: transport; merged implementation; verify release separately。

> 上游摘录（未审读）：Fixes #1573. ## Description 'OAuthState::authenticate\_client\_credentials' and 'OAuthState::set\_credentials' in 'crates/rmcp/src/transport/auth.rs' replaced the real 'AuthorizationManager' in 'self' with a placeholder built from 'DEFAULT\_EXCHANGE\_URL = "http://localhost"' before running fallible operations. Any error returned via '?' left the placeholder installed, so subsequent retries ran discovery against 'http://l

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Allow streaming credential providers in TasksExtension](https://github.com/PrefectHQ/fastmcp/pull/7097)

`PrefectHQ/fastmcp` · **closed** · new · 分数 72 · 上游时间 2026-12-07T08:28:00Z

入选依据：T1 watchlist; security: token; proposal: extension。

> 上游摘录（未审读）：TasksExtension rejected streaming credential providers because a token refresh could hand one Redis connection to two commands at once (redis/redis-py#4433), with the guard to come out once docket shipped the fix. That fix (chrisguidry/docket#579) merged on 3 November 2026 and predates the already-required pydocket>=0.29.1 minimum, so no dependency change is needed — but the guard stayed, and long-lived ElastiCache I

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Refactor DPoP replay protection section for clarity](https://github.com/modelcontextprotocol/ext-auth/pull/52)

`modelcontextprotocol/ext-auth` · **merged** · new · 分数 68 · 上游时间 2026-12-07T19:43:49Z

入选依据：T1 watchlist; breaking: breaking; merged implementation; verify release separately。

> 上游摘录（未审读）：Removed redundant sections on replay protection and mitigations, streamlining the explanation of proof validity and nonce usage. ## Motivation and Context ## How Has This Been Tested? - \[ \] Automated unit / integration tests - \[ \] Tested manually - \[ \] Tested in a real application ## Breaking Changes ## Types of changes - \[ \] Bug fix (non-breaking change which fixes an issue) - \[ \] New feature (non-breaking change wh

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(tools): persist deprecated flag across write paths](https://github.com/IBM/mcp-context-forge/pull/7826)

`IBM/mcp-context-forge` · **open** · new · 分数 66 · 上游时间 2026-12-07T09:47:45Z

入选依据：T2 watchlist; breaking: deprecat; protocol: sse。

> 上游摘录（未审读）：Fixes #7816 ### Summary - Persist 'deprecated' on single and bulk tool creation. - Apply explicit 'deprecated' values on ordinary updates and bulk conflict updates. - Preserve the stored value when an update omits the field or sends 'null'. ### Validation - 'pytest tests/unit/mcpgateway/services/test\_tool\_deprecated.py -q' — 18 passed. - 'pytest tests/unit/mcpgateway/services/test\_tool\_service.py -k 'register\_tool or

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(auth): forward client\_registration\_ttl\_seconds to OAuthProxy from providers](https://github.com/PrefectHQ/fastmcp/pull/7070)

`PrefectHQ/fastmcp` · **merged** · updated · 分数 66 · 上游时间 2026-12-07T15:06:49Z

入选依据：T1 watchlist; security: oauth; merged implementation; verify release separately。

> 上游摘录（未审读）：## Description 'OAuthProxy' gained 'client\_registration\_ttl\_seconds' in 4.2.5, but every provider subclass silently drops it. A server configured with 'GoogleProvider', 'Auth0Provider', 'ClerkProvider', 'DiscordProvider', 'GitHubProvider', 'HuggingFaceProvider', 'OCIProvider' or 'WorkOSProvider' has no way to give abandoned dynamic client registrations a lifetime — they accumulate in 'client\_storage' forever, even th

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [DPoP: Update DPoP profile with server requirements from conformance implementation feedback](https://github.com/modelcontextprotocol/ext-auth/pull/33)

`modelcontextprotocol/ext-auth` · **closed** · updated · 分数 66 · 上游时间 2026-12-07T18:58:04Z

入选依据：T1 watchlist; protocol: protocol, conformance; proposal: sep-, extension。

> 上游摘录（未审读）：Implementing the SEP-1932 conformance suite (modelcontextprotocol/conformance#395, plus community extensions modelcontextprotocol/conformance#527 / modelcontextprotocol/conformance#528 / modelcontextprotocol/conformance#529) surfaced three places where the profile relied on descriptive or absent text. This PR adds the normative sentences: - \*\*Bearer Scheme Downgrade Protection\*\* — an MCP server MUST NOT accept a DPoP

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [sep(SEP-3609): host validation for DNS rebinding protection in Streamable HTTP](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3609)

`modelcontextprotocol/modelcontextprotocol` · **open** · updated · 分数 66 · 上游时间 2026-12-07T12:10:04Z

入选依据：T1 watchlist; protocol: protocol, transport, streamable; proposal: sep-。

> 上游摘录（未审读）：\[Read the rendered SEP\](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/sep/host-validation-dns-rebinding/seps/3609-host-validation-for-dns-rebinding.md) ## Prior discussion - Issue and full threat model: #3370 - Sponsor: @pcarleton ## Summary The Streamable HTTP transport requires servers to validate the 'Origin' header "to prevent DNS rebinding attacks". The header that identifies a rebinding atta

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(document-loader-mcp-server): reject non-image files in read\_image](https://github.com/awslabs/mcp/pull/5246)

`awslabs/mcp` · **merged** · updated · 分数 64 · 上游时间 2026-12-07T15:17:15Z

入选依据：T2 watchlist; protocol: sse; proposal: extension; merged implementation; verify release separately。

> 上游摘录（未审读）：Fixes n/a (no issue filed; reproduction below) ## Summary ### Changes 'read\_image' is described as supporting PNG, JPG, JPEG, GIF, BMP, TIFF and WEBP, but it validated its path with the shared 'validate\_file\_path', whose extension allow-list also contains the document types ('.pdf', '.docx', '.doc', '.xlsx', '.xls', '.pptx', '.ppt'). So a document path passed validation and was returned as an image. - Split the image

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(transport): honor retry policy and server retry interval on SSE stream errors](https://github.com/modelcontextprotocol/rust-sdk/pull/1572)

`modelcontextprotocol/rust-sdk` · **merged** · updated · 分数 64 · 上游时间 2026-12-08T00:42:15Z

入选依据：T2 watchlist; protocol: transport, sse; proposal: sep-; merged implementation; verify release separately。

> 上游摘录（未审读）：## Motivation In 'SseAutoReconnectStream::poll\_next', the 'Some(Err(e))' branch bypassed 'SseRetryPolicy::retry(0)' and 'server\_retry\_interval', jumping straight into 'Retrying' via 'connector.retry\_connection(...)'. This caused three inconsistencies with the graceful-close ('None') path and SEP-1699 / WHATWG SSE reconnection rules: 1. \*\*'NeverRetry' and 'max\_times: Some(0)' still reconnected on stream errors\*\*: A no

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix: use --verify-ssl for the OAuth2 token request](https://github.com/sparfenyuk/mcp-proxy/pull/353)

`sparfenyuk/mcp-proxy` · **open** · new · 分数 64 · 上游时间 2026-12-07T13:12:27Z

入选依据：T2 watchlist; security: oauth, token; protocol: sse。

> 上游摘录（未审读）：With '--client-id', '--client-secret' and '--token-url', the token is fetched by httpx-auth with its own 'httpx.Client', which never sees '--verify-ssl' or '--no-verify-ssl'. A token endpoint behind a private CA or a self-signed certificate therefore fails with a certificate error, even though the flags are set. The help text says they control SSL verification "when acting as a client". This passes 'httpx.Client(veri

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Reject non-HTTP OAuth authorization URLs](https://github.com/stacklok/toolhive/pull/7423)

`stacklok/toolhive` · **open** · updated · 分数 64 · 上游时间 2026-12-07T02:13:21Z

入选依据：T2 watchlist; security: oauth, authorization; protocol: sse。

> 上游摘录（未审读）：## What 'ValidateEndpointURL' only required HTTPS for non-localhost hosts, so a localhost URL with any scheme ('javascript:', 'data:', 'file:', ...) passed validation and could reach 'browser.OpenURL' in the OAuth flow. - Accept only 'https', or 'http' for localhost, in 'validateEndpointURLWithSkip'. - Re-check the scheme immediately before 'browser.OpenURL', even if the earlier endpoint validation was skipped. - Add

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Grant per-binding scopes on WAG redemption](https://github.com/stacklok/toolhive/pull/7533)

`stacklok/toolhive` · **open** · new · 分数 64 · 上游时间 2026-12-07T15:22:20Z

入选依据：T2 watchlist; security: token; protocol: sse。

> 上游摘录（未审读）：## Summary A WAG redemption currently issues a token with no scopes, so per-tool access for platform agents can't be expressed in the server's own vocabulary. The binding only decides which resource an agent may get. This adds a scope limit on each binding and grants those scopes when a WAG is redeemed. - A binding in a policy whose accepted types are exactly '\[wag\]' may list 'scopes', in the runtime config and in th

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Surface unauthenticated workloads in thv list](https://github.com/stacklok/toolhive/pull/7542)

`stacklok/toolhive` · **open** · new · 分数 64 · 上游时间 2026-12-07T19:46:29Z

入选依据：T2 watchlist; security: oauth, token; protocol: sse。

> 上游摘录（未审读）：Fixes #7499 ## Problem When a remote workload transitions to 'unauthenticated' (expired or revoked OAuth refresh token), its proxy process keeps running and stays registered in all configured MCP clients — yet it disappeared from default 'thv list' unless '-a'/'--all' was passed. Clients kept sending tool calls to a live proxy that rejects them, while the CLI gave no indication the workload still existed or needed re

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Fall back to the client timeout when resolving claimed results](https://github.com/PrefectHQ/fastmcp/pull/5190)

`PrefectHQ/fastmcp` · **merged** · new · 分数 60 · 上游时间 2026-12-07T12:37:40Z

入选依据：T1 watchlist; protocol: sse, timeout; merged implementation; verify release separately。

> 上游摘录（未审读）：## Description '\_resolve\_claimed\_result' passed the per-call timeout to 'ClaimContext' unchanged, so an omitted timeout reached resolvers as 'None', which they read as unbounded. 'ClientSession.send\_request' treats 'None' as "use the client timeout"; claim resolution now does the same. Before this, 'Client(timeout=...)' bounded each 'tasks/get' but not the transparent task drive as a whole. Closes #5189 🤖 Code and te

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

## 发布与安全公告

显示 13 / 13 条；全部数据见当日 JSON。

### [spotlight@5.0.0](https://github.com/getsentry/toolkit/releases/tag/spotlight%405.0.0)

`getsentry/toolkit` · **published** · new · 分数 91 · 上游时间 2026-12-06T15:11:51Z

入选依据：T2 watchlist; breaking: deprecat; protocol: stdio; release。

> 上游摘录（未审读）：### New Features ✨ - (local) Record the app's output as logs in local run by @BYK and @MathurAditya724 with @sentry-junior in \[#2916\](https://github.com/getsentry/toolkit/pull/2916) - (mcp) Serve tools per distribution (cli, stdio, cloud) by @dcramer with @sentry-junior in \[#2938\](https://github.com/getsentry/toolkit/pull/2938) - (spotlight) Add deprecated @spotlightjs/spotlight forwarder to sentry local by @BYK and

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [wizard@10.0.0](https://github.com/getsentry/toolkit/releases/tag/wizard%4010.0.0)

`getsentry/toolkit` · **published** · new · 分数 91 · 上游时间 2026-12-06T15:12:09Z

入选依据：T2 watchlist; breaking: deprecat; protocol: stdio; release。

> 上游摘录（未审读）：### New Features ✨ - (local) Record the app's output as logs in local run by @BYK and @MathurAditya724 with @sentry-junior in \[#2916\](https://github.com/getsentry/toolkit/pull/2916) - (mcp) Serve tools per distribution (cli, stdio, cloud) by @dcramer with @sentry-junior in \[#2938\](https://github.com/getsentry/toolkit/pull/2938) - (spotlight) Add deprecated @spotlightjs/spotlight forwarder to sentry local by @BYK and

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v0.73.0](https://github.com/stacklok/toolhive/releases/tag/v0.73.0)

`stacklok/toolhive` · **published** · new · 分数 89 · 上游时间 2026-12-02T16:12:32Z

入选依据：T2 watchlist; security: security, ghsa-, authorization; protocol: transport, sse; release。

> 上游摘录（未审读）：## Security fixes This release fixes one Medium security advisory. It affects only workloads on the legacy SSE transport that use Cedar authorization. - \[GHSA-frcx-r7g4-25m6\](https://github.com/stacklok/toolhive/security/advisories/GHSA-frcx-r7g4-25m6) (4.3): on the legacy SSE transport, list results on the event stream could reach the client unfiltered, and from v0.70.0 a tool's output could set the tool hints that

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [cli@4.7.0](https://github.com/getsentry/toolkit/releases/tag/cli%404.7.0)

`getsentry/toolkit` · **published** · new · 分数 71 · 上游时间 2026-12-07T22:35:52Z

入选依据：T2 watchlist; breaking: migration, compatib; release。

> 上游摘录（未审读）：CLI and SDK updates broaden packaging and workflows, improve diagnostics and validation, and require targeted compatibility migrations for older syntax, types, and accessors. ### New Features ✨ CLI adds optional WASM packaging, v3 compatibility handling, scoped saved queries, distribution updates, flexible wizard names, account listing, and SDK aliases. #### CLI The CLI moves the WASM SQLite driver to optional packag

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v0.70.0](https://github.com/stacklok/toolhive/releases/tag/v0.70.0)

`stacklok/toolhive` · **published** · new · 分数 69 · 上游时间 2026-11-27T17:32:40Z

入选依据：T2 watchlist; security: token; release。

> 上游摘录（未审读）：## What's Changed \* Make Redis per-provider upstream delete atomic by @jhrozek in https://github.com/stacklok/toolhive/pull/7303 \* Add README for pkg/authserver by @jhrozek in https://github.com/stacklok/toolhive/pull/7301 \* Stop the DCR recheck tests racing their loop by @jhrozek in https://github.com/stacklok/toolhive/pull/7172 \* Enforce call-bound access tokens at the vMCP by @rdimitrov in https://github.com/stack

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v0.70.1](https://github.com/stacklok/toolhive/releases/tag/v0.70.1)

`stacklok/toolhive` · **published** · new · 分数 69 · 上游时间 2026-11-28T11:02:23Z

入选依据：T2 watchlist; security: token; release。

> 上游摘录（未审读）：## What's Changed \* Turn on subject resolution at ID-JAG redemption by @jhrozek in https://github.com/stacklok/toolhive/pull/7356 \* fix(runner): delete the previous refresh-token secret on rotation by @feiiiiii5 in https://github.com/stacklok/toolhive/pull/7052 \* Update go modules by @renovate\[bot\] in https://github.com/stacklok/toolhive/pull/7366 \* Update golang.org/x/exp/jsonrpc2 digest to f63ec7c by @renovate\[bot\]

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v0.71.0](https://github.com/stacklok/toolhive/releases/tag/v0.71.0)

`stacklok/toolhive` · **published** · new · 分数 69 · 上游时间 2026-11-30T15:05:31Z

入选依据：T2 watchlist; security: security, ghsa-, oauth; release。

> 上游摘录（未审读）：## Security fixes This release fixes six security advisories. All of them are Medium, and none affects a default configuration: three need vMCP code mode enabled, and three need the embedded OAuth authorization server enabled. \*\*vMCP code mode\*\* ('codeMode.enabled: true', affected since v0.31.0) - \[GHSA-r2fh-h8qq-x5pf\](https://github.com/stacklok/toolhive/security/advisories/GHSA-r2fh-h8qq-x5pf) (6.8): a data race in

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v0.72.0](https://github.com/stacklok/toolhive/releases/tag/v0.72.0)

`stacklok/toolhive` · **published** · new · 分数 69 · 上游时间 2026-12-01T17:06:14Z

入选依据：T2 watchlist; security: security, ghsa-; release。

> 上游摘录（未审读）：## Security fixes This release fixes seven security advisories: five Medium and two Low. Only GHSA-5rmv-vp45-994h and GHSA-g3h2-7q8p-c2jv affect a default configuration ('thv serve' on loopback TCP without authentication); each of the others needs a non-default setting, named below. \*\*'thv serve' API\*\* (cross-site requests and DNS rebinding from a web page in the user's browser) - \[GHSA-5rmv-vp45-994h\](https://github

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v0.74.0](https://github.com/stacklok/toolhive/releases/tag/v0.74.0)

`stacklok/toolhive` · **published** · new · 分数 69 · 上游时间 2026-12-03T12:44:55Z

入选依据：T2 watchlist; security: security, ghsa-, authorization; release。

> 上游摘录（未审读）：## Security fixes This release fixes six security advisories: five Medium and one Low. Each needs a non-default setting or a specific deployment, named below. \*\*Authorization\*\* (Cedar policies on MCP traffic) - \[GHSA-rqh4-3r95-x954\](https://github.com/stacklok/toolhive/security/advisories/GHSA-rqh4-3r95-x954) (4.3): 'forbid' rules on tool annotations did not apply to tools the proxy had not listed, or to tools that d

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v0.75.0](https://github.com/stacklok/toolhive/releases/tag/v0.75.0)

`stacklok/toolhive` · **published** · new · 分数 69 · 上游时间 2026-12-04T10:27:14Z

入选依据：T2 watchlist; security: security, authorization; release。

> 上游摘录（未审读）：# 🚀 \*\*Toolhive v0.75.0 is live!\*\* This release tightens how skills and AI plugins resolve OCI references and adds an embedded mode for skill dependencies. It also ships several security hardening fixes to Cedar authorization, tool-annotation hints and vMCP code mode, and fixes OIDC upstreams that set a DCR registration endpoint. ## 🔒 Security fixes This release fixes four security advisories: two Medium and two Low.

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v0.76.0](https://github.com/stacklok/toolhive/releases/tag/v0.76.0)

`stacklok/toolhive` · **published** · new · 分数 69 · 上游时间 2026-12-04T12:58:46Z

入选依据：T2 watchlist; security: security, ghsa-; release。

> 上游摘录（未审读）：## 🔒 Security fixes This release fixes two Medium security advisories in the Kubernetes operator. Both let a user who can create resources in one namespace disrupt the cluster-wide operator. - \[GHSA-rwc4-xxrg-m9cp\](https://github.com/stacklok/toolhive/security/advisories/GHSA-rwc4-xxrg-m9cp) (4.3): CRD duration and integer fields were not validated the way the operator decodes them, so one malformed resource stopped

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v1.9.1](https://github.com/modelcontextprotocol/go-sdk/releases/tag/v1.9.1)

`modelcontextprotocol/go-sdk` · **published** · new · 分数 63 · 上游时间 2026-12-07T17:04:34Z

入选依据：T2 watchlist; protocol: schema; release。

> 上游摘录（未审读）：This patch release fixes a 'v1.9.0' regression where JSON integer tool arguments written in fractional or scientific notation (such as '3.0' or '1e2') failed to unmarshal into Go integer struct fields. ## Bug Fixes In 'v1.9.0', preserving raw JSON numbers during schema validation (#1462) caused exact-integer literals like '3.0' or '1e2' to pass JSON Schema '"type": "integer"' validation and then fail when unmarshaled

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v0.77.0](https://github.com/stacklok/toolhive/releases/tag/v0.77.0)

`stacklok/toolhive` · **published** · new · 分数 63 · 上游时间 2026-12-05T17:03:38Z

入选依据：T2 watchlist; protocol: streamable; release。

> 上游摘录（未审读）：## What's Changed \* Validate query session ids in streamable proxy by @rdimitrov in https://github.com/stacklok/toolhive/pull/7490 \* Add Server.ResyncTools for per-identity tools resync by @reyortiz3 in https://github.com/stacklok/toolhive/pull/7072 \* Let the server enable plain-http loopback CIMD ids by @rdimitrov in https://github.com/stacklok/toolhive/pull/7494 \* Expose WAG and claim bindings in the JWT-bearer CRD

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

## 协议 / 工作组提交

显示 4 / 4 条；全部数据见当日 JSON。

### [docs: mark Tasks support for fast-agent in the client matrix (#3627)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/1df64b25288f208a4a5f82558f968197053e2cf2)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 71 · 上游时间 2026-12-06T19:16:27Z

入选依据：T1 watchlist; protocol: protocol; proposal: extension。

> 上游摘录（未审读）：docs: mark Tasks support for fast-agent in the client matrix (#3627) Marks Tasks for \[fast-agent\](https://github.com/evalstate/fast-agent) under Frameworks and SDKs. fast-agent has had a client for the Tasks extension ('io.modelcontextprotocol/tasks') since v0.10.79, published to PyPI on 2026-12-05. Its docs are in \[docs/docs/mcp/tasks.md\](https://github.com/evalstate/fast-agent/blob/v0.10.80/docs/docs/mcp/tasks.md).

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Merge pull request #52 from modelcontextprotocol/PieterKas-patch-1](https://github.com/modelcontextprotocol/ext-auth/commit/7b5b697afaf985f029c25b70147c9689d75e0ab6)

`modelcontextprotocol/ext-auth` · **committed** · new · 分数 55 · 上游时间 2026-12-07T19:43:47Z

入选依据：T1 watchlist; protocol: protocol。

> 上游摘录（未审读）：Merge pull request #52 from modelcontextprotocol/PieterKas-patch-1 Refactor DPoP replay protection section for clarity

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Refactor DPoP replay protection section for clarity](https://github.com/modelcontextprotocol/ext-auth/commit/251526c8ade05e9c33fc0d0d161fbe55039b0804)

`modelcontextprotocol/ext-auth` · **committed** · new · 分数 35 · 上游时间 2026-12-07T19:31:40Z

入选依据：T1 watchlist。

> 上游摘录（未审读）：Refactor DPoP replay protection section for clarity Removed redundant sections on replay protection and mitigations, streamlining the explanation of proof validity and nonce usage.

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [chore: clarify that initial Task status can be any valid value (#39)](https://github.com/modelcontextprotocol/ext-tasks/commit/09781e83a0ff0367b7df591ceb21ad9562d0e229)

`modelcontextprotocol/ext-tasks` · **committed** · new · 分数 35 · 上游时间 2026-12-07T19:51:40Z

入选依据：T1 watchlist。

> 上游摘录（未审读）：chore: clarify that initial Task status can be any valid value (#39)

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
