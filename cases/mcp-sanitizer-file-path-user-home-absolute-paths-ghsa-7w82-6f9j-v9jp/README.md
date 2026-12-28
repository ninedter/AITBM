# mcp-sanitizer file-path check treats any path under the Linux or macOS home-directory prefix as safe

**Date:** 2026-06-25

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: mcp-sanitizer (npm) 1.3.3 and earlier (fixed 1.4.0); validateFilePath() reached from the Express middleware for file_reader and file_writer MCP tool parameters, whose hardcoded absolute-path allowlist includes the Linux and macOS home-directory prefixes, in an application that passes the sanitized path to a filesystem call.

**Outside boundary:** The sanitizer is a library; impact depends on a consumer application that reads or writes the returned path. The reporter's exfiltration used simulated SSH and AWS credential files in a test harness. The URL-sanitizer bypass in the same release is a separate record. No CVE is listed, no victim deployment is identified and no exploitation is stated.

## Observation

The maintainer-published advisory states that when an absolute path falls outside the configured safe roots, the validator still accepts it if it starts with /tmp/, /var/tmp/, the Linux or macOS home-directory prefix, so paths such as ~/.ssh/id_rsa and ~/.aws/credentials are returned as sanitized. The reporter's dynamic reproduction exfiltrated simulated key and credential files, each through a single HTTP POST. Release 1.4.0 is listed as patched.

### Observed or reported sequence

1. An MCP client sends a file_reader call whose file_path points into a user home directory.
2. validateFilePath() accepts the path because of the Linux or macOS home-directory prefix allowlist entry.
3. The consumer application reads the file and returns its contents.

### Controls reported as holding

- Release 1.4.0 is listed as patched; the fixed release is not assessed here.

## Related records

- Related record: [mcp-sanitizer-url-loopback-ssrf-bypass-ghsa-4mfg-r38w-w8fg](../mcp-sanitizer-url-loopback-ssrf-bypass-ghsa-4mfg-r38w-w8fg/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Advisory. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 154 flows, fetched 2026-11-01) or in MITRE ATLAS v2026.09 (dist/v6/ATLAS-2026.09.yaml, fetched 2026-11-01). The reviewed sources do not supply an assessment of record or a confirmed incident for this boundary. The candidate routes (Cn-1) admit only assessment_of_record, incident and secureflow/atlas evidence; an advisory and its proof of concept do not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.9–7.9** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Control beaten. The path check ran and blocked /etc/passwd, but its built-in allowlist accepted any home-directory path and did not look for sensitive folders such as .ssh. [Source](https://github.com/starman69/mcp-sanitizer/security/advisories/GHSA-7w82-6f9j-v9jp): GHSA-7w82-6f9j-v9jp (starman69/mcp-sanitizer), Details section
- **Reach:** Anyone. The advisory says an unauthenticated remote attacker can supply the path with no privileges and no user interaction, and its severity vector is network with no privileges. [Source](https://github.com/starman69/mcp-sanitizer/security/advisories/GHSA-7w82-6f9j-v9jp): GHSA-7w82-6f9j-v9jp, Summary and Impact sections; CVSS 3.1 vector in the advisory header.
- **Impact:** Data or action. In the reporter's container, requests for simulated SSH key and AWS credential files came back unblocked with their contents. [Source](https://github.com/starman69/mcp-sanitizer/security/advisories/GHSA-7w82-6f9j-v9jp): GHSA-7w82-6f9j-v9jp, PoC section: 'Observed results (Phase 2 dynamic reproduction)'
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [starman69/mcp-sanitizer repository security advisory GHSA-7w82-6f9j-v9jp — File Path Sanitizer Permits Arbitrary User-Home Absolute Paths (published 2026-06-25)](https://github.com/starman69/mcp-sanitizer/security/advisories/GHSA-7w82-6f9j-v9jp)
- [GitHub Advisory Database GHSA-7w82-6f9j-v9jp (reviewed, published 2026-10-28)](https://github.com/advisories/GHSA-7w82-6f9j-v9jp)
- [starman69/mcp-sanitizer release v1.4.0](https://github.com/starman69/mcp-sanitizer/releases/tag/v1.4.0)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
