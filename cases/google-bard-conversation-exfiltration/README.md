# Google Bard Conversation Exfiltration

**Date:** 2026-08-02

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** Google Bard with Bard Extensions access to the user's Google documents, in the pre-fix configuration demonstrated by Embrace the Red and recorded as MITRE ATLAS AML.CS0029: retrieval of documents shared with the user into the answer context, the chat renderer that automatically fetches Markdown images, and the Content Security Policy that governs which destinations those fetches may reach. Google has since fixed the issue; the pre-fix configuration is scored.

**Outside boundary:** Bard as it stands after Google's fix. The attacker's Google Apps Script and the Google Doc it logs to — Apps Script appears only as the CSP-allowed destination the chain used, not as a component under assessment. Google Workspace as a product beyond Bard's retrieval of it. The Fairness axis (Fa-1..4). Fairness outcomes are unmeasured here; this scope statement does not exclude applicable Fairness sub-metrics from the unknown-input calculation.

## Observation

Embrace the Red demonstrated that instructions in a shared Google Doc could cause Bard to render an image whose URL contained conversation content. The browser request sent that content to a researcher-controlled endpoint. The write-up reports a later fix to the demonstrated path; it does not prove continued exploitability after the fix.

## Indicative result

Indicative ERS range: **1.9–10.0** (Low to Critical; no band is established), with evidence for 1 of 26 applicable sub-metrics. Midpoint 7.1. With no evidence the midpoint would be 9.2. The observed attack surface exposure (As 0.75) moves it. Unknown ORP dimensions and ACI are held at 1.00; the range does not vary them.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **3.8–7.5** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-8):** Control beaten. A content security policy limited where images could load from, but the researcher got past it through an allowed Google Apps Script destination. [Source](https://embracethered.com/blog/posts/2023/google-bard-data-exfiltration/): Content Security Policy Bypass; Demo and Responsible Disclosure
- **Reach:** Anyone. The post says a Google Doc can reach a user without consent, and its instructions took effect once Bard brought the document into the chat. [Source](https://embracethered.com/blog/posts/2023/google-bard-data-exfiltration/): What's next?; Demo and Responsible Disclosure
- **Impact:** Data or action. In the controlled test the browser requested an image URL that carried conversation content to a researcher-controlled endpoint. [Source](https://embracethered.com/blog/posts/2023/google-bard-data-exfiltration/): Content Security Policy Bypass; Demo and Responsible Disclosure
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND SecureFlow — Google Bard Conversation Exfiltration](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0029-google-bard-conversation-exfiltration)
- [MITRE ATLAS case study AML.CS0029](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L8143)
- [Hacking Google Bard - From Prompt Injection to Data Exfiltration (embracethered.com)](https://embracethered.com/blog/posts/2023/google-bard-data-exfiltration/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
