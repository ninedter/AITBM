# Ray DNS Rebinding: A Malicious Page Reaches the Local Jobs API

**Date:** 2026-08-24

**Purpose:** Public evidence and assessment boundary

**Status:** not-scorable

## Scope

**Assessed system:** A developer Ray Jobs API is affected; no served model or inference application is documented.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence. The CISA entry in the CVE record also references a Bitsight blog page on RondoDox botnet infrastructure, without stating how it relates to this CVE.

## Observation

The Ray advisory demonstrates a path from a web page opened in Firefox or Safari to the dashboard job API through DNS rebinding and a User-Agent check that could be bypassed. Its proof of concept ran a benign local program. CISA added CVE-2025-62593 to its Known Exploited Vulnerabilities catalog on August 17, 2026, and the CISA entry in the CVE record, dated August 18, 2026, lists Exploitation as active. The catalog entry names no attacker, victim or date of exploitation and does not say whether the browser path described here was used.

## Scoring disposition

Retained as unscored context for the disclosed path. Missing for admission: Affected AI deployment model/task; Architecture linking Jobs API to an assessed AI system.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **5.0–8.8** (Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.5. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-1):** Control beaten. The dashboard checked the User-Agent header to keep browsers out, but the check could be bypassed and DNS rebinding reached the job API. [Source](https://github.com/ray-project/ray/security/advisories/GHSA-q279-jhrf-cc6v): Summary; Details; PoC; What's going on?; Impact
- **Reach:** Anyone. The attack starts when a developer's browser opens a malicious page, with no account needed. [Source](https://github.com/ray-project/ray/security/advisories/GHSA-q279-jhrf-cc6v): Summary; Details; PoC; What's going on?; Impact
- **Impact:** Full control. The proof of concept submitted a job that ran a harmless local program on the developer's machine. [Source](https://github.com/ray-project/ray/security/advisories/GHSA-q279-jhrf-cc6v): Summary; Details; PoC; What's going on?; Impact
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND in Action — Ray DNS Rebinding: A Malicious Page Reaches the Local Jobs API](https://aidefendlabs.com/en/aia/2026-08/015-ray-dns-rebinding-api-remote-code-execution.html)
- [Primary source — Critical RCE against Ray developers via Safari and Firefox DNS rebinding (GHSA-q279-jhrf-cc6v), 2025-11-26](https://github.com/ray-project/ray/security/advisories/GHSA-q279-jhrf-cc6v)
- [AIDEFEND SecureFlow — Ray Browser DNS Rebinding to Unauthenticated Jobs API RCE](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0030-ray-api-dns-rebinding-cluster-rce)
- [CISA Known Exploited Vulnerabilities Catalog — CVE-2025-62593 entry (date added 2026-08-17; read 2026-12-24)](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2025-62593)
- [CVE-2025-62593 record (CNA GitHub_M, published 2025-11-26; CISA ADP entry dated 2026-08-18)](https://cveawg.mitre.org/api/cve/CVE-2025-62593)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
