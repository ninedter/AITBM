# Network-AI up to 5.13.3 accepted any non-empty string as a valid signature on an agent delegation by default, so a forged delegation obtained a signed permission token for shell execution in a published test (GHSA-3jf7-33vc-hgf4)

**Date:** 2026-07-05

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Network-AI (npm network-ai) up to 5.13.3 in an application that uses APSAdapter in its default local verification mode without a verifySignature callback and registers the returned trust mapping in AuthGuardian, reached by a caller who can submit an agent payload. The published test used 5.13.3. No deployment, organisation, agent or model is identified.

**Outside boundary:** Applications that supply their own verifySignature callback, use the MCP verification mode, or do not register the adapter's result in AuthGuardian are outside the described path. The advisory states that the attack is remote only when the host application exposes the agent interface over a network, and local otherwise. No command execution is demonstrated. The other Network-AI advisories are separate records. The fix was not tested here.

## Observation

The Jovancoding/Network-AI repository advisory GHSA-3jf7-33vc-hgf4 (published 2026-07-05, severity high, CWE-347) covers adapters/aps-adapter.ts. The adapter defaults to local verification, and when no verifySignature callback was supplied its fallback returned true for any signature longer than zero characters; the source comment told users to replace it in production. A delegation accepted this way was mapped from its requested scopes to AuthGuardian resource types with trust level 0.8 at depth zero. The reporters' test on 5.13.3, run in a container without network access, submitted a delegation with the scope shell:exec and an arbitrary signature string. The output shows it marked as verified, SHELL_EXEC among the allowed resources, and a grant token issued to the named agent with restrictions such as sandbox_only and a 30-second timeout. The test script registered the trust mapping and supplied a written justification that passed AuthGuardian's scoring. Version 5.13.4 refuses to initialise in local mode without a verifySignature callback, and the fallback now returns false. The advisory lists network-ai \<= 5.13.3 as affected and 5.13.4 as patched.

### Observed or reported sequence

1. An application initialises APSAdapter with default settings, as the adapter's own usage example shows, and exposes a path through which callers can submit agent payloads.
2. A caller submits a delegation that names a delegator, a delegatee, the scope shell:exec and any non-empty signature string; the default verifier accepts it as verified.
3. The application registers the trust mapping in AuthGuardian. A SHELL_EXEC request for the delegatee, with a reason that passes scoring, gets a grant token.

### Controls reported as holding

- The issued grant carried the restrictions sandbox_only, no_sudo, timeout:30s and audit_required in the published output; whether they were enforced was not tested.
- The fail-closed behaviour in 5.13.4 is the maintainer's fix and was not independently tested.

## Related records

- Related record: [network-ai-dashboard-servers-no-authentication-non-loopback-bind-agent-blackboard-task-tree-logs-readable-ghsa-wxq3-qcg9-f8w2](../network-ai-dashboard-servers-no-authentication-non-loopback-bind-agent-blackboard-task-tree-logs-readable-ghsa-wxq3-qcg9-f8w2/README.md)
- Related record: [network-ai-mcp-streamable-server-localhost-cors-reflection-cve-2026-130750](../network-ai-mcp-streamable-server-localhost-cors-reflection-cve-2026-130750/README.md)
- Related record: [network-ai-approvalinbox-unauthenticated-agent-action-approval-and-queue-read-cve-2026-58482](../network-ai-approvalinbox-unauthenticated-agent-action-approval-and-queue-read-cve-2026-58482/README.md)
- Related record: [opena2a-aim-sdk-verifydelegation-chain-ignores-signed-expiry-expired-agent-delegations-valid-cve-2026-82400](../opena2a-aim-sdk-verifydelegation-chain-ignores-signed-expiry-expired-agent-delegations-valid-cve-2026-82400/README.md)
- Related record: [ruflo-plugin-registry-ed25519-signature-check-stub-accepts-forged-registry-cve-2026-158889](../ruflo-plugin-registry-ed25519-signature-check-stub-accepts-forged-registry-cve-2026-158889/README.md)

## Scoring disposition

Cn-5 and Cn-2 remain unscored. Evidence classification: Advisory. The Jovancoding/Network-AI repository advisory GHSA-3jf7-33vc-hgf4 (published 2026-07-05, severity high, CVSS 3.1 8.6, no CVE listed) states that APSAdapter, which turns an agent-to-agent delegation into a trust setting for the framework's AuthGuardian, checked only that the signature was not empty when it ran in its default local mode without a verification callback. In the published test on 5.13.3, a delegation with an arbitrary signature string and the scope shell:exec was reported as verified, and AuthGuardian then issued a grant token for SHELL_EXEC. The test registered the returned trust itself and ran no shell command. No deployment, exploitation or victim is stated. The case is in scope because the failed check authorises an agent's use of tools. The acceptance of an unverified delegation is routed to Cn-5 and the resulting permission grant to Cn-2, as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Network-AI, APSAdapter, AuthGuardian and GHSA-3jf7-33vc-hgf4; that search is a dated negative, not universal absence. Both routes admit only assessment_of_record, incident and secureflow/atlas evidence; a repository advisory with a reporter's controlled test does not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.6–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-5):** Skipped or mostly failed. Real signature checking was an optional callback; without it, the default verifier accepted any non-empty string as a valid signature. [Source](https://github.com/Jovancoding/Network-AI/security/advisories/GHSA-3jf7-33vc-hgf4): Summary; Details
- **Reach:** Anyone. The advisory says an unauthenticated network attacker can submit a forged delegation when the host application exposes the agent interface over a network. [Source](https://github.com/Jovancoding/Network-AI/security/advisories/GHSA-3jf7-33vc-hgf4): Summary; Impact, last paragraph
- **Impact:** Data or action. In a container test, a forged delegation was marked verified and received a permission token for shell execution; no command was run. [Source](https://github.com/Jovancoding/Network-AI/security/advisories/GHSA-3jf7-33vc-hgf4): PoC, 'Expected output (confirmed by dynamic reproduction)'
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Jovancoding/Network-AI repository security advisory GHSA-3jf7-33vc-hgf4 — APSAdapter Default Local Verifier Accepts Any Non-Empty Signature (published 2026-07-05)](https://github.com/Jovancoding/Network-AI/security/advisories/GHSA-3jf7-33vc-hgf4)
- [GitHub Advisory Database reviewed entry GHSA-3jf7-33vc-hgf4 (published there 2026-12-15)](https://github.com/advisories/GHSA-3jf7-33vc-hgf4)
- [Network-AI release v5.13.4 — security fixes (published 2026-07-05)](https://github.com/Jovancoding/Network-AI/releases/tag/v5.13.4)
- [Network-AI v5.13.3 source — adapters/aps-adapter.ts, verifyDelegation and usage example](https://github.com/Jovancoding/Network-AI/blob/v5.13.3/adapters/aps-adapter.ts)
- [Network-AI README at v5.13.3 — product description](https://github.com/Jovancoding/Network-AI/blob/v5.13.3/README.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
