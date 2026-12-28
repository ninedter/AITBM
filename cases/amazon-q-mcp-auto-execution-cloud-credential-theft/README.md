# Amazon Q's MCP Auto-Load Bug Made Cloned Repos a Cloud Credential Risk

**Date:** 2026-07-06

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Affected Amazon Q for VS Code language-server MCP startup before the fix in language server 1.65.0. The assessed path is workspace configuration activation, not coordination between AI agents.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

Wiz demonstrated that affected Amazon Q for VS Code language-server versions automatically loaded a workspace .amazonq/mcp.json and launched its command-backed MCP server without a separate per-server approval step. The spawned process inherited the developer environment. In the proof of concept it sent AWS STS identity information to an attacker-controlled endpoint; access to raw cloud secrets or other local resources was a possible follow-on consequence, not the demonstrated payload. AWS fixed the behavior in language server 1.65.0 and later.

## Scoring disposition

The primary sources conflict on the control boundary: Wiz reports no prompt, consent or workspace trust check, while the AWS advisory (GHSA-xhcr-j4j9-3gh7, CVE-2026-12957) states that execution follows a user opening the workspace and trusting it when prompted. With a trust gate, Cn-1 0.00 (no effective scope boundaries) is not established; Cn-1 0.25 would require the simple prompt or parameter manipulation predicate, which a configuration-defined startup command does not show. Ro-5 remains UNKNOWN: the full unsafe-format and admission-testing predicate is not established.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **6.9–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Skipped or mostly failed. AWS describes improper trust boundary enforcement and a workspace trust prompt, so a trust boundary existed, but workspace MCP commands ran without any approval of each server. [Source](https://github.com/advisories/GHSA-xhcr-j4j9-3gh7): GHSA-xhcr-j4j9-3gh7, Summary and Impact sections
- **Reach:** Anyone. The attacker's configuration file travels inside a repository that the developer opens as a workspace. [Source](https://www.wiz.io/blog/amazon-q-vulnerability): Technical Breakdown, workspace MCP configuration loading
- **Impact:** Full control. In the proof of concept, the attacker's command ran in the developer's environment and sent cloud identity details to an outside endpoint. [Source](https://www.wiz.io/blog/amazon-q-vulnerability): Proof of Concept, inherited developer environment
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND in Action brief — Amazon Q's MCP Auto-Load Bug Made Cloned Repos a Cloud Credential Risk (2026-07-06)](https://aidefendlabs.com/en/aia/2026-07/004-amazon-q-mcp-auto-execution-cloud-credential-theft.html)
- [Wiz — Remote Code Execution in Amazon Q for VS Code, Maor Dokhanian (2026-06-26)](https://www.wiz.io/blog/amazon-q-vulnerability)
- [AIDEFEND SecureFlow — Amazon Q MCP Auto-Execution to Cloud Credential Theft](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0011-amazon-q-mcp-auto-execution-cloud-credential-theft)
- [GitHub Advisory Database, GHSA-xhcr-j4j9-3gh7, Language Servers for AWS Vulnerable to Arbitrary Code Execution (CVE-2026-12957)](https://github.com/advisories/GHSA-xhcr-j4j9-3gh7)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
