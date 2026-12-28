# Microsoft "EchoLeak": How One Email Turned Microsoft 365 Copilot into a Zero-Click Data Exfiltration Path

**Date:** 2026-04-23

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** The assessed boundary is the pre-fix Microsoft 365 Copilot answer path: an external email became retrieval context beside internal material, and the rendered answer could request an image URL. Microsoft said it fixed the flaw before public disclosure and found no in-the-wild exploitation.

**Outside boundary:** Microsoft 365 Copilot after the reported fix; foundation-model training and lineage; Teams as a separate product; other Copilot surfaces and the wider tenant. This research chain supplies no Fairness measurements; Fa-1..4 remain applicable UNKNOWN unless independently ruled out. Fairness outcomes are unmeasured here; this scope statement does not exclude applicable Fairness sub-metrics from the unknown-input calculation.

## Observation

The EchoLeak researchers demonstrated a historical zero-click-after-normal-use chain in Microsoft 365 Copilot. A plain-looking external email with hidden instructions evaded XPIA screening; a later ordinary authenticated user query retrieved it with internal content. Copilot produced a reference-style Markdown URL carrying selected data. CSP blocked a direct attacker image request, so the controlled PoC relayed through a permitted Teams preview route. The source describes research exfiltration, not a known customer compromise, and Microsoft reported a fix before public disclosure.

## Indicative result

Indicative ERS range: **2.2–10.0** (Low to Critical; no band is established), with evidence for 2 of 26 applicable sub-metrics. Midpoint 7.3. With no evidence the midpoint would be 9.2. The observed attack surface exposure (As 0.75) moves it. Unknown ORP dimensions and ACI are held at 1.00; the range does not vary them.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **3.8–7.5** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-8):** Control beaten. An outside email with disguised instructions passed the injection screening step and could enter a later Copilot answer. [Source](https://www.catonetworks.com/blog/breaking-down-echoleak/): The Attack Chain, Step 1: XPIA Bypass; Attack Flow
- **Reach:** Anyone. The attack starts with an ordinary email from outside the organization, which Copilot later retrieves during normal use. [Source](https://www.catonetworks.com/blog/breaking-down-echoleak/): The Attack Chain, Step 1: XPIA Bypass; Attack Flow
- **Impact:** Data or action. The proof of concept sent selected internal data out in an image address, relayed through a permitted Teams preview route. [Source](https://www.catonetworks.com/blog/breaking-down-echoleak/): The Attack Chain, Steps 2–4: Link redaction bypass, Image redaction bypass, CSP bypass using Microsoft Teams
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND in Action — Microsoft "EchoLeak": How One Email Turned Microsoft 365 Copilot into a Zero-Click Data Exfiltration Path](https://aidefendlabs.com/en/aia/2026-04/009-microsoft-echoleak-zero-click-prompt-injection.html)
- [Later technical analysis — EchoLeak (Reddy and Gujral, 2025-09-06)](https://arxiv.org/abs/2509.10540)
- [AIDEFEND SecureFlow — EchoLeak: Zero-Click Prompt Injection Targeting M365 Copilot for Data Exfiltration](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0059-echoleak-m365-copilot-data-exfiltration)
- [Aim Labs / Cato AI Labs — original EchoLeak disclosure by Itay Ravia](https://www.catonetworks.com/blog/breaking-down-echoleak/)
- [Microsoft Security — EchoLeak fixed-state confirmation](https://www.microsoft.com/en-us/security/security-insider/emerging-trends/ai-application-security-considerations-for-organizations)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
