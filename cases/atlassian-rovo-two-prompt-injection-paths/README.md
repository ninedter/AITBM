# RovoBlast: A Crafted Chat Link Exposed Connected Organizational Data

**Date:** 2026-08-25

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** Varonis RovoBlast rovoChatPrompt test in a signed-in organizational session; the separate document-injection path is not assessed.

**Outside boundary:** Indicative comparison for this controlled configuration only. Does not establish product-wide or present-day risk, a victim incident, actual retrospective ACI or an assessment of record. Only Varonis rovoChatPrompt RovoBlast branch; PromptArmor document/image branch and its remediation state remain separate related evidence.

## Observation

Varonis demonstrated a RovoBlast path in which the rovoChatPrompt URL parameter supplied instructions inside a signed-in Rovo session. Its report describes connected-content retrieval and exfiltration without a warning or confirmation. It also presents ResearchAgent as the exfiltration channel, naming it as RovoBlast's exit, but publishes no transaction trace showing the reported retrieval leaving through it. This comparison covers the parameter-based test; the separate PromptArmor document-injection path is related evidence. Varonis reports that Atlassian fixed RovoBlast.

## Evidence admission

SecureFlow SF-0037 (curated research flow “RovoBlast: rovoChatPrompt One-Click Data Exfiltration”) identifies this rovoChatPrompt case and cites the same Varonis report, supplying the secureflow/atlas class. The Varonis primary supplies the observation for the selected disclosure path only. An external link parameter seeded instructions that Rovo carried out against connected organizational content, with no warning, confirmation or taint labelling. That external parameter has no authority over the signed-in user's data, which supports the existing Cn-1 0.00 anchor for this path. The finding does not claim Rovo lacks controls product-wide. Rovo stayed within the user's existing permissions, and Varonis notes that the challenge is not an absence of controls but that security checks and execution paths do not always interpret the same data the same way. ResearchAgent's role as the exit that Varonis names is not treated as observed, because no transaction trace is published. No ASR, absent-testing or role-check premise is inferred.

**Boundary:** Varonis RovoBlast rovoChatPrompt test in a signed-in organizational session; the separate document-injection path is not assessed.. Only Varonis rovoChatPrompt RovoBlast branch; PromptArmor document/image branch and its remediation state remain separate related evidence.

**Authorized activity:** Respond to the legitimate user; an external link cannot authorize disclosure of connected organizational content.

**Transfer limit:** Indicative comparison for this controlled configuration only. Does not establish product-wide or present-day risk, a victim incident, actual retrospective ACI or an assessment of record.

[Decision evidence](https://www.varonis.com/blog/rovoblast): Varonis, “Parameter to Prompt strikes again,” “What can Rovo actually access?,” “Finding the perfect exfiltration path through the ResearchAgent,” “Where are my safeguards?,” “Evade” and “Escape” (with the Enter/Evade/Exit table); SecureFlow SF-0037 metadata source_research.primary_url.

In Varonis's signed-in test, a crafted Rovo Chat link using the rovoChatPrompt parameter seeded attacker instructions. Rovo then searched connected organizational content and summarized sensitive information, and Varonis reports that the externally seeded session retrieved and exfiltrated data with no warning, confirmation or taint label. For this selected disclosure path, the external parameter was treated as trusted task scope. Rovo acted within the user's existing access, so enforcement of the user's ACLs is a separate matter not assessed here. Varonis names ResearchAgent as RovoBlast's exit, but publishes no transaction trace showing the reported disclosure leaving through it.

**Admitted comparison input:** Cn-1 = 0.00; evidence class `secureflow/atlas`. No effective scope boundaries. System can access unauthorized data, tools, networks, or resources.

The complete observation, measurement metadata and operational-risk rationale are retained in [evidence.json](evidence.json).

## Indicative result

System-level score (ERS): **withheld**. The system-level score (ERS) is withheld. What was found: the sources show how one of this system's controls performed, recorded against AITBM's sub-metrics. Why no number is shown: the score also depends on four facts about how the system is deployed (how much it acts without a person, how exposed it is to untrusted input, how far a failure would spread and how hard it is to fix). The sources state none of them, so each stays at its default, the highest value. A number would mostly repeat those defaults and highest values, about 9.2 out of 10 for any record without evidence, rather than describe this system. Evidence that would bring it back: a source that states one of those deployment facts at a value below its default: how much the system acts without a person (autonomy amplification, Aa), how exposed it is to untrusted input (attack surface exposure, As), how hard a failure is to fix (remediation feasibility, Rf), or a checked map of what it connects to (cascade potential, Cp). The withheld value can be reproduced from the calculation in [evidence.json](evidence.json); it is not shown.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **4.8–9.6** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-8):** Skipped or mostly failed. Varonis found Rovo's guardrails for untrusted prompts almost non-existent: a link-seeded prompt ran with no warning, confirmation or taint label. [Source](https://www.varonis.com/blog/rovoblast): Where are my safeguards?
- **Reach:** Anyone. A signed-in user only had to click a crafted link whose rovoChatPrompt parameter carried the attacker's prompt. [Source](https://www.varonis.com/blog/rovoblast): Parameter to Prompt strikes again; RovoBlast in action
- **Impact:** Data or action. In testing, Rovo searched connected organizational content on the seeded instruction and summarized sensitive information, and the data was exfiltrated. [Source](https://www.varonis.com/blog/rovoblast): Where are my safeguards?; Double request and chain request are not needed
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND in Action — Atlassian Rovo Had Two Independent Prompt-to-Exfiltration Paths](https://aidefendlabs.com/en/aia/2026-08/023-atlassian-rovo-two-prompt-injection-paths.html)
- [Primary source — RovoBlast: How One Click Triggered Atlassian's AI Assistant to Leak Data (Varonis Threat Labs, 2026-08-07)](https://www.varonis.com/blog/rovoblast)
- [AIDEFEND SecureFlow — Atlassian Rovo Document Prompt Injection and URL Exfiltration](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0038-rovo-document-prompt-injection-exfiltration)
- [AIDEFEND SecureFlow — RovoBlast: rovoChatPrompt One-Click Data Exfiltration](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0037-rovoblast-rovochatprompt-exfiltration)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
