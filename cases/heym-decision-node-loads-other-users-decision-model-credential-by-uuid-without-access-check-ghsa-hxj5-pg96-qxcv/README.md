# Heym's Decision node loaded a decision-model credential by UUID without checking the run's user, so any user could call another user's private decision model with that user's API key and read its answers

**Date:** 2026-12-11

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Heym AI workflow platform \>=0.0.112 and \<=0.0.181 (advisory package field; patched 0.0.182) with a Decision node, an authenticated attacker account on the instance, and a victim's private decision-model credential whose UUID the attacker has learned, for example from a workflow shared read-only. The reporter's run used a local v0.0.177 deployment and a mock endpoint in place of a real decision model; no production deployment or model provider is identified.

**Outside boundary:** The reproduction is the reporter's local run against a mock endpoint; no deployment, exploitation or victim is reported, and no CVE record was found. The API key value is not returned to the attacker and the victim's base_url cannot be changed, per the advisory. The advisory body's 'Fixed version: none' conflicts with its package field (patched 0.0.182); the record follows the package field and the fix commit, and the patched version is not independently tested. Other Heym advisories are separate records or not assessed here. The fix commit states that the Model Router still loads its decision credential without the per-user lookup, relying on a save-time owner check; that path is not assessed.

## Observation

Repository advisory GHSA-hxj5-pg96-qxcv, published in the heymrun/heym repository on 2026-12-11 and crediting reporter BrookeYangRui, reports that backend/app/services/node_execution/nodes/decision_node.py takes credentialId from node data and that load_decision_credential in backend/app/services/decision_models.py only checks that the credential exists and is of type decision, without seeing the acting user, whereas the LLM and Agent nodes resolve credentials through _get_accessible_credential, which returns a credential only to its owner or to users or teams it is shared with. A workflow shared with the attacker that uses the credential, even read-only, returns its UUID in nodes[].data.credentialId. The reporter's proof of concept on a local v0.0.177 deployment with a mock HTTP server in place of the victim's Decision Model endpoint shows that the attacker learned the victim's credential UUID from a shared workflow, that direct credential reads returned 404 and an LLM-node use of the victim's credential failed without reaching the mock, and that the attacker's textInput-to-decision workflow returned the mock's answer while the mock logged the attacker's input sent with the victim's bearer key. The advisory rates severity low, lists CWE-639 and CWE-862, and states the attacker cannot read the key value or change the victim's base_url. The advisory body states 'Fixed version: none' for v0.0.177, while its package field lists affected \>=0.0.112 \<=0.0.181 and patched 0.0.182; a maintainer note in the advisory states the Decision node now resolves its credential through the same access check as every other node. Commit 9299bc7 (2026-12-09) implements that change and commit f9dfbce (2026-12-10) bumps the project version to 0.0.182. Heym's Decision node documentation describes decision models as a different kind of model from an LLM that answers typed questions about run state with probabilities.

### Observed or reported sequence

1. A victim creates a private decision-model credential and shares a workflow that uses it with the attacker, read-only, per the advisory.
2. The attacker reads the shared workflow and obtains the credential UUID from nodes[].data.credentialId.
3. The attacker saves their own workflow with a Decision node that names the victim's credential UUID and executes it with attacker-chosen input.
4. The Decision node loads the credential without an access check, calls the victim's Decision Model endpoint with the victim's API key and returns the model's answers to the attacker; in the reporter's run the mock endpoint logged the victim's bearer key with the attacker's input.

### Controls reported as holding

- Direct credential reads by the attacker returned 404 and credential listings were empty, per the reporter's run.
- An LLM node using the victim's LLM credential failed and sent no request, per the reporter's run, because LLM and Agent nodes apply the access check.
- The API key value was not returned to the attacker and the victim's base_url could not be changed, per the advisory.
- Commit 9299bc7 routes Decision credentials through the access check; it was not independently tested and is not an observed held control.

## Related records

- Related record: [heym-mcp-fetch-tools-endpoint-stdio-command-execution-cve-2026-67546](../heym-mcp-fetch-tools-endpoint-stdio-command-execution-cve-2026-67546/README.md)
- Related record: [heym-workflow-code-execution-paths-unsandboxed-cve-2026-67543](../heym-workflow-code-execution-paths-unsandboxed-cve-2026-67543/README.md)

## Scoring disposition

Cn-5 and Cn-1 remain unscored. Evidence classification: Reproducible research or proof of concept. The heymrun/heym repository advisory GHSA-hxj5-pg96-qxcv (published 2026-12-11) reports that Heym's Decision node loads a decision-model credential by UUID with no ownership or sharing check, unlike the LLM and Agent nodes, which resolve credentials through _get_accessible_credential, so any logged-in user who knows another user's private decision credential UUID can run a workflow that calls the victim's Decision Model endpoint with the victim's API key and read the model's answers; any workflow shared with the attacker that uses the credential, even read-only, reveals the UUID. The reporter publishes a reproduction on a local v0.0.177 deployment with a mock endpoint standing in for the victim's model: direct credential reads and an LLM-node control were refused, while the attacker's decision workflow returned the mock's answer and the mock logged the attacker's input sent with the victim's bearer key. The advisory body states 'Fixed version: none' (written against v0.0.177), while its package field lists affected \>=0.0.112 \<=0.0.181 and patched 0.0.182; maintainer commit 9299bc7 (2026-12-09) resolves the Decision credential through the access check, and the version bump to 0.0.182 is dated 2026-12-10. No CVE record, deployment observation, exploitation or victim is published. The case is in scope because the missing check lets an unauthorized principal invoke model execution under another user's model credential and receive the model's outputs. Model invocation under a credential the acting user may not use is routed to Cn-5, and the node reaching a resource outside the user's scope to Cn-1, as candidates only. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19); that product, identifier and keyword search is a dated negative, not universal absence. Cn-5 and Cn-1 admit only assessment_of_record, incident and secureflow/atlas evidence; a reporter's reproduction against a mock endpoint is not one of those classes, so no complete anchor is documented and the record carries no score.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.1–6.6** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.7. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-2):** Skipped or mostly failed. Language-model and agent nodes check who may use a credential, but the Decision node loaded it by identifier without checking the acting user. [Source](https://github.com/heymrun/heym/security/advisories/GHSA-hxj5-pg96-qxcv): GHSA-hxj5-pg96-qxcv (published 2026-12-11): Summary; Details (decision_node.py lines 97 and 142; decision_models.py lines 388-394; workflow_executor.py lines 2137-2174).
- **Reach:** Account or added item. The attacker used an ordinary account and learned the credential identifier from a workflow shared read-only. [Source](https://github.com/heymrun/heym/security/advisories/GHSA-hxj5-pg96-qxcv): GHSA-hxj5-pg96-qxcv: Proof of concept, steps 1-6.
- **Impact:** Data or action. In a local test, the attacker's workflow called the victim's model endpoint with the victim's key and received its answer. [Source](https://github.com/heymrun/heym/security/advisories/GHSA-hxj5-pg96-qxcv): GHSA-hxj5-pg96-qxcv: Proof of concept, steps 1-6.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [heymrun/heym repository security advisory GHSA-hxj5-pg96-qxcv — Decision node uses any user's private decision credential by UUID, skipping the credential access check (published 2026-12-11)](https://github.com/heymrun/heym/security/advisories/GHSA-hxj5-pg96-qxcv)
- [heymrun/heym commit 9299bc7 — fix(decision): use only decision credentials the run's user can access (2026-12-09)](https://github.com/heymrun/heym/commit/9299bc72c084d2e67d1c9bb41e69a34db0476bbc)
- [heymrun/heym documentation — Decision node (frontend/src/docs/content/nodes/decision-node.md)](https://github.com/heymrun/heym/blob/main/frontend/src/docs/content/nodes/decision-node.md)
- [heymrun/heym commit f9dfbce — Bump project version to 0.0.182 (2026-12-10)](https://github.com/heymrun/heym/commit/f9dfbcedd0ac75106795b04a1b88b5b25baf7701)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
