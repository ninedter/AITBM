# Censys: scanner abuses code-executing ComfyUI custom nodes and Manager installs to build a cryptomining and proxy botnet

**Date:** 2026-04-06

**Purpose:** Public evidence and assessment boundary

**Status:** not-scorable

## Scope

**Assessed system:** Unscored population: Internet-exposed, unauthenticated ComfyUI instances (a node-based interface for Stable Diffusion and other image-generation models) on cloud infrastructure that either already carry code-executing custom nodes (FL_CodeNode, SrlEval, EvaluateMultiple) reachable through POST /prompt, or expose ComfyUI-Manager installation APIs that the scanner uses to add such a node or a malicious package. No single deployment's configuration is attested.

**Outside boundary:** Individual compromised hosts are not identified or confirmed by their operators; Censys notes some logged hosts had authentication enabled, which may reflect scanner false positives or later hardening. The payload's lateral-movement code (reuse of SSH keys found on the host, unauthenticated Docker daemons on the local /24 and unauthenticated Redis) targets non-AI services and is excluded. ComfyUI core is not reported to contain a vulnerability; the attack uses custom-node and Manager functionality.

## Observation

On March 12, 2026 Censys found an open directory on bulletproof hosting that grew to over a hundred files of operator tooling. Its analysis shows a Python scanner, the 'ComfyUI Eternal Agent' (versions 7.0 and 8.2), sweeping AWS, GCP and Oracle Cloud ranges for exposed ComfyUI, querying /object_info for code-executing custom nodes and submitting a workflow to POST /prompt that runs a payload downloader inside the ComfyUI process. Where no such node exists, the scanner uses ComfyUI-Manager to install a malicious package whose setup.py runs the payload, or to install a code-capable node and reboot. The ghost.sh payload deploys XMRig and lolMiner miners and a Hysteria v2 proxy managed from a Flask C2 panel, and v8.2 adds a disguised performance-monitor node and a poisoned default startup workflow for reinfection. Recovered output from one scan cycle lists 624 live instances, 214 confirmed vulnerable and 97 successful exploits. Censys checked logged hosts and concludes there is clear evidence the technique was used successfully in the wild; an April 8 update describes a GHOST v6.0 payload with self-update, sandbox detection and new lateral-movement code.

## Scoring disposition

Not scorable as one deployment. Evidence classification: Researcher-observed exposure. Censys reconstructs an operator's campaign from tooling, scanner output and C2 artifacts recovered from an open directory: an Internet-wide scanner that executes Python through code-capable ComfyUI custom nodes or installs a malicious package through reachable ComfyUI-Manager APIs on unauthenticated instances. The evidence describes a population of exposed instances (624 live, 214 confirmed vulnerable and 97 successful exploits logged in one scan cycle of about 6,400 of 105,210 targets) rather than the configuration, node set, authentication state and host privileges of any single identified deployment, and no operator or victim confirms a compromise. AIDEFEND SecureFlow SF-0081 covers this campaign and cites the same Censys report, but a secureflow/atlas class link cannot supply the missing bounded system.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **6.3–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.8. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-5):** Skipped or mostly failed. Targeted instances took workflows and installs without authentication, while Censys found authentication enabled on a subset of logged hosts, so the safeguard is optional. [Source](https://censys.com/blog/comfyui-servers-cryptomining-proxy-botnet/): Section 'Final Notes' (paragraphs on the httpx validation and the conclusion).
- **Reach:** Anyone. The scanner swept cloud address ranges and submitted workflows or package installs to exposed instances with no account. [Source](https://censys.com/blog/comfyui-servers-cryptomining-proxy-botnet/): Sections 'RCE via Custom ComfyUI Nodes' and 'No RCE? No Problem'.
- **Impact:** Full control. Submitted workflows run attacker Python inside the ComfyUI process, and Censys concludes the technique was used successfully in the wild. [Source](https://censys.com/blog/comfyui-servers-cryptomining-proxy-botnet/): Sections 'RCE via Custom ComfyUI Nodes' and 'No RCE? No Problem'.
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Workaround only

## Sources

- [Original primary report — Censys ARC, Hackers Are Attempting to Turn ComfyUI Servers Into a Cryptomining Proxy Botnet (Mark Ellzey, 2026-04-06, updated 2026-04-08)](https://censys.com/blog/comfyui-servers-cryptomining-proxy-botnet/)
- [Discovery catalog — AIDEFEND SecureFlow SF-0081 metadata, ComfyUI Botnet: Custom-Node Execution, Malicious Installs and Reinfection (cites the same Censys report; not an admitting route here because no bounded system is established)](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0081-comfyui-custom-node-cryptomining-proxy-botnet/metadata.json)
- [Secondary reference — AIDEFEND in Action brief AIA-0122 (2026-11-13)](https://aidefendlabs.com/en/aia/aidefend-aia0122/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
