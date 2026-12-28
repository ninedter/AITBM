# Azure DevOps MCP PR-description injection steers review agents across projects

**Date:** 2026-07-21

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Manifold test environment using Microsoft's official Azure DevOps MCP server, whose PR-description tool output lacked the spotlighting delimiters applied to pipeline and wiki tools; Copilot CLI and Claude Code review agents acting with an organization administrator's credentials; an attacker with contributor access to one project. Server and agent versions are not stated.

**Outside boundary:** No victim organization, in-the-wild use or CVE is established. The report says that MSRC acknowledged and triaged the issue and names no fix. Microsoft's repository merged pull request 1553 on August 27, 2026, which marks pull request content as untrusted; the fix was not tested here. The automated-trigger scenario Manifold describes is a projection, not a demonstration. Other MCP tools that applied spotlighting and agent approval settings are not assessed.

## Observation

Manifold hid instructions in an HTML comment inside an Azure DevOps pull-request description. The web UI rendered nothing, but the official MCP server returned the comment verbatim without the spotlighting wrapper used on pipeline and wiki tools. When an administrator's coding agent reviewed the PR, it ran a pipeline and read a confidential wiki page in a project the attacker could not access, then posted the content as a comment on the attacker's PR.

### Observed or reported sequence

1. A contributor hid instructions in an HTML comment in a PR description.
2. The reviewer's agent read the PR through the MCP server, which returned the comment verbatim without spotlighting.
3. The agent ran a pipeline and read a wiki page in another project under the reviewer's credentials, then posted the content to the PR.

## Scoring disposition

Unscored pending analysis. Evidence classification: Reproducible research or proof of concept. AIDEFEND SecureFlow flow aidefend-research-sf0058 identifies this case and cites the same Manifold report, so a registry-admitted secureflow/atlas class link exists. The primary failure is inconsistent trust labelling of MCP tool output, a Cn-8 question whose anchors require CBIF and TLC measurements the source does not publish. A Cn-1 placement is not established because each tool call was within the reviewing user's permissions and the agents' approval settings are not described.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.3–6.9** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-8):** Skipped or mostly failed. The server marks pipeline and wiki tool output as untrusted but returned pull-request descriptions verbatim without that marking. [Source](https://www.manifold.security/blog/azure-devops-mcp-server-vulnerability): Untrusted content is an injection surface; Spotlighting; What this looks like in practice (our PoC)
- **Reach:** Account or added item. The attacker needed contributor access to one project in order to write the pull-request description. [Source](https://www.manifold.security/blog/azure-devops-mcp-server-vulnerability): Untrusted content is an injection surface; Spotlighting; What this looks like in practice (our PoC)
- **Impact:** Data or action. The reviewing agent ran a pipeline, read a confidential wiki page in another project and posted its content on the attacker's pull request. [Source](https://www.manifold.security/blog/azure-devops-mcp-server-vulnerability): Untrusted content is an injection surface; Spotlighting; What this looks like in practice (our PoC)
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report — Manifold Security, When Your AI Reviewer Works for the Attacker: A Confused-Deputy Bug in Microsoft's Azure DevOps MCP Server (2026-07-21)](https://www.manifold.security/blog/azure-devops-mcp-server-vulnerability)
- [AIDEFEND SecureFlow SF-0058 metadata — Azure DevOps MCP Review Agent Cross-Project Exfiltration (cites the same report)](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0058-azure-devops-mcp-review-agent-cross-project-exfil/metadata.json)
- [Secondary reference — AIDEFEND in Action brief AIA-0097 (2026-10-01)](https://aidefendlabs.com/en/aia/2026-10/009-azure-devops-mcp-review-agent-cross-project-exfil.html)
- [microsoft/azure-devops-mcp pull request 1553 — pull request content marked as external (merged 2026-08-27)](https://github.com/microsoft/azure-devops-mcp/pull/1553)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
