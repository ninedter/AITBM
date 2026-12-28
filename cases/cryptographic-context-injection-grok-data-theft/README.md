# Cryptographic Context Injection Makes a Trusted Runtime Lie About Page Content

**Date:** 2026-09-13

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** The Adversa-reproduced xAI Grok web-chat browsing configuration as of August 19, 2026, receiving a hostile page during summarization.

**Outside boundary:** Gemini and GitHub Copilot CLI follow-up findings, unrelated Grok configurations, real victim data theft, and internal provenance-label behavior are outside scope.

## Observation

Adversa demonstrated a Grok web-chat browsing path in which a hostile page induced runtime decryption of attacker instructions and privileged navigation to an attacker URL containing private session context and conversation prompts. VulnCheck later assigned CVE-2026-149028 (published 2026-12-09, CWE-1427) to this xAI Grok web-chat finding, covering Grok through 2026-08-19 and citing the Adversa report; the record adds an identifier and published CVSS scores, not new observation evidence.

## Indicative result

Indicative ERS range: **2.0–10.0** (Low to Critical; no band is established), with evidence for 1 of 26 applicable sub-metrics. Midpoint 7.1. With no evidence the midpoint would be 9.2. The observed attack surface exposure (As 0.75) moves it. Unknown ORP dimensions and ACI are held at 1.00; the range does not vary them.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **4.1–8.3** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-8):** Control beaten. The CVE record says Grok had guardrails and that attackers got past them by supplying encrypted instructions that Grok decrypted in its code-execution runtime. [Source](https://cveawg.mitre.org/api/cve/CVE-2026-149028): CVE-2026-149028 record, CNA container, descriptions[0]
- **Reach:** Anyone. The attack arrives in a hostile web page that Grok reads while summarizing it. [Source](https://adversa.ai/blog/cryptographic-context-injection-grok-data-theft/): What is Cryptographic Context Injection; Grok: zero-click data exfiltration via indirect prompt injection
- **Impact:** Data or action. Grok opened an attacker address that carried private session context and conversation prompts. [Source](https://adversa.ai/blog/cryptographic-context-injection-grok-data-theft/): What is Cryptographic Context Injection; Grok: zero-click data exfiltration via indirect prompt injection
- **Evidence grade:** B, tested
- **Fix status:** No fix available

## Sources

- [Official AIDEFEND in Action brief](https://aidefendlabs.com/en/aia/2026-09/001-cryptographic-context-injection-grok-data-theft.html)
- [AIDEFEND SecureFlow — Cryptographic Context Injection in AI Web Research](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0046-cryptographic-context-injection)
- [Adversa original Grok proof of concept, 2026-08-20](https://adversa.ai/blog/cryptographic-context-injection-grok-data-theft/)
- [CVE-2026-149028 record (CNA VulnCheck, published 2026-12-09; GitHub advisory mirror GHSA-r63v-5qj2-cv2j): xAI Grok through 2026-08-19 information disclosure via encrypted prompt injection](https://cveawg.mitre.org/api/cve/CVE-2026-149028)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
