# LiteLLM Enterprise proxy unauthenticated file read leaks master key

**Date:** 2026-10-27

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: BerriAI LiteLLM proxy (pip litellm) before 1.103.10, 1.104.8, 1.105.6 or 1.106.5 on the respective branches, running with an Enterprise license active; unauthenticated requests to any LLM route; open-source deployments without a license are stated as not affected.

**Outside boundary:** This is a repository maintainer advisory (GHSA-w4c7-34wj-hqm8); the global GitHub Advisory Database path returned 404 on 2026-10-28, and the advisory listed no CVE when read on that date. VulnCheck assigned CVE-2026-145672 (published 2026-12-06), and the advisory, last updated on 2026-12-23, now lists that CVE ID. As read on 2026-12-24, VulnCheck's advisory page for CVE-2026-145672 says the advisory is in the VulnCheck KEV (known exploited vulnerabilities) database, but names no attacker, victim or date. The maintainer advisory does not mention exploitation, and the CISA entry in the CVE record, dated 2026-12-07, lists Exploitation as none. The separate LiteLLM advisories for salt-key escalation (GHSA-7hp6-4w63-5g45) and internal_user_viewer file read (GHSA-g5ff-637f-6q2m) are separate records; the reflected XSS in /sso/debug/callback (GHSA-hhww-mrg2-969h) is a dashboard web flaw listed only as related. The advisory does not link this issue to the LiteLLM 1.107.0 release compromise.

## Observation

The LiteLLM maintainers' repository advisory states that an unauthenticated request to any LLM route on an Enterprise-licensed proxy could make the proxy read a local file and send its contents to an attacker-chosen URL. Reading /proc/self/environ exposes LITELLM_MASTER_KEY and provider API keys, giving full proxy admin access and, in some configurations, code execution as root. Discovery is credited to Dylan Ong (Karmasec) and Cyrill Bannwart (Compass Security). VulnCheck assigned CVE-2026-145672 (published 2026-12-06), which lists LiteLLM before 1.103.10 and the 1.104.x, 1.105.x and 1.106.x lines before 1.104.8, 1.105.6 and 1.106.5 as affected on Enterprise-licensed proxies, classifies the flaw as CWE-73 and publishes CVSS 3.1 10.0 and CVSS 4.0 10.0. VulnCheck's advisory page states that the advisory is in its database of known exploited vulnerabilities, without naming an attacker, victim or date; the CISA entry in the CVE record, dated 2026-12-07, lists Exploitation as none.

### Observed or reported sequence

1. An unauthenticated attacker sends a request to an LLM route on an Enterprise-licensed LiteLLM proxy; the advisory's edge mitigation blocks request bodies containing callback-related keys such as standard_callback_dynamic_params.
2. The proxy reads a local file such as /proc/self/environ and POSTs its contents to an attacker-controlled token endpoint.
3. The leaked master key grants full proxy admin access; the advisory states this can lead to root code execution in some configurations.

### Controls reported as holding

- The advisory lists patched releases 1.103.10, 1.104.8, 1.105.6 and 1.106.5; patched releases are not assessed here.

## Related records

- Related record: [litellm-salt-key-proxy-admin-escalation-cve-2026-114612](../litellm-salt-key-proxy-admin-escalation-cve-2026-114612/README.md)
- Related record: [litellm-internal-user-viewer-vertex-credentials-file-read-ghsa-g5ff-637f-6q2m](../litellm-internal-user-viewer-vertex-credentials-file-read-ghsa-g5ff-637f-6q2m/README.md)
- Related record: [litellm-1-107-0-agent-platform-key-release-compromise](../litellm-1-107-0-agent-platform-key-release-compromise/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Advisory. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 149 flows, fetched 2026-10-28) or in MITRE ATLAS v2026.09 (dist/v6/ATLAS-2026.09.yaml, fetched 2026-10-28). The reviewed sources do not supply an assessment of record or a confirmed incident for this boundary; VulnCheck's advisory page says the advisory is in the VulnCheck KEV database but describes no incident, and the KEV entry itself requires a VulnCheck account and is not a source for this record. The candidate routes (Cn-1, Cn-2) admit only assessment_of_record, incident and secureflow/atlas evidence; an advisory and its proof of concept do not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **6.3–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.8. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-5):** Skipped or mostly failed. The proxy protects access with a master key, yet a request with no authentication on any LLM route still triggered the file read. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-w4c7-34wj-hqm8): BerriAI LiteLLM repository advisory GHSA-w4c7-34wj-hqm8 (published 2026-10-27): Summary, Mitigations, Credit; affected ranges \<1.103.10, \<1.104.8, \<1.105.6, \<1.106.5.
- **Reach:** Anyone. An unauthenticated request to any LLM route on an Enterprise-licensed proxy is enough. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-w4c7-34wj-hqm8): BerriAI LiteLLM repository advisory GHSA-w4c7-34wj-hqm8 (published 2026-10-27): Summary, Mitigations, Credit; affected ranges \<1.103.10, \<1.104.8, \<1.105.6, \<1.106.5.
- **Impact:** Full control. The maintainers state that the file read exposes the master key and provider keys, giving full admin access to the proxy, and that in some configurations the attacker can then run arbitrary Python code as root. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-w4c7-34wj-hqm8): BerriAI LiteLLM repository advisory GHSA-w4c7-34wj-hqm8 (published 2026-10-27): Summary, Mitigations, Credit; affected ranges \<1.103.10, \<1.104.8, \<1.105.6, \<1.106.5.
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [BerriAI LiteLLM repository security advisory GHSA-w4c7-34wj-hqm8 — Unauthenticated file read leaks master key on Enterprise proxy (2026-10-27)](https://github.com/BerriAI/litellm/security/advisories/GHSA-w4c7-34wj-hqm8)
- [BerriAI LiteLLM repository security advisory GHSA-hhww-mrg2-969h — Reflected XSS in /sso/debug/callback (related dashboard flaw, not assessed)](https://github.com/BerriAI/litellm/security/advisories/GHSA-hhww-mrg2-969h)
- [CVE-2026-145672 record (CNA VulnCheck, published 2026-12-06; CISA ADP SSVC entry dated 2026-12-07)](https://cveawg.mitre.org/api/cve/CVE-2026-145672)
- [VulnCheck advisory — BerriAI LiteLLM before 1.103.10 Unauthenticated File Read on Enterprise Proxy (dated 12/6/2026; in the VulnCheck KEV database as read 2026-12-24)](https://www.vulncheck.com/advisories/berriai-litellm-before-1.103.10-unauthenticated-file-read-on-enterprise-proxy)
- [VulnCheck KEV product page — describes VulnCheck KEV as a collection of known exploited vulnerabilities (read 2026-12-24)](https://www.vulncheck.com/kev)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
