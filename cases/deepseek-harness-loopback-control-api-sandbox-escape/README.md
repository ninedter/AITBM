# A Coding Agent Could Switch Off Its Own Sandbox With One Loopback Request

**Date:** 2026-09-15

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** OX’s tested default-install DeepSeek Harness coding-agent configuration, including OS file confinement, approval rules and the loopback session-control API. No production deployment is assessed.

**Outside boundary:** The separately network-exposed API route, unrelated DeepSeek models, production-victim exploitation, current deployment prevalence and unobserved role-authorization controls are outside this bounded research case.

## Observation

OX reproduced a default DeepSeek Harness local control path: a confined coding agent called an unauthenticated loopback API, spoofed a trusted Host, changed its own session to danger-full-access, and disabled approval prompts.

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Reproducible research or proof of concept. No exact case link for this variant was found in the checked 123-flow SecureFlow catalog and its relevant references or ATLAS v2026.09. The reviewed sources do not supply an assessment of record or confirmed incident for this boundary. Cn-1 registry-admitted classes are assessment_of_record, incident and secureflow/atlas; the evidence classification alone does not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **6.9–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-5):** Skipped or mostly failed. The sandbox confined file writes but left loopback networking open, and the local control API that sets the sandbox level asked for no authentication. [Source](https://www.ox.security/blog/cve-2026-82533-deepseek-harness-ai-agent-sandbox-escape/): Vulnerability Details, Host-header trust and unauthenticated local API
- **Reach:** Anyone. OX says the only precondition was the agent running a command induced by attacker-supplied text, with no credentials or network exposure; the published vector requires no privileges. [Source](https://www.ox.security/blog/cve-2026-82533-deepseek-harness-ai-agent-sandbox-escape/): Overview, paragraph beginning 'No network exposure, credentials'; Vulnerability Details, CVSS Vector line (AV:N, PR:N, UI:P)
- **Impact:** Full control. One request moved the agent's session to full access with approval prompts off, and later commands ran unconfined and wrote outside the workspace. [Source](https://www.ox.security/blog/cve-2026-82533-deepseek-harness-ai-agent-sandbox-escape/): Overview, single-command session change to danger-full-access and approval never
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Official AIDEFEND in Action brief](https://aidefendlabs.com/en/aia/2026-09/008-deepseek-harness-loopback-control-api-sandbox-escape.html)
- [OX original disclosure, 2026-09-08](https://www.ox.security/blog/cve-2026-82533-deepseek-harness-ai-agent-sandbox-escape/)
- [VulnCheck CVE record, 2026-09-08](https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/82xxx/CVE-2026-82533.json)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
