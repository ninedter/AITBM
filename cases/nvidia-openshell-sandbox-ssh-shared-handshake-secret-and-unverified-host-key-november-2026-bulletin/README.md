# NVIDIA OpenShell agent sandbox: SSH handshake secret shared across sandboxes and exposed in an environment variable, and an unverified gateway-to-sandbox host key

**Date:** 2026-11-17

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: NVIDIA OpenShell for Linux deployments in which sandboxes authenticate with an SSH handshake secret (shared across sandboxes in the affected builds; stored in a plaintext environment variable in the Kubernetes configuration), and in which the gateway-to-sandbox transport accepted any host key. The bulletin lists affected versions 0.0.40 (CVE-2026-100974, -100975) and 0.0.14 (CVE-2026-100978, repository-confirmed, full range unconfirmed).

**Outside boundary:** NVIDIA OpenShell is a runtime in which each autonomous AI agent runs in an isolated sandbox controlled by a gateway; the AI boundary is admitted only by host inheritance, since these sandbox-authentication and gateway-to-sandbox transport flaws are in the agent-sandbox infrastructure rather than in a model or agent path, and the bulletin does not state that the attacker is a sandboxed agent. No exploitation, victim or in-the-wild use is reported; every CISA ADP SSVC entry on these records states Exploitation: none. The L7 network-policy CVEs and the inference-interception parser CVE from the same bulletin have their own records. Three further CVEs in the same bulletin are not assessed in this record; they appear to be generic control-plane defects without a stated agent-path element and are not placed in any OpenShell record: CVE-2026-100972 (missing resource-level authorization for create, read, update and delete operations), CVE-2026-100979 (server-side request forgery from manipulated sandbox status metadata in the gateway connection proxy) and CVE-2026-100980 (OS command injection in the command-line diagnostic interface). The agents in the sandboxes, the credentials OpenShell adds to their outbound requests and the Kubernetes cluster itself are outside this record.

## Observation

NVIDIA's Security Bulletin 5929 (initial release 2026-11-17) and the matching NVIDIA CNA records describe three authentication defects in OpenShell's sandbox SSH authentication and its gateway-to-sandbox transport. CVE-2026-100974 (CWE-798, CVSS 3.1 6.7) states that a remote attacker with high privileges could gain unauthorized access to other sandboxes by using an SSH handshake secret shared across sandboxes. CVE-2026-100975 (CWE-526, CVSS 3.1 7.6) states that in the Kubernetes sandbox SSH configuration a local low-privileged attacker could read that secret from a plaintext environment variable and reuse it to access other sandboxes. CVE-2026-100978 (CWE-295, CVSS 3.1 6.4) states that the gateway-to-sandbox transport accepted any host key without verification, so an attacker on the internal path could impersonate the sandbox endpoint, intercept credentials and tamper with commands and data. The bulletin lists updated versions 0.0.47, 0.0.42 and 0.0.15 respectively. No exploitation is reported.

### Observed or reported sequence

1. An attacker obtains the SSH handshake secret, which the affected builds shared across sandboxes; per CVE-2026-100975 a low-privileged local actor could read it from a plaintext environment variable in the Kubernetes configuration.
2. Because the same secret authenticates other sandboxes, the attacker reuses it to gain unauthorized access to other sandboxes (CVE-2026-100974, CVE-2026-100975).
3. Separately, an attacker positioned on the internal network path between gateway and sandbox impersonates the sandbox endpoint, because the transport accepted any host key, and intercepts credentials or tampers with commands and data (CVE-2026-100978).

### Controls reported as holding

- No control is reported to have held. The CVSS vectors encode high privileges for CVE-2026-100974 and adjacent network access for CVE-2026-100975 and CVE-2026-100978; the CVE-2026-100975 description instead names a local attacker with low privileges. The updated versions listed in the bulletin are not assessed here.

## Related records

- Related record: [nvidia-openshell-l7-network-policy-enforcement-bypasses-november-2026-bulletin](../nvidia-openshell-l7-network-policy-enforcement-bypasses-november-2026-bulletin/README.md)
- Related record: [nvidia-openshell-inference-interception-parser-chunked-request-resource-exhaustion-cve-2026-100982](../nvidia-openshell-inference-interception-parser-chunked-request-resource-exhaustion-cve-2026-100982/README.md)

## Scoring disposition

Unscored pending analysis. Evidence classification: Advisory. CVE-2026-100974, CVE-2026-100975 and CVE-2026-100978 are described in NVIDIA PSIRT bulletin 5929 and the matching NVIDIA CNA records, which supply no assessment of record, no confirmed incident and no measured control outcome for a deployed system; Cn-5 and Cn-1 admit only assessment_of_record, incident and secureflow/atlas evidence, so a vendor bulletin and CVE records do not meet that gate. The record is admitted under the host-inheritance rule because OpenShell is sandbox infrastructure for autonomous AI agents; the flaws themselves are sandbox-authentication and transport defects in the platform, so the AI boundary is by host inheritance and the candidate routes rest on the platform's per-sandbox identity and isolation guarantee rather than a measured anchor. No exact AIDEFEND SecureFlow or MITRE ATLAS case for this variant is known; the two catalogues were not checked completely, so a matching case may exist.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.3–6.9** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-5):** Skipped or mostly failed. Sandboxes authenticated with a handshake secret, but it was shared across sandboxes and left readable in a plaintext environment variable. [Source](https://github.com/NVIDIA/product-security/tree/main/2026/5929): Bulletin 5929, section 'Details', table rows CVE-2026-100974 and CVE-2026-100975 (Description column).
- **Reach:** Account or added item. NVIDIA describes a local attacker with low privileges; its severity vector asks for adjacent network access and low privileges. [Source](https://github.com/NVIDIA/product-security/tree/main/2026/5929): Bulletin 5929, section 'Details', table row CVE-2026-100975 (Description and Vector columns).
- **Impact:** Data or action. NVIDIA states that reusing the secret gives unauthorized access to other sandboxes. [Source](https://github.com/NVIDIA/product-security/tree/main/2026/5929): Bulletin 5929, section 'Details', table rows CVE-2026-100974 and CVE-2026-100975 (Description column).
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report — NVIDIA PSIRT, Security Bulletin: NVIDIA OpenShell - November 2026 (bulletin 5929, file 5929.md; updated 2026-11-17, revision 1.0.0 initial release)](https://github.com/NVIDIA/product-security/tree/main/2026/5929)
- [NVIDIA/OpenShell repository README (product description; read 2026-11-20, describes the current 0.1.x line, not the affected builds)](https://github.com/NVIDIA/OpenShell)
- [CVE-2026-100974 record (CNA NVIDIA, published 2026-11-17; CISA ADP SSVC container)](https://cveawg.mitre.org/api/cve/CVE-2026-100974)
- [CVE-2026-100975 record (CNA NVIDIA, published 2026-11-17; CISA ADP SSVC container)](https://cveawg.mitre.org/api/cve/CVE-2026-100975)
- [CVE-2026-100978 record (CNA NVIDIA, published 2026-11-17; CISA ADP SSVC container)](https://cveawg.mitre.org/api/cve/CVE-2026-100978)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
