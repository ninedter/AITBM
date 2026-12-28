# DifyTap Turns Multi-Tenant AI App Plumbing Into a Data Exposure Problem

**Date:** 2026-07-06

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Dify local and hosted paths, multiple APIs and version/fix windows in one report.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

Zafran described several distinct DifyTap findings involving trace data, Plugin Daemon APIs, cross-tenant file preview and same-tenant file identifiers, with path-specific authentication and fixes. The PDF preview route also parsed files with a PDFium version that Zafran says was vulnerable to CVE-2024-5846 until December 21, 2025; the report does not demonstrate malformed-PDF memory corruption or exploitation. These findings do not prove that all routes coexisted in one Dify release, and their impact depends on the route and deployed version. As read on 2026-12-24, VulnCheck's advisory page for CVE-2026-41948, the Plugin Daemon path, says the advisory is in the VulnCheck KEV (known exploited vulnerabilities) database; the page names no attacker, victim or date of exploitation. That listing covers CVE-2026-41948 only, not the trace flaw CVE-2026-41947 or the two file flaws, CVE-2026-41949 and CVE-2026-41950. The CISA entry in the CVE-2026-41948 record, dated 2026-05-18, lists Exploitation as poc.

## Scoring disposition

Missing for admission: One version/deployment and route-specific authorization trace; minimization necessity/control evidence.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.4–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-1):** Skipped or mostly failed. Dify's API service placed the caller-supplied filename (and tenant ID) into the internal Plugin Daemon URL without any restriction, so ../ sequences left the tenant's intended path. [Source](https://www.zafran.io/resources/difytap-zafran-discovers-how-attackers-can-silently-wiretap-ai-data-across-tenants-on-a-platform-powering-1m-apps): CVE-2026-41948, Plugin daemon, GET primitive: 'the backend does not enforce any limitations on the filename value'
- **Reach:** Anyone. The plugin icon endpoint used for the path traversal does not require login, so any machine with network access to the Dify instance can send the request. [Source](https://www.zafran.io/resources/difytap-zafran-discovers-how-attackers-can-silently-wiretap-ai-data-across-tenants-on-a-platform-powering-1m-apps): CVE-2026-41948, GET primitive: 'It does not enforce login at all, meaning that any machine with network access to the Dify instance can exploit it'
- **Impact:** Data or action. The traversal reaches private internal Plugin Daemon endpoints, returns their responses such as debug performance data to the caller, and can send requests into other tenants' daemon paths; the report calls the current impact limited. [Source](https://www.zafran.io/resources/difytap-zafran-discovers-how-attackers-can-silently-wiretap-ai-data-across-tenants-on-a-platform-powering-1m-apps): CVE-2026-41948, Impact: 'Those primitives grant access to internal, private endpoints in the Plugin Daemon ... primarily allowing access to debug/pprof for performance data'
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND in Action brief — DifyTap Turns Multi-Tenant AI App Plumbing Into a Data Exposure Problem (2026-07-06)](https://aidefendlabs.com/en/aia/2026-07/003-difytap-cross-tenant-ai-data-exposure.html)
- [Zafran — DifyTap: How Attackers Can Silently Wiretap AI Data Across Tenants (Ido Shani & Gal Zaban, 2026-06-22)](https://www.zafran.io/resources/difytap-zafran-discovers-how-attackers-can-silently-wiretap-ai-data-across-tenants-on-a-platform-powering-1m-apps)
- [AIDEFEND SecureFlow — DifyTap Cross-Tenant AI Data Exposure](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0010-difytap-cross-tenant-ai-data-exposure)
- [CVE Services — CVE-2026-41950 (same-tenant file UUID range)](https://cveawg.mitre.org/api/cve/CVE-2026-41950)
- [CVE Services — CVE-2026-41947 (trace configuration range)](https://cveawg.mitre.org/api/cve/CVE-2026-41947)
- [CVE Services — CVE-2026-41949 (FilePreview range)](https://cveawg.mitre.org/api/cve/CVE-2026-41949)
- [CVE Services — CVE-2026-41948 (Plugin Daemon affected range)](https://cveawg.mitre.org/api/cve/CVE-2026-41948)
- [Dify 1.14.2 release — tenant-scoped trace and FilePreview fixes](https://github.com/langgenius/dify/releases/tag/1.14.2)
- [Dify 1.15.0 release — Plugin Daemon fix](https://github.com/langgenius/dify/releases/tag/1.15.0)
- [Dify pull request 35796 — Plugin Daemon fix chronology](https://github.com/langgenius/dify/pull/35796)
- [VulnCheck advisory — Dify v1.14.1 Path Traversal via Plugin Daemon Internal API Access, CVE-2026-41948 (dated 5/18/2026; in the VulnCheck KEV database as read 2026-12-24)](https://www.vulncheck.com/advisories/dify-path-traversal-via-plugin-daemon-internal-api-access)
- [VulnCheck KEV product page — describes VulnCheck KEV as a collection of known exploited vulnerabilities (read 2026-12-24)](https://www.vulncheck.com/kev)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
