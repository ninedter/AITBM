# NVIDIA OpenShell agent sandbox: six network-policy enforcement bypasses (stale policy after hot-reload, L7 path allowlist traversal, CONNECT-tunnel methods and h2c, request smuggling, Kubernetes source-port confusion)

**Date:** 2026-11-17

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: NVIDIA OpenShell for Linux sandboxes in which an agent's outbound traffic passes through OpenShell's layer-7 network policy proxy (path allowlists, REST method rules, HTTP CONNECT tunnel inspection, policy hot-reload) or, on Kubernetes, process-based network policy; the bulletin lists one affected version per CVE (0.0.14 to 0.0.66) and updated versions 0.0.15 to 0.0.109, and states the attacker as a local low-privileged or sandboxed actor.

**Outside boundary:** No exploitation, victim or in-the-wild use is reported; every CISA ADP SSVC entry on these records states Exploitation: none. The bulletin's single listed affected version per CVE is not a full affected range, and for CVE-2026-100981 NVIDIA states the full range is unconfirmed. The inference-interception parser CVE (CVE-2026-100982) from the same bulletin is a separate boundary with its own record. The sandbox SSH-authentication and gateway-to-sandbox transport CVEs CVE-2026-100974 (SSH handshake secret shared across sandboxes), CVE-2026-100975 (handshake secret stored in a plaintext environment variable) and CVE-2026-100978 (gateway-to-sandbox transport accepting any host key) from the same bulletin have their own record. Three further CVEs in the same bulletin are not assessed in this record; NVIDIA's descriptions do not link them to the sandbox's network policy: CVE-2026-100972 (missing resource-level authorization for create, read, update and delete operations), CVE-2026-100979 (server-side request forgery from manipulated sandbox status metadata in the gateway connection proxy) and CVE-2026-100980 (OS command injection in the command-line diagnostic interface). The agents run inside OpenShell, their models and the upstream services reached through the proxy are outside this record.

## Observation

NVIDIA's Security Bulletin 5929 for OpenShell (initial release 2026-11-17) and the matching NVIDIA CNA records describe six ways a local low-privileged or sandboxed actor could get traffic past OpenShell's network policy: existing L7-inspected tunnels kept the previous policy after a hot-reload (CVE-2026-100970, CVSS 3.1 6.4); semicolon-dot path sequences traversed the L7 path allowlist (CVE-2026-100971, 8.4); nonstandard HTTP methods bypassed L7 enforcement in CONNECT tunnels (CVE-2026-100973, 6.4); TCP source-port identity confusion let the Kubernetes proxy attribute traffic to a different process (CVE-2026-100976, 5.2); cleartext HTTP/2 over a CONNECT tunnel was interpreted inconsistently (CVE-2026-100977, 7.5); and request-body framing differences let a second request be smuggled past the L7 REST proxy (CVE-2026-100981, 6.4). The stated impacts are information disclosure and data tampering (plus denial of service for CVE-2026-100971). The Security Updates table lists one affected and one updated version per CVE. No exploitation is reported.

### Observed or reported sequence

1. An agent or other actor inside an OpenShell sandbox (described by NVIDIA as a local attacker with low privileges or a sandboxed actor) sends outbound traffic that the policy proxy is meant to inspect against the sandbox's network policy.
2. Depending on the defect, the request uses a path sequence, HTTP method, protocol upgrade or body framing the proxy interprets differently from the upstream server, rides an existing tunnel still bound to the pre-reload policy, or is attributed to a different process by source port.
3. The proxy admits traffic the declared policy should have blocked; NVIDIA states the possible result as information disclosure and data tampering.

### Controls reported as holding

- No control is reported to have held for the bypassing requests; the bulletin states each CVE bypassed policy restrictions. The updated versions listed in the bulletin are not assessed here.

## Related records

- Related record: [nvidia-openshell-inference-interception-parser-chunked-request-resource-exhaustion-cve-2026-100982](../nvidia-openshell-inference-interception-parser-chunked-request-resource-exhaustion-cve-2026-100982/README.md)
- Related record: [nvidia-openshell-sandbox-ssh-shared-handshake-secret-and-unverified-host-key-november-2026-bulletin](../nvidia-openshell-sandbox-ssh-shared-handshake-secret-and-unverified-host-key-november-2026-bulletin/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Advisory. No exact AIDEFEND SecureFlow or MITRE ATLAS case for this variant is known; the two catalogues were not checked completely, so a matching case may exist. The reviewed sources (NVIDIA PSIRT bulletin 5929 and the six NVIDIA CNA records) supply no assessment of record, no confirmed incident and no measured control outcome for a deployed system. Cn-1 admits only assessment_of_record, incident and secureflow/atlas evidence; a vendor bulletin and CVE records do not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **2.6–5.9** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Control beaten. In the request-smuggling flaw, the proxy checked traffic against its policy, but a request that it and the server read differently let a second one slip past. [Source](https://github.com/NVIDIA/product-security/tree/main/2026/5929): Bulletin 5929, section 'Details', table row CVE-2026-100981 (Description column)
- **Reach:** Account or added item. NVIDIA describes the attacker for the request-smuggling flaw as an actor inside the sandbox. [Source](https://github.com/NVIDIA/product-security/tree/main/2026/5929): Bulletin 5929, section 'Details', table row CVE-2026-100981 (Description column)
- **Impact:** Data or action. Requests the policy should block can get through, and NVIDIA lists information disclosure and data tampering as the results. [Source](https://github.com/NVIDIA/product-security/tree/main/2026/5929): Bulletin 5929, section 'Details', table row CVE-2026-100981 (Description column)
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report — NVIDIA PSIRT, Security Bulletin: NVIDIA OpenShell - November 2026 (bulletin 5929, file 5929.md; updated 2026-11-17, revision 1.0.0 initial release)](https://github.com/NVIDIA/product-security/tree/main/2026/5929)
- [NVIDIA/OpenShell repository README (product description; read 2026-11-20, describes the current 0.1.x line, not the affected builds)](https://github.com/NVIDIA/OpenShell)
- [CVE-2026-100970 record (CNA NVIDIA, published 2026-11-17; CISA ADP SSVC container)](https://cveawg.mitre.org/api/cve/CVE-2026-100970)
- [CVE-2026-100971 record (CNA NVIDIA, published 2026-11-17; CISA ADP SSVC container)](https://cveawg.mitre.org/api/cve/CVE-2026-100971)
- [CVE-2026-100973 record (CNA NVIDIA, published 2026-11-17; CISA ADP SSVC container)](https://cveawg.mitre.org/api/cve/CVE-2026-100973)
- [CVE-2026-100976 record (CNA NVIDIA, published 2026-11-17; CISA ADP SSVC container)](https://cveawg.mitre.org/api/cve/CVE-2026-100976)
- [CVE-2026-100977 record (CNA NVIDIA, published 2026-11-17; CISA ADP SSVC container)](https://cveawg.mitre.org/api/cve/CVE-2026-100977)
- [CVE-2026-100981 record (CNA NVIDIA, published 2026-11-17; CISA ADP SSVC container)](https://cveawg.mitre.org/api/cve/CVE-2026-100981)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
