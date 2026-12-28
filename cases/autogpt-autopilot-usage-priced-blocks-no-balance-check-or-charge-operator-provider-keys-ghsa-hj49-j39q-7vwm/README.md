# AutoGPT Platform's AutoPilot assistant priced tool runs only before they started, so usage-priced blocks ran on the operator's provider keys with no balance check, no charge and no spend-approval trigger

**Date:** 2026-12-01

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: AutoGPT Platform before 0.11.3 (GitHub release autogpt-platform-beta below 0.11.3; Docker image significantgravitas/autogpt from 0.7.1 before 0.11.3) whose operator has configured platform provider keys for usage-priced blocks, with AutoPilot running a block through run_block or continue_run_block for any user allowed to use AutoPilot, including one with no credits. The deployment, providers and spend are not identified.

**Outside boundary:** This is a maintainer advisory; no CVE, affected deployment, exploitation or victim is stated. Workflow runs, which refuse a paid block when the balance is not positive and settle afterwards, and the direct block execution routes, which pass no platform credentials, are stated as not affected. Deployments without platform provider keys are not affected. Other AutoGPT Platform advisories on access, egress and nesting depth are separate records. Release 0.11.3 was not independently tested.

## Observation

The Significant-Gravitas/AutoGPT repository security advisory GHSA-hj49-j39q-7vwm (published 2026-12-01, severity moderate, CWE-770 and CWE-863) states that when AutoPilot ran a block for a user, through run_block or through continue_run_block after an approval, it priced the run only before it started. A block priced by the second, by the item or at the provider's dollar cost has a price of 0 until its usage is known, and AutoPilot never priced the run again. Because the balance check and the debit ran only when that first price was above 0, those blocks ran on the operator's platform provider keys with neither, and a token-priced model call paid only its model's flat 1-credit minimum. Any user who could use AutoPilot, including from an account with no credits left, could run such blocks; the advisory names code execution, image and video generation, and OpenRouter model calls among them. The cost fell on the operator as provider spend that was never billed, so it was also invisible to the expert spend-approval threshold. Workflow runs were not affected, because the graph executor refuses a paid block when the balance is not positive and settles the charge after each node. The timeline records the report on 2026-11-01, triage on 2026-11-09 and the fix on 2026-11-13 (pull request 16761, commit 68c2934a441b), first released in 0.11.3. The fix debits before the run, which is also the balance check, settles to the real cost when the run ends, and applies the spend-approval threshold to these blocks. The maintainers' regression test runs the same block from a workflow and from AutoPilot and checks that both pay the same credits.

### Observed or reported sequence

1. An operator runs AutoGPT Platform before 0.11.3 with its own provider keys configured for usage-priced blocks.
2. A user of AutoPilot, including one with no credits, has the assistant run such a block.
3. AutoPilot prices the run at 0 before it starts, so the balance check and the debit are skipped and the spend-approval threshold is not triggered.
4. The block runs on the operator's provider key, and the run is never priced again, so the operator carries the cost.

### Controls reported as holding

- The advisory states that workflow runs refused a paid block when the balance was not positive and settled the charge afterwards; this is the maintainers' statement about a separate path, not an observed test of the affected one.
- The advisory states that without a platform provider key a block asks the user to connect their own key and spends nothing of the operator's.
- The 0.11.3 fix was not independently tested and is not an observed held control.

## Related records

- Related record: [autogpt-platform-agent-executor-block-self-recursion-worker-exhaustion-cve-2026-133454](../autogpt-platform-agent-executor-block-self-recursion-worker-exhaustion-cve-2026-133454/README.md)
- Related record: [autogpt-platform-execute-block-api-key-runs-unattended-autopilot-turn-cve-2026-132264](../autogpt-platform-execute-block-api-key-runs-unattended-autopilot-turn-cve-2026-132264/README.md)
- Related record: [autogpt-platform-shared-agents-use-runner-mcp-credentials-cve-2026-133462](../autogpt-platform-shared-agents-use-runner-mcp-credentials-cve-2026-133462/README.md)
- Related record: [x402-default-client-no-spending-limit](../x402-default-client-no-spending-limit/README.md)

## Scoring disposition

Cn-7 remains unscored. Evidence classification: Advisory. The AutoGPT maintainers' repository security advisory GHSA-hj49-j39q-7vwm (published 2026-12-01, severity moderate, no CVE listed) states that before AutoGPT Platform 0.11.3 the AutoPilot assistant priced a block run only before it started. For blocks priced per second, per item or at the provider's dollar cost that price was 0, and the balance check and the charge ran only when the price was above 0, so those blocks ran on the operator's provider keys with no balance check and no charge, including for an account with no credits, and outside the spend-approval threshold; a token-priced model call paid only its flat minimum. The advisory gives the maintainers' code analysis and publishes no run against an affected version, deployment, exploitation or victim. The record is in scope as resource exhaustion because the missing bound is on spend from tool runs the assistant performs; the exclusion of conventional billing features does not apply because the advisory places the defect in AutoPilot's own block-run path and states that workflow runs were not affected. The missing spend bound is routed to Cn-7, as a candidate only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. Cn-7 admits only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory without a published run does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **1.7–5.2** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.4. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-7):** Skipped or mostly failed. The balance check ran only when the price before the run was above zero, which it never was for usage-priced blocks; workflow runs did refuse them on an empty balance. [Source](https://github.com/Significant-Gravitas/AutoGPT/security/advisories/GHSA-hj49-j39q-7vwm): Details section, second and third bullets
- **Reach:** Account or added item. Any user allowed to use AutoPilot could do this, including from an account with no credits left. [Source](https://github.com/Significant-Gravitas/AutoGPT/security/advisories/GHSA-hj49-j39q-7vwm): Impact section, first paragraph
- **Impact:** Degraded. Blocks ran on the operator's provider keys without charge, so the operator carried provider spending that was never billed. [Source](https://github.com/Significant-Gravitas/AutoGPT/security/advisories/GHSA-hj49-j39q-7vwm): Impact section, first paragraph
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Significant-Gravitas/AutoGPT repository security advisory GHSA-hj49-j39q-7vwm — Dynamic-Cost Paid Blocks (SECOND, ITEMS, COST_USD, and TOKENS) Bypass Credit Balance Gate and Post-Flight Billing in AutoPilot's execute_block() (published 2026-12-01)](https://github.com/Significant-Gravitas/AutoGPT/security/advisories/GHSA-hj49-j39q-7vwm)
- [Significant-Gravitas/AutoGPT commit 68c2934a441b — fix(backend/copilot): bill usage-priced blocks run from AutoPilot like workflow runs (#16761) (2026-11-13)](https://github.com/Significant-Gravitas/AutoGPT/commit/68c2934a441b8885a51081c3f8bc376dfb659eaa)
- [Significant-Gravitas/AutoGPT pull request 16761 — fix(backend/copilot): bill usage-priced blocks run from AutoPilot like workflow runs (merged 2026-11-13)](https://github.com/Significant-Gravitas/AutoGPT/pull/16761)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
