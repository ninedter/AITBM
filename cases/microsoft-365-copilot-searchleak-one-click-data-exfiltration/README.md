# SearchLeak: How a Microsoft 365 Copilot Search Link Became a One-Click Data Exfiltration Path

**Date:** 2026-06-22

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** Microsoft 365 Copilot Enterprise Search in the pre-remediation state reported by Varonis (disclosed June 2026, fixed by Microsoft as CVE-2026-42824): specifically the handling of the Copilot Search q URL parameter, the streaming answer renderer, the client Content Security Policy allowlist, and the outbound image-fetch path that could be relayed through Bing image-search endpoints.

**Outside boundary:** Microsoft 365 Copilot surfaces and agent features outside the reported Enterprise Search path; tenant-specific DLP, permission and labeling settings not tested by Varonis; the Bing image-search service as a product; and the remediated state after CVE-2026-42824. Fairness metrics lack measurements and remain applicable UNKNOWN unless a separate applicability rule is met.

## Observation

Varonis demonstrated a crafted Enterprise Search link that made Copilot treat query text as instructions after a user click. The response briefly exposed a media URL to the browser before final sanitization; a permitted Bing image path carried a selected value toward an attacker endpoint. The test concerns the pre-fix Copilot search and rendering chain.

## Indicative result

Indicative ERS range: **2.1–10.0** (Low to Critical; no band is established), with evidence for 1 of 26 applicable sub-metrics. Midpoint 7.3. With no evidence the midpoint would be 9.2. The observed attack surface exposure (As 0.75) moves it. Unknown ORP dimensions and ACI are held at 1.00; the range does not vary them.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **3.8–7.5** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-8):** Control beaten. Final sanitization ran, but the streamed answer exposed the image URL to the browser first, and an allowed Bing address got past the content policy. [Source](https://www.varonis.com/blog/searchleak): Stage 2: Racing the guardrail; Stage 3: Making Bing do the dirty work
- **Reach:** Anyone. The victim only had to click a crafted Enterprise Search link whose query text Copilot followed as instructions. [Source](https://www.varonis.com/blog/searchleak): The three-link chain; Stage 1: P2P injection
- **Impact:** Data or action. In the demonstration, Copilot placed the title of an email from the victim's mailbox in an image address, and the attacker's server received that request. [Source](https://www.varonis.com/blog/searchleak): The full attack in practice; Stage 3: Making Bing do the dirty work
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND in Action — SearchLeak: How a Microsoft 365 Copilot Search Link Became a One-Click Data Exfiltration Path (research by Varonis)](https://aidefendlabs.com/en/aia/2026-06/005-microsoft-365-copilot-searchleak-one-click-data-exfiltration.html)
- [CVE Program published CNA record: CVE-2026-42824](https://cveawg.mitre.org/api/cve/CVE-2026-42824)
- [Primary source — SearchLeak: How We Turned M365 Copilot Into a One-Click Data Exfiltration Weapon (2026-06-15)](https://www.varonis.com/blog/searchleak)
- [AIDEFEND SecureFlow — SearchLeak: One-Click Data Exfiltration via Microsoft 365 Copilot](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0002-m365-copilot-searchleak-one-click-data-exfiltration)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
