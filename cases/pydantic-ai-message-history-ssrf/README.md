# Pydantic AI Shows How Message History Can Become Server-Side Fetch Authority

**Date:** 2026-08-05

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Maintainer advisory says replayed URL attachments may make an application server fetch untrusted internal/link-local addresses when affected history handling is used.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

Affected Pydantic AI applications accepting externally supplied message history could fetch attacker-chosen internal URLs. Two later maintainer advisories describe IPv6 bypasses of the fix that apply only where local URLs are allowed; no named deployment compromise is shown. Source update (2026-12-24): a further maintainer advisory, GHSA-5fj9-5pjw-vpwc (published 2026-11-04, updated 2026-12-03), states that the cloud-metadata blocklist checked for URL downloads, which applies even when local URLs are allowed, did not include Tencent Cloud's instance metadata address 169.254.0.23. It affects applications on Tencent Cloud that allow local URLs, and someone who can supply a URL the application downloads, for example through user input or model output, could have it fetch the metadata service that returns the instance's temporary role credentials. With local URLs disallowed, the default, the address is refused. The advisory lists pydantic-ai and pydantic-ai-slim 1.56.0 to 1.107.9 and 2.0.0b1 to 2.65.0 as affected and 1.107.10 and 2.66.0 as patched. No exploitation is stated.

## Scoring disposition

An ERS needs an observed internal fetch in an actual application, with its rules on allowed URLs. The advisory only describes how untrusted message history could trigger one.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **5.3–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** No effective control. The advisory says the download helper fetched URLs without validating that the target was a public address; address checks were first added by the fix. [Source](https://github.com/pydantic/pydantic-ai/security/advisories/GHSA-2jrp-274c-jhv3): Description; Technical Details of the Fix
- **Reach:** Anyone. The advisory says a user of a chat interface can submit a message with a file URL pointing to an internal resource, and its CVSS vector requires no privileges. [Source](https://github.com/pydantic/pydantic-ai/security/advisories/GHSA-2jrp-274c-jhv3): Attack Scenario; Severity: CVSS 3.1 vector AV:N/AC:L/PR:N/UI:N
- **Impact:** Data or action. The application server could be made to send requests to internal addresses chosen by the attacker. [Source](https://github.com/pydantic/pydantic-ai/security/advisories/GHSA-2jrp-274c-jhv3): Description; Affected versions; Fix
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND in Action — Pydantic AI Shows How Message History Can Become Server-Side Fetch Authority](https://aidefendlabs.com/en/aia/2026-08/007-pydantic-ai-message-history-ssrf.html)
- [Primary source — Server-Side Request Forgery (SSRF) in URL Download Handling](https://github.com/pydantic/pydantic-ai/security/advisories/GHSA-2jrp-274c-jhv3)
- [Pydantic AI maintainer advisory — IPv6-encoded cloud metadata bypass (GHSA-cqp8-fcvh-x7r3)](https://github.com/pydantic/pydantic-ai/security/advisories/GHSA-cqp8-fcvh-x7r3)
- [Pydantic AI maintainer advisory — additional IPv6 transition-form bypass (GHSA-cg7w-rg45-pc59)](https://github.com/pydantic/pydantic-ai/security/advisories/GHSA-cg7w-rg45-pc59)
- [Pydantic AI maintainer advisory — cloud-metadata guard does not block Tencent Cloud's metadata service, 169.254.0.23 (GHSA-5fj9-5pjw-vpwc, published 2026-11-04; updated 2026-12-03)](https://github.com/pydantic/pydantic-ai/security/advisories/GHSA-5fj9-5pjw-vpwc)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
