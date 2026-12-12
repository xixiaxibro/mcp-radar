# MCP Radar · 2026-12-12 (UTC)

采集时间：2026-12-12T01:17:06+00:00 · 回看窗口：14 天。

这是公开来源的更新索引和选题素材，不是已经审读、复现的技术结论。标题和摘录来自上游；优先级由可见规则计算。

本次窗口内 1903 条记录；本日累计 362 个新增/变更版本；失败端点 24 个；覆盖警告 1 个。

## 覆盖与限制

PR merged 表示代码进入分支，不代表已发布；release 不自动证明符合某协议版本。初次运行只建立窗口基线。

仅跟踪 watchlist 中公开仓库的 PR、指定仓库 issue/commit、release、公开安全公告和订阅源。未提供 API 的社区讨论、社交媒体和完整标准文档变更不在覆盖保证内。RSS 仅提供源当前保留的条目。

- 采集失败：`IBM/mcp-context-forge` / releases — Unterminated string starting at: line 1 column 569536 (char 569535)
- 采集失败：`awslabs/mcp` / pulls — Unterminated string starting at: line 1 column 2284651 (char 2284650)
- 采集失败：`cloudflare/agents` / pulls — Unterminated string starting at: line 1 column 1972993 (char 1972992)
- 采集失败：`cloudflare/workers-sdk` / pulls — Expecting property name enclosed in double quotes: line 1 column 2061274 (char 2061273)
- 采集失败：`lastmile-ai/mcp-agent` / pulls — Unterminated string starting at: line 1 column 1734169 (char 1734168)
- 采集失败：`modelcontextprotocol/agents-wg` / pulls — Unterminated string starting at: line 1 column 476303 (char 476302)
- 采集失败：`modelcontextprotocol/conformance` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/ext-apps` / security-advisories — The read operation timed out
- 采集失败：`modelcontextprotocol/ext-auth` / pulls — Unterminated string starting at: line 1 column 337493 (char 337492)
- 采集失败：`modelcontextprotocol/ext-tasks` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/go-sdk` / pulls — Unterminated string starting at: line 1 column 861928 (char 861927)
- 采集失败：`modelcontextprotocol/inspector` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/inspector` / security-advisories — The read operation timed out
- 采集失败：`modelcontextprotocol/modelcontextprotocol` / commits — Expecting value: line 1 column 10273 (char 10272)
- 采集失败：`modelcontextprotocol/modelcontextprotocol` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/python-sdk` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/python-sdk` / releases — The read operation timed out
- 采集失败：`modelcontextprotocol/registry` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/registry` / releases — Unterminated string starting at: line 1 column 911345 (char 911344)
- 采集失败：`modelcontextprotocol/registry` / security-advisories — The read operation timed out
- 采集失败：`modelcontextprotocol/typescript-sdk` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/typescript-sdk` / releases — Unterminated string starting at: line 1 column 171248 (char 171247)
- 采集失败：`modelcontextprotocol/typescript-sdk` / security-advisories — The read operation timed out
- 采集失败：`snyk/agent-scan` / releases — Unterminated string starting at: line 1 column 1218242 (char 1218241)
- 覆盖提示：`modelcontextprotocol/agents-wg` / source — Repository renamed/redirected to modelcontextprotocol/agents-ig

## 重点 PR / 提案

显示 20 / 334 条；全部数据见当日 JSON。

### [Serve requests without a handshake on stateless stdio](https://github.com/PrefectHQ/fastmcp/pull/7155)

`PrefectHQ/fastmcp` · **merged** · new · 分数 88 · 上游时间 2026-12-09T03:35:15Z

入选依据：T1 watchlist; breaking: migration; protocol: stdio; merged implementation; verify release separately。

> 上游摘录（未审读）：\_Requested by \*\*nate\*\* · \[project thread\](https://claude.ai/code/project/chan\_01EkwKAptPX4vtXECnAMud7W?thread=cmsg\_01EkwKAptPX4vtXECnAMud7W3F2Qc26153mbgFjwrtzmKV)\_ - Fixes #6931 (reported by @AarnavNoble): 'stateless=True' on stdio stopped doing anything after the SDK v2 migration, so 'fastmcp run --reload' over stdio refused every request after the first restart. - Stateless stdio now feeds the server a 'notificatio

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs: propose HTTP over STDIO negotiation](https://github.com/modelcontextprotocol/transports-wg/pull/66)

`modelcontextprotocol/transports-wg` · **merged** · updated · 分数 88 · 上游时间 2026-12-11T22:07:40Z

入选依据：T1 watchlist; breaking: compatib; protocol: transport, stdio, negotiat; merged implementation; verify release separately。

> 上游摘录（未审读）：Proposes using 'server/discover' and 'supportedVersions' to select an HTTP-only MCP revision, then sending the HTTP/2 preface on the same pipes. Compatible clients and servers can switch without restarting the process or introducing a separate transport capability or upgrade RPC.

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Docs: add a quotable OAuth capability summary to the client OAuth page (CON-213)](https://github.com/PrefectHQ/fastmcp/pull/7224)

`PrefectHQ/fastmcp` · **merged** · new · 分数 86 · 上游时间 2026-12-10T22:19:54Z

入选依据：T1 watchlist; security: oauth, authorization; protocol: transport, capabilit; merged implementation; verify release separately。

> 上游摘录（未审读）：Closes CON-213. Adds a direct statement of what the FastMCP client's OAuth support is, in a form that can be lifted into a "which MCP tools support OAuth" answer. 'docs/clients/auth/oauth.mdx' only. ## Changes - \*\*Direct answer\*\* at the top: OAuth over HTTP-based transports, enabled with 'auth="oauth"' or an 'OAuth' helper instance. - \*\*New "Supported Capabilities" list\*\* before Client Usage: Authorization Code flow

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [auth: key ID-JAG principals and task scopes by the asserting issuer](https://github.com/PrefectHQ/fastmcp/pull/7257)

`PrefectHQ/fastmcp` · **merged** · new · 分数 86 · 上游时间 2026-12-11T23:48:12Z

入选依据：T1 watchlist; security: token; protocol: sse; merged implementation; verify release separately。

> 上游摘录（未审读）：\_Requested by \*\*nate\*\* · \[project thread\](https://claude.ai/code/project/chan\_01EkwKAptPX4vtXECnAMud7W?thread=cmsg\_01EkwKAptPX4vtXECnAMud7WPue9KaQT7RPojJxeNBUT3n)\_ Key ID-JAG principals and task scopes by the asserting issuer, so subjects from different identity providers stay distinct. Task scope keys change for tokens that carry both 'iss' and 'sub'. Co-authored-by: SaaSforUS 🤖 Generated with \[Claude Code\](https://

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Check a contributor's offered fix against the contract in triage](https://github.com/PrefectHQ/fastmcp/pull/6793)

`PrefectHQ/fastmcp` · **merged** · updated · 分数 76 · 上游时间 2026-12-10T16:51:40Z

入选依据：T1 watchlist; protocol: sse; proposal: proposal; merged implementation; verify release separately。

> 上游摘录（未审读）：\_Requested by \*\*nate\*\* · \[project thread\](https://claude.ai/code/project/chan\_01EkwKAptPX4vtXECnAMud7W?thread=cmsg\_01EkwKAptPX4vtXECnAMud7WSNNVWTvsV81puHf9fSLxsK)\_ When a reporter said "I have a fix, can I open a PR", assess skipped reproduce and asked the maintainer whether to take that fix. The question then just repeated the reporter's proposal. On #6785 it asked "JSON-encode nested query values?", but the spec de

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Add Floo integration docs: connect a FastMCP Client to Floo's remote MCP server](https://github.com/PrefectHQ/fastmcp/pull/7164)

`PrefectHQ/fastmcp` · **closed** · new · 分数 76 · 上游时间 2026-12-09T04:24:50Z

入选依据：T1 watchlist; security: oauth, authorization; protocol: streamable。

> 上游摘录（未审读）：## Description Floo is a platform that runs agents' web apps in production: hosting, Postgres, auth, scheduled jobs, and storage, managed through MCP. Its MCP server is live and remote at 'https://api.getfloo.com/mcp' (Streamable HTTP, OAuth or 'Authorization: Bearer' with a Floo API key), so FastMCP users can deploy and operate apps on Floo with the 'Client' they already use, with no Floo-specific code. This PR docu

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Allow JWTVerifier to accept multiple signing algorithms](https://github.com/PrefectHQ/fastmcp/pull/7229)

`PrefectHQ/fastmcp` · **closed** · new · 分数 76 · 上游时间 2026-12-10T22:04:00Z

入选依据：T1 watchlist; security: token; protocol: sse。

> 上游摘录（未审读）：## Description Lets 'JWTVerifier' accept more than one signing algorithm, as discussed in #7195. Closes #7195 \*\*What changed\*\* - Added 'algorithms: Sequence\[str\] \| None = None' to 'JWTVerifier', alongside 'algorithm: str \| None = None'. - 'verify\_token' checks the token header's 'alg' against the allowlist before fetching JWKS. - '\_refresh\_jwks' caches keys grouped by 'kty' for every key type the allowlist implies. '

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [sep(SEP-XXXX): HTTP/2 over STDIO Transport](https://github.com/modelcontextprotocol/transports-wg/pull/79)

`modelcontextprotocol/transports-wg` · **merged** · updated · 分数 76 · 上游时间 2026-12-11T23:15:27Z

入选依据：T1 watchlist; protocol: transport, stdio; proposal: sep-; merged implementation; verify release separately。

> 上游摘录（未审读）：Drafts a Standards Track SEP defining cleartext HTTP/2 (RFC 9113 prior knowledge) over inherited 'stdin' and 'stdout' pipes as the '2027-03-30' 'stdio' transport. ### Summary - \*\*HTTP/2 pipe profile:\*\* Cleartext HTTP/2 over 'stdin'/'stdout' with 'stderr' logging preserved, server push disabled, client-only streams, bounded per-stream flow control, and fixed 'POST http://mcp.stdio.invalid/' target. - \*\*Data-model alig

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [sep(SEP-2598): add revised pluggable transports draft](https://github.com/modelcontextprotocol/transports-wg/pull/80)

`modelcontextprotocol/transports-wg` · **merged** · updated · 分数 76 · 上游时间 2026-12-12T00:07:30Z

入选依据：T1 watchlist; protocol: protocol, transport; proposal: sep-, proposal; merged implementation; verify release separately。

> 上游摘录（未审读）：Adds a revised draft of \*\*SEP-2598: Pluggable Transports\*\* under 'proposals/pluggable-transports/XXXX-pluggable-transports.md' for Transports Working Group review. Built on \[SEP-3498\](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3498) (Separating Data Model from Transport Representation) and \[SEP-3371\](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3371) (Consistent SDK Extensi

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(auth): keep explicit default port in advertised issuer](https://github.com/modelcontextprotocol/rust-sdk/pull/1498)

`modelcontextprotocol/rust-sdk` · **merged** · updated · 分数 74 · 上游时间 2026-12-11T16:35:25Z

入选依据：T2 watchlist; security: authorization; protocol: transport; merged implementation; verify release separately。

> 上游摘录（未审读）：## Summary When protected resource metadata advertises an issuer with an explicit default port ('https://auth.example.com:443/tenant1'), discovery parses it into a 'Url', which drops the ':443', and then uses that normalized string as the expected issuer. The authorization server metadata echoes the advertised string back, so the comparison fails even though the two documents agree. ## Fix In 'authorization\_metadata\_

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Isolate the DCR consent test from shared transport](https://github.com/stacklok/toolhive/pull/7562)

`stacklok/toolhive` · **merged** · updated · 分数 74 · 上游时间 2026-12-11T18:04:41Z

入选依据：T2 watchlist; security: oauth; protocol: transport; merged implementation; verify release separately。

> 上游摘录（未审读）：## Summary - A DCR recheck test failed once in CI on an unrelated pull request, with 'http: CloseIdleConnections called' on its POST to '/oauth/consent' (\[failing job\](https://github.com/stacklok/toolhive/actions/runs/48265643744/job/148170236417)). The test's HTTP client used the process-wide 'http.DefaultTransport', and every 'httptest.Server.Close' in the package's parallel tests calls 'CloseIdleConnections' on it

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Allow streaming credential providers in TasksExtension](https://github.com/PrefectHQ/fastmcp/pull/7097)

`PrefectHQ/fastmcp` · **open** · updated · 分数 72 · 上游时间 2026-12-10T20:53:11Z

入选依据：T1 watchlist; security: token; proposal: extension。

> 上游摘录（未审读）：TasksExtension rejected streaming credential providers because a token refresh could hand one Redis connection to two commands at once (redis/redis-py#4433), with the guard to come out once docket shipped the fix. That fix (chrisguidry/docket#579) merged on 3 November 2026 and predates the already-required pydocket>=0.29.1 minimum, so no dependency change is needed — but the guard stayed, and long-lived ElastiCache I

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Rename the OAuth pages module and clarify overloaded names](https://github.com/PrefectHQ/fastmcp/pull/7202)

`PrefectHQ/fastmcp` · **open** · new · 分数 72 · 上游时间 2026-12-10T15:13:16Z

入选依据：T1 watchlist; security: oauth, injection; proposal: extension。

> 上游摘录（未审读）：A few names in FastMCP mean two unrelated things. 'fastmcp.utilities.ui' holds the HTML for OAuth sign-in and consent pages, but next to MCP Apps it reads like Apps UI. 'EventStore' stores the messages of an open HTTP stream for resumability, and now sits beside the Events extension, which is a different feature. And core's dependency injection imports 'Provider' from uncalled-for, the same word as component provider

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Add a compatibility diff to the release and review skills](https://github.com/PrefectHQ/fastmcp/pull/6795)

`PrefectHQ/fastmcp` · **merged** · updated · 分数 68 · 上游时间 2026-12-10T16:45:53Z

入选依据：T1 watchlist; breaking: breaking, compatib; merged implementation; verify release separately。

> 上游摘录（未审读）：\_Requested by \*\*nate\*\* · \[project thread\](https://claude.ai/code/project/chan\_01EkwKAptPX4vtXECnAMud7W?thread=cmsg\_01EkwKAptPX4vtXECnAMud7WYRmur1PCMVfmUwFXsV13X5)\_ ## Description #5556 carried a 'breaking change' label for an exception class that only escapes through an undocumented override, and it was parked for months. Meanwhile its real risk, 'authlib' no longer being installed for people who imported it without

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Add Authplane auth provider](https://github.com/PrefectHQ/fastmcp/pull/6729)

`PrefectHQ/fastmcp` · **merged** · updated · 分数 66 · 上游时间 2026-12-10T16:45:48Z

入选依据：T1 watchlist; security: oauth; merged implementation; verify release separately。

> 上游摘录（未审读）：This lands #4745 (muralx), which adds 'AuthplaneAuthProvider' for self-hosted Authplane OAuth servers, following the AuthKit pattern with no new dependencies. The contributor's branch can't be updated from here, so it is carried as their own commit, plus the trims its review asked for: the version badge is dropped, the vendor-package section is cut to one linked sentence, the example client drops a legacy-only ping,

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Don't pass the client's token through an authenticated proxy](https://github.com/PrefectHQ/fastmcp/pull/7156)

`PrefectHQ/fastmcp` · **merged** · new · 分数 66 · 上游时间 2026-12-09T05:18:55Z

入选依据：T1 watchlist; security: authorization, token; merged implementation; verify release separately。

> 上游摘录（未审读）：\_Requested by \*\*nate\*\* · \[project thread\](https://claude.ai/code/project/chan\_01EkwKAptPX4vtXECnAMud7W?thread=cmsg\_01EkwKAptPX4vtXECnAMud7W3F2Qc26153mbgFjwrtzmKV)\_ - Fixes #7088: 'create\_proxy(..., auth=...)' validated the client's bearer token, then forwarded the same 'Authorization' header to the backend. The spec says servers MUST NOT pass through a token issued for them. - Forwarding now drops 'Authorization' whe

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Review backports into release branches with main's skills](https://github.com/PrefectHQ/fastmcp/pull/7157)

`PrefectHQ/fastmcp` · **merged** · new · 分数 66 · 上游时间 2026-12-09T02:46:08Z

入选依据：T1 watchlist; security: ghsa-; merged implementation; verify release separately。

> 上游摘录（未审读）：\_Requested by \*\*nate\*\* · \[project thread\](https://claude.ai/code/project/chan\_01EkwKAptPX4vtXECnAMud7W?thread=cmsg\_01EkwKAptPX4vtXECnAMud7W9DRcjNp6RADMuwE6QsyYKU)\_ The triage reviewer skipped every PR not based on 'main', so backports landed with no review at all, including #7056, the 3.x half of the GHSA-53cj fix, and the 428-line backport in #6949. The skip existed because a release branch can predate the reviewer'

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs: add v4.2.8 changelog entries](https://github.com/PrefectHQ/fastmcp/pull/7166)

`PrefectHQ/fastmcp` · **merged** · new · 分数 66 · 上游时间 2026-12-09T17:26:51Z

入选依据：T1 watchlist; security: token; merged implementation; verify release separately。

> 上游摘录（未审读）：Adds the v4.2.8 "You Shall Not Passthrough" entries to the changelog and updates pages, and adds release-smoke probes for the authenticated-proxy token change (#7156), 'enabled=False' metadata (#7098) and the AuthMiddleware version fallback (#7139). Merging this drafts the v4.2.8 release. --- \_Generated by \[Claude Code\](https://claude.ai/code)\_

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Check the security advisory inbox when cutting a release](https://github.com/PrefectHQ/fastmcp/pull/7170)

`PrefectHQ/fastmcp` · **merged** · new · 分数 66 · 上游时间 2026-12-09T16:16:53Z

入选依据：T1 watchlist; security: security, token; merged implementation; verify release separately。

> 上游摘录（未审读）：\_Requested by \*\*nate\*\* · \[project thread\](https://claude.ai/code/project/chan\_01EkwKAptPX4vtXECnAMud7W?thread=cmsg\_01EkwKAptPX4vtXECnAMud7WPue9KaQT7RPojJxeNBUT3n)\_ The release procedure never looks at repository security advisories, so a fix can ship while its accepted advisory stays unpublished, and new reports can sit unread across several releases. Looking is also easy to get wrong: a token without the advisory pe

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Document the shape FastMCP's extensions follow](https://github.com/PrefectHQ/fastmcp/pull/7201)

`PrefectHQ/fastmcp` · **open** · new · 分数 66 · 上游时间 2026-12-10T03:38:16Z

入选依据：T1 watchlist; protocol: protocol; proposal: extension。

> 上游摘录（未审读）：Tasks, Events and Skills are FastMCP's three protocol extensions, and each grew its own shape: skills registers itself and adds methods to 'Client', while tasks and events need 'add\_extension()' and ship client helpers as free functions in their own packages. Nothing written down says which of those is the pattern, so the next extension author has to guess. This adds a "Packaging an extension" section to the extensio

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

## 发布与安全公告

显示 15 / 25 条；全部数据见当日 JSON。

### [1.0.9](https://github.com/modelcontextprotocol/inspector/releases/tag/1.0.9)

`modelcontextprotocol/inspector` · **published** · new · 分数 129 · 上游时间 2026-12-11T10:54:24Z

入选依据：T1 watchlist; breaking: deprecat; security: security; protocol: protocol; release。

> 上游摘录（未审读）：## What's Changed ### v1.x security fixes 1.0.9 is a security release for the deprecated v1 line. \*\*v1 reaches end of life on 2027-01-01\*\*, after which it gets no fixes of any kind, including security. Upgrade with 'npx @modelcontextprotocol/inspector@v1-latest', or move to v2 ('@latest'). \* \*\*The Apps tab only forwards an MCP App's tool calls for tools visible to apps.\*\* A 'tools/call' from an app view for a tool th

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [OAuthProxy merged ID-JAG users from different identity providers who share a subject](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-4wv4-fj64-gpmg)

`PrefectHQ/fastmcp` · **published** · new · 分数 101 · 上游时间 2026-12-12T00:26:19Z

入选依据：T1 watchlist; security: oauth, token; protocol: sse; advisory。

> 上游摘录（未审读）：## Summary OAuthProxy mints its own token for a redeemed ID-JAG, so the token's 'iss' was the proxy for every trusted identity provider. A subject is unique only within the provider that asserted it, so the '(client\_id, iss, sub)' principal merged users of different providers who share a 'sub'. Task scopes keyed by 'client\_id\|sub' had the same gap for any verifier trusting several issuers. ## Impact On a server trust

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [2.19.0](https://github.com/modelcontextprotocol/inspector/releases/tag/2.19.0)

`modelcontextprotocol/inspector` · **published** · new · 分数 101 · 上游时间 2026-12-11T09:47:29Z

入选依据：T1 watchlist; security: security, ghsa-; protocol: protocol; release。

> 上游摘录（未审读）：## What's Changed ### Security fixes \* \*\*MCP App views can no longer call tools hidden from apps.\*\* The host refuses an app's 'tools/call' for a tool whose '\_meta.ui.visibility' excludes '"app"', or that the server does not list, with JSON-RPC '-32602', before the request reaches the server. (\[GHSA-6977-jcvm-w66h\](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-6977-jcvm-w66h)) \* \*\*Enterpri

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Release v0.79.0](https://github.com/stacklok/toolhive/releases/tag/v0.79.0)

`stacklok/toolhive` · **published** · new · 分数 97 · 上游时间 2026-12-11T15:46:23Z

入选依据：T2 watchlist; breaking: breaking; security: security, oauth, authorization; release。

> 上游摘录（未审读）：# 🚀 \*\*Toolhive v0.79.0 is live!\*\* This release focuses on security hardening across the embedded authorization server, remote MCP OAuth, network isolation, and the Kubernetes operator. It also completes SPIFFE token-exchange delegation and adds per-binding scopes for WAG redemption. Several fixes tighten behavior that used to be permissive, so read the breaking changes below before you upgrade. ## ⚠️ Breaking Changes

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v0.79.1](https://github.com/stacklok/toolhive/releases/tag/v0.79.1)

`stacklok/toolhive` · **published** · new · 分数 97 · 上游时间 2026-12-11T15:59:37Z

入选依据：T2 watchlist; breaking: breaking; security: authorization; release。

> 上游摘录（未审读）：# 🚀 \*\*Toolhive v0.79.1 is live!\*\* This patch release moves artifact signing to Sigstore Rekor v2, which unblocks the release pipeline after a Rekor v1 outage. It also adds groundwork for upstream authorization servers that use Client ID Metadata Documents (CIMD). ## ⚠️ Breaking Changes - \*\*Release signatures now use Rekor v2 and RFC 3161 timestamps.\*\* Verifying ToolHive archives, container images or Helm charts now r

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Unbounded pending device logins in the auth server allow unauthenticated OOM](https://github.com/stacklok/toolhive/security/advisories/GHSA-pmc3-89c8-mxr6)

`stacklok/toolhive` · **published** · new · 分数 89 · 上游时间 2026-12-11T13:03:54Z

入选依据：T2 watchlist; security: oauth, authorization; protocol: sse; advisory。

> 上游摘录（未审读）：### Summary When the embedded authorization server has the device authorization grant enabled, every accepted user code submitted to 'POST /oauth/device' stored a pending device login for ten minutes. The only limit on that route was a per-source-address rate limiter. An unauthenticated caller who could send requests from many source addresses could store pending logins until the process ran out of memory. Two relate

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Pre-auth OOM of vMCP: IsUnsafeJWS accepts x5c and JWS headers of any size](https://github.com/stacklok/toolhive/security/advisories/GHSA-w5cr-42f9-wc6f)

`stacklok/toolhive` · **published** · new · 分数 89 · 上游时间 2026-12-11T13:03:55Z

入选依据：T2 watchlist; security: authorization, token; protocol: sse; advisory。

> 上游摘录（未审读）：### Summary The embedded authorization server parses several JSON Web Signature (JWS) inputs before it checks their signatures: client assertions, request objects, JWT bearer and ID-JAG assertions, and token exchange subject tokens. The JOSE library decodes the whole protected header, including every certificate in 'x5c', so a long header costs far more memory than its size. The existing guard refused only embedded '

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Tokens without a subject shared principal-scoped session state](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-g3qv-ccc3-7v63)

`PrefectHQ/fastmcp` · **published** · new · 分数 81 · 上游时间 2026-12-12T00:26:20Z

入选依据：T1 watchlist; security: token; advisory。

> 上游摘录（未审读）：## Summary FastMCP keys per-user state ('UserSession', the built-in 'FileUpload' store and other principal-scoped storage) by the token's '(client\_id, iss, sub)'. Some identity providers issue access tokens without a 'sub' claim, so every user of one client got the same principal and shared that state. ## Impact With such a provider, one user could read or overwrite another user's session state and uploaded files. ##

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Webhook verification and delivery read a receiver's whole response into memory](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-69q6-8rx2-mw2c)

`PrefectHQ/fastmcp` · **published** · new · 分数 75 · 上游时间 2026-12-12T00:26:18Z

入选依据：T1 watchlist; protocol: sse; advisory。

> 上游摘录（未审读）：## Summary When fastmcp-events verified a webhook subscription or delivered an event, it read the receiver's entire response, decompressed, into memory. A receiver could answer with a small compressed body that expands to gigabytes. ## Impact A client allowed to register a webhook could point it at a receiver it controls and exhaust the server's memory. Servers that don't enable webhook delivery are not affected. ##

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [OpenAPI tools expanded an object argument for a string parameter into extra query and cookie parameters](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-6gh9-rqmj-453h)

`PrefectHQ/fastmcp` · **published** · new · 分数 75 · 上游时间 2026-12-12T00:26:21Z

入选依据：T1 watchlist; protocol: sse, schema; advisory。

> 上游摘录（未审读）：## Summary OpenAPI tools serialized exploded form-style query (and, on 4.x, cookie) parameters by expanding an object value into one parameter per property, deciding from the runtime value rather than the declared schema. An object passed for a parameter declared as a string reached the upstream API as parameters the operation never declared, or as a second copy of a parameter that a tool transform hides and pins. ##

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Servers started with run() on a loopback address accepted any Host and Origin (DNS rebinding)](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-8wrm-97hg-3347)

`PrefectHQ/fastmcp` · **published** · new · 分数 75 · 上游时间 2026-12-12T00:25:20Z

入选依据：T1 watchlist; protocol: sse; advisory。

> 上游摘录（未审读）：## Summary FastMCP's Host and Origin check ('host\_origin\_protection') was off by default, and FastMCP turns off the MCP SDK's own DNS-rebinding check. An HTTP or SSE server started with 'run()' on '127.0.0.1' or 'localhost' therefore accepted requests with any 'Host' and 'Origin'. ## Impact A web page the server's user visits could use DNS rebinding to reach the local server from the browser and call its tools, which

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Tasks on a mounted server skipped that server's middleware, including AuthMiddleware](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-c9jv-cqx3-hjv6)

`PrefectHQ/fastmcp` · **published** · new · 分数 71 · 上游时间 2026-12-12T00:26:16Z

入选依据：T1 watchlist; proposal: extension; advisory。

> 上游摘录（未审读）：## Summary With the tasks extension, a 'tools/call' that asked to run as a task was submitted from the parent server before the call reached a mounted child server. The child's middleware never ran for that call, so a child protected by 'AuthMiddleware' (or any other middleware) refused the call in the foreground but ran it when the client asked for a task. ## Impact A client allowed to call the parent server could r

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [OAuth mix-up in thv run: remote MCP server can steal tokens for other services](https://github.com/stacklok/toolhive/security/advisories/GHSA-5fxr-h2mc-549g)

`stacklok/toolhive` · **published** · new · 分数 69 · 上游时间 2026-12-11T13:03:48Z

入选依据：T2 watchlist; security: oauth, authorization, pkce; advisory。

> 上游摘录（未审读）：### Summary When 'thv run' connects to a remote MCP server that requires OAuth, ToolHive discovers the authorization server from metadata that the remote MCP server points to. The OAuth callback checked only 'state' before it sent the authorization code and PKCE verifier to the token endpoint of that authorization server. With a client ID metadata document, every authorization server sees the same 'client\_id' and red

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Operator-created proxy Roles grant access to every StatefulSet, Service and Secret in the namespace](https://github.com/stacklok/toolhive/security/advisories/GHSA-6xq3-2j25-fc4g)

`stacklok/toolhive` · **published** · new · 分数 69 · 上游时间 2026-12-11T16:01:12Z

入选依据：T2 watchlist; security: token; advisory。

> 上游摘录（未审读）：### Summary For every MCPServer, the operator creates a ' -proxy-runner' ServiceAccount and Role. The Role allows create, update, patch, and delete on every StatefulSet and every Service in the namespace, not only on the ones that belong to that MCPServer. Anyone who can run code in the proxy runner pod, or holds its token, can therefore start a pod under any other service account in the namespace. They can also redi

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Multi-upstream IdP mix-up lets a later upstream impersonate users](https://github.com/stacklok/toolhive/security/advisories/GHSA-cq95-p782-fp35)

`stacklok/toolhive` · **published** · new · 分数 69 · 上游时间 2026-12-11T13:03:49Z

入选依据：T2 watchlist; security: oauth, authorization; advisory。

> 上游摘录（未审读）：### Summary When the embedded authorization server is configured with two or more upstream identity providers, every upstream redirected the browser back to '/oauth/callback'. The callback chose the upstream that redeems the authorization code from the pending authorization record alone. That record says where the browser was sent, not which upstream answered. A hostile or compromised upstream that is configured afte

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

## 协议 / 工作组提交

显示 3 / 3 条；全部数据见当日 JSON。

### [docs: propose HTTP over STDIO negotiation (#66)](https://github.com/modelcontextprotocol/transports-wg/commit/2d5015e63d150a24dcddea9c362e095e27b9d273)

`modelcontextprotocol/transports-wg` · **committed** · new · 分数 83 · 上游时间 2026-12-11T22:07:37Z

入选依据：T1 watchlist; breaking: compatib; protocol: transport, stdio, negotiat。

> 上游摘录（未审读）：docs: propose HTTP over STDIO negotiation (#66) Proposes using 'server/discover' and 'supportedVersions' to select an HTTP-only MCP revision, then sending the HTTP/2 preface on the same pipes. Compatible clients and servers can switch without restarting the process or introducing a separate transport capability or upgrade RPC.

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [sep(SEP-XXXX): HTTP/2 over STDIO Transport (#79)](https://github.com/modelcontextprotocol/transports-wg/commit/06e29a3e36e29b1e2cc25936127a7e7e76241989)

`modelcontextprotocol/transports-wg` · **committed** · new · 分数 71 · 上游时间 2026-12-11T23:15:24Z

入选依据：T1 watchlist; protocol: transport, stdio; proposal: sep-。

> 上游摘录（未审读）：sep(SEP-XXXX): HTTP/2 over STDIO Transport (#79) Drafts a Standards Track SEP defining cleartext HTTP/2 (RFC 9113 prior knowledge) over inherited 'stdin' and 'stdout' pipes as the '2027-03-30' 'stdio' transport. ### Summary - \*\*HTTP/2 pipe profile:\*\* Cleartext HTTP/2 over 'stdin'/'stdout' with 'stderr' logging preserved, server push disabled, client-only streams, bounded per-stream flow control, and fixed 'POST http:

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [sep(SEP-2598): add revised pluggable transports draft (#80)](https://github.com/modelcontextprotocol/transports-wg/commit/ca7257c40cb21fc85f20cac4929b5dade538826f)

`modelcontextprotocol/transports-wg` · **committed** · new · 分数 71 · 上游时间 2026-12-12T00:07:27Z

入选依据：T1 watchlist; protocol: protocol, transport; proposal: sep-, proposal。

> 上游摘录（未审读）：sep(SEP-2598): add revised pluggable transports draft (#80) Adds a revised draft of \*\*SEP-2598: Pluggable Transports\*\* under 'proposals/pluggable-transports/XXXX-pluggable-transports.md' for Transports Working Group review. Built on \[SEP-3498\](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3498) (Separating Data Model from Transport Representation) and \[SEP-3371\](https://github.com/modelcontextprot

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
