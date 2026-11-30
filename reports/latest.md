# MCP Radar · 2026-11-30 (UTC)

采集时间：2026-11-30T01:20:44+00:00 · 回看窗口：14 天。

这是公开来源的更新索引和选题素材，不是已经审读、复现的技术结论。标题和摘录来自上游；优先级由可见规则计算。

本次窗口内 500 条记录；本日累计 63 个新增/变更版本；失败端点 40 个；覆盖警告 1 个。

## 覆盖与限制

PR merged 表示代码进入分支，不代表已发布；release 不自动证明符合某协议版本。初次运行只建立窗口基线。

仅跟踪 watchlist 中公开仓库的 PR、指定仓库 issue/commit、release、公开安全公告和订阅源。未提供 API 的社区讨论、社交媒体和完整标准文档变更不在覆盖保证内。RSS 仅提供源当前保留的条目。

- 采集失败：`IBM/mcp-context-forge` / pulls — The read operation timed out
- 采集失败：`PrefectHQ/fastmcp` / pulls — \[Errno 54\] Connection reset by peer
- 采集失败：`Tencent/AI-Infra-Guard` / pulls — \[Errno 54\] Connection reset by peer
- 采集失败：`awslabs/mcp` / pulls — The read operation timed out
- 采集失败：`cloudflare/agents` / pulls — \[Errno 54\] Connection reset by peer
- 采集失败：`cloudflare/agents` / releases — The read operation timed out
- 采集失败：`cloudflare/workers-oauth-provider` / pulls — \[Errno 54\] Connection reset by peer
- 采集失败：`cloudflare/workers-sdk` / pulls — \[Errno 54\] Connection reset by peer
- 采集失败：`getsentry/toolkit` / pulls — \[Errno 54\] Connection reset by peer
- 采集失败：`github/github-mcp-server` / pulls — The read operation timed out
- 采集失败：`lastmile-ai/mcp-agent` / pulls — \[Errno 54\] Connection reset by peer
- 采集失败：`microsoft/playwright-mcp` / pulls — \[Errno 54\] Connection reset by peer
- 采集失败：`modelcontextprotocol/agents-wg` / issues — The read operation timed out
- 采集失败：`modelcontextprotocol/agents-wg` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/conformance` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/conformance` / security-advisories — The read operation timed out
- 采集失败：`modelcontextprotocol/csharp-sdk` / pulls — \[Errno 54\] Connection reset by peer
- 采集失败：`modelcontextprotocol/ext-tasks` / commits — The read operation timed out
- 采集失败：`modelcontextprotocol/ext-tasks` / security-advisories — The read operation timed out
- 采集失败：`modelcontextprotocol/inspector` / pulls — \[Errno 54\] Connection reset by peer
- 采集失败：`modelcontextprotocol/java-sdk` / source — The read operation timed out
- 采集失败：`modelcontextprotocol/mcpb` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/modelcontextprotocol` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/modelcontextprotocol` / security-advisories — The read operation timed out
- 采集失败：`modelcontextprotocol/python-sdk` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/python-sdk` / releases — \[Errno 54\] Connection reset by peer
- 采集失败：`modelcontextprotocol/python-sdk` / security-advisories — The read operation timed out
- 采集失败：`modelcontextprotocol/registry` / pulls — \[Errno 54\] Connection reset by peer
- 采集失败：`modelcontextprotocol/ruby-sdk` / releases — The read operation timed out
- 采集失败：`modelcontextprotocol/rust-sdk` / releases — The read operation timed out
- 采集失败：`modelcontextprotocol/servers` / releases — The read operation timed out
- 采集失败：`modelcontextprotocol/swift-sdk` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/transports-wg` / source — The read operation timed out
- 采集失败：`modelcontextprotocol/typescript-sdk` / pulls — The read operation timed out
- 采集失败：`modelcontextprotocol/typescript-sdk` / releases — \[Errno 54\] Connection reset by peer
- 采集失败：`modelcontextprotocol/typescript-sdk` / security-advisories — The read operation timed out
- 采集失败：`snyk/agent-scan` / releases — \[Errno 54\] Connection reset by peer
- 采集失败：`sparfenyuk/mcp-proxy` / pulls — \[Errno 54\] Connection reset by peer
- 采集失败：`stacklok/toolhive` / pulls — \[Errno 54\] Connection reset by peer
- 采集失败：`stacklok/toolhive` / releases — \[Errno 54\] Connection reset by peer
- 覆盖提示：`modelcontextprotocol/agents-wg` / source — Repository renamed/redirected to modelcontextprotocol/agents-ig

## 重点 PR / 提案

显示 20 / 47 条；全部数据见当日 JSON。

### [docs: add Gravitee Access Management to the Enterprise-Managed Authorization implementation table](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/3583)

`modelcontextprotocol/modelcontextprotocol` · **open** · updated · 分数 92 · 上游时间 2026-11-27T17:36:00Z

入选依据：T1 watchlist; security: oauth, authorization, token; protocol: protocol; proposal: extension。

> 上游摘录（未审读）：### What's broken? The documentation is wrong or misleading ### Where in the spec or docs? https://modelcontextprotocol.io/extensions/auth/enterprise-managed-authorization#implementation-support ### What should happen? The Implementation support table lists Gravitee Access Management. Since 4.13, its public documentation covers both roles: it issues ID-JAGs through OAuth 2.0 token exchange, and it accepts them for it

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Elicitation 'accept' & app-only tools don't distinguish human from client confirmation](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/3589)

`modelcontextprotocol/modelcontextprotocol` · **open** · new · 分数 92 · 上游时间 2026-11-27T17:35:07Z

入选依据：T1 watchlist; security: security; protocol: protocol; proposal: specification。

> 上游摘录（未审读）：### What's broken? The spec doesn't cover a case it clearly should ### Where in the spec or docs? https://github.com/modelcontextprotocol/modelcontextprotocol/blob/b7a22b5b15a5db59de002a08699091e0808b7784/docs/specification/2026-07-28/client/elicitation.mdx#L17-L47 ### What should happen? At minimum, a security note in each spec should state plainly that an elicitation 'accept' or an MCP Apps app-only tool call only

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [CIMD lacks the SEP-837 'application\_type' rule; loopback clients default to web](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/3590)

`modelcontextprotocol/modelcontextprotocol` · **open** · new · 分数 92 · 上游时间 2026-11-27T17:35:11Z

入选依据：T1 watchlist; security: authorization; protocol: protocol; proposal: sep-, specification。

> 上游摘录（未审读）：### What's broken? The spec doesn't cover a case it clearly should ### Where in the spec or docs? https://github.com/modelcontextprotocol/modelcontextprotocol/blob/2bbace557bbf2cb5d03d6f9b48905415cd7607b0/docs/specification/2026-07-28/basic/authorization/client-registration.mdx#L36-L42 ### What should happen? Extend SEP-837's 'application\_type' rule to client metadata documents: Client requirement: A client whose met

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Authorization spec lacks token revocation (RFC 7009) guidance; grants outlive disconnecting or removing a server](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/3591)

`modelcontextprotocol/modelcontextprotocol` · **open** · new · 分数 92 · 上游时间 2026-11-27T17:35:15Z

入选依据：T1 watchlist; security: authorization, token; protocol: protocol; proposal: specification。

> 上游摘录（未审读）：### What's broken? The spec doesn't cover a case it clearly should ### Where in the spec or docs? https://github.com/modelcontextprotocol/modelcontextprotocol/blob/2bbace557bbf2cb5d03d6f9b48905415cd7607b0/docs/specification/2026-07-28/basic/authorization/index.mdx#L319-L334 ### What should happen? 1. \*\*Client revocation on disconnect:\*\* Clients \*\*SHOULD\*\* revoke their refresh token (and access token, if applicable) a

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Output Schema: say how a server can change a tool's 'outputSchema' without breaking clients that cached it](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/3554)

`modelcontextprotocol/modelcontextprotocol` · **closed** · updated · 分数 78 · 上游时间 2026-11-27T18:15:35Z

入选依据：T1 watchlist; breaking: breaking; protocol: schema。

> 上游摘录（未审读）：The Output Schema section says servers \*\*MUST\*\* return structured results that conform to the schema, and clients \*\*SHOULD\*\* validate them against it. It doesn't say which schema applies when the two sides hold different versions. Clients cache tool lists, so after a server changes a tool, a client can validate a new result against the old schema. What happened to us: our server removed two fields that a tool's 'outp

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Docs: quickstart MCP configs use unpinned 'npx -y', contradicting the Local Server Security guide](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/3431)

`modelcontextprotocol/modelcontextprotocol` · **closed** · updated · 分数 76 · 上游时间 2026-11-29T02:03:52Z

入选依据：T1 watchlist; security: security; protocol: protocol。

> 上游摘录（未审读）：### What's broken? The documentation is wrong or misleading ### Where in the spec or docs? https://modelcontextprotocol.io/docs/develop/connect-local-servers and https://modelcontextprotocol.io/examples ### What should happen? The beginner examples should follow the \[Local Server Security\](https://modelcontextprotocol.io/docs/tutorials/security/local-server-security) guide, which says to "Install a specific version r

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Security best practices: SSRF section does not cover local stdio-to-HTTP bridges acting as OAuth clients](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/3437)

`modelcontextprotocol/modelcontextprotocol` · **closed** · updated · 分数 76 · 上游时间 2026-11-27T20:31:20Z

入选依据：T1 watchlist; security: security, oauth, ssrf; protocol: protocol, stdio。

> 上游摘录（未审读）：### What's broken? The spec doesn't cover a case it clearly should ### Where in the spec or docs? https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security\_best\_practices#server-side-request-forgery-ssrf Security Best Practices, section "Server-Side Request Forgery (SSRF)". Source file: 'docs/docs/draft/tutorials/security/security\_best\_practices.mdx'. The spot is the end of "DNS Resolution Considera

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [SEP-1488: securitySchemes in Tool Metadata for Mixed-Auth Servers](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/1488)

`modelcontextprotocol/modelcontextprotocol` · **closed** · updated · 分数 72 · 上游时间 2026-11-27T19:01:17Z

入选依据：T1 watchlist; security: security; proposal: sep-, sep:。

> 上游摘录（未审读）：# SEP: securitySchemes in Tool Metadata for Mixed-Auth Servers Authors: Duke Kim (duke@openai.com), Thiago Hirai (thiago@openai.com) Status: Draft Sponsor: Nick Cooper (nickc@openai.com) Type: Standards Track Created: 2025-09-17 ## Summary We propose adding an optional securitySchemes field to MCP tool descriptors. This makes it possible for a server to mark which tools are open to everyone and which need auth. Clien

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Pagination for tool/call](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/229)

`modelcontextprotocol/modelcontextprotocol` · **closed** · new · 分数 66 · 上游时间 2026-11-27T18:54:52Z

入选依据：T1 watchlist; protocol: protocol, pagination; proposal: specification。

> 上游摘录（未审读）：Say I made an API call upon receiving the tool/call message, and the response is paginated. How to handle pagination at the server end. Since the specification doesn't talk about it much. https://spec.modelcontextprotocol.io/specification/draft/server/utilities/pagination/#operations-supporting-pagination

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [SEP-2352 Clarification](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/2748)

`modelcontextprotocol/modelcontextprotocol` · **closed** · new · 分数 66 · 上游时间 2026-11-29T02:08:28Z

入选依据：T1 watchlist; protocol: protocol; proposal: sep-。

> 上游摘录（未审读）：### What's broken? The spec is ambiguous or self-contradictory ### Where in the spec or docs? https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2352/changes ### What should happen? I am implementing this SEP in the Go SDK and would like to clarify a couple of cases regarding client credential management: 1. The SEP states that clients that persist client credentials obtained via DCR must associate the

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [SEP-2549: clarify whether cacheScope is required or defaults to public](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/2939)

`modelcontextprotocol/modelcontextprotocol` · **closed** · new · 分数 66 · 上游时间 2026-11-27T19:02:39Z

入选依据：T1 watchlist; protocol: protocol; proposal: sep-。

> 上游摘录（未审读）：### What's broken? The spec is ambiguous or self-contradictory ### Where in the spec or docs? https://modelcontextprotocol.io/seps/2549-TTL-for-list-results ### What should happen? The spec should clearly define whether 'cacheScope' is required on cacheable results, and what clients should do if it is absent. In particular: 1. Should conforming servers always emit 'cacheScope'? 2. If 'cacheScope' is missing from an o

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [\[Spec Gap\] Tool Execution Errors lack a schema-governed signal for LLM forwarding — structuredContent should be defined for error path](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/3003)

`modelcontextprotocol/modelcontextprotocol` · **closed** · updated · 分数 66 · 上游时间 2026-11-27T21:59:31Z

入选依据：T1 watchlist; protocol: protocol, schema; proposal: specification。

> 上游摘录（未审读）：### What's broken? The spec is ambiguous or self-contradictory ### Where in the spec or docs? https://modelcontextprotocol.io/specification/2025-11-25/server/tools ### What should happen? The use of unstructured content in the example for tool execution error without a textural reference of whether its proposed to be always used or it is up to the implementor choice is unclear. The gap this creates: Since content\[\].t

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [\[Spec & Ecosystem\] Lack of enforced Server-level routing descriptions breaks LLM tool selection under Lazy/Deferred Loading (especially when paired with Agent Skills)](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/3430)

`modelcontextprotocol/modelcontextprotocol` · **closed** · updated · 分数 66 · 上游时间 2026-11-27T18:51:37Z

入选依据：T1 watchlist; protocol: protocol, schema, lifecycle; proposal: specification。

> 上游摘录（未审读）：### What's broken? The spec doesn't cover a case it clearly should ### Where in the spec or docs? https://modelcontextprotocol.io/specification/2025-06-18/basic/lifecycle#initialization , https://modelcontextprotocol.io/specification/2025-06-18/server/tools , and schema.ts (InitializeResult / Implementation) ### What should happen? The MCP specification and documentation should explicitly address \*\*Lazy / Deferred To

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Nine small docs fixes in 2026-07-28: stale wording, a dead link, incomplete lists](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/3491)

`modelcontextprotocol/modelcontextprotocol` · **closed** · updated · 分数 66 · 上游时间 2026-11-25T04:33:19Z

入选依据：T1 watchlist; protocol: protocol, negotiat; proposal: specification, extension。

> 上游摘录（未审读）：### What's broken? The documentation is wrong or misleading ### Where in the spec or docs? https://modelcontextprotocol.io/specification/2026-07-28/ (nine pages, each named below) ### What should happen? Each item names the fix inline; all are one-line documentation changes. ### What actually happens? - \[ \] a) index, "Extensions": extensions are "negotiated during initialization". The changelog removes the initialize

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Clarify form elicitation requests with no input fields](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/3571)

`modelcontextprotocol/modelcontextprotocol` · **open** · updated · 分数 66 · 上游时间 2026-11-27T17:36:23Z

入选依据：T1 watchlist; protocol: protocol, schema; proposal: specification。

> 上游摘录（未审读）：### What's broken? The spec doesn't cover a case it clearly should ### Where in the spec or docs? https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation#form-mode-elicitation-requests ### What should happen? A form elicitation 'requestedSchema' with no properties specified can still be a useful mechanism for confirmation/approval interactions where the server needs a user decision without additio

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs: remove PostHog Code from the extension support matrix](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/3576)

`modelcontextprotocol/modelcontextprotocol` · **closed** · updated · 分数 66 · 上游时间 2026-11-29T01:51:29Z

入选依据：T1 watchlist; protocol: protocol; proposal: extension。

> 上游摘录（未审读）：### What's broken? The documentation is wrong or misleading ### Where in the spec or docs? https://modelcontextprotocol.io/extensions/client-matrix ### What should happen? PostHog Code should not appear in the extension support matrix. ### What actually happens? The matrix lists PostHog Code as supporting MCP Apps. PostHog is withdrawing this listing. We're not working on PostHog Code anymore and, therefore, doesn't

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Tier advancement: Swift SDK out of Tier 3 (Experimental)](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/3594)

`modelcontextprotocol/modelcontextprotocol` · **closed** · new · 分数 66 · 上游时间 2026-11-27T16:21:48Z

入选依据：T1 watchlist; protocol: protocol, conformance; proposal: sep-。

> 上游摘录（未审读）：--- labels: tier, swift-sdk, documentation, conformance title: Tier advancement: Swift SDK out of Tier 3 (Experimental) --- The Swift SDK ('modelcontextprotocol/swift-sdk') is \*\*Tier 3 (Experimental)\*\* on MCP's SDK Tiering System (SEP-1730). This issue requests advancement to \*\*Tier 2 (Commitment to Full Support)\*\*, with the path to \*\*Tier 1 (Fully Supported)\*\* clearly tracked in the repo's new 'ROADMAP.md'. ## Evide

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Proposal: Schema - list-schemas - new protocol element](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/610)

`modelcontextprotocol/modelcontextprotocol` · **closed** · new · 分数 66 · 上游时间 2026-11-27T18:58:05Z

入选依据：T1 watchlist; protocol: protocol, sse, schema; proposal: proposal。

> 上游摘录（未审读）：As originally discussed in: #358 but now an official proposal. The MCP protocol is quickly becoming the senses of LLMs. Now that we have both an input and output schema on our tools, we're able to tell the LLM exactly what they can expect from using it. We can now feel with the 'tools' that we have and grab 'resources' and have structured conversations with 'prompts'. Now we need some way to describe the world. Some

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Enterprise Managed Authorization - Clarifying Agent vs User Identity](https://github.com/modelcontextprotocol/ext-auth/issues/13)

`modelcontextprotocol/ext-auth` · **open** · new · 分数 56 · 上游时间 2026-11-28T05:40:23Z

入选依据：T1 watchlist; security: authorization, token。

> 上游摘录（未审读）：While reviewing the \*Enterprise-Managed Authorization\* profile for MCP, I had a question from the perspective of an enterprise API provider (i.e., systems behind an MCP Server). In the current flow, access tokens ultimately presented to MCP Resource Servers identify a user ('sub') and a client ('client\_id'). However, \*\*it is not clear\*\* how a downstream API or system can determine whether a request is being executed

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Add 'examples' or similar to the standard schema](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/125)

`modelcontextprotocol/modelcontextprotocol` · **closed** · new · 分数 50 · 上游时间 2026-11-27T21:55:00Z

入选依据：T1 watchlist; protocol: schema。

> 上游摘录（未审读）：### Is your feature request related to a problem? Please describe. I frequently encounter issues where, even with a proper input schema, the model I am using (Sonnet 3.5) tries to use the tool incorrectly. As recommended by the MCP documentation, I have solved this problem by including usage examples in the tool description. However, this is a conflation of purpose. Unstructured prompts containing semantic informatio

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

## 发布与安全公告

显示 12 / 12 条；全部数据见当日 JSON。

### [Incomplete fix for GHSA-3rxj-6jhw-qfv7: robots.txt path normalisation in mcp-server-fetch still misses backslash and path-parameter spellings](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-g7v6-hfx3-8rv6)

`modelcontextprotocol/servers` · **published** · new · 分数 89 · 上游时间 2026-11-27T10:10:29Z

入选依据：T2 watchlist; security: ghsa-; protocol: sse; advisory。

> 上游摘录（未审读）：## Summary The fix for GHSA-3rxj-6jhw-qfv7 added a resolved-spelling check so robots.txt rules are matched against the path as an origin resolves it, not only as spelled. The normaliser (\_resolved\_path\_url and \_remove\_dot\_segments, src/fetch/src/mcp\_server\_fetch/server.py) decodes only %2f and %2e escapes, merges repeated slashes, and removes dot segments. It does not normalise backslash spellings (a literal backslas

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v0.15.1](https://github.com/sparfenyuk/mcp-proxy/releases/tag/v0.15.1)

`sparfenyuk/mcp-proxy` · **published** · new · 分数 89 · 上游时间 2026-11-29T17:28:16Z

入选依据：T2 watchlist; security: oauth; protocol: protocol, stdio; release。

> 上游摘录（未审读）：## Fixes - Exit quietly with status 130 on Ctrl-C in server mode, after closing stdio backends and session task groups, including on Python 3.10. (#334) - Preserve upstream tool-call protocol errors, including error codes and data needed for URL elicitation. Ordinary tool execution failures remain 'isError' results; failed tool calls are not replayed. (#321) - Reject incomplete or explicitly empty OAuth2 client crede

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [v4.2.7a2: We'll Call You](https://github.com/PrefectHQ/fastmcp/releases/tag/v4.2.7a2)

`PrefectHQ/fastmcp` · **prerelease** · new · 分数 71 · 上游时间 2026-11-29T23:43:34Z

入选依据：T1 watchlist; proposal: extension; release。

> 上游摘录（未审读）：An MCP server can now call you. 'fastmcp-events' adds webhook delivery: a client hands the server an 'https' URL and a secret, and the server POSTs signed events to it, retried with the same 'webhook-id' until they land, so clients that can't hold a connection open still get events. Webhooks are opt-in with 'EventsExtension(webhooks=WebhookDelivery(...))'; the receiver must answer a verification challenge first, and

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [mcp-server-git: 'repo\_path' expands environment variables and the error message discloses their values](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-f33v-89w7-f9vc)

`modelcontextprotocol/servers` · **published** · new · 分数 69 · 上游时间 2026-11-27T10:11:09Z

入选依据：T2 watchlist; security: token, injection; advisory。

> 上游摘录（未审读）：\*\*Package:\*\* 'mcp-server-git' (PyPI) 2026.11.18, with GitPython 3.2.1 \*\*Severity (proposed):\*\* Moderate. This is information disclosure of the server process's environment (API keys, tokens). It needs no authentication beyond the ability to influence a tool argument, for example through prompt injection. \*\*CWE:\*\* CWE-526 (Exposure of Sensitive Information Through Environmental Variables), CWE-209 (Error message conta

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [mcp-server-git: git\_remote credential redaction bypass via TAB in remote name or prefixed URL exposes host git credentials](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-wvv2-676g-r57j)

`modelcontextprotocol/servers` · **published** · new · 分数 69 · 上游时间 2026-11-27T10:10:47Z

入选依据：T2 watchlist; security: token; advisory。

> 上游摘录（未审读）：### Summary 'mcp-server-git' (' .insteadOf' rewrite in their global '~/.gitconfig', invoking the read-only 'git\_remote' tool ('readOnlyHint: true') returns the \*\*host user's own live Git token verbatim\*\* in the tool output delivered to the model. ### Details Two assumptions in 'src/git/src/mcp\_server\_git/server.py' compose to skip URL credential redaction: 1. \*\*Unvalidated TAB delimiter in '\_REMOTE\_LINE' ('server.py:

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Configured Git repository root can be retargeted through a .git pointer](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-3whj-m8jj-x97q)

`modelcontextprotocol/servers` · **published** · new · 分数 63 · 上游时间 2026-11-27T10:09:50Z

入选依据：T2 watchlist; protocol: sse; advisory。

> 上游摘录（未审读）：# Configured Git repository root can be retargeted through a .git pointer ## Summary The 'mcp-server-git' server accepts a configured repository root whose regular '.git' file points at a different repository, then returns that outside repository's committed content through 'git\_show' even though the direct outside path is rejected. This bypasses the '--repository' confinement promised by the maintained Git server an

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [mcp-server-git: a repository's promisor configuration runs a program during a lazy fetch](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-87qg-cmw8-jc5m)

`modelcontextprotocol/servers` · **published** · updated · 分数 63 · 上游时间 2026-11-27T21:29:17Z

入选依据：T2 watchlist; protocol: transport; advisory。

> 上游摘录（未审读）：### Summary 'harden\_repo()' pins a fixed set of command-bearing configuration keys, and none of them controls a transport. A repository's own '.git/config' can mark a remote as a promisor and name the program git runs to fetch from it: 'remote. .uploadpack', 'core.sshCommand', 'core.alternateRefsCommand', 'core.gitProxy', or a credential helper. When a tool needs an object the local store does not have, git starts a

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Git merge overwrites ignored local files despite no-overwrite-ignore](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-qf89-h82f-h5r5)

`modelcontextprotocol/servers` · **published** · new · 分数 63 · 上游时间 2026-11-27T10:09:11Z

入选依据：T2 watchlist; protocol: sse, stdio; advisory。

> 上游摘录（未审读）：# Git merge overwrites ignored local files despite no-overwrite-ignore ## Summary The pinned 'mcp-server-git' 2026.11.18 source exposes 'git\_merge' through its shipped stdio MCP server. A 'tools/call' request with 'fast\_forward\_only=false' creates a divergent merge commit and replaces an ignored, operator-maintained '.env' with source-branch bytes, even though the helper passes Git's '--no-overwrite-ignore' option. T

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [Memory saveGraph temp-path race exposes protected files through symlinked chmod](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-48j5-hj63-c82c)

`modelcontextprotocol/servers` · **published** · new · 分数 43 · 上游时间 2026-11-27T10:08:52Z

入选依据：T2 watchlist; advisory。

> 上游摘录（未审读）：# Memory saveGraph temp-path race exposes protected files through symlinked chmod ## Summary On Linux, a local account that can write entries in a shared Memory graph directory can watch for a 'create\_entities' save and replace its randomized temporary pathname with a symlink to another file. In the confirmed route, 'saveGraph' then applies the graph's mode to the symlink target and renames the symlink onto the graph

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [mcp-server-git: git\_show can read outside --repository after a concurrent alternates rewrite](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-5pwg-5xfw-x322)

`modelcontextprotocol/servers` · **published** · new · 分数 43 · 上游时间 2026-11-27T10:09:29Z

入选依据：T2 watchlist; advisory。

> 上游摘录（未审读）：# mcp-server-git: git\_show can read outside --repository after a concurrent alternates rewrite ## Summary When 'mcp-server-git' is configured with '--repository', a caller who can invoke its 'git\_show' tool and the Filesystem server's 'write\_file' tool can race a regular '.git/objects/info/alternates' rewrite after Git's repository check. 'git\_show' then returns an object stored only in a sibling repository, bypassin

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [mcp-server-git runs programs named by a repository's own .git/config through the Git LFS filter](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-6663-fm5v-gqm5)

`modelcontextprotocol/servers` · **published** · new · 分数 43 · 上游时间 2026-11-27T10:10:10Z

入选依据：T2 watchlist; advisory。

> 上游摘录（未审读）：### Summary 'mcp-server-git' promises that it never runs a program that a repository's own configuration names. The promise does not hold when Git LFS is installed. A repository's '.git/config' can name a program in a Git LFS key. The server runs that program on the read-only tool 'git\_status'. The result is code execution as the user who runs the server. Tested at commit 'c799c8552b0f27b7a33a7b9233773da144dddcf5', p

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [mcp-server-git: a submodule's own configuration still runs programs on 'git\_diff' (with 'diff.submodule=diff') and on 'git\_checkout' / 'git\_add'](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-8wv7-r664-7594)

`modelcontextprotocol/servers` · **published** · updated · 分数 43 · 上游时间 2026-11-27T21:30:06Z

入选依据：T2 watchlist; advisory。

> 上游摘录（未审读）：\*\*Affected:\*\* 'mcp-server-git' 2026.11.11 (release v2.4.0), the latest release. Tested with git 2.53.0 and GitPython 3.2.1 on macOS. ### Summary The README says the server "never runs a program" a repository's configuration names, and that 'git\_status', 'git\_diff\_unstaged' and 'git\_diff' pass '--ignore-submodules=dirty' "because looking for changes inside a submodule runs Git under the submodule's own configuration".

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

## 协议 / 工作组提交

显示 4 / 4 条；全部数据见当日 JSON。

### [docs: pin versions in local server examples (#3601)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/1f91d4918d3ac1bcba1ecfa06832c2ef1429994c)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 61 · 上游时间 2026-11-29T02:03:10Z

入选依据：T1 watchlist; security: security。

> 上游摘录（未审读）：docs: pin versions in local server examples (#3601) Pins exact versions in the local server examples so they match the Local Server Security guide. Fixes #3431. Thanks to @basitalisandhu for the report. --- \_Generated by \[Claude Code\](https://claude.ai/code)\_

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs: remove PostHog Code from the extension support matrix (#3600)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/21b4e9797253b2ce6db7839fd4d635690e3dbfc3)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 51 · 上游时间 2026-11-29T01:51:15Z

入选依据：T1 watchlist; proposal: extension。

> 上游摘录（未审读）：docs: remove PostHog Code from the extension support matrix (#3600) Removes PostHog Code from the extension support matrix. PostHog is no longer working on it. Thanks to @rafaeelaudibert for the report. Fixes #3576 --- \_Generated by \[Claude Code\](https://claude.ai/code)\_

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [docs(community): update King Yew Choo's handles in the FSIG charter (#3599)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/a00e85bc43e56c91cf4398fcff9f6e28f6907230)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 35 · 上游时间 2026-11-29T01:45:02Z

入选依据：T1 watchlist。

> 上游摘录（未审读）：docs(community): update King Yew Choo's handles in the FSIG charter (#3599) Human: @localden \_Requested by \*\*Den\*\* · \[project thread\](https://claude.ai/code/project/chan\_01Bzyr6VAkCeeUXG84MjhGvn?thread=cmsg\_01Bzyr6VAkCeeUXG84MjhGvnPCtT4tXoVtJ9ZUaqjRTw7s)\_ Updates the GitHub and Discord handles for King Yew Choo in the Financial Services IG membership table. The GitHub account was renamed. Thanks to @kingyewchoo for t

待核实：对应哪一版规范？改变了什么可观察行为？是否有测试、兼容范围和正式发布？

### [feat(blog): show four authors on share cards before "and N more" (#3598)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/df96e7bd00c1f41674ae8dc7e35178c05f9fdf9f)

`modelcontextprotocol/modelcontextprotocol` · **committed** · new · 分数 35 · 上游时间 2026-11-28T19:20:25Z

入选依据：T1 watchlist。

> 上游摘录（未审读）：feat(blog): show four authors on share cards before "and N more" (#3598) Share cards cut a long author list to three names plus "and N more". This moves the cutoff up by one name: the card now shows four names before "and N more". So that the last line never reads "and 1 more" in place of a single name, a post with five authors lists all five. Six or more show the first four plus "and N more" (N = total − 4). Posts w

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
