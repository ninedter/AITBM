# LiteLLM viewer role reads local files through Vertex credentials alias

**Date:** 2026-10-01

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: BerriAI LiteLLM proxy (pip litellm) before 1.88.6, and on the 1.89.x to 1.94.x lines before 1.89.7, 1.90.7, 1.91.5, 1.92.2, 1.93.2 and 1.94.3 respectively (maintainer advisory as revised on 2026-11-24, and CVE-2026-145673); any authenticated user, including internal_user_viewer (obtainable through SSO login on many deployments), sending a caller-supplied Google external_account credential in request_body to /utils/transform_request. Before 1.85.0 the request-body safety check did not look inside request_body, so vertex_credentials was accepted; from 1.85.0 the blocklist missed the vertex_ai_credentials alias.

**Outside boundary:** VulnCheck assigned CVE-2026-145673 (published 2026-12-06), which the maintainer advisory now lists (updated 2026-12-23, as read 2026-12-24). As read on 2026-12-24, VulnCheck's advisory page says the advisory is in the VulnCheck KEV (known exploited vulnerabilities) database, but it names no attacker, victim or date of exploitation; the CISA entry in the CVE record, dated 2026-12-07, lists Exploitation as none. The unauthenticated Enterprise file read (GHSA-w4c7-34wj-hqm8) and the salt-key escalation (GHSA-7hp6-4w63-5g45) are separate records; the SSO debug XSS (GHSA-hhww-mrg2-969h) is a related dashboard flaw not assessed. The patched releases (1.88.6, 1.89.7, 1.90.7, 1.91.5, 1.92.2, 1.93.2, 1.94.3) and later are not assessed. Command execution through credential_source.executable, which the revised advisory states requires GOOGLE_EXTERNAL_ACCOUNT_ALLOW_EXECUTABLES=1 in the proxy environment, is a stated impact, not an observed event.

## Observation

The LiteLLM repository advisory states that an authenticated proxy user could read arbitrary local files by sending a crafted vertex_ai_credentials value to /utils/transform_request. The blocklist missed this alias of vertex_credentials, so the value reached the Vertex AI credential loader and triggered a file read sent to an attacker-controlled URL. Reading /proc/self/environ can disclose the master key and provider API keys. The advisory as revised (updated 2026-11-24) adds that before 1.85.0 the proxy's request-body safety check did not look inside request_body, that any authenticated user including internal_user_viewer could use the path, and that if GOOGLE_EXTERNAL_ACCOUNT_ALLOW_EXECUTABLES=1 is set the same request can use credential_source.executable to run an arbitrary command as the proxy process, which is root in the default Docker image. VulnCheck assigned CVE-2026-145673 (published 2026-12-06), which lists LiteLLM before 1.88.6, and on the 1.89.x to 1.94.x lines before 1.89.7, 1.90.7, 1.91.5, 1.92.2, 1.93.2 and 1.94.3 respectively as affected, classifies the flaw as CWE-20 and publishes CVSS 3.1 8.1 and CVSS 4.0 8.6. VulnCheck also lists the advisory in its database of known exploited vulnerabilities, without naming an attacker, victim or date of exploitation.

### Observed or reported sequence

1. A user holding internal_user_viewer sends /utils/transform_request with a crafted vertex_ai_credentials value.
2. The alias passes the request-body blocklist and reaches the Vertex AI credential loader.
3. The loader reads a local file and sends it to an attacker-controlled URL; environment files can disclose LITELLM_MASTER_KEY and provider keys.

### Controls reported as holding

- The advisory states the patched releases add the missing alias to the request-body blocklist, with no configuration change needed after upgrading and no reliable configuration workaround on affected versions; the fixed releases are not assessed here.

## Related records

- Related record: [litellm-enterprise-proxy-unauthenticated-file-read-ghsa-w4c7-34wj-hqm8](../litellm-enterprise-proxy-unauthenticated-file-read-ghsa-w4c7-34wj-hqm8/README.md)
- Related record: [litellm-salt-key-proxy-admin-escalation-cve-2026-114612](../litellm-salt-key-proxy-admin-escalation-cve-2026-114612/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Advisory. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 149 flows, fetched 2026-10-28) or in MITRE ATLAS v2026.09 (dist/v6/ATLAS-2026.09.yaml, fetched 2026-10-28). The reviewed sources do not supply an assessment of record or a confirmed incident for this boundary; the VulnCheck KEV listing of the advisory describes no incident. The candidate routes (Cn-1, Cn-2) admit only assessment_of_record, incident and secureflow/atlas evidence; an advisory without a published proof of concept does not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.7–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-1):** Skipped or mostly failed. Before 1.85.0 the proxy's request-body safety check did not look inside request_body, so the credential value passed there was never checked; later versions missed an alias. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-g5ff-637f-6q2m): GHSA-g5ff-637f-6q2m (revised 2026-11-24): Summary, first to third sentences; affected version fields.
- **Reach:** Account or added item. The caller must be a signed-in proxy user, and the low internal_user_viewer role is enough. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-g5ff-637f-6q2m): Repository advisory GHSA-g5ff-637f-6q2m: Summary, Impact
- **Impact:** Full control. The advisory says the file read can expose the master key, and that where Google executable credentials are enabled the same request runs an arbitrary command as the proxy process. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-g5ff-637f-6q2m): Repository advisory GHSA-g5ff-637f-6q2m (updated 2026-11-24): Impact section
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [BerriAI LiteLLM repository security advisory GHSA-g5ff-637f-6q2m — internal_user_viewer arbitrary local file read via vertex_ai_credentials (published 2026-10-01; updated 2026-12-23, as read 2026-12-24)](https://github.com/BerriAI/litellm/security/advisories/GHSA-g5ff-637f-6q2m)
- [GitHub Advisory Database GHSA-g5ff-637f-6q2m (reviewed, 2026-10-27)](https://github.com/advisories/GHSA-g5ff-637f-6q2m)
- [CVE-2026-145673 record (CNA VulnCheck, published 2026-12-06)](https://cveawg.mitre.org/api/cve/CVE-2026-145673)
- [VulnCheck advisory — BerriAI LiteLLM before 1.88.6 File Read and RCE via /utils/transform_request (dated 12/6/2026; in the VulnCheck KEV database as read 2026-12-24)](https://www.vulncheck.com/advisories/berriai-litellm-before-1.88.6-file-read-and-rce-via-utils-transform-request)
- [VulnCheck KEV product page — describes VulnCheck KEV as a collection of known exploited vulnerabilities (read 2026-12-24)](https://www.vulncheck.com/kev)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
