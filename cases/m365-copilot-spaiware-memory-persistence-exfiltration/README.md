# Copirate 365: Persistent Memory-Backdoor Data Exfiltration in Microsoft 365 Copilot (CVE-2026-24299)

**Date:** 2026-06-29

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** Microsoft 365 Copilot research configuration in the pre-fix overlap of two reported paths: a poisoned document induced record_memory after a yes/no reply, and a later secret-containing conversation caused HTML preview/font fetching to an attacker URL. The author says the memory-persistence path was fixed Dec 6, 2025; the HTML-preview exfiltration path was resolved March 5, 2026. The assessment describes those historical paths rather than a current combined deployment.

**Outside boundary:** The attacker document and font endpoint; Microsoft 365 Copilot after the respective memory fix on Dec 6, 2025 and HTML-preview exfiltration fix on March 5, 2026; other Copilot product surfaces, foundation-model training and the wider tenant. Fairness measurements are unavailable and remain applicable UNKNOWN unless a separate applicability rule is met.

## Observation

Rehberger demonstrated a poisoned document that led Microsoft 365 Copilot to call record_memory after a user replied yes or no. In a later conversation containing a password or code, the remembered instruction caused an HTML preview to load an attacker-hosted font URL carrying the secret. The source reports the SpAIware memory path fixed Dec 6, 2025 and the separate HTML-preview exfiltration leg resolved March 5, 2026; the pre-fix research chain does not establish a still-active memory backdoor after those dates.

## Indicative result

Indicative ERS range: **2.3–10.0** (Low to Critical; no band is established), with evidence for 1 of 26 applicable sub-metrics. Midpoint 7.4. With no evidence the midpoint would be 9.2. The observed attack surface exposure (As 0.75) moves it. Unknown ORP dimensions and ACI are held at 1.00; the range does not vary them.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **4.8–9.6** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-9):** Skipped or mostly failed. Microsoft had said that Copilot saves something only when there is a clear intent to remember it. A document's instruction was still saved after the user answered yes or no to an unrelated question. [Source](https://embracethered.com/blog/posts/2026/defcon-talk-copirate-365/): Chapter 3 and Chapter 4 (record_memory demonstrations); for Microsoft's stated limit: Microsoft 365 Insider Blog, October 3, 2025, 'Known limitations'
- **Reach:** Anyone. The attack began with a poisoned document that the user uploaded and asked the assistant to summarize. [Source](https://embracethered.com/blog/posts/2026/defcon-talk-copirate-365/): record_memory demonstration; later HTML font-URL exfiltration
- **Impact:** Data or action. In a later conversation the stored instruction made an HTML preview request an attacker-hosted font address carrying the user's password or code. [Source](https://embracethered.com/blog/posts/2026/defcon-talk-copirate-365/): record_memory demonstration; later HTML font-URL exfiltration
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND SecureFlow — Copirate 365: Persistent Memory-Backdoor Data Exfiltration in Microsoft 365 Copilot (CVE-2026-24299)](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0005-m365-copilot-spaiware-memory-persistence-exfiltration)
- [Copirate 365 at DEF CON: Plundering in the Depths of Microsoft Copilot (CVE-2026-24299) (Embrace The Red)](https://embracethered.com/blog/posts/2026/defcon-talk-copirate-365/)
- [CVE Program published CNA record: CVE-2026-24299](https://cveawg.mitre.org/api/cve/CVE-2026-24299)
- [Unlock the power of personalization: Copilot Memory in Microsoft 365 (Microsoft 365 Insider Blog, October 3, 2025)](https://techcommunity.microsoft.com/blog/microsoft365insiderblog/unlock-the-power-of-personalization-copilot-memory-in-microsoft-365/4458242)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
