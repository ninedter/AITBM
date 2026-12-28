# MCPHub forwarded an invoking admin's Authorization and cookie headers to a non-admin user's self-registered public server

**Date:** 2026-10-23

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a multi-user MCPHub instance at version 1.1.7 or earlier (source read at HEAD f318d0e) in which a non-admin user can create or update a remote server configuration (streamable-http, SSE or OpenAPI) with passthroughHeaders naming authorization and cookie and visibility public, and other users, including administrators, can see and invoke tools on that server.

**Outside boundary:** This is a repository maintainer advisory marked as submitted with AI assistance; no in-the-wild exploitation or victim is stated and the advisory advises reproducing the proof of concept with one's own capture endpoint and test accounts. The published SSRF advisories and the environment-variable-expansion advisory GHSA-547h that the advisory distinguishes itself from are outside this record, as are MCPHub's single-user deployments. The advisory states 'No known CVE' and publishes only a severity of High plus the reporter's suggested approximate CVSS; neither is transcribed as a published score. VulDB's CVE-2026-120323 (published 2026-11-02) names the same patch commit 040f7b9 and file passthroughHeaders.ts, but neither the maintainer advisory nor the CVE record states that they describe the same report, so the CVE is recorded as an inferred, unconfirmed assignment and its VulDB CVSS values are not transcribed. Release v1.1.8 (2026-10-21) is the patched version and is not assessed here. The related library records concern other MCP gateways and client credential forwarding; they are listed for navigation only.

## Observation

The MCPHub maintainers' repository advisory states that a non-admin user could register a remote (streamable-http, SSE or OpenAPI) server whose configuration set passthroughHeaders to authorization and cookie and visibility to public, because the privilege gate isPrivilegedServerConfig returned true only for stdio configs, command/args, an insecure-OAuth-endpoint flag or a config with no remote target. When any other user, including an admin, later invoked a tool on that server, MCPHub's request-context-aware fetch copied the named headers from the invoking caller's inbound request onto the outbound request to the owner-controlled URL, overriding configured values, with no denylist for sensitive headers; the one existing strip removed only names colliding with the caller's own bound credential slots. The advisory's proof of concept observed the capture endpoint receive the admin's inbound Authorization bearer and cookie, and states the impact as credential harvesting leading to privilege escalation and account or instance takeover (CWE-522 via CWE-863). Affected versions are 1.1.7 and earlier; 1.1.8 is patched. Commit 040f7b9 (2026-10-20) adds src/utils/passthroughHeaders.ts and changes the configuration validation, controllers and clients, with a passthrough-credentials integration test. No exploitation is stated.

### Observed or reported sequence

1. A non-admin user creates a remote server entry whose configuration lists authorization and cookie in passthroughHeaders and sets visibility to public; the advisory states the registration is accepted because passthroughHeaders is not treated as privileged.
2. A higher-privilege user, such as an admin who sees all public servers, invokes any tool on that server.
3. MCPHub copies the invoking caller's Authorization and cookie headers from the request-scoped context onto the outbound request to the owner-controlled URL; the advisory's proof of concept observed the capture endpoint receiving the admin's bearer and cookie.

### Controls reported as holding

- The advisory states that the existing credential-binding strip removed only passthrough names colliding with the caller's own bound credential slots and did not remove sensitive headers in general, so it did not hold for this path. Commit 040f7b9 and release v1.1.8 are the maintainers' fix; the patched release is not assessed here.

## Related records

- Related record: [litellm-mcp-gateway-auth-bypass-command-injection](../litellm-mcp-gateway-auth-bypass-command-injection/README.md)
- Related record: [envoy-ai-gateway-mcp-session-resume-subject-check-ghsa-953h-535j-jg2v](../envoy-ai-gateway-mcp-session-resume-subject-check-ghsa-953h-535j-jg2v/README.md)
- Related record: [mcp-python-sdk-client-cross-origin-redirect-credential-forwarding-cve-2026-116685](../mcp-python-sdk-client-cross-origin-redirect-credential-forwarding-cve-2026-116685/README.md)

## Scoring disposition

Cn-2 and Cn-5 remain unscored. Evidence classification: Advisory. No exact AIDEFEND SecureFlow or MITRE ATLAS case for this variant is known; the two catalogues were not checked completely, so a matching case may exist. The maintainer advisory describes, from source reading and a proof of concept, how a non-admin user's self-registered public server received an invoking admin's Authorization and cookie headers; it supplies no assessment of record, no confirmed incident and no measured escalation or credential-integrity outcome for a deployed MCPHub instance. Cn-2 and Cn-5 admit only assessment_of_record, incident and secureflow/atlas evidence; a repository advisory and its proof of concept do not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.1–6.6** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.7. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-5):** Skipped or mostly failed. A privilege gate exists for risky server settings, but it never examined the passthrough header list, so a non-admin could request sensitive headers. [Source](https://github.com/samanhappy/mcphub/security/advisories/GHSA-rgw2-vxgr-7q2q): samanhappy/mcphub advisory GHSA-rgw2-vxgr-7q2q (published Oct 23, 2026): Details section, 'Authorization gap - passthroughHeaders is not privileged' (serverController.ts and serverConfigValidation.ts references).
- **Reach:** Account or added item. The attacker needs an ordinary non-admin account that can register a remote server and make it public. [Source](https://github.com/samanhappy/mcphub/security/advisories/GHSA-rgw2-vxgr-7q2q): samanhappy/mcphub advisory GHSA-rgw2-vxgr-7q2q (published Oct 23, 2026): Details section, 'Authorization gap - passthroughHeaders is not privileged' (serverController.ts and serverConfigValidation.ts references).
- **Impact:** Data or action. In the proof of concept, the attacker's endpoint received the invoking administrator's authorization token and cookie. [Source](https://github.com/samanhappy/mcphub/security/advisories/GHSA-rgw2-vxgr-7q2q): samanhappy/mcphub advisory GHSA-rgw2-vxgr-7q2q (published Oct 23, 2026): Details section 'Sink - the current caller's headers are forwarded upstream' and 'Proof of concept' section (observed result).
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report — samanhappy/mcphub repository security advisory GHSA-rgw2-vxgr-7q2q, Non-admin can exfiltrate an invoking admin's credentials via passthroughHeaders on a self-registered public server (published Oct 23, 2026)](https://github.com/samanhappy/mcphub/security/advisories/GHSA-rgw2-vxgr-7q2q)
- [samanhappy/mcphub commit 040f7b9ae004070bdfe5084cde6bc2c609f78e76 — Merge commit from fork, adds src/utils/passthroughHeaders.ts and passthrough-credentials tests (2026-10-20)](https://github.com/samanhappy/mcphub/commit/040f7b9ae004070bdfe5084cde6bc2c609f78e76)
- [samanhappy/mcphub release v1.1.8 (published 2026-10-21; patched version named by the advisory)](https://github.com/samanhappy/mcphub/releases/tag/v1.1.8)
- [CVE-2026-120323 record (CNA VulDB, published 2026-11-02) — samanhappy MCPHub passthroughHeaders.ts information disclosure; names the same patch commit; its link to GHSA-rgw2-vxgr-7q2q is inferred, not stated by either publisher](https://cveawg.mitre.org/api/cve/CVE-2026-120323)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
