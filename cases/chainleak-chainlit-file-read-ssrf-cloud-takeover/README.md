# ChainLeak Shows How AI Framework Helper APIs Can Expose Prompts, Files, and Cloud Keys

**Date:** 2026-07-06

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** The demonstrated Chainlit and optional cache paths do not establish one assessed application architecture.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

Zafran reported separate Chainlit file-read and server-side request-forgery weaknesses, plus cross-user prompt-cache exposure when the affected LangChain cache configuration is used. The file-read proof of concept required an authenticated caller. Internal-service and cloud-metadata access through SSRF, including IMDSv1 paths, depends on deployment reachability and configuration; disclosed secrets could enable further cloud access, but a completed cloud takeover is not established by these findings.

## Scoring disposition

Missing for admission: Actual application model/tool architecture; Which CVE and configuration applied to one assessed deployment.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.3–6.9** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. The element update endpoint checked only that the element type was custom and never validated the path field, so any server file was copied into the caller's session. [Source](https://www.zafran.io/resources/chainleak-critical-ai-framework-vulnerabilities-expose-data-enable-cloud-takeover): ChainLeak report: authenticated file read, SSRF and Cloud Access demonstrations
- **Reach:** Account or added item. The file-read proof of concept required an authenticated caller. [Source](https://www.zafran.io/resources/chainleak-critical-ai-framework-vulnerabilities-expose-data-enable-cloud-takeover): ChainLeak report: authenticated file read, SSRF and Cloud Access demonstrations
- **Impact:** Data or action. The file-read proof of concept exposed local files on the server. [Source](https://www.zafran.io/resources/chainleak-critical-ai-framework-vulnerabilities-expose-data-enable-cloud-takeover): ChainLeak report: authenticated file read, SSRF and Cloud Access demonstrations
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND in Action brief — ChainLeak Shows How AI Framework Helper APIs Can Expose Prompts, Files, and Cloud Keys (2026-07-06)](https://aidefendlabs.com/en/aia/2026-07/008-chainleak-chainlit-file-read-ssrf-cloud-takeover.html)
- [Zafran Labs — ChainLeak: Critical AI Framework Vulnerabilities Expose Data, Enable Cloud Takeover, Gal Zaban & Ido Shani (2026-01-20)](https://www.zafran.io/resources/chainleak-critical-ai-framework-vulnerabilities-expose-data-enable-cloud-takeover)
- [AIDEFEND SecureFlow — ChainLeak: Chainlit File Read and SSRF to Cloud Exposure](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0015-chainleak-chainlit-file-read-ssrf-cloud-takeover)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
