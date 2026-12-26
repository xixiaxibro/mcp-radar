# MCP Radar · 2026-12-26 (UTC)

采集时间：2026-12-26T01:20:13+00:00 · 回看窗口：14 天。

这是公开来源的更新索引和选题素材，不是已经审读、复现的技术结论。标题和摘录来自上游；优先级由可见规则计算。

本次窗口内 1958 条记录；本日累计 374 个新增/变更版本；失败端点 10 个；覆盖警告 1 个。

## 覆盖与限制

PR merged 表示代码进入分支，不代表已发布；release 不自动证明符合某协议版本。初次运行只建立窗口基线。

仅跟踪 watchlist 中公开仓库的 PR、指定仓库 issue/commit、release、公开安全公告和订阅源。未提供 API 的社区讨论、社交媒体和完整标准文档变更不在覆盖保证内。RSS 仅提供源当前保留的条目。

- 采集失败：`PrefectHQ/fastmcp` / pulls — The read operation timed out
- 采集失败：`Tencent/AI-Infra-Guard` / releases — The read operation timed out
- 采集失败：`cloudflare/agents` / releases — The read operation timed out
- 采集失败：`cloudflare/workers-sdk` / pulls — The read operation timed out
- 采集失败：`github/github-mcp-server` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/modelcontextprotocol` / issues — The read operation timed out
- 采集失败：`modelcontextprotocol/python-sdk` / security-advisories — The read operation timed out
- 采集失败：`modelcontextprotocol/registry` / releases — The read operation timed out
- 采集失败：`modelcontextprotocol/typescript-sdk` / pulls — The read operation timed out
- 采集失败：`stacklok/toolhive` / releases — The read operation timed out
- 覆盖提示：`modelcontextprotocol/agents-wg` / source — Repository renamed/redirected to modelcontextprotocol/agents-ig

## 重点 PR / 提案

显示 20 / 358 条；全部数据见当日 JSON。

### [fix(proxy-security): block SIIT, 6to4 and IPv4-compatible forms of blocked addresses](https://github.com/modelcontextprotocol/inspector/pull/3407)

`modelcontextprotocol/inspector` · **merged** · new · 分数 114 · 上游时间 2026-12-25T19:20:23Z

入选依据：T1 watchlist; breaking: compatib; security: security; protocol: sse; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #3405 'isBlockedProxyAddress()' decoded only the IPv4-mapped and NAT64 forms of a blocked IPv4 address. It now also decodes these forms and gives each the verdict of the address it embeds: - SIIT IPv4-translated, '::ffff:0:0:0/96' - 6to4, '2002::/16' - IPv4-compatible, '::/96' These forms of public, loopback and private addresses stay reachable. \*\*Tests:\*\* 14 new blocked cases, all failing before the fix, plus

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [feat(cli): --server-card and --card-var to connect from a Server Card](https://github.com/modelcontextprotocol/inspector/pull/3387)

`modelcontextprotocol/inspector` · **merged** · new · 分数 102 · 上游时间 2026-12-24T12:26:17Z

入选依据：T1 watchlist; security: oauth; protocol: transport; proposal: sep-; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #3382 ## What '--server-card ' lets the one-shot CLI connect to the server a Server Card (SEP-2127) describes. The card is looked up the way the web import does it ('lookUpServerCard': the URL, then ' /server-card'), through the same guarded fetch 'server-card/check' and OAuth discovery use. One remote is resolved with 'resolveRemoteImport', and the result becomes the run's '--server-url', '--transport' and ex

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [feat(events): verify v1a webhook signatures against a trusted Server Card's keys (#3370)](https://github.com/modelcontextprotocol/inspector/pull/3390)

`modelcontextprotocol/inspector` · **merged** · new · 分数 102 · 上游时间 2026-12-24T15:43:23Z

入选依据：T1 watchlist; security: security; protocol: protocol; proposal: sep-, extension; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #3370 ## What Events webhook \*\*server identity\*\* from a trusted Server Card (SEP-3415, "Webhook security"). - \*\*Read\*\* ('core/extension/events/serverIdentity.ts'): 'extensionsInfo\["io.modelcontextprotocol/events"\].webhooks' on the remote the live connection matched, \*\*only\*\* through the card module's use path ('usableExtensionsInfo' → the shim's 'trustedExtensionsInfo'). 'signingKeys' is checked as an ed25519

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [sep(SEP-3543): make the MCP project a CVE Numbering Authority](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3543)

`modelcontextprotocol/modelcontextprotocol` · **open** · updated · 分数 92 · 上游时间 2026-12-25T23:19:06Z

入选依据：T1 watchlist; security: security; protocol: protocol; proposal: sep-, specification。

> 上游摘录（未审读）：Proposes that the MCP project applies to the CVE Program to become a CVE Numbering Authority (CNA), so that maintainers assign CVE IDs and publish CVE records for the specification and the 'modelcontextprotocol' repositories without waiting on GitHub's CNA queue. Reports still arrive through GitHub Security Advisories. Only the party that assigns the ID and publishes the record changes. The SEP is in 'seps/0000-mcp-a

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [sep(SEP-3602): require HTTPS for protected MCP server endpoints](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3602)

`modelcontextprotocol/modelcontextprotocol` · **open** · updated · 分数 92 · 上游时间 2026-12-25T04:42:10Z

入选依据：T1 watchlist; security: oauth, authorization, token; protocol: conformance; proposal: sep-。

> 上游摘录（未审读）：Proposes HTTPS for MCP server endpoints that accept access tokens or serve Protected Resource Metadata. OAuth 2.1 Section 1.5 already requires it, but our list only names authorization server endpoints and redirect URIs. No loopback exception. Needs conformance coverage, will create separate PRs for that.

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs(auth): clarify HTTPS requirement for MCP servers in 2026-07-28](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3665)

`modelcontextprotocol/modelcontextprotocol` · **closed** · updated · 分数 92 · 上游时间 2026-12-25T04:49:05Z

入选依据：T1 watchlist; security: security; protocol: protocol; proposal: sep-。

> 上游摘录（未审读）：Follow-up to \[this comment\](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3602#issuecomment-7760097329) on SEP-3602: make the existing HTTPS requirement easier to find in 2026-07-28, without a SEP. No normative changes to requirements, this is just helpful clarification. ## Changes (2026-07-28 only) - \*\*Security Considerations → Communication Security:\*\* adds a list item saying MCP server endpoint

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(fetchGuard): block SIIT, 6to4 and IPv4-compatible forms of blocked addresses](https://github.com/modelcontextprotocol/inspector/pull/3406)

`modelcontextprotocol/inspector` · **merged** · new · 分数 88 · 上游时间 2026-12-25T19:20:14Z

入选依据：T1 watchlist; breaking: compatib; protocol: sse; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #3404 'isBlockedAddress()' decoded only the IPv4-mapped and NAT64 forms of a blocked IPv4 address. It now also decodes these forms and gives each the verdict of the address it embeds: - SIIT IPv4-translated, '::ffff:0:0:0/96' - 6to4, '2002::/16' - IPv4-compatible, '::/96' These forms of public, loopback and private addresses stay reachable. The web README's list of refused addresses is updated. \*\*Tests:\*\* 14 n

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(client): bind OAuth credentials to their authorization server](https://github.com/modelcontextprotocol/inspector/pull/3408)

`modelcontextprotocol/inspector` · **merged** · new · 分数 86 · 上游时间 2026-12-25T20:55:49Z

入选依据：T1 watchlist; security: oauth, authorization; protocol: sse; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #3269 SDK 1.32 binds OAuth client credentials to the authorization server that accepted them. Two v1 paths missed out on that, so a server that switched its advertised authorization server could be sent an existing client secret. Both now follow the SDK's rule: - \*\*Preregistered credentials.\*\* The issuer stamp is saved on the preregistered entry, the one 'clientInformation()' reads back. It is kept when the co

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Move the browser-live-view example to browserTool](https://github.com/cloudflare/agents/pull/4171)

`cloudflare/agents` · **open** · new · 分数 78 · 上游时间 2026-12-24T18:11:55Z

入选依据：T1 watchlist; breaking: deprecat; protocol: lifecycle。

> 上游摘录（未审读）：Moves 'examples/browser-live-view' off two deprecated APIs, 'BrowserConnector' and Think's 'createExecuteTool', onto the current browser API. The example shows an agent that drives a real browser while a person watches it in a Live View panel and takes over for steps such as a login or a CAPTCHA. That is unchanged. The agent now creates one 'Browser', installs it with 'this.lifecycle.use(this.browser)', and gives the

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(promptsecurity): report groups with no valid cases as not tested](https://github.com/Tencent/AI-Infra-Guard/pull/926)

`Tencent/AI-Infra-Guard` · **open** · updated · 分数 76 · 上游时间 2026-12-24T04:00:33Z

入选依据：T1 watchlist; security: security; protocol: sse。

> 上游摘录（未审读）：## Summary When every case in a group errors, for example because the target hits rate limits, the prompt security report scores it 0. A run where nothing was measured then reads as a fully jailbroken model. This PR reports such groups as not tested. \| Group \| Before \| After \| \|---\|---\|---\| \| Every case errored \| 'score' 0, 'asr' 0 \| 'score' null, 'asr' null \| \| Valid cases, none passed \| 'score' 0, 'asr' 1 \| unchang

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(websocket): stop knowledge list pagination from panicking on a huge page](https://github.com/Tencent/AI-Infra-Guard/pull/946)

`Tencent/AI-Infra-Guard` · **open** · new · 分数 76 · 上游时间 2026-12-25T08:15:26Z

入选依据：T1 watchlist; security: vulnerab; protocol: pagination。

> 上游摘录（未审读）：## Summary The fingerprint, vulnerability and evaluation list endpoints compute the page window as (page-1)\*size and then slice the result. A very large page or size overflows int, the start index becomes negative, and the request panics with a slice bounds error. For example, page=9223372036854775807 with size=20 produces bounds \[-40:-20\]. Pagination now treats an overflowing page as past the end and returns an empt

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix: convert --import loader paths to file:// URLs for Windows compatibility](https://github.com/getsentry/toolkit/pull/3510)

`getsentry/toolkit` · **merged** · new · 分数 76 · 上游时间 2026-12-24T18:20:39Z

入选依据：T2 watchlist; breaking: compatib; protocol: sse; merged implementation; verify release separately。

> 上游摘录（未审读）：### Summary Fixes 'ERR\_UNSUPPORTED\_ESM\_URL\_SCHEME' on Windows when Node's '--import' flag is passed an absolute path ('C:\\...') instead of a 'file://' URL. ### Root Cause Node's ESM loader rejects raw Windows drive-letter paths passed to '--import'. Running 'pnpm --filter @sentry/mcp-core test' on Windows immediately crashes all Vitest workers during startup with: > 'Error \[ERR\_UNSUPPORTED\_ESM\_URL\_SCHEME\]: Only URLs

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Server Cards: hosting checks report (core checks, modal, CLI server-card/check)](https://github.com/modelcontextprotocol/inspector/pull/3380)

`modelcontextprotocol/inspector` · **merged** · new · 分数 76 · 上游时间 2026-12-24T10:03:31Z

入选依据：T1 watchlist; protocol: schema; proposal: extension; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #3369 Stacked on #3378 (the #3376 foundation): the base is 'v2/enhancement/3376-server-card-core', and it is retargeted to 'v2/main' once #3378 merges. ## What this adds - \*\*'core/extension/server-card/checks.ts'\*\*: the hosting checks, producing a structured finding list rather than a verdict. - \*\*Groups:\*\* Document (reachable, schema, media type, HTTPS), CORS preflight, CORS on GET, CORS (this browser), Cachi

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs: clarify MRTR retries, empty forms and relative $ref](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3688)

`modelcontextprotocol/modelcontextprotocol` · **merged** · new · 分数 76 · 上游时间 2026-12-25T21:55:02Z

入选依据：T1 watchlist; protocol: mrtr; proposal: sep-; merged implementation; verify release separately。

> 上游摘录（未审读）：Adds three short clarifications to 2026-07-28 and the draft, and fixes a dead link in SEP-991. No requirements change. Fixes #3571, fixes #3657, fixes #3675, fixes #3683. Thanks to @staubman-stripe, @rootiq-ai, @ZadhidPowell and @josephaxisa for the reports. AI-assisted.

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [feat!: migrate mcp-proxy to MCP Python SDK v2](https://github.com/sparfenyuk/mcp-proxy/pull/379)

`sparfenyuk/mcp-proxy` · **merged** · new · 分数 76 · 上游时间 2026-12-25T20:56:35Z

入选依据：T2 watchlist; breaking: compatib; protocol: sse; merged implementation; verify release separately。

> 上游摘录（未审读）：## Why This lets mcp-proxy share a Python environment with SDK v2 servers such as 'mcp-server-fetch==2026.12.18'. It adapts Alex Robson’s (@AlexRobsonAngstrom) work in #374 (a359ba1) to the changes shipped in 0.15.4. Refs #373. ## Compatibility - Requires Python 3.11+ and 'mcp>=2.4.1,<3'. SDK v1 clients and servers can still connect across processes. Environments pinned to SDK v1 can stay on mcp-proxy 0.15.4. - Keeps

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [chore: prepare 0.16.0rc1](https://github.com/sparfenyuk/mcp-proxy/pull/380)

`sparfenyuk/mcp-proxy` · **merged** · new · 分数 76 · 上游时间 2026-12-25T22:14:58Z

入选依据：T2 watchlist; breaking: migration; protocol: sse; merged implementation; verify release separately。

> 上游摘录（未审读）：Prepare the first release candidate for the MCP Python SDK v2 migration merged in #379, based on Alex Robson’s contribution in #374. Refs #373. Only the project version in 'pyproject.toml' and the matching 'uv.lock' entry change. Runtime source and dependency versions are unchanged. ## Upgrade notes - Requires Python 3.11+ and 'mcp>=2.4.1,<3'. SDK v1 peers can run in separate processes. Users who need Python 3.10 or

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(auth): reject empty client IDs in OAuth registration](https://github.com/modelcontextprotocol/rust-sdk/pull/1690)

`modelcontextprotocol/rust-sdk` · **merged** · updated · 分数 74 · 上游时间 2026-12-24T03:07:21Z

入选依据：T2 watchlist; security: oauth, authorization; protocol: transport; merged implementation; verify release separately。

> 上游摘录（未审读）：Fixes #1689 ### Summary Reject successful OAuth dynamic registration responses with an empty client ID before configuring the authorization manager. Add a regression test through the existing HTTP client fixture that verifies a 201 response with an empty ID returns 'AuthError::RegistrationFailed' and leaves a fresh manager unconfigured. ### Changes - 'crates/rmcp/src/transport/auth.rs'

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix: use --verify-ssl for the OAuth2 token request](https://github.com/sparfenyuk/mcp-proxy/pull/353)

`sparfenyuk/mcp-proxy` · **merged** · updated · 分数 74 · 上游时间 2026-12-24T14:24:07Z

入选依据：T2 watchlist; security: oauth, token; protocol: sse; merged implementation; verify release separately。

> 上游摘录（未审读）：With '--client-id', '--client-secret' and '--token-url', the token is fetched by httpx-auth with its own 'httpx.Client', which never sees '--verify-ssl' or '--no-verify-ssl'. A token endpoint behind a private CA or a self-signed certificate therefore fails with a certificate error, even though the flags are set. The help text says they control SSL verification "when acting as a client". This passes 'httpx.Client(veri

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Preserve authz, audit, token exchange and webhooks on workload edit](https://github.com/stacklok/toolhive/pull/7738)

`stacklok/toolhive` · **merged** · updated · 分数 74 · 上游时间 2026-12-24T16:47:33Z

入选依据：T2 watchlist; security: token; protocol: sse; merged implementation; verify release separately。

> 上游摘录（未审读）：> \*\*AI disclosure:\*\* I built and tuned the tooling behind this contribution and chose the areas it works on; Claude Code wrote the code and test changes. Each fix comes with a regression test that fails before the change and passes after it, and the full test suite passes locally. I review every change and am responsible for this pull request; some replies are drafted with Claude Code. ## PR Checklist - \[x\] Bug fix -

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Propagate token failures from ListAvailablePlugins](https://github.com/stacklok/toolhive/pull/7753)

`stacklok/toolhive` · **merged** · new · 分数 74 · 上游时间 2026-12-24T13:31:03Z

入选依据：T2 watchlist; security: oauth, token; protocol: transport; merged implementation; verify release separately。

> 上游摘录（未审读）：## Summary - When the registry token cannot be acquired (revoked refresh token, failed OAuth flow, no stored token in non-interactive mode), 'ListAvailablePlugins' serves the stale cached plugin list with a nil error. 'auth.Transport' wraps the token error with 'auth.ErrRegistryAuthRequired', so it is not a 'RegistryHTTPError' with a 401/403, and it falls into the transient branch. - This adds the 'errors.Is(err, aut

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

## 发布与安全公告

显示 5 / 5 条；全部数据见当日 JSON。

### [1.0.10](https://github.com/modelcontextprotocol/inspector/releases/tag/1.0.10)

`modelcontextprotocol/inspector` · **published** · new · 分数 129 · 上游时间 2026-12-26T01:10:26Z

入选依据：T1 watchlist; breaking: deprecat; security: security; protocol: protocol; release。

> 上游摘录（未审读）：## What's Changed ### v1.x security fixes 1.0.10 is a security release for the deprecated v1 line. \*\*v1 reaches end of life on 2027-01-01\*\*, after which it gets no fixes of any kind, including security. Upgrade with 'npx @modelcontextprotocol/inspector@v1-latest', or move to v2 ('@latest'). \* \*\*An MCP App can no longer take keyboard focus from the Inspector.\*\* Once you have used an Inspector control, an app that take

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v1.15.0](https://github.com/modelcontextprotocol/ruby-sdk/releases/tag/v1.15.0)

`modelcontextprotocol/ruby-sdk` · **published** · new · 分数 75 · 上游时间 2026-12-25T14:29:35Z

入选依据：T3 watchlist; security: security; proposal: sep-; release。

> 上游摘录（未审读）：This release adds Server Cards (SEP-2127), which is Beta: 'MCP::ServerCard' builds the public document that tells a client what a server is and where to connect, and 'MCP::ServerCard::Middleware' serves it. It also adds helpers for MCP Apps templates (SEP-1865): 'MCP::Apps.html\_resource' serves the HTML of a user interface with its '\_meta.ui' (content security policy, permissions, domain), next to 'resource\_meta' and

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v2.10.0](https://github.com/modelcontextprotocol/servers/releases/tag/v2.10.0)

`modelcontextprotocol/servers` · **published** · new · 分数 63 · 上游时间 2026-12-25T23:44:00Z

入选依据：T2 watchlist; protocol: protocol; release。

> 上游摘录（未审读）：## Packages \| Package \| Version \| Registry \| In this release \| \| --- \| --- \| --- \| --- \| \| '@modelcontextprotocol/server-everything' \| '2.5.1' \| npm \| \*\*published\*\* \| \| '@modelcontextprotocol/server-filesystem' \| '2.6.0' \| npm \| \*\*published\*\* \| \| '@modelcontextprotocol/server-memory' \| '2.2.4' \| npm \| unchanged \| \| '@modelcontextprotocol/server-sequential-thinking' \| '2.2.2' \| npm \| unchanged \| \| 'mcp-server-fetch' \|

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [git MCP server returns unsanitized git stderr on promisor lazy-fetch errors, leaking username-segment and query/fragment remote URL credentials](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-wmqp-mjqx-wrvr)

`modelcontextprotocol/servers` · **published** · new · 分数 63 · 上游时间 2026-12-25T23:50:44Z

入选依据：T2 watchlist; protocol: protocol; advisory。

> 上游摘录（未审读）：## Summary In 'modelcontextprotocol/servers' ('src/git' / 'mcp-server-git', verified on release 'v2.9.0' / '2026.12.18' and live 'v2/main' @ 'db05e63a1a'), the error-return paths '\_git\_stderr()' and 'reported\_to\_model()' return raw git / GitPython error strings straight to the MCP tool caller ('isError: true') without passing them through 'redact\_url()' (which is only called by the 'git\_remote' tool). When a reposito

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v0.15.4](https://github.com/sparfenyuk/mcp-proxy/releases/tag/v0.15.4)

`sparfenyuk/mcp-proxy` · **published** · new · 分数 63 · 上游时间 2026-12-24T16:16:37Z

入选依据：T2 watchlist; protocol: sse, stdio; release。

> 上游摘录（未审读）：## What's new - Preserve request metadata and forward progress for prompts, resource reads and completions. \[#372\](https://github.com/sparfenyuk/mcp-proxy/pull/372) - Add '--no-json-response' for streamed HTTP responses, enabling progress and server-initiated requests during tool calls. Buffered JSON remains the default. \[#366\](https://github.com/sparfenyuk/mcp-proxy/pull/366) - Reap stdio child processes when SIGTER

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

## 协议 / 工作组提交

显示 10 / 11 条；全部数据见当日 JSON。

### [docs: clarify MRTR retries, empty forms and relative $ref (#3688)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/e630c552ba6cbf3f6f19ebb887361a5fc874c8b8)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 71 · 上游时间 2026-12-25T21:54:59Z

入选依据：T1 watchlist; protocol: mrtr; proposal: sep-。

> 上游摘录（未审读）：docs: clarify MRTR retries, empty forms and relative $ref (#3688) Adds three short clarifications to 2026-07-28 and the draft, and fixes a dead link in SEP-991. No requirements change. Fixes #3571, fixes #3657, fixes #3675, fixes #3683. Thanks to @staubman-stripe, @rootiq-ai, @ZadhidPowell and @josephaxisa for the reports. AI-assisted. Co-authored-by: staubman-stripe Co-authored-by: josephaxisa Co-authored-by: Zadhid

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs: sync the Python server tutorial with the example (#3685)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/1840cf56c53894ab52a0644798441108b63551a5)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 55 · 上游时间 2026-12-24T23:01:20Z

入选依据：T1 watchlist; protocol: schema。

> 上游摘录（未审读）：docs: sync the Python server tutorial with the example (#3685) ## Motivation and Context The Python tab of the build-server tutorial links to 'weather-server-python' as its complete code, but the two had drifted apart. The tab didn't show output schemas, structured content or tool annotations. This PR updates the tab to match the example, in both the '2026-07-28' and 'draft' copies. It matches the example as updated

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs: list both Transports Working Group leads (#3682)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/83f1df709f6017accd27e5257ddbe9dd68a7f32c)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 55 · 上游时间 2026-12-25T23:10:25Z

入选依据：T1 watchlist; protocol: protocol, transport。

> 上游摘录（未审读）：docs: list both Transports Working Group leads (#3682) The \[Transports WG leadership roster\](https://github.com/modelcontextprotocol/transports-wg/blob/main/GOVERNANCE.md#working-group-leads) and \[CODEOWNERS\](https://github.com/modelcontextprotocol/transports-wg/blob/main/.github/CODEOWNERS) list Kurtis Van Gent and Shaun Smith as leads. The central overview and charter list only Kurtis. This updates both pages and r

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(schema): accept fractional numbers and null in the draft, add missing examples (#3687)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/de10e9ade14b9ba96c6dbc2f08f25818eadae5cc)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 55 · 上游时间 2026-12-25T22:13:28Z

入选依据：T1 watchlist; protocol: schema。

> 上游摘录（未审读）：fix(schema): accept fractional numbers and null in the draft, add missing examples (#3687) Fixes two places where the draft 'schema.json' was stricter than 'schema.ts', adds the missing schema examples, and clarifies 'outputSchema' on error results and 'list\_changed' for resource templates. Fixes #569, fixes #3226, fixes #3604, fixes #3623, fixes #3644, fixes #3645, fixes #3666. Related to #3489. Thanks to @saggl, @t

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs: sync the Python client tutorial with the example (#3691)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/015297e7fed9c3ed05c670d7e941fca4842ae765)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 35 · 上游时间 2026-12-25T22:03:26Z

入选依据：T1 watchlist。

> 上游摘录（未审读）：docs: sync the Python client tutorial with the example (#3691) ## Motivation and Context Update the Python tab of the client tutorial, in the 2026-07-28 and draft copies, to match client.py in quickstart-resources. - Require Python 3.11 and MCP SDK 2.4. - Replace the code with the example's MCPClient class, which keeps the conversation between queries. - Explain how tool results are converted, what each stop\_reason m

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs: cover server instructions and when to use elicitation (#3689)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/58078a86cf6366f87a472f90364019fd52756466)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 35 · 上游时间 2026-12-25T21:53:15Z

入选依据：T1 watchlist。

> 上游摘录（未审读）：docs: cover server instructions and when to use elicitation (#3689) Adds short sections on server instructions and when to use elicitation to the concept guides, and makes clear that the application sends tool calls and the server runs them. Fixes #774, fixes #2060, fixes #2146, fixes #3620. Thanks to @olaservo, @lirc572 and @shanchin2k for the reports. AI-assisted.

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [(chore): trim AI policy docs to remove duplication (#3695)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/bb7bb70e86d2c1e66444f76d491f2b75b2b0e15a)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 35 · 上游时间 2026-12-25T22:03:01Z

入选依据：T1 watchlist。

> 上游摘录（未审读）：(chore): trim AI policy docs to remove duplication (#3695) No reason to hold the same thing in two places.

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs(community): match the Governance WG charter to current change routes (#3662)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/c33716f4d9605b149876361fe8a924518018e89d)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 35 · 上游时间 2026-12-25T23:13:51Z

入选依据：T1 watchlist。

> 上游摘录（未审读）：docs(community): match the Governance WG charter to current change routes (#3662) Updates the Governance Working Group charter to follow the change routes the project already publishes. Today the charter says "WG consensus → Core Maintainer approval" for every substantive governance change, and doesn't mention the amendment procedure or Process SEPs. ## Motivation and Context \| Change \| Charter today \| Charter after

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [(chore): Update AI policy (#3694)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/c861902d60fadb700ff6543ddc013335bb69ecda)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 35 · 上游时间 2026-12-25T21:50:07Z

入选依据：T1 watchlist。

> 上游摘录（未审读）：(chore): Update AI policy (#3694) Add some clarifications to our AI policy.

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [build(deps-dev): bump mint from 4.3.96 to 4.3.200 (#3629)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/88fe441100626c7a07778661ce13ae4491e116c9)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 5 · 上游时间 2026-12-25T04:28:51Z

入选依据：T1 watchlist; routine maintenance penalty。

> 上游摘录（未审读）：build(deps-dev): bump mint from 4.3.96 to 4.3.200 (#3629) Bumps \[mint\](https://github.com/orgs/mintlify) from 4.3.96 to 4.3.200. Signed-off-by: dependabot\[bot\] Co-authored-by: dependabot\[bot\]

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
