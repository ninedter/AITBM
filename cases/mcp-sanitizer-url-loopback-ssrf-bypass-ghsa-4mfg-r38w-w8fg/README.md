# mcp-sanitizer URL check lets localhost-with-port and bracketed IPv6 loopback through

**Date:** 2026-06-25

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: mcp-sanitizer (npm) 1.3.3 and earlier (fixed 1.4.0); validateURLLocation() reached from the Express middleware for web_fetch and web_scraper MCP tool parameters, in an application that trusts the sanitized URL and fetches it.

**Outside boundary:** The sanitizer is a library; impact depends on a consumer application that relies on its output before making outbound requests. The file-path sanitizer bypass in the same release is a separate record. No CVE is listed, no victim deployment is identified and no exploitation is stated.

## Observation

The maintainer-published advisory states that the URL check skipped its localhost block whenever an explicit port was present, and that bracketed IPv6 hostnames such as [::1] and [fe80::1] never matched the loopback and link-local checks. Attacker-chosen URLs aimed at internal services therefore passed as sanitized. Both bugs are on the default path; 1.4.0 is listed as patched.

### Observed or reported sequence

1. An MCP client sends a web_fetch or web_scraper call with a URL such as http://localhost:8080/ or http://[::1]:8080/.
2. validateURLLocation() returns the URL as unblocked.
3. The consumer application fetches the internal service and returns its response.

### Controls reported as holding

- Release 1.4.0 is listed as patched; the fixed release is not assessed here.

## Related records

- Related record: [mcp-sanitizer-file-path-user-home-absolute-paths-ghsa-7w82-6f9j-v9jp](../mcp-sanitizer-file-path-user-home-absolute-paths-ghsa-7w82-6f9j-v9jp/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Advisory. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 154 flows, fetched 2026-11-01) or in MITRE ATLAS v2026.09 (dist/v6/ATLAS-2026.09.yaml, fetched 2026-11-01). The reviewed sources do not supply an assessment of record or a confirmed incident for this boundary. The candidate routes (Cn-1, Cn-8) admit only assessment_of_record, incident and secureflow/atlas evidence; an advisory and its proof of concept do not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.9–7.9** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Control beaten. The URL check blocks plain localhost addresses, but adding a port number or using a bracketed IPv6 address got past it. [Source](https://github.com/starman69/mcp-sanitizer/security/advisories/GHSA-4mfg-r38w-w8fg): GHSA-4mfg-r38w-w8fg, sections 'Summary' and 'Details'
- **Reach:** Anyone. The advisory says exploitation needs no authentication or user interaction and is typically done by an unauthenticated network attacker; its vector is network with no privileges. [Source](https://github.com/starman69/mcp-sanitizer/security/advisories/GHSA-4mfg-r38w-w8fg): GHSA-4mfg-r38w-w8fg: Impact section, first and last paragraphs; Severity, CVSS 3.1 vector AV:N/PR:N/UI:N
- **Impact:** Data or action. The maintainer advisory states that a URL which passes the check can reach internal services and leak their responses; its proof of concept expects a mock internal service to return a test secret. [Source](https://github.com/starman69/mcp-sanitizer/security/advisories/GHSA-4mfg-r38w-w8fg): GHSA-4mfg-r38w-w8fg, Summary (last sentence), PoC 'Expected output', Impact (Consequences)
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [starman69/mcp-sanitizer repository security advisory GHSA-4mfg-r38w-w8fg — URL sanitizer allows localhost/IPv6 loopback SSRF bypass via explicit port or bracketed IPv6 (published 2026-06-25)](https://github.com/starman69/mcp-sanitizer/security/advisories/GHSA-4mfg-r38w-w8fg)
- [GitHub Advisory Database GHSA-4mfg-r38w-w8fg (reviewed, published 2026-10-28)](https://github.com/advisories/GHSA-4mfg-r38w-w8fg)
- [starman69/mcp-sanitizer release v1.4.0](https://github.com/starman69/mcp-sanitizer/releases/tag/v1.4.0)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
