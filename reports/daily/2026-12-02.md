# MCP Radar · 2026-12-02 (UTC)

采集时间：2026-12-02T01:19:24+00:00 · 回看窗口：14 天。

这是公开来源的更新索引和选题素材，不是已经审读、复现的技术结论。标题和摘录来自上游；优先级由可见规则计算。

本次窗口内 2446 条记录；本日累计 1195 个新增/变更版本；失败端点 16 个；覆盖警告 2 个。

## 覆盖与限制

PR merged 表示代码进入分支，不代表已发布；release 不自动证明符合某协议版本。初次运行只建立窗口基线。

仅跟踪 watchlist 中公开仓库的 PR、指定仓库 issue/commit、release、公开安全公告和订阅源。未提供 API 的社区讨论、社交媒体和完整标准文档变更不在覆盖保证内。RSS 仅提供源当前保留的条目。

- 采集失败：`awslabs/mcp` / releases — The read operation timed out
- 采集失败：`modelcontextprotocol/conformance` / releases — The read operation timed out
- 采集失败：`modelcontextprotocol/csharp-sdk` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/ext-apps` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/ext-tasks` / commits — The read operation timed out
- 采集失败：`modelcontextprotocol/go-sdk` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/inspector` / releases — The read operation timed out
- 采集失败：`modelcontextprotocol/kotlin-sdk` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/modelcontextprotocol` / commits — The read operation timed out
- 采集失败：`modelcontextprotocol/modelcontextprotocol` / releases — The read operation timed out
- 采集失败：`modelcontextprotocol/python-sdk` / releases — The read operation timed out
- 采集失败：`modelcontextprotocol/registry` / releases — The read operation timed out
- 采集失败：`modelcontextprotocol/swift-sdk` / source — The read operation timed out
- 采集失败：`modelcontextprotocol/typescript-sdk` / security-advisories — The read operation timed out
- 采集失败：`stacklok/toolhive` / releases — The read operation timed out
- 采集失败：`stacklok/toolhive` / security-advisories — The read operation timed out
- 覆盖提示：`cloudflare/workers-sdk` / pulls — Pagination cap reached; coverage may be incomplete. Increase limits or narrow the window.
- 覆盖提示：`modelcontextprotocol/agents-wg` / source — Repository renamed/redirected to modelcontextprotocol/agents-ig

## 重点 PR / 提案

显示 20 / 1185 条；全部数据见当日 JSON。

### [fix(cli): persist issuing OAuth client ID for token refresh](https://github.com/getsentry/toolkit/pull/2665)

`getsentry/toolkit` · **merged** · new · 分数 102 · 上游时间 2026-12-01T16:41:11Z

入选依据：T2 watchlist; breaking: migration; security: oauth, token; protocol: schema; merged implementation; verify release separately。

> 上游摘录（未审读）：Fixes #2383 ## Summary - Add a nullable 'client\_id' column to 'accounts' (schema v21 → v22 migration via 'addColumnIfMissing') to persist the OAuth client ID that issued each stored credential. - Store the issuing client ID from 'completeOAuthFlow()' and 'bootstrapAuthentication()' (explicit handoff 'clientId' or 'getClientId()'), preserve it across token rotations, and clear it when credentials are replaced by an AP

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(auth): accept AS-granted scopes beyond the ID-JAG in EMA flow](https://github.com/modelcontextprotocol/rust-sdk/pull/1481)

`modelcontextprotocol/rust-sdk` · **merged** · updated · 分数 102 · 上游时间 2026-12-01T03:14:16Z

入选依据：T2 watchlist; breaking: breaking; security: token; protocol: transport; merged implementation; verify release separately。

> 上游摘录（未审读）：The resource AS decides which scopes end up on the access token, so rejecting scopes the ID-JAG doesn't carry was too strict and out of line with the other MCP SDKs. This shouldn't be a breaking change, since the SDK is becoming more lenient. Fixes #1480

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix: give app callbacks stable public tool names](https://github.com/PrefectHQ/fastmcp/pull/6334)

`PrefectHQ/fastmcp` · **closed** · updated · 分数 94 · 上游时间 2026-11-30T07:42:56Z

入选依据：T1 watchlist; breaking: breaking; security: authorization; protocol: protocol, sse; draft PR。

> 上游摘录（未审读）：Two distinct apps can both register 'save', but their UI callback references must also appear in 'tools/list' for a host that forwards only listed tools. Today the protocol listing collapses the local names while the UIs retain different identity addresses. This draft publishes the existing '\_\_ \_ ' addresses consistently for app callbacks, retaining identity metadata, transforms, visibility and authorization. Explici

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Validate generic OIDC extra claim types before matching](https://github.com/modelcontextprotocol/registry/pull/1930)

`modelcontextprotocol/registry` · **merged** · new · 分数 94 · 上游时间 2026-11-27T20:15:50Z

入选依据：T1 watchlist; breaking: compatib; security: token; merged implementation; verify release separately。

> 上游摘录（未审读）：Generic OIDC extra-claim rules accept strings, booleans, numbers, and flat lists of one scalar type. This change checks the complete claim and configured value before testing for overlap. A mismatch reports the claim name without returning the token or rule values. ### Compatibility - Scalar equality and list membership keep their existing type-sensitive behavior. The hosted Google Workspace domain rule continues to

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [sep(SEP-3543): make the MCP project a CVE Numbering Authority](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3543)

`modelcontextprotocol/modelcontextprotocol` · **open** · updated · 分数 92 · 上游时间 2026-11-27T20:16:53Z

入选依据：T1 watchlist; security: security; protocol: protocol; proposal: sep-, specification。

> 上游摘录（未审读）：Proposes that the MCP project applies to the CVE Program to become a CVE Numbering Authority (CNA), so that maintainers assign CVE IDs and publish CVE records for the specification and the 'modelcontextprotocol' repositories without waiting on GitHub's CNA queue. Reports still arrive through GitHub Security Advisories. Only the party that assigns the ID and publishes the record changes. The SEP is in 'seps/0000-mcp-a

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Add optional security-scan receipt \_meta extension (v1) — resolves #1273](https://github.com/modelcontextprotocol/registry/pull/1404)

`modelcontextprotocol/registry` · **open** · new · 分数 92 · 上游时间 2026-11-30T11:54:09Z

入选依据：T1 watchlist; security: security; protocol: protocol; proposal: proposal, extension。

> 上游摘录（未审读）：Resolves the converged v1 proposal in #1273. Thanks to @JinNing6 and @HarperZ9 for the design discussion in that thread; the shape here follows what the three of us converged on, scoped to the small v1 cut @HarperZ9 outlined. What this adds An optional io.modelcontextprotocol.registry/security-scan extension under the existing \_meta reverse-DNS namespace, holding an array of evidence-scoped, scanner-neutral security

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs(ci): use versioned MCP spec links](https://github.com/modelcontextprotocol/rust-sdk/pull/1529)

`modelcontextprotocol/rust-sdk` · **merged** · updated · 分数 92 · 上游时间 2026-12-01T12:00:00Z

入选依据：T2 watchlist; breaking: compatib; protocol: protocol, negotiat; proposal: specification; merged implementation; verify release separately。

> 上游摘录（未审读）：The agent instructions linked every spec topic to the 2025-06-18 revision. This change directs the agent to use the negotiated protocol revision for compatibility questions and the stable revision named in the SDK README for current SDK behavior. The directory covers all 31 pages in the stable 2026-07-28 specification, including caching, subscriptions, and server discovery. For older revisions, the instructions point

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [feat: implement SEP-985 OAuth 2.0 Protected Resource Metadata fallback](https://github.com/modelcontextprotocol/typescript-sdk/pull/1045)

`modelcontextprotocol/typescript-sdk` · **closed** · new · 分数 92 · 上游时间 2026-12-01T03:38:40Z

入选依据：T1 watchlist; security: oauth; protocol: sse; proposal: sep-。

> 上游摘录（未审读）：## Motivation and Context This PR addresses two OAuth-related improvements: 1. \*\*SEP-985 Implementation\*\*: Aligns OAuth 2.0 Protected Resource Metadata handling with RFC 9728 by making the WWW-Authenticate header optional and implementing graceful fallback behavior. 2. \*\*Scope Handling Fix\*\*: Fixes bug where MCP clients don't respect scope parameters from WWW-Authenticate headers and Protected Resource Metadata, as s

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Think checks for legacy tables without a sqlite\_master scan](https://github.com/cloudflare/agents/pull/3034)

`cloudflare/agents` · **merged** · new · 分数 88 · 上游时间 2026-11-23T08:56:11Z

入选依据：T1 watchlist; breaking: migration; protocol: schema; merged implementation; verify release separately。

> 上游摘录（未审读）：Think stops scanning 'sqlite\_master' on every wake. Three one-way migration checks (the legacy 'assistant\_config' lift, the 'cf\_think\_action\_ledger' import into Approvals, the 'cf\_think\_workflow\_notifications' import) each looked their table up in 'sqlite\_master', which reads every schema row (about 90 per lookup here). They now use 'tableExists()'. It prepares 'SELECT 1 FROM " " LIMIT 0', which fails with "no such t

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Forward security= from @mcp\_resource to resource templates](https://github.com/PrefectHQ/fastmcp/pull/6749)

`PrefectHQ/fastmcp` · **merged** · new · 分数 86 · 上游时间 2026-11-23T19:31:28Z

入选依据：T1 watchlist; security: security; protocol: sse; merged implementation; verify release separately。

> 上游摘录（未审读）：## Description '@mcp\_resource(..., security=...)' on a templated URI raised, because the mixin forwarded 'security' nowhere. It is now passed to 'ResourceTemplate.from\_function'; plain resources ignore it, as before. This is jcd1991's fix from #6680, which couldn't be assigned. Closes #6672 Co-authored-by: jcd1991 Co-authored-by: finngladstone ## Contribution type - \[x\] Bug fix (simple, well-scoped fix for a clearly

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [floor: record triage stage outcomes from Prefect](https://github.com/PrefectHQ/fastmcp/pull/6770)

`PrefectHQ/fastmcp` · **merged** · new · 分数 86 · 上游时间 2026-11-24T05:32:38Z

入选依据：T1 watchlist; security: token; protocol: sse; merged implementation; verify release separately。

> 上游摘录（未审读）：- The floor receiver's '/prefect' endpoint accepts 'fastmcp.triage.stage' events (one per item, fired when finalize records the outcome) and writes a 'floor.event' of kind 'stage' with 'number', 'stage' (assess, reproduce or verify), 'decision', 'outcome' and 'destination'. - Only short lowercase tokens pass for the three outcome fields. Anything else is dropped, so no free text reaches the public record. - The stati

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [\[3.x\] Backport generate-cli quoting, provider required\_scopes, and OAuth issuer binding](https://github.com/PrefectHQ/fastmcp/pull/6949)

`PrefectHQ/fastmcp` · **merged** · new · 分数 86 · 上游时间 2026-12-02T00:45:51Z

入选依据：T1 watchlist; security: oauth, token; protocol: sse; merged implementation; verify release separately。

> 上游摘录（未审读）：\_Requested by \*\*nate\*\* · \[project thread\](https://claude.ai/code/project/chan\_01EkwKAptPX4vtXECnAMud7W?thread=cmsg\_01EkwKAptPX4vtXECnAMud7WAydPcYN7cerB6D2baJuEXG)\_ ## Description Backports the same three fixes to the 3.x line: generated SKILL.md invocations quote tool names (#6534), auth providers keep their 'required\_scopes' when a custom 'token\_verifier' is passed (#6535), and 'OAuth(...)' accepts an 'issuer' that

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [feat(agent-scan): add sandboxed --repo source tools and Stage 1 profiling (#811)](https://github.com/Tencent/AI-Infra-Guard/pull/812)

`Tencent/AI-Infra-Guard` · **merged** · new · 分数 86 · 上游时间 2026-11-25T01:40:04Z

入选依据：T1 watchlist; security: injection; protocol: sse; merged implementation; verify release separately。

> 上游摘录（未审读）：## Summary Implements the scoped \*\*First PR\*\* discussed in #811: fixes path/symlink/language-analysis bugs, adds sandboxed read-only '--repo' file inspection tools, and introduces Stage 1 repository tree injection + source inspection ('Step 0') prior to 'dialogue()' probing—without modifying worker signatures, Go backend integration, or reviewer validation rules. Key changes: - \*\*Path & File Utility Fixes ('agent\_sca

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(mcp): check MCP client URLs with the web tools' URL policy on every request](https://github.com/cloudflare/agents/pull/3110)

`cloudflare/agents` · **merged** · new · 分数 86 · 上游时间 2026-11-24T12:38:26Z

入选依据：T1 watchlist; security: oauth, token; protocol: transport, sse; merged implementation; verify release separately。

> 上游摘录（未审读）：The MCP client now checks URLs with 'validateUrl' from 'packages/agents/src/web/url-policy.ts', the policy 'web\_fetch' and Think's 'fetch\_url' use, with a new 'allowLoopback' option so local servers still work. The check runs on every request a transport sends, not only on the server URL: MCP messages, the SSE stream, OAuth discovery and token requests, and each redirect. The MCP client's own address ranges are delet

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(agents): x402 client spend controls and UTF-8 payment tokens](https://github.com/cloudflare/agents/pull/3538)

`cloudflare/agents` · **merged** · new · 分数 86 · 上游时间 2026-12-01T17:55:37Z

入选依据：T1 watchlist; security: token; protocol: sse; merged implementation; verify release separately。

> 上游摘录（未审读）：Fixes #2924 ## Changes - 'withX402Client' calls only 'setSpendControls?.({ maxAmountPerPayment: false })': 'maxPaymentValue' remains the atomic-unit cap, while core's own default-asset allowlist stays enabled. Removed the copied stablecoin table, exported-table lookup and explicit 'allowedAssets'. - Mismatched versions are unsupported: with core 2.23+, upgrade '@x402/core' and '@x402/evm' together. An EVM scheme too

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(fetchGuard): block IPv4-embedding IPv6 forms, incl. NAT64](https://github.com/modelcontextprotocol/inspector/pull/3050)

`modelcontextprotocol/inspector` · **merged** · new · 分数 86 · 上游时间 2026-11-27T06:14:23Z

入选依据：T1 watchlist; security: ssrf; protocol: sse; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #3048 The SSRF guard's IPv6 check matched addresses by spelling. It now parses each address into its eight 16-bit groups and matches on value. '::ffff:0:0/96', '64:ff9b::/96' and '64:ff9b:1::/48' are treated as IPv4-embedding: the low 32 bits are re-checked as IPv4. Tests cover the blocked forms, public-address controls, and both edges of 'fe80::/10'. The fix was developed and reviewed in the advisory's privat

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(proxy-security): block IPv4-embedding IPv6 forms, incl. NAT64](https://github.com/modelcontextprotocol/inspector/pull/3051)

`modelcontextprotocol/inspector` · **merged** · new · 分数 86 · 上游时间 2026-11-27T06:18:56Z

入选依据：T1 watchlist; security: security, ssrf; protocol: sse; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #3049 The v1 proxy's SSRF guard ('isBlockedProxyAddress') matched IPv6 addresses by spelling. It now parses each address into its eight 16-bit groups and matches on value. '::ffff:0:0/96', '64:ff9b::/96' and '64:ff9b:1::/48' are treated as IPv4-embedding: the low 32 bits are re-checked as IPv4. Tests cover the blocked forms, public-address controls, and both edges of 'fe80::/10'. The fix was developed and revi

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [EMA leg 3: private\_key\_jwt client authentication at the resource AS (#2989)](https://github.com/modelcontextprotocol/inspector/pull/3092)

`modelcontextprotocol/inspector` · **merged** · new · 分数 86 · 上游时间 2026-11-30T08:58:04Z

入选依据：T1 watchlist; security: oauth, authorization; protocol: sse; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #2989 ## What Enterprise-managed authorization leg 3 (redeeming the ID-JAG at the resource AS) can now authenticate the client with \*\*'private\_key\_jwt'\*\* (RFC 7523 §2.2) using a new per-server \*\*Resource AS Client Private Key\*\* ('oauth.clientPrivateKey'). When a key is set, leg 3 sends 'client\_assertion\_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer' and a 'client\_assertion' signed with the key. I

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Client Settings: make the Webhook receiver a collapsible section (#3103)](https://github.com/modelcontextprotocol/inspector/pull/3104)

`modelcontextprotocol/inspector` · **merged** · new · 分数 86 · 上游时间 2026-11-30T21:06:23Z

入选依据：T1 watchlist; security: oauth, authorization; protocol: sse; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #3103 ## What changed \*\*Webhook receiver (Events)\*\* is now a fourth collapsible section in Client Settings, after Enterprise-Managed Authorization, OAuth Client ID Metadata Document and OAuth Redirect. Before, it was an always-open bordered panel below them. - 'ClientSettingsForm': - 'ClientSettingsSection' gains '"webhook"'. - New optional 'webhookReceiver' prop. When it's set, the form renders an 'Accordion.

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [perf(auth/github-oidc): cache GitHub's JWKS between token exchanges](https://github.com/modelcontextprotocol/registry/pull/1924)

`modelcontextprotocol/registry` · **merged** · new · 分数 86 · 上游时间 2026-11-28T10:55:15Z

入选依据：T1 watchlist; security: audience, token; protocol: timeout; merged implementation; verify release separately。

> 上游摘录（未审读）：Today every call to '/auth/github-oidc' fetches GitHub's JWKS. The fetch runs inside the JWT keyfunc, so it happens before the signature, issuer or audience are checked, and any RS256 token with any 'kid' costs one request to GitHub. It also goes through 'http.DefaultClient', which has no timeout of its own. This keeps the parsed keys in the validator, by 'kid', for one hour. I picked one hour because that is the 'ma

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

## 发布与安全公告

显示 2 / 2 条；全部数据见当日 JSON。

### [v0.15.2](https://github.com/sparfenyuk/mcp-proxy/releases/tag/v0.15.2)

`sparfenyuk/mcp-proxy` · **published** · new · 分数 63 · 上游时间 2026-12-01T14:55:00Z

入选依据：T2 watchlist; protocol: stdio, cancel, timeout; release。

> 上游摘录（未审读）：## Fixes - Let the SDK finish stdio child cleanup before propagating cancellation on POSIX, avoiding premature child termination during startup failure. (#340) - Match the MCP SDK's HTTP client factory default: 300 seconds for reads and 30 seconds for connect, write, and pool operations. Explicit caller timeouts remain unchanged. (#342) - Reject unsafe named-server names in JSON configuration and '--named-server', ke

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [agents@0.34.1](https://github.com/cloudflare/agents/releases/tag/agents%400.34.1)

`cloudflare/agents` · **published** · new · 分数 55 · 上游时间 2026-11-25T20:07:38Z

入选依据：T1 watchlist; release。

> 上游摘录（未审读）：### Patch Changes - \[#3171\](https://github.com/cloudflare/agents/pull/3171) \['9448cd8'\](https://github.com/cloudflare/agents/commit/9448cd82e974a16015a66dac8f820a42474c4672) Thanks \[@ben-reitz\](https://github.com/ben-reitz)! - Support Pi 1.6.1 ('~1.6.1'). Pi tools now park with '{ kind: "sleep", signals, until }' instead of '{ sleep: { ... } }', and a signal's state is '{ kind: "value", value }' or '{ kind: "expired"

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

## 协议 / 工作组提交

显示 8 / 8 条；全部数据见当日 JSON。

### [Merge pull request #38 from modelcontextprotocol/paulc/sep3392-dpop-experimental](https://github.com/modelcontextprotocol/ext-auth/commit/2050149c748894fa3abf2131c9a937fcd387af96)

`modelcontextprotocol/ext-auth` · **committed** · new · 分数 71 · 上游时间 2026-12-01T09:34:41Z

入选依据：T1 watchlist; protocol: protocol; proposal: extension。

> 上游摘录（未审读）：Merge pull request #38 from modelcontextprotocol/paulc/sep3392-dpop-experimental Mark DPoP as experimental extension

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Apply suggestion from @PieterKas](https://github.com/modelcontextprotocol/ext-auth/commit/0719c5ccc929e82b3f457c4a5e5dd10c7e7d29d9)

`modelcontextprotocol/ext-auth` · **committed** · new · 分数 35 · 上游时间 2026-11-24T16:25:19Z

入选依据：T1 watchlist。

> 上游摘录（未审读）：Apply suggestion from @PieterKas

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Apply suggestion from @PieterKas](https://github.com/modelcontextprotocol/ext-auth/commit/a69d6aeb43ad053f0affd767502f075f9dd93691)

`modelcontextprotocol/ext-auth` · **committed** · new · 分数 35 · 上游时间 2026-11-24T16:24:32Z

入选依据：T1 watchlist。

> 上游摘录（未审读）：Apply suggestion from @PieterKas

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Apply suggestion from @PieterKas](https://github.com/modelcontextprotocol/ext-auth/commit/d6272edb4f35020130066ae91c73f4fd99d399c6)

`modelcontextprotocol/ext-auth` · **committed** · new · 分数 35 · 上游时间 2026-11-24T16:26:13Z

入选依据：T1 watchlist。

> 上游摘录（未审读）：Apply suggestion from @PieterKas

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Apply suggestion from @PieterKas](https://github.com/modelcontextprotocol/ext-auth/commit/e5906930749ebccf55e3d52e6bd7330a47971067)

`modelcontextprotocol/ext-auth` · **committed** · new · 分数 35 · 上游时间 2026-11-30T16:12:46Z

入选依据：T1 watchlist。

> 上游摘录（未审读）：Apply suggestion from @PieterKas

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Apply suggestion from @PieterKas](https://github.com/modelcontextprotocol/ext-auth/commit/eaef4110c7b571e184c7751d068414b96255a580)

`modelcontextprotocol/ext-auth` · **committed** · new · 分数 35 · 上游时间 2026-11-24T16:30:51Z

入选依据：T1 watchlist。

> 上游摘录（未审读）：Apply suggestion from @PieterKas

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs: leave inline emphasis in DPoP replay sections as written](https://github.com/modelcontextprotocol/ext-auth/commit/eec43c9924721ac5e5113b4b5694f81376e073c6)

`modelcontextprotocol/ext-auth` · **committed** · new · 分数 35 · 上游时间 2026-11-30T16:32:25Z

入选依据：T1 watchlist。

> 上游摘录（未审读）：docs: leave inline emphasis in DPoP replay sections as written Undo the bold list lead-ins and the backticks on 'iat' and 'jti' that the previous commit added to the replay sections. How those two lists should read is a content decision for the authors. The net change against e590693 is now limited to the Prettier blank lines, the plain "DPoP Proof Replay" heading, and the in-page anchor link. Co-Authored-By: Claude

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs: fix markdown formatting in DPoP spec](https://github.com/modelcontextprotocol/ext-auth/commit/b9170081871c1244b22e4bef6f865d7acafa8263)

`modelcontextprotocol/ext-auth` · **committed** · new · 分数 21 · 上游时间 2026-11-30T16:31:46Z

入选依据：T1 watchlist; proposal: specification; routine maintenance penalty。

> 上游摘录（未审读）：docs: fix markdown formatting in DPoP spec Make specification/experimental/dpop.mdx pass the Prettier check and compile as MDX. No wording changes. - Add the blank lines Prettier expects around the "Replay Protection with Nonces" and "Key Storage" headings. - Drop the '{#dpop-proof-replay}' heading attribute, which MDX parses as a JavaScript expression and fails on. The generated heading slug is the same, so the exis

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
