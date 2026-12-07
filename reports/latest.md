# MCP Radar · 2026-12-07 (UTC)

采集时间：2026-12-07T01:29:36+00:00 · 回看窗口：14 天。

这是公开来源的更新索引和选题素材，不是已经审读、复现的技术结论。标题和摘录来自上游；优先级由可见规则计算。

本次窗口内 2131 条记录；本日累计 99 个新增/变更版本；失败端点 23 个；覆盖警告 3 个。

## 覆盖与限制

PR merged 表示代码进入分支，不代表已发布；release 不自动证明符合某协议版本。初次运行只建立窗口基线。

仅跟踪 watchlist 中公开仓库的 PR、指定仓库 issue/commit、release、公开安全公告和订阅源。未提供 API 的社区讨论、社交媒体和完整标准文档变更不在覆盖保证内。RSS 仅提供源当前保留的条目。

- 采集失败：`IBM/mcp-context-forge` / security-advisories — The read operation timed out
- 采集失败：`cloudflare/agents` / releases — The read operation timed out
- 采集失败：`cloudflare/workers-sdk` / security-advisories — The read operation timed out
- 采集失败：`getsentry/toolkit` / releases — The read operation timed out
- 采集失败：`lastmile-ai/mcp-agent` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/agents-wg` / issues — Unterminated string starting at: line 1 column 16216 (char 16215)
- 采集失败：`modelcontextprotocol/csharp-sdk` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/csharp-sdk` / security-advisories — Unterminated string starting at: line 1 column 377 (char 376)
- 采集失败：`modelcontextprotocol/ext-skills` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/ext-tasks` / issues — The read operation timed out
- 采集失败：`modelcontextprotocol/go-sdk` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/go-sdk` / releases — The read operation timed out
- 采集失败：`modelcontextprotocol/kotlin-sdk` / security-advisories — Unterminated string starting at: line 1 column 26392 (char 26391)
- 采集失败：`modelcontextprotocol/mcpb` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/modelcontextprotocol` / commits — The read operation timed out
- 采集失败：`modelcontextprotocol/php-sdk` / pulls — Unterminated string starting at: line 1 column 292965 (char 292964)
- 采集失败：`modelcontextprotocol/ruby-sdk` / releases — The read operation timed out
- 采集失败：`modelcontextprotocol/rust-sdk` / security-advisories — The read operation timed out
- 采集失败：`modelcontextprotocol/servers` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/swift-sdk` / source — The read operation timed out
- 采集失败：`sparfenyuk/mcp-proxy` / pulls — The read operation timed out
- 采集失败：`stacklok/toolhive` / pulls — The read operation timed out
- 采集失败：`stacklok/toolhive` / releases — The read operation timed out
- 覆盖提示：`cloudflare/agents` / pulls — Pagination cap reached; coverage may be incomplete. Increase limits or narrow the window.
- 覆盖提示：`cloudflare/workers-sdk` / pulls — Pagination cap reached; coverage may be incomplete. Increase limits or narrow the window.
- 覆盖提示：`modelcontextprotocol/agents-wg` / source — Repository renamed/redirected to modelcontextprotocol/agents-ig

## 重点 PR / 提案

显示 20 / 96 条；全部数据见当日 JSON。

### [SEP-2848: Out-of-Band Approval for Tool Calls](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2848)

`modelcontextprotocol/modelcontextprotocol` · **open** · updated · 分数 82 · 上游时间 2026-12-06T17:54:46Z

入选依据：T1 watchlist; security: authorization; protocol: protocol; proposal: sep-, proposal, extension; draft PR。

> 上游摘录（未审读）：## Summary Draft \*\*Extensions Track\*\* SEP proposing \*\*out-of-band approval\*\* as an optional interaction of the Actionable Denials extension proposed by \[SEP-2643\](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2643). It lets an MCP server gate a tool call on an out-of-band approval without holding the original request open. When the server's authorization decision is a \*requestable\* denial (somethi

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [feat(authorization-server): check code\_challenge\_methods\_supported in the OIDC discovery document](https://github.com/modelcontextprotocol/conformance/pull/618)

`modelcontextprotocol/conformance` · **open** · new · 分数 76 · 上游时间 2026-12-06T20:29:05Z

入选依据：T1 watchlist; security: authorization; protocol: sse。

> 上游摘录（未审读）：Fixes #612. ## Problem 'authorization-server-metadata-endpoint' stops at the first well-known URL that returns 200 and validates only that document. A server that publishes both RFC 8414 metadata and an OpenID Connect Discovery document only ever has the first one examined: the discovery document can omit 'code\_challenge\_methods\_supported' and the server still passes, even though MCP (2025-11-25 and 2026-07-28, "Auth

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs: mark Tasks support for fast-agent in the client matrix](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3627)

`modelcontextprotocol/modelcontextprotocol` · **merged** · new · 分数 76 · 上游时间 2026-12-06T19:16:30Z

入选依据：T1 watchlist; protocol: protocol; proposal: extension; merged implementation; verify release separately。

> 上游摘录（未审读）：Marks Tasks for \[fast-agent\](https://github.com/evalstate/fast-agent) under Frameworks and SDKs. fast-agent has had a client for the Tasks extension ('io.modelcontextprotocol/tasks') since v0.10.79, published to PyPI on 2026-12-05. Its docs are in \[docs/docs/mcp/tasks.md\](https://github.com/evalstate/fast-agent/blob/v0.10.80/docs/docs/mcp/tasks.md). ## How I checked I read the source at v0.10.80. I did not run it aga

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Support the core of the Tasks extension](https://github.com/modelcontextprotocol/ruby-sdk/pull/745)

`modelcontextprotocol/ruby-sdk` · **open** · updated · 分数 72 · 上游时间 2026-12-06T17:36:06Z

入选依据：T3 watchlist; breaking: compatib; protocol: protocol; proposal: sep-, specification, extension。

> 上游摘录（未审读）：## Motivation and Context SEP-2663 removed the experimental tasks of the 2025-11-25 specification from the core protocol and defined them again, not wire-compatibly, as the extension 'io.modelcontextprotocol/tasks' for 2026-07-28: the server decides per request whether to answer with a task, 'tasks/result' and 'tasks/list' are gone, and the result is read through 'tasks/get'. The SDK did not implement it. This adds i

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(sep-2164): grade the resource-not-found error code as a MUST](https://github.com/modelcontextprotocol/conformance/pull/554)

`modelcontextprotocol/conformance` · **open** · new · 分数 66 · 上游时间 2026-12-06T20:29:03Z

入选依据：T1 watchlist; protocol: protocol; proposal: sep-。

> 上游摘录（未审读）：Closes #552. 'sep-2164-error-code' reports WARNING when a server answers a non-existent resource with something other than '-32602'. That matched the spec text when #246 landed, but modelcontextprotocol/modelcontextprotocol#2863 aligned the spec with SEP-2164 and the released 2026-07-28 page now reads: > If the requested resource does not exist, servers \*\*MUST\*\* return a JSON-RPC error with code '-32602' (Invalid Par

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Out-of-Band Approval: 'cancel' on approval input ends the pending task, but core treats 'cancel' as a dismissal](https://github.com/modelcontextprotocol/ext-auth/issues/44)

`modelcontextprotocol/ext-auth` · **open** · new · 分数 66 · 上游时间 2026-12-06T18:23:01Z

入选依据：T1 watchlist; protocol: cancel; proposal: specification。

> 上游摘录（未审读）：Out-of-Band Approval ends a pending approval task when the client answers required approval input with 'cancel' (\[Task Input, Declined input\](https://github.com/monmohan/ext-auth/blob/7446abfde096e793cb228ca28c46232192b33e6f/specification/experimental/out-of-band-approval.mdx#L325)): > If the client answers required input with 'decline' or 'cancel', the server completes the pending task as a terminal denial and appli

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Out-of-Band Approval: a client can report "cancelled" after the execution claim has won](https://github.com/modelcontextprotocol/ext-auth/issues/46)

`modelcontextprotocol/ext-auth` · **open** · new · 分数 66 · 上游时间 2026-12-06T18:23:03Z

入选依据：T1 watchlist; protocol: cancel; proposal: specification。

> 上游摘录（未审读）：An authorized 'tasks/cancel' gets the normal empty acknowledgement even when the execution claim has already won and the tool is running or has run (\[Client Requirements, Terminal status\](https://github.com/monmohan/ext-auth/blob/7446abfde096e793cb228ca28c46232192b33e6f/specification/experimental/out-of-band-approval.mdx#L192)): > An approval-aware client therefore SHOULD observe the terminal status before discarding

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Actionable Denials: the out-of-band refusal example shows 'unavailable', which is now the exception](https://github.com/modelcontextprotocol/ext-auth/issues/48)

`modelcontextprotocol/ext-auth` · **open** · new · 分数 66 · 上游时间 2026-12-06T18:23:06Z

入选依据：T1 watchlist; protocol: lifecycle; proposal: specification。

> 上游摘录（未审读）：Out-of-Band Approval gives a terminal denial 'remediation: "unavailable"' only when current policy establishes that no remediation exists for the call. A backend refusal, or a policy denial after a grant, otherwise carries 'undisclosed' (\[Lifecycle table\](https://github.com/monmohan/ext-auth/blob/7446abfde096e793cb228ca28c46232192b33e6f/specification/experimental/out-of-band-approval.mdx#L250)). The Actionable Denial

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Out-of-Band Approval: withholding approval details from a successful tool result can break its 'outputSchema'](https://github.com/modelcontextprotocol/ext-auth/issues/51)

`modelcontextprotocol/ext-auth` · **open** · new · 分数 66 · 上游时间 2026-12-06T18:23:09Z

入选依据：T1 watchlist; protocol: schema; proposal: specification。

> 上游摘录（未审读）：Confidentiality of approval details now takes precedence over passing the tool's output through unchanged (\[Client-visible content\](https://github.com/monmohan/ext-auth/blob/7446abfde096e793cb228ca28c46232192b33e6f/specification/experimental/out-of-band-approval.mdx#L657)): > This rule takes precedence over preserving the content that the tool returned. When that content would carry such information, the server withh

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(server): abort in-flight modern requests closed before inflight registration](https://github.com/modelcontextprotocol/typescript-sdk/pull/3278)

`modelcontextprotocol/typescript-sdk` · **open** · updated · 分数 66 · 上游时间 2026-12-06T08:08:15Z

入选依据：T1 watchlist; protocol: sse; proposal: extension。

> 上游摘录（未审读）：Fixes #3276 ### Summary In 'createMcpHandler', 'serveModern' awaits 'factory()', 'extensionsSettled(server)', and 'findScopeChallenge()' before registering the produced instance in 'inflight' or handing off to 'listenRouter.serve()' / 'invoke()'. If 'handler.close()' runs during any of those pre-registration awaits (or while reading the request body), 'close()' drains the empty 'inflight' set and resolves, after whic

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(postgres-mcp-server): accept username-only secret for PG\_WIRE\_IAM\_PROTOCOL](https://github.com/awslabs/mcp/pull/4829)

`awslabs/mcp` · **open** · updated · 分数 64 · 上游时间 2026-12-06T09:44:02Z

入选依据：T2 watchlist; security: token; protocol: protocol。

> 上游摘录（未审读）：Fixes #4824 ## Summary ### Changes With '--connection\_method PG\_WIRE\_IAM\_PROTOCOL', the password is a generated IAM auth token, so the '--secret\_arn' secret only needs a 'username'. Both IAM code paths, however, read the secret through 'get\_credentials\_from\_secret()', which raises when there is no 'password' key. - 'connection/psycopg\_pool\_connection.py': the secret parsing moves into a private '\_read\_credentials\_fro

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(handler): keep RequestContext meta on extract](https://github.com/modelcontextprotocol/rust-sdk/pull/1583)

`modelcontextprotocol/rust-sdk` · **open** · new · 分数 64 · 上游时间 2026-12-06T22:46:22Z

入选依据：T2 watchlist; security: token; protocol: capabilit。

> 上游摘录（未审读）：Fixes #1580 A tool or prompt handler that takes 'RequestMetaObject' before 'RequestContext' sees empty 'ctx.meta': no progress token, and no client info or capabilities on sessionless requests. ## Motivation and Context The 'RequestMetaObject' extractor 'mem::swap's the meta out of the 'RequestContext', so every extractor that runs after it reads a default meta. The fix clones it, as the other 'RequestContext'-derive

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Promote registry v1.8.22 to production](https://github.com/modelcontextprotocol/registry/pull/1952)

`modelcontextprotocol/registry` · **merged** · new · 分数 60 · 上游时间 2026-12-06T11:51:53Z

入选依据：T1 watchlist; protocol: protocol; merged implementation; verify release separately。

> 上游摘录（未审读）：Promote the production registry and the jobs that share its image tag to v1.8.22. \[Release\](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.22) · \[Release build\](https://github.com/modelcontextprotocol/registry/actions/runs/47645123592) · \[Staging deployment\](https://github.com/modelcontextprotocol/registry/actions/runs/47644971531) · \[Production preview\](https://github.com/modelcontextprotocol/reg

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Promote registry v1.8.23 to production](https://github.com/modelcontextprotocol/registry/pull/1955)

`modelcontextprotocol/registry` · **merged** · new · 分数 60 · 上游时间 2026-12-06T16:39:57Z

入选依据：T1 watchlist; protocol: protocol; merged implementation; verify release separately。

> 上游摘录（未审读）：Promote the registry and the jobs that share its image tag to v1.8.23. Publish and edit will require a package, a remote endpoint, or a valid HTTPS website URL for manual setup. The release also adds sweep findings for PyPI pins without distribution files. \[Release\](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.23) · \[Release build\](https://github.com/modelcontextprotocol/registry/actions/runs/47

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(codemod): read unindented pnpm-workspace.yaml package entries](https://github.com/modelcontextprotocol/typescript-sdk/pull/3280)

`modelcontextprotocol/typescript-sdk` · **open** · updated · 分数 58 · 上游时间 2026-12-06T08:08:18Z

入选依据：T1 watchlist; breaking: migration。

> 上游摘录（未审读）：## What was wrong The codemod reads the 'packages:' list of 'pnpm-workspace.yaml' with a line regex that requires each entry to be indented. YAML also allows the list at the same column as its key: '''yaml packages: - 'packages/\*' - apps/web ''' With that layout 'pnpmWorkspaceGlobs()' returned no globs, so 'discoverManifests()' found only the root manifest. Workspace members were then missing from the migration repor

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(http): fail closed when token scope lookup fails](https://github.com/github/github-mcp-server/pull/4042)

`github/github-mcp-server` · **open** · new · 分数 56 · 上游时间 2026-12-06T18:35:13Z

入选依据：T1 watchlist; security: oauth, token。

> 上游摘录（未审读）：## Summary When GitHub's token scope endpoint fails, OAuth tool calls now return a clear 503 instead of proceeding without a scope check. Classic PAT inventories retain only tools permitted without verified scopes, and a failed lookup is not retried within the same request. ## Why The two existing error paths silently bypass scope checks when scope verification fails. This produces an unrestricted PAT tool inventory

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Add Actionable Denials as an experimental extension](https://github.com/modelcontextprotocol/ext-auth/pull/43)

`modelcontextprotocol/ext-auth` · **open** · updated · 分数 56 · 上游时间 2026-12-06T14:08:43Z

入选依据：T1 watchlist; protocol: protocol; proposal: sep-, proposal, specification; draft PR。

> 上游摘录（未审读）：Brings Actionable Denials to 'specification/experimental/actionable-denials.mdx', as an Experimental extension under \[SEP-3392\](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3392). Its optional task interaction, Out-of-Band Approval, is in 'specification/experimental/out-of-band-approval.mdx'. The proposals are \[SEP-2643\](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2643) and

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(client): percent-encode client\_secret\_basic credentials like the Python SDK](https://github.com/modelcontextprotocol/typescript-sdk/pull/3039)

`modelcontextprotocol/typescript-sdk` · **open** · updated · 分数 56 · 上游时间 2026-12-06T07:41:20Z

入选依据：T1 watchlist; security: token。

> 上游摘录（未审读）：## Summary 'applyBasicAuth' base64-encoded the client id and secret as they were. RFC 6749 §2.3.1 requires each half to be encoded before they are joined with ':', and a token endpoint splits the decoded value on the first ':' and decodes both halves. The encoder is the RFC 3986 percent-encoding the Python SDK uses ('quote(value, safe="")'), so '~' stays raw while spaces, '+', '%', and a ':' inside a client identifie

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Serialize 'MCP::Annotations' given to content classes](https://github.com/modelcontextprotocol/ruby-sdk/pull/769)

`modelcontextprotocol/ruby-sdk` · **merged** · new · 分数 54 · 上游时间 2026-12-06T11:12:10Z

入选依据：T3 watchlist; protocol: sse; proposal: specification; merged implementation; verify release separately。

> 上游摘录（未审读）：## Motivation and Context The MCP specification defines an optional 'annotations' field of type 'Annotations' on 'TextContent', 'ImageContent', 'AudioContent', and 'EmbeddedResource'. 'MCP::Resource' and 'MCP::ResourceTemplate' serialize an 'MCP::Annotations' instance with 'annotations&.to\_h' (#403), but the four content classes put the given object into the hash as is. So passing an 'MCP::Annotations' instance, as t

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [fix(events): surface HTTP disconnects in push subscriptions](https://github.com/PrefectHQ/fastmcp/pull/7039)

`PrefectHQ/fastmcp` · **closed** · updated · 分数 50 · 上游时间 2026-12-07T02:10:35Z

入选依据：T1 watchlist; protocol: cancel。

> 上游摘录（未审读）：Closes #7033 ## I meant to leave this PR as a draft. I forgot about the issue assignment requirement and clicked Ready for review by mistake. So now it's closed. :( ## Description When an HTTP connection fails during a push subscription, the MCP session can cancel the request before it reports the failure. The subscription loop then ends normally, even though the connection has failed. Push subscriptions now use the

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

## 发布与安全公告

显示 3 / 3 条；全部数据见当日 JSON。

### [v1.8.22](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.22)

`modelcontextprotocol/registry` · **published** · new · 分数 101 · 上游时间 2026-12-06T11:45:34Z

入选依据：T1 watchlist; security: token; protocol: protocol; release。

> 上游摘录（未审读）：## What's Changed \* Promote registry v1.8.21 to production by @rdimitrov in https://github.com/modelcontextprotocol/registry/pull/1934 \* Unify submission validation and versioned route registration by @rdimitrov in https://github.com/modelcontextprotocol/registry/pull/1935 \* perf(auth/github-oidc): cache GitHub's JWKS between token exchanges by @JosephDoUrden in https://github.com/modelcontextprotocol/registry/pull/1

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v1.8.23](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.23)

`modelcontextprotocol/registry` · **published** · new · 分数 75 · 上游时间 2026-12-06T14:37:09Z

入选依据：T1 watchlist; protocol: protocol; release。

> 上游摘录（未审读）：## What's Changed \* Promote registry v1.8.22 to production by @rdimitrov in https://github.com/modelcontextprotocol/registry/pull/1952 \* Flag active listings with unavailable PyPI release files by @rdimitrov in https://github.com/modelcontextprotocol/registry/pull/1953 \* Require a package, remote endpoint, or website on registry submissions by @rdimitrov in https://github.com/modelcontextprotocol/registry/pull/1954 \*

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Authentication weakness could allow unauthorized publishing](https://github.com/modelcontextprotocol/registry/security/advisories/GHSA-gffq-g4jm-4rph)

`modelcontextprotocol/registry` · **published** · new · 分数 55 · 上游时间 2026-12-06T12:06:26Z

入选依据：T1 watchlist; advisory。

> 上游摘录（未审读）：An authentication weakness in the MCP Registry could, under certain conditions, allow a third party to publish under a name they do not control. ### Details The registry did not fully validate credentials before granting publishing rights. Further details are withheld. ### Proof of concept Reproduced in a local test environment. Steps are withheld to protect deployments that have not upgraded, and no additional infor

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
