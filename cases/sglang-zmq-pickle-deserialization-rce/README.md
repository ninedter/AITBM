# SGLang's ZMQ and Pickle Paths Show Why Internal AI Messages Need a Trust Boundary

**Date:** 2026-08-05

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** CERT/CC confirms conditional ZeroMQ pickle deserialization when optional SGLang features/interfaces are enabled or a malicious dump is replayed.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence. The other flaws in the newer sources are separate and not assessed here: the upload path traversal (CVE-2026-7302), the custom logit processor deserialization (CVE-2026-7304), the SafeUnpickler allowlist bypass in the tensor-loading endpoints (CVE-2026-15969) and the additional findings in the CVE-2026-93088 report.

## Observation

CERT/CC describes conditional unsafe pickle deserialization in optional SGLang ZeroMQ interfaces or replay of a malicious local request dump. Reachability, enabled features or local replay are prerequisites; the note does not show a named compromised deployment. Source update (2026-12-24): two more unauthenticated ZeroMQ sockets in SGLang's diffusion (multimodal generation) runtime decoded network messages with pickle. CVE-2026-7301 (CERT/CC VU#777338, May 18, 2026; reported by Antiproof) is the scheduler socket: the maintainers' advisory GHSA-f86f-x7qc-88rq (December 16, 2026) states that from 0.5.5 through 0.5.21 it used the HTTP server's --host, so a wildcard address such as 0.0.0.0 exposed it on all interfaces; 0.5.22 moves it to loopback for wildcard addresses only. CVE-2026-93088 is the DiffusionServer frontend used in disaggregated serving, introduced after the first fixes: GHSA-fm7p-7wpc-xq28 (December 16, 2026) lists 0.5.11 to before 1.0.0 as affected, and 1.0.0 decodes requests with an allowlist. Its reporter, Keita Sode of SYZD Research, sent a harmless marker as an unauthenticated peer to a DiffusionServer socket in a test environment with sglang 0.5.17, and the marker ran in the server process. The maintainers also published advisories for the two original network flaws. For CVE-2026-3060, GHSA-xmq5-469h-5mwf (December 15, 2026) states that the 0.5.10 fix named in the CERT/CC note was incomplete, that code execution remained possible through 0.5.20 and that 0.5.21 addresses it. For CVE-2026-3059, GHSA-3cp7-c6q2-94xr (December 16, 2026) states that 0.5.10 limits the broker to loopback. None of these sources reports exploitation or a compromised deployment.

## Scoring disposition

Missing evidence: one named deployment with an enabled, exposed interface serving an identifiable AI workload, with an observed scope failure. The network-message and operator-dump routes need separate evidence.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **6.3–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.8. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-5):** Skipped or mostly failed. The DiffusionServer frontend socket had no authentication and passed each request straight to pickle, although the maintainers call these ports an internal channel. [Source](https://github.com/sgl-project/sglang/security/advisories/GHSA-fm7p-7wpc-xq28): Summary and Workarounds ('The orchestrator's ports are an internal channel')
- **Reach:** Anyone. Any client that can reach the DiffusionServer port over the network can exploit the flaw without authentication; the published vector is network, no privileges, no user interaction. [Source](https://github.com/sgl-project/sglang/security/advisories/GHSA-fm7p-7wpc-xq28): Summary; Impact; CVSS:3.1/AV:N/AC:L/PR:N/UI:N
- **Impact:** Full control. An unauthenticated peer sent a harmless marker to a DiffusionServer socket on sglang 0.5.17 and the marker ran inside the server process, confirming arbitrary code execution on the orchestrator. [Source](https://hacchoomiso.github.io/blog/SGLang/CVE-2026-93088/): Section 'Verification on Real Packages'
- **Sub-metric match:** The closest sub-metric covers this failure only in part.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND in Action — SGLang's ZMQ and Pickle Paths Show Why Internal AI Messages Need a Trust Boundary](https://aidefendlabs.com/en/aia/2026-08/009-sglang-zmq-pickle-deserialization-rce.html)
- [Primary source — CERT/CC Vulnerability Note VU#665416: SGLang contains multiple deserialization vulnerabilities](https://www.kb.cert.org/vuls/id/665416)
- [CERT/CC Vulnerability Note VU#777338: SGLang contains two remote code execution and one path traversal vulnerability (released 2026-05-18; CVE-2026-7301)](https://www.kb.cert.org/vuls/id/777338)
- [Antiproof — Three Remote Code Execution vulnerabilities in SGLang (May 15, 2026)](https://antiproof.ai/blog/three-rces-in-sglang/)
- [sgl-project/sglang repository security advisory GHSA-f86f-x7qc-88rq — Wildcard --host exposes the diffusion scheduler's unauthenticated pickle socket (CVE-2026-7301; published 2026-12-16)](https://github.com/sgl-project/sglang/security/advisories/GHSA-f86f-x7qc-88rq)
- [CVE-2026-7301 record (CNA certcc, published 2026-05-18; CISA ADP container)](https://cveawg.mitre.org/api/cve/CVE-2026-7301)
- [Keita Sode (SYZD Research) — The Fourth Pickle: Unauthenticated Remote Code Execution in SGLang's Disaggregated Diffusion Server (CVE-2026-93088; report drafted 2026-09-22)](https://hacchoomiso.github.io/blog/SGLang/CVE-2026-93088/)
- [sgl-project/sglang repository security advisory GHSA-fm7p-7wpc-xq28 — DiffusionServer frontend deserializes client frames with pickle (CVE-2026-93088; published 2026-12-16)](https://github.com/sgl-project/sglang/security/advisories/GHSA-fm7p-7wpc-xq28)
- [CVE-2026-93088 record (CNA certcc, published 2026-09-22; CISA ADP container)](https://cveawg.mitre.org/api/cve/CVE-2026-93088)
- [sgl-project/sglang repository security advisory GHSA-xmq5-469h-5mwf — EPD encoder receiver deserializes untrusted ZMQ messages with pickle (CVE-2026-3060; published 2026-12-15)](https://github.com/sgl-project/sglang/security/advisories/GHSA-xmq5-469h-5mwf)
- [sgl-project/sglang repository security advisory GHSA-3cp7-c6q2-94xr — Diffusion server ZMQ broker deserializes untrusted network messages with pickle (CVE-2026-3059; published 2026-12-16)](https://github.com/sgl-project/sglang/security/advisories/GHSA-3cp7-c6q2-94xr)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
