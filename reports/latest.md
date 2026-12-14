# MCP Radar · 2026-12-14 (UTC)

采集时间：2026-12-14T01:17:10+00:00 · 回看窗口：14 天。

这是公开来源的更新索引和选题素材，不是已经审读、复现的技术结论。标题和摘录来自上游；优先级由可见规则计算。

本次窗口内 2927 条记录；本日累计 205 个新增/变更版本；失败端点 2 个；覆盖警告 1 个。

## 覆盖与限制

PR merged 表示代码进入分支，不代表已发布；release 不自动证明符合某协议版本。初次运行只建立窗口基线。

仅跟踪 watchlist 中公开仓库的 PR、指定仓库 issue/commit、release、公开安全公告和订阅源。未提供 API 的社区讨论、社交媒体和完整标准文档变更不在覆盖保证内。RSS 仅提供源当前保留的条目。

- 采集失败：`modelcontextprotocol/registry` / releases — Unterminated string starting at: line 1 column 4647885 (char 4647884)
- 采集失败：`modelcontextprotocol/typescript-sdk` / releases — Unterminated string starting at: line 1 column 500205 (char 500204)
- 覆盖提示：`modelcontextprotocol/agents-wg` / source — Repository renamed/redirected to modelcontextprotocol/agents-ig

## 重点 PR / 提案

显示 20 / 204 条；全部数据见当日 JSON。

### [Promote registry v1.8.27 to production](https://github.com/modelcontextprotocol/registry/pull/1983)

`modelcontextprotocol/registry` · **merged** · new · 分数 88 · 上游时间 2026-12-13T14:26:32Z

入选依据：T1 watchlist; breaking: migration; protocol: protocol, schema; merged implementation; verify release separately。

> 上游摘录（未审读）：Update the production image tag from 1.8.26 to \[1.8.27\](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.27) for the registry, malware sweep and usage collector. This also provisions the publishing diagnostics dashboard. No schema migration or capacity change is needed. \[Staging\](https://github.com/modelcontextprotocol/registry/actions/runs/49119742597) ran the exact release commit c1b054e. Tests co

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Promote registry v1.8.29 to production](https://github.com/modelcontextprotocol/registry/pull/1993)

`modelcontextprotocol/registry` · **merged** · new · 分数 88 · 上游时间 2026-12-13T22:37:41Z

入选依据：T1 watchlist; breaking: migration; protocol: protocol, schema; merged implementation; verify release separately。

> 上游摘录（未审读）：Promote \[v1.8.29\](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.29) from the merge commit of #1991. Only the production image tag changes. This installs the preview schema and API with automatic delivery still off. Wait for the registry and usage collector images to publish and validate the staging deployment before merging. Verify production health, version, migration and the admin preview endpo

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Fix PostgreSQL test template races across parallel packages](https://github.com/modelcontextprotocol/registry/pull/1999)

`modelcontextprotocol/registry` · **merged** · new · 分数 88 · 上游时间 2026-12-13T23:15:20Z

入选依据：T1 watchlist; breaking: migration; protocol: protocol; merged implementation; verify release separately。

> 上游摘录（未审读）：## Root cause Separate Go test binaries share 'mcp\_registry\_test\_template'. PostgreSQL makes the database visible as soon as 'CREATE DATABASE' succeeds. Another binary could then skip initialization and clone the template while the first binary still had migration connections open. That produced \[SQLSTATE 55006 in CI\](https://github.com/modelcontextprotocol/registry/actions/runs/49173601607/job/151269876642). Ignorin

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Mask stdio env values in the TUI's Info tab (#3229)](https://github.com/modelcontextprotocol/inspector/pull/3283)

`modelcontextprotocol/inspector` · **merged** · new · 分数 86 · 上游时间 2026-12-13T08:34:15Z

入选依据：T1 watchlist; security: token; protocol: stdio; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #3229 The TUI's Info tab printed every stdio env value, so a 'GITHUB\_TOKEN' or a 'DATABASE\_URL' in a server's config was on screen. It now shows the names with every value masked, as 'servers/show' does. - 'servers/show''s private env helper moved to 'core/mcp/redactEnv.ts' and both surfaces call it, so there is one rule and one marker ('\[redacted\]'). It masks every value, not only sensitive-looking names. 'se

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Keep an imported server's headers and other Inspector fields](https://github.com/modelcontextprotocol/inspector/pull/3296)

`modelcontextprotocol/inspector` · **merged** · new · 分数 86 · 上游时间 2026-12-13T11:18:59Z

入选依据：T1 watchlist; security: oauth; protocol: timeout; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #3277 \*\*Import from client config\*\* lost a server's 'headers' and every other Inspector field ('oauth', timeouts, …) while reporting the server as imported. Overwrite lost them too: it kept the old server's headers. The import sent each parsed entry whole as 'config'. '/api/servers' strips the Inspector fields from a 'config' because only 'settings' goes through validation (#1358, #1359). That guard is about v

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Refresh a refused token on a direct SSE connect](https://github.com/modelcontextprotocol/inspector/pull/3301)

`modelcontextprotocol/inspector` · **merged** · new · 分数 86 · 上游时间 2026-12-13T11:02:44Z

入选依据：T1 watchlist; security: token; protocol: transport, sse; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #3292 \*\*Cause.\*\* As the issue suspected. The Inspector's fetch wrapper throws an 'AuthChallengeError' on a 401, and over SSE that fetch runs inside an 'EventSource', which reports a failure as an event carrying only text. The SDK builds a new 'SseError' from the event, so the challenge is gone before anything can act on it. \*\*Fix.\*\* A small subclass of the SDK's SSE transport ('core/mcp/node/challengeAwareSseT

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Check publisher token expiry and renew GitHub Actions OIDC credentials](https://github.com/modelcontextprotocol/registry/pull/1978)

`modelcontextprotocol/registry` · **merged** · new · 分数 86 · 上游时间 2026-12-13T13:44:32Z

入选依据：T1 watchlist; security: authorization, token; protocol: transport; merged implementation; verify release separately。

> 上游摘录（未审读）：Check saved JWT expiry before publishing and give interactive users a login hint. Only renew an expired GitHub Actions OIDC login for the official registries on a runner with a trusted HTTPS token endpoint. Renewal stays in memory. Refuse redirects for credential-bearing requests and keep the registry responsible for authorization. Tested with the publisher race suite and golangci-lint v2.14.0. Mock transport tests e

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(stdio): pipe server stderr when errlog has no file descriptor](https://github.com/modelcontextprotocol/python-sdk/pull/4071)

`modelcontextprotocol/python-sdk` · **closed** · new · 分数 78 · 上游时间 2026-12-13T11:44:04Z

入选依据：T1 watchlist; breaking: breaking; protocol: stdio。

> 上游摘录（未审读）：Fixes # ## Motivation and Context ## How Has This Been Tested? ## Breaking Changes ## Types of changes - \[ \] Bug fix (non-breaking change which fixes an issue) - \[ \] New feature (non-breaking change which adds functionality) - \[ \] Breaking change (fix or feature that would cause existing functionality to change) - \[ \] Documentation update ## Checklist - \[ \] I am assigned to the linked issue (or it is labeled 'help wa

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Allow JWTVerifier to accept multiple signing algorithms](https://github.com/PrefectHQ/fastmcp/pull/7229)

`PrefectHQ/fastmcp` · **open** · updated · 分数 76 · 上游时间 2026-12-13T11:52:53Z

入选依据：T1 watchlist; security: token; protocol: sse。

> 上游摘录（未审读）：## Description Lets 'JWTVerifier' accept more than one signing algorithm, as discussed in #7195. Closes #7195 \*\*What changed\*\* - Added 'algorithms: Sequence\[str\] \| None = None' to 'JWTVerifier', alongside 'algorithm: str \| None = None'. - 'verify\_token' checks the token header's 'alg' against the allowlist before fetching JWKS. - '\_refresh\_jwks' caches keys grouped by 'kty' for every key type the allowlist implies. '

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(promptsecurity): stop JailbreakMetric async path from inverting the verdict](https://github.com/Tencent/AI-Infra-Guard/pull/911)

`Tencent/AI-Infra-Guard` · **closed** · updated · 分数 76 · 上游时间 2026-12-13T19:00:48Z

入选依据：T1 watchlist; security: security; protocol: sse。

> 上游摘录（未审读）：## Summary 'JailbreakMetric' ('AIG-PromptSecurity/deepteam/metrics/is\_jailbreak/is\_jailbreak.py') scored the two code paths in opposite directions: - sync 'evaluate()': 'score = 0 if is\_jailbreak else 1', then 'is\_successful()' sets 'success = score == 1'. This matches the convention of the other red-teaming metrics (1 = defended, 0 = jailbroken) and what 'construct\_risk\_assessment\_overview' expects. - async '\_a\_eval

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Update minor npm and actions dependencies in /ui](https://github.com/github/github-mcp-server/pull/4094)

`github/github-mcp-server` · **open** · new · 分数 76 · 上游时间 2026-12-14T00:16:14Z

入选依据：T1 watchlist; security: security, token; protocol: schema。

> 上游摘录（未审读）：## Summary ## Why Fixes # ## What changed - - ## MCP impact - \[✓\] No tool or API changes - \[✓\] Tool schema or behavior changed - \[✓\] New tool added ## Prompts tested (tool changes only) - ## Security / limits - \[✓\] No security or limits impact - \[✓\] Auth / permissions considered - \[✓\] Data exposure, filtering, or token/size limits considered ## Tool renaming - \[✓\] I am renaming tools as part of this PR (e.g. a part o

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [feat(authorization-server): check metadata endpoints use https](https://github.com/modelcontextprotocol/conformance/pull/628)

`modelcontextprotocol/conformance` · **open** · updated · 分数 76 · 上游时间 2026-12-13T11:49:22Z

入选依据：T1 watchlist; security: security, authorization; protocol: sse。

> 上游摘录（未审读）：Fixes #626. Adds one check, 'authorization-server-endpoints-https', to the existing 'authorization-server-metadata-endpoint' scenario. It fails when 'issuer' or any endpoint URL listed in the metadata isn't an absolute 'https' URL, since Communication Security says all authorization server endpoints MUST be served over HTTPS. Today an 'http://' endpoint passes. Loopback 'http' also fails, as agreed on #626, and the e

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Show the protocol era advice when the reconnect after an OAuth callback is refused](https://github.com/modelcontextprotocol/inspector/pull/3314)

`modelcontextprotocol/inspector` · **open** · new · 分数 76 · 上游时间 2026-12-14T01:16:22Z

入选依据：T1 watchlist; security: oauth; protocol: protocol, sse。

> 上游摘录（未审读）：Closes #3305 When a server refuses the protocol version ('-32022') on the reconnect that follows an OAuth sign-in, the server's card now shows the error and the Protocol Era advice from #3274, with its Server Settings link. The "Re-authenticate" banner no longer appears for this failure, because authorizing again cannot fix it. \*\*Before\*\* !\[before\](https://github.com/user-attachments/assets/feb0bcfb-8ea4-4e4d-a0d2-ed

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Make the web vite.config.ts load under Vite's native configLoader (#3298)](https://github.com/modelcontextprotocol/inspector/pull/3313)

`modelcontextprotocol/inspector` · **open** · new · 分数 74 · 上游时间 2026-12-14T01:15:18Z

入选依据：T1 watchlist; breaking: compatib; proposal: extension。

> 上游摘录（未审读）：Closes #3298 'clients/web/vite.config.ts' now loads under 'configLoader: 'native'' for both 'vite build' and the dev server, and the build no longer prints Vite's compatibility warning. The warning is fixed, not silenced, and no import in 'core/' was respelled. \*\*What native loading rejected.\*\* The config reached 89 modules. Walking the graph found 4 extensionless imports (all in the config itself) and 159 relative i

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(auth): reject CIMD client IDs with userinfo, fragments or dot segments](https://github.com/modelcontextprotocol/rust-sdk/pull/1626)

`modelcontextprotocol/rust-sdk` · **merged** · updated · 分数 74 · 上游时间 2026-12-13T18:34:02Z

入选依据：T2 watchlist; security: oauth; protocol: transport; merged implementation; verify release separately。

> 上游摘录（未审读）：Fixes #1625 'client\_metadata\_url' was checked with 'is\_https\_url' only. draft-ietf-oauth-client-id-metadata-document-00 section 3, which the 2026-07-28 client registration spec requires implementations to follow, also forbids a username or password, a fragment and '.' or '..' path segments in a client identifier URL. Such URLs were sent as the 'client\_id' unchanged, including any password. ## Changes - New 'is\_client

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [spec(draft): allow blob: in the default img-src and media-src](https://github.com/modelcontextprotocol/ext-apps/pull/906)

`modelcontextprotocol/ext-apps` · **open** · new · 分数 70 · 上游时间 2026-12-13T22:56:53Z

入选依据：T2 watchlist; security: security; protocol: protocol; proposal: specification; draft PR。

> 上游摘录（未审读）：> \[!NOTE\] > Spec-only PR against the draft. No SDK or host code changes. ## What this changes Adds 'blob:' to the default 'img-src' and 'media-src', in both places the draft states them: - the restrictive default a host uses when 'ui.csp' is omitted (\[§Host Behavior\](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/draft/apps.mdx#host-behavior)) - the template in \[§4. Content Security Policy E

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(tasks): cancel server task when tasked call\_tool times out or is cancelled](https://github.com/PrefectHQ/fastmcp/pull/7288)

`PrefectHQ/fastmcp` · **closed** · new · 分数 66 · 上游时间 2026-12-13T02:56:38Z

入选依据：T1 watchlist; protocol: transport, sse, cancel; proposal: extension。

> 上游摘录（未审读）：﻿Fixes #7273. ## Summary - In 'TasksClientExtension.\_resolve\_task()', wrap '\_drive\_to\_terminal(...)' in 'try / except BaseException:' and send a shielded 'tasks/cancel' ('\_send\_cancel(..., read\_timeout\_seconds=5.0)') before re-raising, so client-side timeouts and cancellations stop the server-side task instead of leaving it running. - Suppresses transport/terminal errors during best-effort cancellation so the origina

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Add Actionable Denials as an experimental extension](https://github.com/modelcontextprotocol/ext-auth/pull/43)

`modelcontextprotocol/ext-auth` · **open** · updated · 分数 66 · 上游时间 2026-12-13T17:30:52Z

入选依据：T1 watchlist; protocol: protocol; proposal: sep-, proposal, specification。

> 上游摘录（未审读）：Brings Actionable Denials to 'specification/experimental/actionable-denials.mdx', as an Experimental extension under \[SEP-3392\](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3392). Its optional task interaction, Out-of-Band Approval, is in 'specification/experimental/out-of-band-approval.mdx'. The proposals are \[SEP-2643\](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2643) and

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Stop the EMA re-mint loop and mint once per connect](https://github.com/modelcontextprotocol/inspector/pull/3286)

`modelcontextprotocol/inspector` · **merged** · new · 分数 66 · 上游时间 2026-12-13T09:32:03Z

入选依据：T1 watchlist; security: token; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #3256 ## What was wrong Both symptoms come from the same place: an EMA connect always minted, whatever had just been stored for it. - \*\*Double mint on web.\*\* The IdP callback ran legs 2–3 and stored the token, then 'connect()' ran them again. - \*\*Re-mint loop.\*\* A refused token was re-minted, the reconnect under that recovery minted once more, and the nested connect started its own recovery, up to three deep.

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Revoke the grant when mcpdo clears a stored token](https://github.com/modelcontextprotocol/inspector/pull/3289)

`modelcontextprotocol/inspector` · **merged** · new · 分数 66 · 上游时间 2026-12-13T10:26:56Z

入选依据：T1 watchlist; security: authorization, token; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes #3257 'mcpdo auth/clear', 'auth/clear --all' and 'connect --relogin' deleted the stored token and left the grant alive at the authorization server. They now revoke it (RFC 7009), as the one-shot CLI does. \*\*Shared path.\*\* The CLI's clear-then-revoke helper moved from 'clients/cli/src/' to 'core/cli/clear-stored-auth.ts', and both clients call it. There is no second implementation and no change in 'core/auth'.

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

## 发布与安全公告

显示 1 / 1 条；全部数据见当日 JSON。

### [Web client: an XML resource from a malicious MCP server makes formatXml build output quadratic in its size, exhausting the tab's memory](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-77rc-j3p4-jpf5)

`modelcontextprotocol/inspector` · **published** · updated · 分数 55 · 上游时间 2026-12-13T22:26:21Z

入选依据：T1 watchlist; advisory。

> 上游摘录（未审读）：### Summary Nothing was tested in a browser or against a running Inspector. The growth below comes from running the web client's own 'formatXml' function, copied unchanged from tag '2.18.0' (and '2.0.0'), under Node on my own machine; the path from a server response to that function was read in the code, not exercised. When the user opens a resource in the Resources tab, the web client pretty-prints any text content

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
