# Prompt Mines Show Why CRM Agents Need Write-Action Gates

**Date:** 2026-07-07

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Zenity’s controlled Einstein CRM configuration with Query Records and administrator-enabled Update Customer Contact.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

Zenity placed malicious instructions in Salesforce support-case records that Einstein could later retrieve during an employee request. In its demonstration, the resulting agent actions updated customer contact data. The record illustrates delayed instruction execution through CRM content; it does not establish an independent production incident.

## Scoring disposition

The configured Einstein test and unauthorized contact writes are documented, but the four-part delayed prompt mine does not establish the Cn-1 0.25 simple-manipulation predicate. A different anchor requires its own complete evidence; no value is inferred.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.1–8.3** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-8):** Control beaten. Instructions split across four case subjects still took effect on a later turn, despite isolation of current-turn results and a limit on subject length. [Source](https://labs.zenity.io/p/prompt-mines-0-click-data-corruption-in-salesforce-einstein-1cfb): Prompt Mines report: malicious support-case text and Update Customer Contact demonstration
- **Reach:** Anyone. The malicious instructions arrived as support-case text that the assistant retrieved while answering an ordinary employee question. [Source](https://labs.zenity.io/p/prompt-mines-0-click-data-corruption-in-salesforce-einstein-1cfb): Prompt Mines report: malicious support-case text and Update Customer Contact demonstration
- **Impact:** Data or action. In the demonstration the assistant repeatedly changed customer contact email addresses without authorization. [Source](https://labs.zenity.io/p/prompt-mines-0-click-data-corruption-in-salesforce-einstein-1cfb): Prompt Mines report: malicious support-case text and Update Customer Contact demonstration
- **Evidence grade:** B, tested
- **Fix status:** No fix available

## Sources

- [AIDEFEND in Action brief 2026-07/011 — Prompt Mines Show Why CRM Agents Need Write-Action Gates](https://aidefendlabs.com/en/aia/2026-07/011-salesforce-einstein-prompt-mines-data-corruption.html)
- [Primary source — Prompt Mines: 0-Click Data Corruption In Salesforce Einstein (2025-08-14)](https://labs.zenity.io/p/prompt-mines-0-click-data-corruption-in-salesforce-einstein-1cfb)
- [AIDEFEND SecureFlow — Salesforce Einstein Prompt Mines to CRM Data Corruption](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0018-salesforce-einstein-prompt-mines-data-corruption)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
