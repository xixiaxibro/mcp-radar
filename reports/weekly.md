# MCP Radar · 滚动七日选题

观测日期：2026-11-30 至 2026-12-06（UTC）。仅汇总已经采集的日报，不补造缺失日期。

去重条目 2214；日报记录的失败端点 106 个。分数表示阅读优先级，不表示技术正确性。

| 优先级 | 来源 | 状态 | 条目 |
|---:|---|---|---|
| 129 | modelcontextprotocol/inspector | published | [1.0.8](https://github.com/modelcontextprotocol/inspector/releases/tag/1.0.8) |
| 102 | getsentry/toolkit | merged | [fix(cli): persist issuing OAuth client ID for token refresh](https://github.com/getsentry/toolkit/pull/2665) |
| 102 | modelcontextprotocol/rust-sdk | merged | [fix(auth): accept AS-granted scopes beyond the ID-JAG in EMA flow](https://github.com/modelcontextprotocol/rust-sdk/pull/1481) |
| 101 | PrefectHQ/fastmcp | published | [Auth providers drop required\_scopes when a custom token\_verifier is passed](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-cvvj-vqcj-pr6v) |
| 94 | PrefectHQ/fastmcp | closed | [fix: give app callbacks stable public tool names](https://github.com/PrefectHQ/fastmcp/pull/6334) |
| 94 | modelcontextprotocol/inspector | merged | [fix(sandbox): relay host messages only to the proxy's own origin (GHSA-v2hc-926m-x3hr)](https://github.com/modelcontextprotocol/inspector/pull/3119) |
| 94 | modelcontextprotocol/modelcontextprotocol | closed | [(implementation): SEP-2577 - Deprecate Roots, Sampling, and Logging](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/2885) |
| 94 | modelcontextprotocol/registry | merged | [Validate generic OIDC extra claim types before matching](https://github.com/modelcontextprotocol/registry/pull/1930) |
| 92 | modelcontextprotocol/ext-auth | merged | [WIP: Workload Identity Federation as an experimental extension](https://github.com/modelcontextprotocol/ext-auth/pull/40) |
| 92 | modelcontextprotocol/modelcontextprotocol | closed | [(implementation): SEP-837 - Update authorization spec to clarify client type requirements](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/2869) |
| 92 | modelcontextprotocol/modelcontextprotocol | closed | [(implementation): SEP-2350 - Clarify client-side scope accumulation in step-up authorization](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/2878) |
| 92 | modelcontextprotocol/modelcontextprotocol | open | [docs: add Gravitee Access Management to the Enterprise-Managed Authorization implementation table](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/3583) |
| 92 | modelcontextprotocol/modelcontextprotocol | open | [Elicitation 'accept' & app-only tools don't distinguish human from client confirmation](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/3589) |
| 92 | modelcontextprotocol/modelcontextprotocol | open | [CIMD lacks the SEP-837 'application\_type' rule; loopback clients default to web](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/3590) |
| 92 | modelcontextprotocol/modelcontextprotocol | open | [Authorization spec lacks token revocation (RFC 7009) guidance; grants outlive disconnecting or removing a server](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/3591) |
| 92 | modelcontextprotocol/modelcontextprotocol | open | [sep(SEP-3543): make the MCP project a CVE Numbering Authority](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3543) |
| 92 | modelcontextprotocol/registry | open | [Add optional security-scan receipt \_meta extension (v1) — resolves #1273](https://github.com/modelcontextprotocol/registry/pull/1404) |
| 92 | modelcontextprotocol/rust-sdk | merged | [docs(ci): use versioned MCP spec links](https://github.com/modelcontextprotocol/rust-sdk/pull/1529) |
| 92 | modelcontextprotocol/typescript-sdk | closed | [feat: implement SEP-985 OAuth 2.0 Protected Resource Metadata fallback](https://github.com/modelcontextprotocol/typescript-sdk/pull/1045) |
| 90 | modelcontextprotocol/rust-sdk | merged | [chore(conformance): run the enterprise-managed-authorization client scenario](https://github.com/modelcontextprotocol/rust-sdk/pull/1565) |
| 89 | getsentry/toolkit | published | [cli@4.0.0](https://github.com/getsentry/toolkit/releases/tag/cli%404.0.0) |
| 89 | modelcontextprotocol/servers | published | [Incomplete fix for GHSA-3rxj-6jhw-qfv7: robots.txt path normalisation in mcp-server-fetch still misses backslash and path-parameter spellings](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-g7v6-hfx3-8rv6) |
| 89 | modelcontextprotocol/servers | published | [mcp-server-git: a filter defined in an include file that a git command creates is run by that command's own child processes (git\_commit autostash, git\_merge with pull.twohead=resolve)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-vv37-2wgg-9rq6) |
| 89 | sparfenyuk/mcp-proxy | published | [v0.15.1](https://github.com/sparfenyuk/mcp-proxy/releases/tag/v0.15.1) |
| 89 | stacklok/toolhive | published | [Cedar list filtering skipped for results delivered on the SSE event stream](https://github.com/stacklok/toolhive/security/advisories/GHSA-frcx-r7g4-25m6) |
| 89 | stacklok/toolhive | published | [Integer arguments from vMCP code mode bypass Cedar decimal forbid rules](https://github.com/stacklok/toolhive/security/advisories/GHSA-ph3p-52h9-v9vc) |
| 89 | stacklok/toolhive | published | [Case-variant argument names in vMCP code mode bypass Cedar forbid rules](https://github.com/stacklok/toolhive/security/advisories/GHSA-rc59-8pgw-8cg5) |
| 88 | cloudflare/agents | merged | [Think checks for legacy tables without a sqlite\_master scan](https://github.com/cloudflare/agents/pull/3034) |
| 88 | cloudflare/agents | merged | [Agent: one migration of a previous release's storage, run once inside one transaction](https://github.com/cloudflare/agents/pull/3867) |
| 86 | PrefectHQ/fastmcp | merged | [Forward security= from @mcp\_resource to resource templates](https://github.com/PrefectHQ/fastmcp/pull/6749) |
| 86 | PrefectHQ/fastmcp | merged | [floor: record triage stage outcomes from Prefect](https://github.com/PrefectHQ/fastmcp/pull/6770) |
| 86 | PrefectHQ/fastmcp | merged | [\[3.x\] Backport generate-cli quoting, provider required\_scopes, and OAuth issuer binding](https://github.com/PrefectHQ/fastmcp/pull/6949) |
| 86 | Tencent/AI-Infra-Guard | merged | [feat(agent-scan): add sandboxed --repo source tools and Stage 1 profiling (#811)](https://github.com/Tencent/AI-Infra-Guard/pull/812) |
| 86 | cloudflare/agents | merged | [fix(mcp): check MCP client URLs with the web tools' URL policy on every request](https://github.com/cloudflare/agents/pull/3110) |
| 86 | cloudflare/agents | merged | [fix(agents): x402 client spend controls and UTF-8 payment tokens](https://github.com/cloudflare/agents/pull/3538) |
| 86 | cloudflare/agents | merged | [docs: what a Think trace shows beside the GenAI spans](https://github.com/cloudflare/agents/pull/3921) |
| 86 | github/github-mcp-server | merged | [feat(auth): add GitHub App server-to-server authentication for stdio](https://github.com/github/github-mcp-server/pull/2797) |
| 86 | modelcontextprotocol/inspector | merged | [fix(fetchGuard): block IPv4-embedding IPv6 forms, incl. NAT64](https://github.com/modelcontextprotocol/inspector/pull/3050) |
| 86 | modelcontextprotocol/inspector | merged | [fix(proxy-security): block IPv4-embedding IPv6 forms, incl. NAT64](https://github.com/modelcontextprotocol/inspector/pull/3051) |
| 86 | modelcontextprotocol/inspector | merged | [EMA leg 3: private\_key\_jwt client authentication at the resource AS (#2989)](https://github.com/modelcontextprotocol/inspector/pull/3092) |

写作前检查：规范版本 → PR 与测试 → 发布版本 → 最小复现 → 结论边界。
