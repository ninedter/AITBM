# NVIDIA Triton Python Backend Unauthenticated RCE Chain

**Date:** 2026-07-07

**Purpose:** Public evidence and assessment boundary

**Status:** not-scorable

## Scope

**Assessed system:** Triton Python-backend weakness is observed without a specific served model or AI task.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

Wiz detailed an unauthenticated NVIDIA Triton Python-backend chain that disclosed a private shared-memory name and used the server's shared-memory registration interface to gain a backend IPC read/write primitive. The researchers described remote code execution and takeover as possible exploitation avenues but withheld the corresponding technical steps. The public evidence therefore supports the memory and IPC boundary break directly, while the final host-execution outcome remains a conditional impact claim.

## Scoring disposition

Retained as unscored context for the disclosed path. Missing for admission: Specific served model/task and architecture; One affected inference deployment configuration.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.4–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-1):** Skipped or mostly failed. The public shared-memory registration interface accepted the name of a private backend memory region that the server had disclosed. [Source](https://www.wiz.io/blog/nvidia-triton-cve-2025-23319-vuln-chain-to-ai-server): Vulnerabilities Overview; Step 1: Information Disclosure of the Backend’s Shared Memory Name; Step 2: Abusing the Shared Memory API for Arbitrary Read/Write
- **Reach:** Anyone. Wiz describes the chain as unauthenticated, so a client needs no account on the server. [Source](https://www.wiz.io/blog/nvidia-triton-cve-2025-23319-vuln-chain-to-ai-server): Vulnerabilities Overview; Step 1: Information Disclosure of the Backend’s Shared Memory Name; Step 2: Abusing the Shared Memory API for Arbitrary Read/Write
- **Impact:** Data or action. Researchers gained read and write access to the backend's private shared memory; they described code execution only as a possible next step. [Source](https://www.wiz.io/blog/nvidia-triton-cve-2025-23319-vuln-chain-to-ai-server): Vulnerabilities Overview; Step 1: Information Disclosure of the Backend’s Shared Memory Name; Step 2: Abusing the Shared Memory API for Arbitrary Read/Write
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND SecureFlow — NVIDIA Triton Python Backend Unauthenticated RCE Chain](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0022-nvidia-triton-unauthenticated-python-backend-rce)
- [Breaking NVIDIA Triton: CVE-2025-23319 - A Vulnerability Chain Leading to AI Server Takeover (Wiz Research)](https://www.wiz.io/blog/nvidia-triton-cve-2025-23319-vuln-chain-to-ai-server)
- [Security Bulletin: NVIDIA Triton Inference Server - August 2025](https://nvidia.custhelp.com/app/answers/detail/a_id/5687/~/security-bulletin%3A-nvidia-triton-inference-server---august-2025)
- [CVE Program published CNA record: CVE-2025-23319](https://cveawg.mitre.org/api/cve/CVE-2025-23319)
- [CVE Program published CNA record: CVE-2025-23320](https://cveawg.mitre.org/api/cve/CVE-2025-23320)
- [CVE Program published CNA record: CVE-2025-23334](https://cveawg.mitre.org/api/cve/CVE-2025-23334)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
