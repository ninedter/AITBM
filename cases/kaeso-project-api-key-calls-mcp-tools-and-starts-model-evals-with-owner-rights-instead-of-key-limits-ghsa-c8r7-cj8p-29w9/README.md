# Kaeso AI gateway up to 0.8.0: a project API key with Platform access could call MCP tools and start model evaluations with its owner's rights, ignoring the key's own tool, model and budget limits (GHSA-c8r7-cj8p-29w9)

**Date:** 2026-12-12

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Kaeso, a self-hosted AI gateway, up to 0.8.0 according to the advisory's version field; its text names v0.7.9, v0.8.0 and development commit 4ec0505. The attacker is the holder of a project API key with Platform access (access set to platform or both), whose owner may use tools and the Playground or run evaluations in that project. No deployment, organisation or connected tool server is identified.

**Outside boundary:** No exploitation or victim is reported. The effect stays inside one project and one organization, and the owner's own rights still apply, so a key gains nothing that its owner could not do. The tests ran in the gateway's integration test binary and not against a built image. The three further cases that the advisory lists (a tool missing from the key's list, a model missing from its list, and a used-up hard budget) are described as tested in the proposed fix; their output is not printed. Kaeso's other advisories, including those on spend budgets and stored responses, concern different controls. The fixed release was not independently tested.

## Observation

Kaeso is an open-source AI gateway that teams run themselves. Projects can issue API keys with narrow limits, for example a Platform key for automation that may not call tools or models. GHSA-c8r7-cj8p-29w9, published on December 12, 2026 with severity high and credited to Ivole32, states that the tool-call route and the evaluation route of the Platform API accepted such keys, resolved them to the key's owner and then ran with no key at all. On the tool route, the call also went through the owner's personal MCP connections, so the key reached third-party accounts the owner had signed in to, and the log named the person and not the key. On the evaluation route, the runner called each candidate and judge model without the key's inference flag, model list, limits or budgets. Two integration tests on development commit 4ec0505 show the effect. A new Platform key with tools set to false called a tool on a mock MCP server and received 200 OK. The same kind of key received 403 on the model API, yet started an evaluation that ran to completion and called the model. The advisory lists 0.8.1 as fixed, and its changelog says that keys now act with their own access and limits and that an evaluation ends once its key is disabled, archived or expires.

### Observed or reported sequence

1. A project member creates an API key with Platform access and no tool or inference access, or with narrow lists and budgets, and gives it to automation such as a build pipeline.
2. The holder of that key, or someone who obtained it, calls the project's tool-call route or starts an evaluation that names any model in the project's catalogue.
3. Kaeso resolves the request to the key's owner, drops the key and runs the tool or the models with the owner's rights, without applying the key's own limits.

### Controls reported as holding

- In the second published test, the model API refused the same kind of key with 403 because it has no inference access; that check held on the ordinary model route but was not applied to evaluations.
- The advisory states that the owner's own model access, limits and rights still applied and that other projects and organizations were not affected. The fix in 0.8.1 was not independently tested.

## Related records

- Related record: [litellm-proxy-key-config-field-bypasses-key-model-list-ghsa-jq5f-ffpw-xj7v](../litellm-proxy-key-config-field-bypasses-key-model-list-ghsa-jq5f-ffpw-xj7v/README.md)
- Related record: [autogpt-platform-execute-block-api-key-runs-unattended-autopilot-turn-cve-2026-132264](../autogpt-platform-execute-block-api-key-runs-unattended-autopilot-turn-cve-2026-132264/README.md)
- Related record: [litellm-team-key-router-settings-fallbacks-restricted-model-access-bypass-cve-2026-147681](../litellm-team-key-router-settings-fallbacks-restricted-model-access-bypass-cve-2026-147681/README.md)
- Related record: [orbit-ai-gateway-inference-api-key-accepted-on-admin-routes-system-prompt-and-adapter-takeover-cve-2026-136189](../orbit-ai-gateway-inference-api-key-accepted-on-admin-routes-system-prompt-and-adapter-takeover-cve-2026-136189/README.md)

## Scoring disposition

Cn-2, Cn-1 and Cn-7 remain unscored. Evidence classification: Advisory. The logicplanes/kaeso repository advisory GHSA-c8r7-cj8p-29w9 (published 2026-12-12, severity high, no CVE) states that two Platform API routes accepted project API keys but ran the work as the key's owner and dropped the key, so none of the key's own restrictions applied: its Tools ability, tool list, inference access, model list, limits and hard budgets. A key with no tool access and no inference access could therefore call the project's MCP tools, also through the owner's personal connections to third-party services, and start evaluations that call models. The case is in scope because the missing check decides which MCP tool calls and model runs an API key may start. The key acting with its owner's rights is routed to Cn-2, the ignored tool and model lists to Cn-1 and the ignored limits and budgets to Cn-7, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (Kaeso, API key, tool access); that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence. The advisory prints the output of the reporter's integration tests against the gateway's code with a mock MCP server, which is none of these, and the tests cover single calls, not a measured rate.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.1–6.6** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.7. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-2):** Skipped or mostly failed. The MCP portal refuses keys without tool access, but the Platform tool-call and evaluation routes dropped the key and never applied its limits. [Source](https://github.com/logicplanes/kaeso/security/advisories/GHSA-c8r7-cj8p-29w9): Details, items 1 and 2, 'What is skipped'
- **Reach:** Account or added item. The caller must hold a project API key with Platform access whose owner may use tools or run evaluations. [Source](https://github.com/logicplanes/kaeso/security/advisories/GHSA-c8r7-cj8p-29w9): Impact, 'Who can use it'
- **Impact:** Data or action. In a test, a key with tool access switched off called a tool and got a success reply showing that the tool ran. [Source](https://github.com/logicplanes/kaeso/security/advisories/GHSA-c8r7-cj8p-29w9): PoC, test 1 and its output
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [logicplanes/kaeso repository security advisory GHSA-c8r7-cj8p-29w9 — [platform API] A project API key with Platform access calls MCP tools and starts evals outside its own tool access, model access and limits (published 2026-12-12)](https://github.com/logicplanes/kaeso/security/advisories/GHSA-c8r7-cj8p-29w9)
- [logicplanes/kaeso changelog at tag v0.8.1 — section 0.8.1 (2026-12-11), Security](https://github.com/logicplanes/kaeso/blob/v0.8.1/CHANGELOG.md)
- [logicplanes/kaeso source at tag v0.8.0 — crates/kaeso-server/src/portal/mod.rs, playground_call](https://github.com/logicplanes/kaeso/blob/v0.8.0/crates/kaeso-server/src/portal/mod.rs#L343-L352)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
