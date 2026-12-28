# MLflow webhook redirect permits unauthenticated full-read SSRF against internal/metadata targets; credential theft is a potential impact.

**Date:** 2026-08-24

**Purpose:** Public evidence and assessment boundary

**Status:** not-scorable

## Scope

**Assessed system:** The tracking-server webhook weakness is established; a deployed model or inference architecture is not.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

The MLflow repository advisory reproduces an unauthenticated 302 redirect that returns data from a local test service. The repository advisory, global advisory and CNA record all list \>=3.10.0 and \<3.15.0. Both advisories identify 3.15.0 as patched and describe a separate method-preserving redirect write path. All three records now score it 8.6 (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:N). September follow-up hardening addresses IPv6-transition bypasses and recommends 3.16.0 or later on affected networks. The reproduction used substitute local secrets and does not demonstrate theft from a deployed cloud account.

## Scoring disposition

Retained as unscored context for the disclosed path. Missing for admission: Deployed AI application and model architecture; Affected webhook exposure in one assessed system.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.8–7.5** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-1):** Control beaten. The webhook test checked that the address was public, but a redirect that was not checked again led the server to an internal address. [Source](https://github.com/mlflow/mlflow/security/advisories/GHSA-7gwp-5pfp-969j): Summary; Details; PoC; Redirect variants; Fix
- **Reach:** Anyone. The advisory reproduces the request without any authentication. [Source](https://github.com/mlflow/mlflow/security/advisories/GHSA-7gwp-5pfp-969j): Summary; Details; PoC; Redirect variants; Fix
- **Impact:** Data or action. The reproduction returned the response body of an internal test service, which held substitute secrets, to the caller. [Source](https://github.com/mlflow/mlflow/security/advisories/GHSA-7gwp-5pfp-969j): Summary; Details; PoC; Redirect variants; Fix
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND in Action — MLflow Webhook Redirects Turn a Public URL into Full-Read SSRF](https://aidefendlabs.com/en/aia/2026-08/014-mlflow-ssrf-cloud-metadata-credential-theft.html)
- [Primary source — Unauthenticated full-read SSRF in MLflow webhook delivery (GHSA-7gwp-5pfp-969j), 2026-08-02](https://github.com/mlflow/mlflow/security/advisories/GHSA-7gwp-5pfp-969j)
- [CISA Known Exploited Vulnerabilities catalog — CVE-2026-64849 added 2026-08-19](https://github.com/cisagov/kev-data/blob/develop/known_exploited_vulnerabilities.json)
- [AIDEFEND SecureFlow — MLflow Unauthenticated Webhook Redirect to Full-Read SSRF](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0029-mlflow-unauthenticated-ssrf-cloud-credentials)
- [Current global GHSA/CVE-2026-64849 record (updated 2026-12-08)](https://github.com/advisories/GHSA-7gwp-5pfp-969j)
- [CVE Services CNA record — CVE-2026-64849](https://cveawg.mitre.org/api/cve/CVE-2026-64849)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
