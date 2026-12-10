# MCP Radar · 2026-12-10 (UTC)

采集时间：2026-12-10T01:17:13+00:00 · 回看窗口：14 天。

这是公开来源的更新索引和选题素材，不是已经审读、复现的技术结论。标题和摘录来自上游；优先级由可见规则计算。

本次窗口内 2112 条记录；本日累计 231 个新增/变更版本；失败端点 15 个；覆盖警告 1 个。

## 覆盖与限制

PR merged 表示代码进入分支，不代表已发布；release 不自动证明符合某协议版本。初次运行只建立窗口基线。

仅跟踪 watchlist 中公开仓库的 PR、指定仓库 issue/commit、release、公开安全公告和订阅源。未提供 API 的社区讨论、社交媒体和完整标准文档变更不在覆盖保证内。RSS 仅提供源当前保留的条目。

- 采集失败：`PrefectHQ/fastmcp` / pulls — Unterminated string starting at: line 1 column 1709365 (char 1709364)
- 采集失败：`cloudflare/workers-oauth-provider` / pulls — Unterminated string starting at: line 1 column 1968623 (char 1968622)
- 采集失败：`modelcontextprotocol/conformance` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/ext-apps` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/inspector` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/inspector` / releases — The read operation timed out
- 采集失败：`modelcontextprotocol/modelcontextprotocol` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/php-sdk` / pulls — Unterminated string starting at: line 1 column 2182568 (char 2182567)
- 采集失败：`modelcontextprotocol/python-sdk` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/registry` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/registry` / releases — The read operation timed out
- 采集失败：`modelcontextprotocol/transports-wg` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/typescript-sdk` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/typescript-sdk` / releases — The read operation timed out
- 采集失败：`stacklok/toolhive` / releases — Unterminated string starting at: line 1 column 1504686 (char 1504685)
- 覆盖提示：`modelcontextprotocol/agents-wg` / source — Repository renamed/redirected to modelcontextprotocol/agents-ig

## 重点 PR / 提案

显示 20 / 222 条；全部数据见当日 JSON。

### [fix: eliminate hangs, deadlocks, CPU spins, and head-of-line blocking across Client, Server, OAuth, and Transports](https://github.com/modelcontextprotocol/swift-sdk/pull/441)

`modelcontextprotocol/swift-sdk` · **merged** · new · 分数 92 · 上游时间 2026-12-09T23:10:23Z

入选依据：T3 watchlist; breaking: compatib; security: oauth; protocol: protocol, transport; merged implementation; verify release separately。

> 上游摘录（未审读）：## Summary Consolidates focused reliability and performance fixes eliminating hangs, deadlocks, CPU spin loops, memory exhaustion vectors, and actor head-of-line (HOL) blocking across the MCP Swift SDK while preserving 100% public API compatibility and '2025-11-25' / '2026-07-28' wire-format parity: > Inspired by \[modelcontextprotocol/swift-sdk#415\](https://github.com/modelcontextprotocol/swift-sdk/pull/415) by @dmac

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(data): widen 16 CVE rules to the releases their GHSA lists as affected](https://github.com/Tencent/AI-Infra-Guard/pull/875)

`Tencent/AI-Infra-Guard` · **merged** · new · 分数 86 · 上游时间 2026-12-10T01:28:54Z

入选依据：T1 watchlist; security: cve-; protocol: sse; merged implementation; verify release separately。

> 上游摘录（未审读）：## Summary 16 CVE rules for MLflow, Gradio, vLLM and Ollama match fewer releases than GitHub's reviewed advisory (GHSA) lists as affected. The fingerprints for all four products extract a version, so a deployment on one of the missed releases is identified and then reported clean. The rules miss releases in two ways: - Some use '==' for the single release named in the original report. For example, mlflow CVE-2024-885

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(skill-scan): normalize finding levels before scoring them](https://github.com/Tencent/AI-Infra-Guard/pull/880)

`Tencent/AI-Infra-Guard` · **merged** · new · 分数 86 · 上游时间 2026-12-10T01:26:21Z

入选依据：T1 watchlist; security: vulnerab; protocol: schema; merged implementation; verify release separately。

> 上游摘录（未审读）：## Summary The skill-scan ' ' schema in 'skill-scan/skill\_scan/agent/agent.py' only asks for ''' Level ''' The Chinese prompt also asks for a Chinese reply, so models write the level as '高', '中', '8.8', 'CVSS 7.5' or 'High (CVSS 8.1)'. 'VulnerabilityExtractor' stores that text unchanged. Downstream code only knows a few exact spellings: - 'calc\_skill\_score' ('project\_analyzer.py') matches 'critical'/'严重', 'high'/'高危'

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs(readme): fix broken Deprecations link](https://github.com/IBM/mcp-context-forge/pull/7879)

`IBM/mcp-context-forge` · **merged** · new · 分数 76 · 上游时间 2026-12-09T09:50:39Z

入选依据：T2 watchlist; breaking: deprecat; protocol: sse; merged implementation; verify release separately。

> 上游摘录（未审读）：## Summary Fixes the Deprecations link in the README's documentation table. It pointed to 'https://ibm.github.io/mcp-context-forge/deprecations/', which doesn't resolve. It now points to 'https://ibm.github.io/mcp-context-forge/latest/deprecations/'. ## Changes 'README.md': update the Deprecations URL to include the '/latest/' path segment. ## Testing 'make linting-docs-markdown-links' — the link check passes with th

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Create GitHub mcp](https://github.com/github/github-mcp-server/pull/4064)

`github/github-mcp-server` · **open** · new · 分数 76 · 上游时间 2026-12-09T18:34:29Z

入选依据：T1 watchlist; security: security, token; protocol: schema。

> 上游摘录（未审读）：## Summary ## Why Fixes # ## What changed - - ## MCP impact - \[x\] No tool or API changes - \[ \] Tool schema or behavior changed - \[x\] New tool added ## Prompts tested (tool changes only) - ## Security / limits - \[ \] No security or limits impact - \[ \] Auth / permissions considered - \[x\] Data exposure, filtering, or token/size limits considered ## Tool renaming - \[ \] I am renaming tools as part of this PR (e.g. a part o

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [\[1.1.3\] - A2A Agent Card Refresh, RBAC Hardening, and Gateway Ownership Controls](https://github.com/IBM/mcp-context-forge/pull/7883)

`IBM/mcp-context-forge` · **merged** · new · 分数 74 · 上游时间 2026-12-09T16:46:40Z

入选依据：T2 watchlist; security: security, token; protocol: lifecycle; merged implementation; verify release separately。

> 上游摘录（未审读）：### Overview Release 1.1.3 adds \*\*A2A Agent Card refresh with apply or reject\*\*. It also tightens \*\*role management, restricted-token, and gateway ownership checks\*\*, and hardens \*\*API token lifecycle\*\* rules. - \*\*API & Platform\*\* - A2A gains Agent Card refresh with pending, apply, and reject steps. A2A agents expose their tool on virtual servers. - \*\*Security & Auth\*\* - Role management needs 'admin.user\_management'.

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Grant per-binding scopes on WAG redemption](https://github.com/stacklok/toolhive/pull/7533)

`stacklok/toolhive` · **merged** · updated · 分数 74 · 上游时间 2026-12-09T12:19:53Z

入选依据：T2 watchlist; security: token; protocol: sse; merged implementation; verify release separately。

> 上游摘录（未审读）：## Summary A WAG redemption currently issues a token with no scopes, so per-tool access for platform agents can't be expressed in the server's own vocabulary. The binding only decides which resource an agent may get. This adds a scope limit on each binding and grants those scopes when a WAG is redeemed. - A binding in a policy whose accepted types are exactly '\[wag\]' may list 'scopes', in the runtime config and in th

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(fingerprints): preserve regex backslash escapes in quoted rule strings](https://github.com/Tencent/AI-Infra-Guard/pull/852)

`Tencent/AI-Infra-Guard` · **merged** · updated · 分数 66 · 上游时间 2026-12-09T02:08:39Z

入选依据：T1 watchlist; security: token; merged implementation; verify release separately。

> 上游摘录（未审读）：## Summary 'parseQuotedText' in 'common/fingerprints/parser/token.go' previously stripped the leading backslash from \*\*every\*\* '\\x' sequence inside quoted rule strings, including patterns following the regex operator '~='. This silently corrupted all 12 'body~=' regex matchers in the shipped 'data/fingerprints/ai-agent-config.yaml': - 'body~="^\\s\*\\{"' was lexed as '^s\*{', causing exposed JSON configs that start with

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(fingerprints): reject rule operators a field cannot evaluate](https://github.com/Tencent/AI-Infra-Guard/pull/853)

`Tencent/AI-Infra-Guard` · **merged** · updated · 分数 66 · 上游时间 2026-12-09T02:08:50Z

入选依据：T1 watchlist; security: token; merged implementation; verify release separately。

> 上游摘录（未审读）：## Summary The rule tokenizer accepts every comparison operator after every field, but the evaluators only handle some of them: - 'Eval' (fingerprints) handles '=', '==', '!=', '~='. 'body >= "x"', 'header ' ' =' ' = "abc"' with 'ParseTokens' + 'TransFormExp', then call 'Eval'. ## Checklist - \[x\] 'go build ./...' succeeds locally - \[x\] I followed the existing file/rule format conventions for this contribution type -

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(data): remove rules for CVE IDs that CVE.org has rejected](https://github.com/Tencent/AI-Infra-Guard/pull/862)

`Tencent/AI-Infra-Guard` · **merged** · updated · 分数 66 · 上游时间 2026-12-09T02:10:29Z

入选依据：T1 watchlist; security: security; merged implementation; verify release separately。

> 上游摘录（未审读）：## Summary 34 CVE IDs in 'data/vuln' (each with a 'data/vuln\_en' copy) are in the \*\*REJECTED\*\* state on CVE.org. Their CNA withdrew them, either as a duplicate of another CVE, or because the report turned out not to be a security issue or not to be in distributable software. The scanner still reports them, so users get findings with no advisory behind them. The duplicates also show up next to the canonical CVE, so on

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(data): stop reporting other products' CVEs on seven components](https://github.com/Tencent/AI-Infra-Guard/pull/863)

`Tencent/AI-Infra-Guard` · **merged** · updated · 分数 66 · 上游时间 2026-12-09T02:10:40Z

入选依据：T1 watchlist; security: cve-; merged implementation; verify release separately。

> 上游摘录（未审读）：## Summary Seven CVE rules sit under a component the CVE isn't about. The CVE.org record for each one names a different product: in 'containers.cna.affected', or, for CVE-2025-56265 (whose affected entry is 'n/a'), in the description. 'GetAdvisories' matches rules by 'info.name', so every instance of the wrong component the scanner finds can be reported with a CVE that doesn't apply to it: \| Rule on 'main' \| What the

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(data): use the release version as the CVE-2026-44567 bound](https://github.com/Tencent/AI-Infra-Guard/pull/864)

`Tencent/AI-Infra-Guard` · **merged** · updated · 分数 66 · 上游时间 2026-12-09T02:10:51Z

入选依据：T1 watchlist; security: cve-, authorization; merged implementation; verify release separately。

> 上游摘录（未审读）：## Summary The scanner reports CVE-2026-44567 (HIGH, Open WebUI improper authorization) for \*\*every\*\* Open WebUI it finds, current 0.6.x releases included. The rule compares the detected version against a commit hash: '''yaml rule: version < "b8d7fdf16e57deaf7faaa4dad7c2c5666e8b18ed" ''' 'versionCheck' ('common/fingerprints/parser/synax.go') doesn't know about commit hashes. It moves the trailing 'ed' into a pre-rele

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(mcp-scan): score CVSS-score and worded finding levels by their severity](https://github.com/Tencent/AI-Infra-Guard/pull/872)

`Tencent/AI-Infra-Guard` · **merged** · new · 分数 66 · 上游时间 2026-12-10T01:25:03Z

入选依据：T1 watchlist; security: vulnerab; merged implementation; verify release separately。

> 上游摘录（未审读）：## Summary The mcp-scan review prompt ('mcp-scan/mcp\_scan/prompt/agents/vuln\_review.md') asks the model for ''' \[Standardized level, e.g., CVSS score or High/Medium/Low\] ''' 'VulnerabilityExtractor' stores that text unchanged, and everything downstream only understands the level words: 'calc\_mcp\_score' ('critical'/'high'/'medium', anything else costs 10 points), the SARIF 'map\_level' (anything unknown becomes 'note')

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(data): use the GHSA fixed versions for six Open WebUI CVE rules](https://github.com/Tencent/AI-Infra-Guard/pull/876)

`Tencent/AI-Infra-Guard` · **merged** · new · 分数 66 · 上游时间 2026-12-10T01:29:18Z

入选依据：T1 watchlist; security: cve-; merged implementation; verify release separately。

> 上游摘录（未审读）：## Summary Six rules under 'data/vuln\*/open-webui/' set the fixed version to the release right after the one named in the original report. GitHub's reviewed advisories list later fixed releases for all six. The 'openwebui' fingerprint reads the version from '/api/version', so the scanner says nothing on releases that are still affected. \| CVE \| Rule on 'main' \| Reviewed advisory \| This PR \| \|---\|---\|---\|---\| \| CVE-20

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(data): translate three English rules that were left as placeholders](https://github.com/Tencent/AI-Infra-Guard/pull/882)

`Tencent/AI-Infra-Guard` · **merged** · new · 分数 66 · 上游时间 2026-12-10T01:27:01Z

入选依据：T1 watchlist; security: cve-; merged implementation; verify release separately。

> 上游摘录（未审读）：## Summary Three rules in 'data/vuln\_en' are not translations of their 'data/vuln' originals. They are generated placeholders, each with a made-up summary, a different severity and this rule: '''yaml rule: version < "1.2.3" # Placeholder version rule, replace with actual version if available ''' English scans load their rules from 'data/vuln\_en', so English users get the placeholder findings. \*\*'open-webui/CVE-2024-3

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Add Actionable Denials as an experimental extension](https://github.com/modelcontextprotocol/ext-auth/pull/43)

`modelcontextprotocol/ext-auth` · **open** · updated · 分数 66 · 上游时间 2026-12-09T16:59:00Z

入选依据：T1 watchlist; protocol: protocol; proposal: sep-, proposal, specification。

> 上游摘录（未审读）：Brings Actionable Denials to 'specification/experimental/actionable-denials.mdx', as an Experimental extension under \[SEP-3392\](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3392). Its optional task interaction, Out-of-Band Approval, is in 'specification/experimental/out-of-band-approval.mdx'. The proposals are \[SEP-2643\](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2643) and

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(test): time out stalled stdio reads per line](https://github.com/modelcontextprotocol/rust-sdk/pull/1616)

`modelcontextprotocol/rust-sdk` · **open** · new · 分数 66 · 上游时间 2026-12-09T19:02:09Z

入选依据：T2 watchlist; breaking: breaking; protocol: stdio。

> 上游摘录（未审读）：Closes #1556 ## Motivation and Context 'raw\_client\_concurrent\_large\_stdio\_tool\_responses\_are\_not\_lost' no longer fails on slow machines when all responses arrive. ## How Has This Been Tested? - \[x\] Automated unit / integration tests - \[ \] Tested manually - \[ \] Tested in a real application ## Breaking Changes None. ## Types of changes - \[ \] Bug fix (non-breaking change which fixes an issue) - \[ \] New feature (non-brea

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(test): make two tests pass on Windows](https://github.com/modelcontextprotocol/rust-sdk/pull/1618)

`modelcontextprotocol/rust-sdk` · **open** · new · 分数 66 · 上游时间 2026-12-09T19:01:24Z

入选依据：T2 watchlist; breaking: breaking; protocol: transport。

> 上游摘录（未审读）：Closes #1364 ## Motivation and Context Fixes two tests that were failing only on Windows. Both issues were in the tests, and the SDK code is unchanged. ## How Has This Been Tested? - \[x\] Automated unit / integration tests - \[ \] Tested manually - \[ \] Tested in a real application ## Breaking Changes None. ## Types of changes - \[ \] Bug fix (non-breaking change which fixes an issue) - \[ \] New feature (non-breaking change

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Reject non-HTTP OAuth authorization URLs](https://github.com/stacklok/toolhive/pull/7423)

`stacklok/toolhive` · **open** · updated · 分数 64 · 上游时间 2026-12-09T07:59:52Z

入选依据：T2 watchlist; security: oauth, authorization; protocol: sse。

> 上游摘录（未审读）：## What 'ValidateEndpointURL' only required HTTPS for non-localhost hosts, so a localhost URL with any scheme ('javascript:', 'data:', 'file:', ...) passed validation and could reach 'browser.OpenURL' in the OAuth flow. - Accept only 'https', or 'http' for localhost, in 'validateEndpointURLWithSkip'. - Re-check the scheme immediately before 'browser.OpenURL', even if the earlier endpoint validation was skipped. - Add

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Surface unauthenticated workloads in thv list](https://github.com/stacklok/toolhive/pull/7542)

`stacklok/toolhive` · **closed** · updated · 分数 64 · 上游时间 2026-12-09T10:24:08Z

入选依据：T2 watchlist; security: oauth, token; protocol: sse。

> 上游摘录（未审读）：Fixes #7499 ## Problem When a remote workload transitions to 'unauthenticated' (expired or revoked OAuth refresh token), its proxy process keeps running and stays registered in all configured MCP clients — yet it disappeared from default 'thv list' unless '-a'/'--all' was passed. Clients kept sending tool calls to a live proxy that rejects them, while the CLI gave no indication the workload still existed or needed re

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

## 发布与安全公告

显示 9 / 9 条；全部数据见当日 JSON。

### [cli@4.8.0](https://github.com/getsentry/toolkit/releases/tag/cli%404.8.0)

`getsentry/toolkit` · **published** · new · 分数 91 · 上游时间 2026-12-10T01:57:48Z

入选依据：T2 watchlist; breaking: migration, compatib; protocol: capabilit; release。

> 上游摘录（未审读）：CLI workflows broaden, SDK calls require positional issues, migration-sensitive images and aliases change, while diagnostics, tracing, and tooling safeguards improve. ### New Features ✨ CLI compatibility, attribute tools, batch issue workflows, and deterministic AI tracing expand capabilities; update SDK status calls to pass issues positionally. #### CLI CLI compatibility now runs moved v3 top-level commands through

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v1.1.3 - A2A Agent Card Refresh, RBAC Hardening, and Gateway Ownership Controls](https://github.com/IBM/mcp-context-forge/releases/tag/v1.1.3)

`IBM/mcp-context-forge` · **published** · new · 分数 89 · 上游时间 2026-12-09T17:13:53Z

入选依据：T2 watchlist; security: token; protocol: lifecycle; release。

> 上游摘录（未审读）：## \[1.1.3\] - A2A Agent Card Refresh, RBAC Hardening, and Gateway Ownership Controls ### Overview Release 1.1.3 adds \*\*A2A Agent Card refresh with apply or reject\*\*. It also tightens \*\*role management, restricted-token, and gateway ownership checks\*\*, and hardens \*\*API token lifecycle\*\* rules. - \*\*API & Platform\*\* - A2A gains Agent Card refresh with pending, apply, and reject steps. A2A agents expose their tool on vir

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [OAuthProxy remembered consent was not bound to the requested scopes](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-39hv-x76v-j25m)

`PrefectHQ/fastmcp` · **published** · new · 分数 81 · 上游时间 2026-12-09T17:12:41Z

入选依据：T1 watchlist; security: oauth, authorization; advisory。

> 上游摘录（未审读）：## Summary When 'OAuthProxy' remembered a user's consent, it keyed the remembered approval on the client ID and redirect URI only. A later authorization request from the same client and redirect URI was approved silently even when it asked for different, broader scopes than the user had approved. ## Impact This affects servers where remembered consent is in effect: 'require\_authorization\_consent="remember"', or the d

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [JWTVerifier accepts bearer tokens before their nbf (not-before) time](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-p3jh-m45x-q6fj)

`PrefectHQ/fastmcp` · **published** · new · 分数 81 · 上游时间 2026-12-09T17:12:39Z

入选依据：T1 watchlist; security: audience, token; advisory。

> 上游摘录（未审读）：## Summary 'JWTVerifier' checked a token's signature, 'exp', issuer, audience and scopes, but never its 'nbf' (not before) claim. A token whose 'nbf' was still in the future was accepted as soon as it was presented. ## Impact Servers that use 'JWTVerifier', directly or through a provider built on it, accept a token before the issuer meant it to become valid. This only matters when an issuer deliberately mints tokens

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v1.4.2](https://github.com/cloudflare/workers-oauth-provider/releases/tag/v1.4.2)

`cloudflare/workers-oauth-provider` · **published** · new · 分数 81 · 上游时间 2026-12-09T15:47:12Z

入选依据：T1 watchlist; security: oauth; release。

> 上游摘录（未审读）：### Patch Changes - \[#443\](https://github.com/cloudflare/workers-oauth-provider/pull/443) \['9d52dc9'\](https://github.com/cloudflare/workers-oauth-provider/commit/9d52dc9ce0cbd4bc8cd5a779f0ca2fb943484e2b) Thanks \[@acoyfellow\](https://github.com/acoyfellow)! - Harden '\_\_Host-' cookie parsing and transaction binding in 'oauth-consent': - Strip only RFC 6265 ASCII 'SP'/'HTAB' when reading 'Cookie' headers (never Unicode

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v4.2.8: You Shall Not Passthrough](https://github.com/PrefectHQ/fastmcp/releases/tag/v4.2.8)

`PrefectHQ/fastmcp` · **published** · new · 分数 75 · 上游时间 2026-12-09T17:33:30Z

入选依据：T1 watchlist; protocol: stdio; release。

> 上游摘录（未审读）：This patch fixes a long list of smaller bugs across the CLI, sampling, events, auth and proxies. Server discovery now finds Claude Code's shared project configuration, merges global Cursor servers into workspace discovery, skips unreadable JSON configs and lists each server under the file it came from. 'fastmcp list' and 'fastmcp call' resolve 'file.py:object' specs as files, stateless stdio servers answer clients th

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [rmcp-macros-v3.13.0](https://github.com/modelcontextprotocol/rust-sdk/releases/tag/rmcp-macros-v3.13.0)

`modelcontextprotocol/rust-sdk` · **published** · new · 分数 63 · 上游时间 2026-12-09T14:53:36Z

入选依据：T2 watchlist; protocol: protocol; release。

> 上游摘录（未审读）：### Fixed - \*(server)\* reject unissued list cursors (\[#1497\](https://github.com/modelcontextprotocol/rust-sdk/pull/1497))

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [rmcp-v3.13.0](https://github.com/modelcontextprotocol/rust-sdk/releases/tag/rmcp-v3.13.0)

`modelcontextprotocol/rust-sdk` · **published** · new · 分数 63 · 上游时间 2026-12-09T14:54:08Z

入选依据：T2 watchlist; protocol: protocol, transport; release。

> 上游摘录（未审读）：### Added - \*(transport)\* add max\_line\_length to TokioChildProcessBuilder (\[#1522\](https://github.com/modelcontextprotocol/rust-sdk/pull/1522)) ### Fixed - \*(transport)\* make transports enable their role (\[#1600\](https://github.com/modelcontextprotocol/rust-sdk/pull/1600)) - \*(server)\* reject unissued list cursors (\[#1497\](https://github.com/modelcontextprotocol/rust-sdk/pull/1497)) - \*(transport)\* finish a message l

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [2026.12.20261209191324](https://github.com/awslabs/mcp/releases/tag/2026.12.20261209191324)

`awslabs/mcp` · **published** · new · 分数 43 · 上游时间 2026-12-10T01:37:47Z

入选依据：T2 watchlist; release。

> 上游摘录（未审读）：# 2026.12.20261209191324 ## What's Changed \* fix(postgres-mcp-server): improve the quality of MCP SQL parser by @kennthhz in https://github.com/awslabs/mcp/pull/5231 \* chore(aws-transform-mcp-server): add @eswarjal to CODEOWNERS by @occhangg in https://github.com/awslabs/mcp/pull/5240 \* fix(eks-mcp-server): fix filter\_pattern guidance for get\_cloudwatch\_logs and show the query on error by @aws-don in https://github.c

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
