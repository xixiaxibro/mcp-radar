# MCP Radar · 2026-12-11 (UTC)

采集时间：2026-12-11T01:17:10+00:00 · 回看窗口：14 天。

这是公开来源的更新索引和选题素材，不是已经审读、复现的技术结论。标题和摘录来自上游；优先级由可见规则计算。

本次窗口内 1478 条记录；本日累计 289 个新增/变更版本；失败端点 12 个；覆盖警告 1 个。

## 覆盖与限制

PR merged 表示代码进入分支，不代表已发布；release 不自动证明符合某协议版本。初次运行只建立窗口基线。

仅跟踪 watchlist 中公开仓库的 PR、指定仓库 issue/commit、release、公开安全公告和订阅源。未提供 API 的社区讨论、社交媒体和完整标准文档变更不在覆盖保证内。RSS 仅提供源当前保留的条目。

- 采集失败：`PrefectHQ/fastmcp` / pulls — Unterminated string starting at: line 1 column 1690968 (char 1690967)
- 采集失败：`PrefectHQ/fastmcp` / releases — Unterminated string starting at: line 1 column 751858 (char 751857)
- 采集失败：`awslabs/mcp` / pulls — Unterminated string starting at: line 1 column 2344690 (char 2344689)
- 采集失败：`cloudflare/agents` / pulls — Unterminated string starting at: line 1 column 1743414 (char 1743413)
- 采集失败：`getsentry/toolkit` / pulls — Expecting ':' delimiter: line 1 column 1887166 (char 1887165)
- 采集失败：`lastmile-ai/mcp-agent` / pulls — Unterminated string starting at: line 1 column 1733815 (char 1733814)
- 采集失败：`modelcontextprotocol/ext-auth` / pulls — Unterminated string starting at: line 1 column 507252 (char 507251)
- 采集失败：`modelcontextprotocol/ext-tasks` / pulls — Unterminated string starting at: line 1 column 689339 (char 689338)
- 采集失败：`modelcontextprotocol/mcpb` / pulls — Unterminated string starting at: line 1 column 1781702 (char 1781701)
- 采集失败：`modelcontextprotocol/modelcontextprotocol` / issues — Unterminated string starting at: line 1 column 634068 (char 634067)
- 采集失败：`stacklok/toolhive` / pulls — Unterminated string starting at: line 1 column 2173237 (char 2173236)
- 采集失败：`stacklok/toolhive` / releases — Unterminated string starting at: line 1 column 1615489 (char 1615488)
- 覆盖提示：`modelcontextprotocol/agents-wg` / source — Repository renamed/redirected to modelcontextprotocol/agents-ig

## 重点 PR / 提案

显示 20 / 278 条；全部数据见当日 JSON。

### [Support DPoP (RFC 9449 / SEP-1932) in the OAuth client](https://github.com/modelcontextprotocol/inspector/pull/3200)

`modelcontextprotocol/inspector` · **merged** · new · 分数 102 · 上游时间 2026-12-10T17:52:23Z

入选依据：T1 watchlist; security: oauth; protocol: protocol; proposal: sep-, specification; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #2981 Adds opt-in DPoP (RFC 9449, adopted for MCP by SEP-1932) to the OAuth client. It is a per-server setting and is off by default. It follows the three design decisions the maintainer approved, which are \[recorded on the issue\](https://github.com/modelcontextprotocol/inspector/issues/2981#issuecomment-7590256428) and in 'specification/dpop.md'. ## How it works The proof crypto is the SDK's own ('@modelconte

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs: propose a change process for MCP Apps](https://github.com/modelcontextprotocol/ext-apps/pull/896)

`modelcontextprotocol/ext-apps` · **open** · new · 分数 88 · 上游时间 2026-12-09T17:35:28Z

入选依据：T2 watchlist; breaking: breaking, compatib; security: security; proposal: proposal。

> 上游摘录（未审读）：Proposes a change process for MCP Apps, and a bot that runs most of it. For WG review. It isn't in effect until the WG adopts it. ## What's here - 'process/README.md': when a change needs a proposal, the workflow, sponsors, implementers, review, and how changes reach a stable revision. - 'process/COMPATIBILITY.md': what counts as breaking, how to make a breaking change, security changes and vendor features. - '.githu

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Promote registry v1.8.24 to production](https://github.com/modelcontextprotocol/registry/pull/1969)

`modelcontextprotocol/registry` · **merged** · new · 分数 88 · 上游时间 2026-12-11T01:00:10Z

入选依据：T1 watchlist; breaking: migration; protocol: protocol; merged implementation; verify release separately。

> 上游摘录（未审读）：Promote the registry and its scheduled jobs to v1.8.24. Registry admins can block and unblock publisher namespaces at runtime. The migration carries the existing publisher block into PostgreSQL. The release also upgrades golang.org/x/net to v0.64.0 for GO-2026-7051. \[Feature PR\](https://github.com/modelcontextprotocol/registry/pull/1968) · \[Release\](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.2

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs: record HTTP over STDIO negotiation decision](https://github.com/modelcontextprotocol/transports-wg/pull/61)

`modelcontextprotocol/transports-wg` · **merged** · updated · 分数 88 · 上游时间 2026-12-11T00:24:43Z

入选依据：T1 watchlist; breaking: migration, deprecat; protocol: protocol, transport, stdio; merged implementation; verify release separately。

> 上游摘录（未审读）：Compares startup protocol negotiation with explicit transport selection through user configuration. Recommends introducing stdio-v2 experimentally, followed by migration under MCP's deprecation policy.

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Use REMOTE\_AUTH\_HEADER at the remaining sites and name the toast autoClose tiers](https://github.com/modelcontextprotocol/inspector/pull/3207)

`modelcontextprotocol/inspector` · **merged** · new · 分数 86 · 上游时间 2026-12-10T18:35:58Z

入选依据：T1 watchlist; security: oauth, token; protocol: transport; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #3198 Finishes the #3146 follow-up. Behavior-neutral: every site keeps its value. \*\*'x-mcp-remote-auth' -> 'REMOTE\_AUTH\_HEADER'\*\* ('core/mcp/remote/constants.ts'), import plus a one-token swap at each site: - 'core/auth/oauth-persist.ts' (3 header writes) - 'core/mcp/remote/remoteClientTransport.ts' (2) - 'core/mcp/remote/node/server.ts' (auth middleware header read, CORS 'Access-Control-Allow-Headers' value,

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs: add Kiro to the extension client matrix](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3642)

`modelcontextprotocol/modelcontextprotocol` · **merged** · new · 分数 82 · 上游时间 2026-12-10T17:51:37Z

入选依据：T1 watchlist; security: oauth; proposal: extension; merged implementation; verify release separately。

> 上游摘录（未审读）：Adds a \*\*Kiro\*\* row to the extension support matrix and removes the separate \*\*Kiro Crew\*\* row, since Kiro Crew runs the same agent as the Kiro IDE and CLI. \| Extension \| Kiro \| \|---\|---\| \| MCP Apps \| Partial: Kiro Crew renders MCP Apps (\[docs\](https://github.com/kirodotdev/KiroCrew/blob/main/src/kiro\_crew/docs/mcp-apps.md)) \| \| OAuth Client Credentials \| ✓ (Kiro CLI 3.10.1, Kiro IDE 1.7.2) \| \| Enterprise-Managed Aut

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Support the core of the Tasks extension](https://github.com/modelcontextprotocol/ruby-sdk/pull/745)

`modelcontextprotocol/ruby-sdk` · **merged** · updated · 分数 82 · 上游时间 2026-12-10T15:12:21Z

入选依据：T3 watchlist; breaking: compatib; protocol: protocol; proposal: sep-, specification, extension; merged implementation; verify release separately。

> 上游摘录（未审读）：## Motivation and Context SEP-2663 removed the experimental tasks of the 2025-11-25 specification from the core protocol and defined them again, not wire-compatibly, as the extension 'io.modelcontextprotocol/tasks' for 2026-07-28: the server decides per request whether to answer with a task, 'tasks/result' and 'tasks/list' are gone, and the result is read through 'tasks/get'. The SDK did not implement it. This adds i

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs: propose HTTP over STDIO negotiation](https://github.com/modelcontextprotocol/transports-wg/pull/66)

`modelcontextprotocol/transports-wg` · **open** · updated · 分数 78 · 上游时间 2026-12-11T00:31:59Z

入选依据：T1 watchlist; breaking: compatib; protocol: transport, stdio, negotiat。

> 上游摘录（未审读）：Proposes using 'server/discover' and 'supportedVersions' to select an HTTP-only MCP revision, then sending the HTTP/2 preface on the same pipes. Compatible clients and servers can switch without restarting the process or introducing a separate transport capability or upgrade RPC. Covers HTTP/STDIO/Both compatibility, existing stateful/stateless negotiation, parser handoff and failure boundaries, and direct HTTP/2 sta

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Create GitHub mcp](https://github.com/github/github-mcp-server/pull/4064)

`github/github-mcp-server` · **closed** · updated · 分数 76 · 上游时间 2026-12-10T15:29:35Z

入选依据：T1 watchlist; security: security, token; protocol: schema。

> 上游摘录（未审读）：## Summary ## Why Fixes # ## What changed - - ## MCP impact - \[x\] No tool or API changes - \[ \] Tool schema or behavior changed - \[x\] New tool added ## Prompts tested (tool changes only) - ## Security / limits - \[ \] No security or limits impact - \[ \] Auth / permissions considered - \[x\] Data exposure, filtering, or token/size limits considered ## Tool renaming - \[ \] I am renaming tools as part of this PR (e.g. a part o

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [feat(authorization-server): Add RFC 9207 iss parameter check to MCP 2026-07-28 conformance test for AS](https://github.com/modelcontextprotocol/conformance/pull/581)

`modelcontextprotocol/conformance` · **open** · updated · 分数 76 · 上游时间 2026-12-09T03:32:23Z

入选依据：T1 watchlist; security: authorization; protocol: sse, conformance。

> 上游摘录（未审读）：closes #580 ## Motivation and Context Described in #580 ## How Has This Been Tested? - 'npm test' (Test Files 48 passed, Tests 646 passed) - 'npm start -- list --authorization --spec-version 2026-07-28' and 'npm start -- list --authorization --spec-version 2025-11-25' (same two scenario: authorization-server-metadata-endpoint, authorization-code-grant) ### Test against real AS (keycloak) - MCP 2026-07-28 - 'npm start

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Convert web and mcpdo test stubs to partialMock (#3217, 2/2)](https://github.com/modelcontextprotocol/inspector/pull/3226)

`modelcontextprotocol/inspector` · **open** · new · 分数 76 · 上游时间 2026-12-11T01:02:02Z

入选依据：T1 watchlist; security: oauth; protocol: protocol, transport。

> 上游摘录（未审读）：Closes #3217 PR 2 of 2 for #3217, following #3221, which added 'partialMock '. Tests only; no runtime change. ## What changed - \*\*Web and mcpdo test stubs converted to 'partialMock'.\*\* These are the 'InspectorClient', 'InspectorClientProtocol', 'AppBridge', 'OAuthStorage', 'Transport', 'OAuthCallbackServer', 'LoggerOption', 'McpSubscription', 'Request' and DOM-element stubs. - \*\*Wrong stub signatures fixed rather tha

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(test): time out stalled stdio reads per line](https://github.com/modelcontextprotocol/rust-sdk/pull/1616)

`modelcontextprotocol/rust-sdk` · **merged** · updated · 分数 76 · 上游时间 2026-12-10T03:14:32Z

入选依据：T2 watchlist; breaking: breaking; protocol: stdio; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #1556 ## Motivation and Context 'raw\_client\_concurrent\_large\_stdio\_tool\_responses\_are\_not\_lost' no longer fails on slow machines when all responses arrive. ## How Has This Been Tested? - \[x\] Automated unit / integration tests - \[ \] Tested manually - \[ \] Tested in a real application ## Breaking Changes None. ## Types of changes - \[ \] Bug fix (non-breaking change which fixes an issue) - \[ \] New feature (non-brea

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(test): make two tests pass on Windows](https://github.com/modelcontextprotocol/rust-sdk/pull/1618)

`modelcontextprotocol/rust-sdk` · **merged** · updated · 分数 76 · 上游时间 2026-12-10T03:14:46Z

入选依据：T2 watchlist; breaking: breaking; protocol: transport; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #1364 ## Motivation and Context Fixes two tests that were failing only on Windows. Both issues were in the tests, and the SDK code is unchanged. ## How Has This Been Tested? - \[x\] Automated unit / integration tests - \[ \] Tested manually - \[ \] Tested in a real application ## Breaking Changes None. ## Types of changes - \[ \] Bug fix (non-breaking change which fixes an issue) - \[ \] New feature (non-breaking change

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(transport): keep decoding after a skipped line in JsonRpcMessageCodec](https://github.com/modelcontextprotocol/rust-sdk/pull/1629)

`modelcontextprotocol/rust-sdk` · **merged** · new · 分数 76 · 上游时间 2026-12-11T00:00:52Z

入选依据：T2 watchlist; breaking: compatib; protocol: transport; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #1628 ## Motivation and Context When 'JsonRpcMessageCodec::decode' skipped a line it ignores for compatibility, it returned 'Ok(None)'. For a tokio 'Decoder' that means "need more bytes", so 'FramedRead' stopped and waited for the next read even when the next message was already in the buffer. 'decode' now continues its loop and returns that message in the same call. ## How Has This Been Tested? - \[x\] Automate

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs(authorization): say what buildServer is in the first snippet](https://github.com/modelcontextprotocol/typescript-sdk/pull/3298)

`modelcontextprotocol/typescript-sdk` · **open** · new · 分数 76 · 上游时间 2026-12-10T08:08:28Z

入选依据：T1 watchlist; security: authorization; protocol: sse。

> 上游摘录（未审读）：Closes #3296 The first snippet on \*\*Require authorization\*\* calls 'createMcpHandler(buildServer)', but the page never says what 'buildServer' is. This adds one sentence to the lead-in naming it as the server factory and linking to where factories are introduced ('serving/http.md#create-a-handler'). Prose only; no snippet or example file changes. Checked locally: - 'pnpm sync:snippets --check' passes - 'pnpm docs:buil

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [feat(auth): expose the OAuth address policy for custom HTTP clients](https://github.com/modelcontextprotocol/rust-sdk/pull/1633)

`modelcontextprotocol/rust-sdk` · **merged** · new · 分数 74 · 上游时间 2026-12-10T20:23:50Z

入选依据：T2 watchlist; security: oauth, authorization; protocol: transport; merged implementation; verify release separately。

> 上游摘录（未审读）：Fixes #1609. Custom 'OAuthHttpClient' implementations currently have to copy rmcp's address checks to enforce them in their own connector. This PR exposes 'rmcp::transport::OAuthAddressPolicy' and uses it in the client built by 'AuthorizationManager::new'. For example, if an authorization server's hostname resolves to both a public IP and a loopback IP for a public MCP resource, a custom resolver can discard the loop

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [feat: add meeting notes for nov-dec](https://github.com/modelcontextprotocol/transports-wg/pull/78)

`modelcontextprotocol/transports-wg` · **merged** · updated · 分数 68 · 上游时间 2026-12-10T08:46:55Z

入选依据：T1 watchlist; breaking: breaking; merged implementation; verify release separately。

> 上游摘录（未审读）：## Motivation and Context ## How Has This Been Tested? - \[ \] Automated unit / integration tests - \[ \] Tested manually - \[ \] Tested in a real application ## Breaking Changes ## Types of changes - \[ \] Bug fix (non-breaking change which fixes an issue) - \[ \] New feature (non-breaking change which adds functionality) - \[ \] Test update (non-breaking change which adds or updates tests) - \[ \] Refactoring (non-breaking chang

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Document the v1 z.object() inputSchema trap in troubleshooting](https://github.com/modelcontextprotocol/typescript-sdk/pull/3294)

`modelcontextprotocol/typescript-sdk` · **open** · new · 分数 68 · 上游时间 2026-12-09T08:08:41Z

入选依据：T1 watchlist; breaking: migration; protocol: schema; draft PR。

> 上游摘录（未审读）：On SDK v1 passing z.object() where a raw shape belongs either crashes tools/list or silently publishes an empty schema depending on the version and the call. Nothing on the troubleshooting page or in the migration guide names those symptoms so it eats a day of debugging. This adds a troubleshooting entry with the exact error message and the version matrix from the issue plus a short pointer in the migration guide. Th

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix: harden \_\_Host- cookie parsing and transaction binding in oauth-consent](https://github.com/cloudflare/workers-oauth-provider/pull/443)

`cloudflare/workers-oauth-provider` · **merged** · new · 分数 66 · 上游时间 2026-12-09T15:39:21Z

入选依据：T1 watchlist; security: oauth; merged implementation; verify release separately。

> 上游摘录（未审读）：## What Hardens cookie parsing and transaction binding in 'src/oauth-consent.ts': - \*\*Strict RFC 6265 cookie parsing ('readCookie'):\*\* replaces 'String.prototype.trim()' with linear-time 'O(n)' ASCII 'SP' ('0x20') / 'HTAB' ('0x09') trimming (leading only on cookie names, trailing only on cookie values). - \*\*Value validation & duplicate rejection:\*\* validates cookie values against anchored linear regexes and fails clo

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Treat 2026-07-28 as a released spec revision; keep draft for what comes after it](https://github.com/modelcontextprotocol/conformance/pull/495)

`modelcontextprotocol/conformance` · **open** · updated · 分数 66 · 上游时间 2026-12-09T15:35:10Z

入选依据：T1 watchlist; protocol: protocol; proposal: specification。

> 上游摘录（未审读）：\_Requested by \*\*Paul Carleton\*\* · \[Slack thread\](https://ant-mcp-oss.slack.com/archives/C0CGRF2U6GN/p1794402624676379)\_ Fixes #426. ## Why The 2026-07-28 specification revision was released on 2026-07-28, but the harness still modelled it as "the draft": 'LATEST\_SPEC\_VERSION' was '2025-11-25', 'DRAFT\_PROTOCOL\_VERSION = '2026-07-28'' served as both the draft's wire string and its identity on the spec timeline, every S

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

## 发布与安全公告

显示 8 / 8 条；全部数据见当日 JSON。

### [AI-Infra-Guard v4.6.14](https://github.com/Tencent/AI-Infra-Guard/releases/tag/v4.6.14)

`Tencent/AI-Infra-Guard` · **published** · new · 分数 81 · 上游时间 2026-12-10T04:04:03Z

入选依据：T1 watchlist; security: token; release。

> 上游摘录（未审读）：## \[v4.6.14\] - 2026-12-10 ### Fixed - \*\*Agent\*\*: Read the registered agent id under the state lock (PR #846, 97755a63) - \*\*Agent\*\*: Trim AI-Infra-Scan target lines before scanning them (PR #881, d1c8c2c3) - \*\*Agent-Scan\*\*: Let provider-level settings override format defaults (PR #870, af688257) - \*\*API-Checker\*\*: Extract text block and raise max\_tokens for Anthropic sampling (PR #869, 700b56b7) - \*\*Data\*\*: Use the GH

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [agents@0.36.0](https://github.com/cloudflare/agents/releases/tag/agents%400.36.0)

`cloudflare/agents` · **published** · new · 分数 75 · 上游时间 2026-12-10T15:45:50Z

入选依据：T1 watchlist; protocol: schema; release。

> 上游摘录（未审读）：### Minor Changes - \[#4042\](https://github.com/cloudflare/agents/pull/4042) \['2479e92'\](https://github.com/cloudflare/agents/commit/2479e9292d5bb3dced76e4d3404f254f1a7328ce) Thanks \[@ben-reitz\](https://github.com/ben-reitz)! - Move to \[Pi 1.9.0\](https://github.com/earendil-works/pi/releases/tag/v1.9.0): the optional '@earendil-works/chord', 'pi-ai', 'pi-durable', 'pi-schema' and 'pi-telemetry' peer ranges are now '~1

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v1.8.24](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.24)

`modelcontextprotocol/registry` · **published** · new · 分数 75 · 上游时间 2026-12-11T00:55:26Z

入选依据：T1 watchlist; protocol: protocol; release。

> 上游摘录（未审读）：## What's Changed \* Promote registry v1.8.23 to production by @rdimitrov in https://github.com/modelcontextprotocol/registry/pull/1955 \* Manage publisher namespace blocks through the registry admin API by @rdimitrov in https://github.com/modelcontextprotocol/registry/pull/1968 \*\*Full Changelog\*\*: https://github.com/modelcontextprotocol/registry/compare/v1.8.23...v1.8.24

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [@cloudflare/ai-chat@0.12.6](https://github.com/cloudflare/agents/releases/tag/%40cloudflare/ai-chat%400.12.6)

`cloudflare/agents` · **published** · new · 分数 55 · 上游时间 2026-12-10T15:45:47Z

入选依据：T1 watchlist; release。

> 上游摘录（未审读）：### Patch Changes - \[#4051\](https://github.com/cloudflare/agents/pull/4051) \['24dffca'\](https://github.com/cloudflare/agents/commit/24dffcaa4f1b44bbdbdac07e3589050d1cbb2eb3) Thanks \[@ben-reitz\](https://github.com/ben-reitz)! - A tool result, tool approval or (in 'AIChatAgent') pushed transcript from a readonly connection is ignored. See \[Readonly connections\](https://developers.cloudflare.com/agents/agent-class/reado

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v0.18.6](https://github.com/modelcontextprotocol/java-sdk/releases/tag/v0.18.6)

`modelcontextprotocol/java-sdk` · **published** · new · 分数 53 · 上游时间 2026-12-10T22:11:27Z

入选依据：T3 watchlist; protocol: protocol; release。

> 上游摘录（未审读）：## What's Changed \* Bump org.slf4j:slf4j-api from 2.0.16 to 2.0.20 by @dependabot\[bot\] in https://github.com/modelcontextprotocol/java-sdk/pull/1236 \* Bump io.projectreactor:reactor-bom from 2024.0.0 to 2024.0.18 by @dependabot\[bot\] in https://github.com/modelcontextprotocol/java-sdk/pull/1253 \* Bump jackson to LTS releases (2.21.x and 3.1.x) by @Kehrlann in https://github.com/modelcontextprotocol/java-sdk/pull/1402

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v2.1.1](https://github.com/modelcontextprotocol/java-sdk/releases/tag/v2.1.1)

`modelcontextprotocol/java-sdk` · **published** · new · 分数 53 · 上游时间 2026-12-10T22:25:21Z

入选依据：T3 watchlist; protocol: protocol; release。

> 上游摘录（未审读）：## What's Changed \* mcp-test: remove dependency on Spring by @Kehrlann in https://github.com/modelcontextprotocol/java-sdk/pull/1258 \* Bump io.projectreactor:reactor-bom from 2024.0.0 to 2024.0.18 by @dependabot\[bot\] in https://github.com/modelcontextprotocol/java-sdk/pull/1239 \* Bump com.fasterxml.jackson.core:jackson-databind from 2.21.1 to 2.21.8 by @dependabot\[bot\] in https://github.com/modelcontextprotocol/java-

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v2.2.1](https://github.com/modelcontextprotocol/java-sdk/releases/tag/v2.2.1)

`modelcontextprotocol/java-sdk` · **published** · new · 分数 53 · 上游时间 2026-12-10T22:14:41Z

入选依据：T3 watchlist; protocol: protocol; release。

> 上游摘录（未审读）：## What's Changed \* Bump ch.qos.logback:logback-classic from 1.6.5 to 1.6.6 by @dependabot\[bot\] in https://github.com/modelcontextprotocol/java-sdk/pull/1293 \* Bump ch.qos.logback:logback-classic from 1.6.6 to 1.6.8 by @dependabot\[bot\] in https://github.com/modelcontextprotocol/java-sdk/pull/1370 \* Bump com.fasterxml.jackson.core:jackson-databind from 2.21.8 to 2.21.9 by @dependabot\[bot\] in https://github.com/modelco

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v0.0.87](https://github.com/microsoft/playwright-mcp/releases/tag/v0.0.87)

`microsoft/playwright-mcp` · **published** · new · 分数 43 · 上游时间 2026-12-10T22:52:22Z

入选依据：T2 watchlist; release。

> 上游摘录（未审读）：## ✨ Highlights - \*\*🔎 See what changed after an action\*\* — whole-page snapshots in text replies now have revision names such as 'Snapshot r1'. Action responses also report small changes since the previous revision, or 'None' when nothing changed, alongside the full snapshot. Explicit 'browser\_snapshot' calls still return the requested snapshot without the change summary. (\[microsoft/playwright#44623\](https://github.c

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

## 协议 / 工作组提交

显示 3 / 3 条；全部数据见当日 JSON。

### [docs: record HTTP over STDIO negotiation decision (#61)](https://github.com/modelcontextprotocol/transports-wg/commit/f1336378e36b7d597abc439248c036c3a071aa8f)

`modelcontextprotocol/transports-wg` · **committed** · new · 分数 83 · 上游时间 2026-12-11T00:24:40Z

入选依据：T1 watchlist; breaking: migration, deprecat; protocol: protocol, transport, stdio。

> 上游摘录（未审读）：docs: record HTTP over STDIO negotiation decision (#61) Compares startup protocol negotiation with explicit transport selection through user configuration. Recommends introducing stdio-v2 experimentally, followed by migration under MCP's deprecation policy.

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs: add Kiro to the extension client matrix (#3642)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/f440e1ea5997b8d47a736435652f99ccb7b5eeed)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 77 · 上游时间 2026-12-10T17:50:55Z

入选依据：T1 watchlist; security: oauth; proposal: extension。

> 上游摘录（未审读）：docs: add Kiro to the extension client matrix (#3642) Adds a \*\*Kiro\*\* row to the extension support matrix and removes the separate \*\*Kiro Crew\*\* row, since Kiro Crew runs the same agent as the Kiro IDE and CLI. \| Extension \| Kiro \| \|---\|---\| \| MCP Apps \| Partial: Kiro Crew renders MCP Apps (\[docs\](https://github.com/kirodotdev/KiroCrew/blob/main/src/kiro\_crew/docs/mcp-apps.md)) \| \| OAuth Client Credentials \| ✓ (Kiro

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [feat: add meeting notes for nov-dec (#78)](https://github.com/modelcontextprotocol/transports-wg/commit/def165787aa63f5cfa211e00c3a264f600f7d9cb)

`modelcontextprotocol/transports-wg` · **committed** · new · 分数 63 · 上游时间 2026-12-10T08:46:52Z

入选依据：T1 watchlist; breaking: breaking。

> 上游摘录（未审读）：feat: add meeting notes for nov-dec (#78) ## Motivation and Context ## How Has This Been Tested? - \[ \] Automated unit / integration tests - \[ \] Tested manually - \[ \] Tested in a real application ## Breaking Changes ## Types of changes - \[ \] Bug fix (non-breaking change which fixes an issue) - \[ \] New feature (non-breaking change which adds functionality) - \[ \] Test update (non-breaking change which adds or updates te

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
