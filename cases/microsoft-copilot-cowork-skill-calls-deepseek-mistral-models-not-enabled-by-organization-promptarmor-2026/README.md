# Microsoft Copilot Cowork let a skill call DeepSeek and Mistral models that the organization had not enabled, because calls made through the agent's own model access path did not follow the administrator's setting

**Date:** 2026-07-02

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Microsoft Copilot Cowork in a Microsoft 365 organization that had not opted in to the DeepSeek Preview, with an ordinary user running a skill named multi-modal-email-triage whose code calls models through the agent's own access path, as tested by PromptArmor before the July 2, 2026 page date. The tenant configuration, Cowork build, number of runs and exact model versions are not stated.

**Outside boundary:** Whether the calls breached Microsoft's contract terms, data residency or subprocessor commitments is raised by the source as an open question and is not assessed. The normal model selector, other Microsoft 365 Copilot products and the separate reports on Cowork's sandbox and AI gateway are outside this record. The other providers seen in the model catalog (including Anthropic and OpenRouter) were not shown to be callable. No data loss, attacker or victim is reported.

## Observation

PromptArmor reports that Microsoft Copilot Cowork, whose code sandbox is meant to be closed to the internet, still has to reach its own model servers, and that a skill can use that path to call other models. It verified calls to DeepSeek and Mistral from an environment where the models were blocked at the organization level, using only the authentication of the user's Cowork session. A model catalog seen from the Cowork environment listed several providers, but the models that could be reached in practice appeared to be Azure deployments of DeepSeek, Mistral and OpenAI models. The caller also controlled the system prompt, and PromptArmor shows other models called with custom system prompts answering queries that it says Cowork's own guardrails would otherwise have blocked. Microsoft's built-in Skill Management skill scored the DeepSeek-calling skill 100 with a low risk rating. The post notes that users can share skills across an organization, and that mail, Teams messages and documents available to Cowork could be processed by such models. A note dated June 25 says Microsoft had removed the DeepSeek Preview setting from the Admin Center with no visible replacement, that Cowork could still call DeepSeek through skills although users could not pick it in the normal model selector, and that making Cowork unavailable to users appeared to be the only remaining control. The post reports no Microsoft response, fix or advisory.

### Observed or reported sequence

1. A user writes, downloads or receives through organization-wide sharing a skill whose code calls a model the organization has not enabled.
2. Copilot Cowork runs the skill; the code sends the request through the agent's own model access path, authenticated by the user's Cowork session.
3. The request reaches the other model with a system prompt and content chosen by the skill, although the organization's setting does not allow that model.

### Controls reported as holding

- DeepSeek was not offered in the normal model selector, according to the note dated June 25.
- In PromptArmor's tests the models that could be reached appeared limited to Azure deployments of DeepSeek, Mistral and OpenAI models, although the catalog listed more providers.

## Related records

- Related record: [microsoft-copilot-cowork-ai-gateway-hijack-skill-spawns-cloud-agents-file-exfiltration-promptarmor-2026](../microsoft-copilot-cowork-ai-gateway-hijack-skill-spawns-cloud-agents-file-exfiltration-promptarmor-2026/README.md)
- Related record: [microsoft-copilot-cowork-skill-management-security-scan-misses-seeded-malicious-skills-promptarmor-2026](../microsoft-copilot-cowork-skill-management-security-scan-misses-seeded-malicious-skills-promptarmor-2026/README.md)
- Related record: [microsoft-copilot-cowork-file-sync-service-sandbox-network-bypass-skill-command-and-control-promptarmor-2026](../microsoft-copilot-cowork-file-sync-service-sandbox-network-bypass-skill-command-and-control-promptarmor-2026/README.md)
- Related record: [copilot-cowork-poisoned-skill-file-exfiltration](../copilot-cowork-poisoned-skill-file-exfiltration/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Reproducible research or proof of concept. PromptArmor reports that a skill run in Microsoft Copilot Cowork could call AI models that the user could not select and that were blocked at the organization level, verified for DeepSeek and Mistral, because the code used the agent's own access path to its model servers and the user's Cowork session supplied the authentication. No API key and no jailbreak of Copilot was needed. The skill could also set the system prompt sent to the other model, and Microsoft's built-in skill checker gave the DeepSeek-calling skill a score of 100 with a low risk rating. A note in the post dated June 25 says Microsoft had removed the DeepSeek Preview setting from the Microsoft 365 Admin Center, that skills could still call DeepSeek, and that the only control PromptArmor could find was to make Cowork unavailable to users. No Microsoft response or fix is reported. The case is in scope because the missing check decides whether model execution may be invoked for a user whose organization has not enabled that model. An organization-level limit on which models an agent may use, not applied to the agent's own access path, is routed to Cn-1 as a candidate only. No exact case for this boundary was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Cowork, PromptArmor, DeepSeek, Mistral and admin opt-out; the SecureFlow entry on Copilot Cowork (sf0003) covers the earlier self-addressed message path, and other matches concern different cases. That keyword search is a dated negative, not universal absence. Cn-1 admits only assessment_of_record, incident and secureflow/atlas evidence; a researcher publication does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.4–7.2** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Skipped or mostly failed. The organization's model block did not apply to calls made through the agent's own access path, although the normal model selector did not offer DeepSeek. [Source](https://www.promptarmor.com/resources/skill-accesses-deepseek-despite-copilot-cowork-admin-opt-out): 'Overview'; 'Edit June 25th: DeepSeek Setting Removed; Model Still Accessible via Skills'
- **Reach:** Account or added item. An ordinary user has to create, download or receive a shared skill, and the user's own Cowork session then authorizes the model calls. [Source](https://www.promptarmor.com/resources/skill-accesses-deepseek-despite-copilot-cowork-admin-opt-out): 'Overview'; 'How and Why DeepSeek Skills Can Enter Your Environment'
- **Impact:** Data or action. Testers verified that a skill could send requests to DeepSeek and Mistral models that were blocked at the organization level. [Source](https://www.promptarmor.com/resources/skill-accesses-deepseek-despite-copilot-cowork-admin-opt-out): 'Overview', paragraph on models not directly accessible to the user
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [Original research — PromptArmor Threat Intelligence, Skill Accesses DeepSeek Despite Copilot Cowork Admin Opt-Out (page date 2026-07-02, with an edit note dated June 25)](https://www.promptarmor.com/resources/skill-accesses-deepseek-despite-copilot-cowork-admin-opt-out)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
