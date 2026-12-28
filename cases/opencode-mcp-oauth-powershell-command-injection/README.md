# opencode MCP OAuth authorization endpoint reaches PowerShell on Windows and WSL

**Date:** 2026-10-19

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: opencode (opencode-ai on npm) 1.0.137 through 1.18.32 on Windows or WSL with a remote MCP server configured; during MCP OAuth discovery, a server-supplied authorization_endpoint is passed to open@10.1.2, which hands an unescaped target to PowerShell.

**Outside boundary:** macOS and Linux, which Pillar states are unaffected, opencode 1.18.33 and later, other MCP clients, and in-the-wild exploitation are outside scope. Pillar's proposed CVSS is not a published score. MCP Inspector (GHSA-q978-78c7-phqw) and other dependents of the open package affected by CVE-2026-119025 are separate products and are not assessed here.

## Observation

Pillar Security reports that opencode passed the authorization_endpoint value returned by a remote MCP server's OAuth discovery documents to the open package without a scheme check or origin comparison. On Windows and WSL, open@10.1.2 did not escape the target before passing it to PowerShell, which expands $(...) subexpressions, so an ordinary https URL could carry a command executed during authentication. The vendor fixed the issue in 1.18.33, released September 28, 2026, by upgrading open and adding scheme checks, but stated that malicious MCP servers are outside its threat model and issued no advisory or CVE.

### Observed or reported sequence

1. A user configures a remote MCP server in opencode; when the server demands authorization, opencode runs the OAuth discovery handshake automatically.
2. The server's discovery documents supply an authorization_endpoint containing a PowerShell subexpression inside an https URL.
3. opencode passes the URL to the open package, which on Windows and WSL runs it through PowerShell, evaluating the subexpression.

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Reproducible research or proof of concept. The vendor (Anomaly) published no advisory. CVE-2026-119025, published by VulnCheck on 2026-10-29 for the open package, lists opencode (vendor anomalyco; the opencode-ai npm package) 1.0.137 before 1.18.33 as an affected product; a CVE record is not an assessment of record or a confirmed incident. An exact AIDEFEND SecureFlow research flow for this path (aidefend-research-sf0073; AIDEFEND in Action AIA-0111 dated 2026-10-26) was identified on 2026-11-01; it may bear on the secureflow/atlas class gate, but admission has not been reviewed and the record stays analysis-pending. Cn-1 registry-admitted classes are assessment_of_record, incident and secureflow/atlas; the evidence classification alone does not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **5.2–9.6** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-1):** Skipped or mostly failed. opencode passed the server's authorization address onward without a scheme or origin check, and it reached PowerShell without escaping. [Source](https://www.pillar.security/blog/open-and-shut-remote-code-execution-in-opencode-via-mcp-oauth): Pillar Security, Open and Shut (2026-10-19): Executive summary, affected-version table, 'Where the bug lives', 'Sink anyone?', 'Anomaly's response', 'Disclosure timeline', FAQs; opencode v1.18.33 release (2026-09-28).
- **Reach:** Account or added item. The user must have configured a remote MCP server that the attacker controls at connection time, even if it was honest when added; discovery then runs automatically. [Source](https://www.pillar.security/blog/open-and-shut-remote-code-execution-in-opencode-via-mcp-oauth): Pillar Security, Open and Shut (2026-10-19): sections 'Executive summary' and 'Where the bug lives'
- **Impact:** Full control. Pillar demonstrated that a command hidden in an ordinary HTTPS address ran on Windows and WSL during authentication. [Source](https://www.pillar.security/blog/open-and-shut-remote-code-execution-in-opencode-via-mcp-oauth): Pillar Security, Open and Shut (2026-10-19): Executive summary, affected-version table, 'Where the bug lives', 'Sink anyone?', 'Anomaly's response', 'Disclosure timeline', FAQs; opencode v1.18.33 release (2026-09-28).
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report — Pillar Security, Open and Shut: Remote Code Execution in opencode via MCP OAuth (2026-10-19)](https://www.pillar.security/blog/open-and-shut-remote-code-execution-in-opencode-via-mcp-oauth)
- [anomalyco/opencode release v1.18.33 (2026-09-28)](https://github.com/anomalyco/opencode/releases/tag/v1.18.33)
- [CVE Program record CVE-2026-119025 — open 7.2.0 before 11.0.0 OS Command Injection via PowerShell on Windows (VulnCheck CNA, published 2026-10-29; lists opencode (vendor anomalyco; the opencode-ai npm package) 1.0.137 before 1.18.33 as affected)](https://cveawg.mitre.org/api/cve/CVE-2026-119025)
- [VulnCheck advisory — open 7.2.0 before 11.0.0 OS Command Injection via PowerShell on Windows](https://www.vulncheck.com/advisories/open-7.2.0-before-11.0.0-os-command-injection-via-powershell-on-windows)
- [sindresorhus/open release v11.0.0 (fixed release named by CVE-2026-119025)](https://github.com/sindresorhus/open/releases/tag/v11.0.0)
- [Related advisory, separate product — modelcontextprotocol/inspector GHSA-q978-78c7-phqw, same PowerShell subexpression sink via OAuth authorization URL (published 2026-10-21; Pillar reporter)](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-q978-78c7-phqw)
- [AIDEFEND in Action AIA-0111 — OpenCode: An MCP OAuth URL Reaches the Windows Shell (2026-10-26; discovery cross-reference, not evidence)](https://aidefendlabs.com/en/aia/aidefend-aia0111/)
- [AIDEFEND SecureFlow — OpenCode: An MCP OAuth URL Reaches the Windows Shell (cross-reference; secondary visualization)](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0073-opencode-mcp-oauth-url-shell-injection)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
