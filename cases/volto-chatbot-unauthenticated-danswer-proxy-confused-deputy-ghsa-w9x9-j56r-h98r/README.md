# volto-chatbot proxy forwards unauthenticated requests to the Danswer RAG API with service credentials

**Date:** 2026-06-25

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: @eeacms/volto-chatbot 2.0.3 and earlier (fixed 2.0.4); Volto add-on Express middleware registered on **/_v1_da/** for every HTTP method with no authentication guard, forwarding the attacker-supplied path to ${DANSWER_URL}/api and attaching the configured DANSWER_API_KEY bearer token or cached Danswer login cookie.

**Outside boundary:** The Danswer (RAG chat) backend itself is not assessed; what an attacker can reach depends on the rights of the configured service account. The reproduction used a mock Danswer server that echoes requests, so no real Danswer data access, user deletion or victim deployment is established. No CVE is listed and no exploitation in the wild is stated.

## Observation

The maintainer-published advisory states that the volto-chatbot middleware accepts unauthenticated requests on any /_v1_da/ path and proxies them, with any method and sub-path, to the configured Danswer API while attaching the server-side Danswer API key or session cookie. The reporter's Docker harness showed an unauthenticated POST to an admin-only Danswer endpoint arriving upstream with the server's bearer token. Release 2.0.4 is listed as patched.

### Observed or reported sequence

1. An unauthenticated network client sends a request to /_v1_da/\<any Danswer API path\> on the Volto server.
2. The middleware rewrites the path to the Danswer /api endpoint without an allowlist or method restriction.
3. The request is dispatched with the server's Danswer API key or session cookie, and the response is returned to the client.

### Controls reported as holding

- Release 2.0.4 is listed as the patched version; the fixed release is not assessed here.

## Scoring disposition

Cn-1, Cn-5 remain unscored. Evidence classification: Advisory. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 154 flows, fetched 2026-11-01) or in MITRE ATLAS v2026.09 (dist/v6/ATLAS-2026.09.yaml, fetched 2026-11-01). The reviewed sources do not supply an assessment of record or a confirmed incident for this boundary. The candidate routes (Cn-1, Cn-5) admit only assessment_of_record, incident and secureflow/atlas evidence; an advisory and its proof of concept do not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **5.0–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.5. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-5):** No effective control. The proxy has no authentication guard, path allowlist or method restriction on any request it forwards to the Danswer API. [Source](https://github.com/eea/volto-chatbot/security/advisories/GHSA-w9x9-j56r-h98r): GHSA-w9x9-j56r-h98r: Summary and Details
- **Reach:** Anyone. Any network client can send requests to the proxy path without signing in. [Source](https://github.com/eea/volto-chatbot/security/advisories/GHSA-w9x9-j56r-h98r): GHSA-w9x9-j56r-h98r: Summary and Details
- **Impact:** Data or action. In the test, an unauthenticated admin user-deletion request reached a mock Danswer server carrying the server's own bearer token. [Source](https://github.com/eea/volto-chatbot/security/advisories/GHSA-w9x9-j56r-h98r): GHSA-w9x9-j56r-h98r: PoC section, mock server output
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [eea/volto-chatbot repository security advisory GHSA-w9x9-j56r-h98r — Unauthenticated Danswer API Confused Deputy Proxy in @eeacms/volto-chatbot (published 2026-06-25)](https://github.com/eea/volto-chatbot/security/advisories/GHSA-w9x9-j56r-h98r)
- [GitHub Advisory Database GHSA-w9x9-j56r-h98r (reviewed and published to the database 2026-10-29)](https://github.com/advisories/GHSA-w9x9-j56r-h98r)
- [eea/volto-chatbot release 2.0.4](https://github.com/eea/volto-chatbot/releases/tag/2.0.4)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
