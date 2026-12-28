# NVIDIA Riva: an Internet-wide scan of gRPC services found 45 reachable speech-AI inference endpoints that answered a client presenting no certificate, the only client authentication the product offers (arXiv 2612.36058)

**Date:** 2026-12-22

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded population: self-hosted NVIDIA Riva servers whose gRPC API was reachable from the public IPv4 Internet on one of the eight scanned ports, had Server Reflection available, and answered it without a client certificate; 45 endpoints (IP address and port pairs) in the authentication results and 42 hosts in the disclosure table. Riva versions, models, operators and scan dates for these endpoints are not stated.

**Outside boundary:** No Riva inference method was invoked, so unauthorized transcription, translation or speech generation, access to audio or text, and compute use are not demonstrated. The other 13 applications in the authentication analysis, the separate etcd study and the controlled Temporal demonstration are not AI model services and are context only. Two earlier Riva access-control CVEs that the paper cites are background; no version is given for the observed endpoints, so they are not linked to this exposure. No attacker, misuse or victim is reported.

## Observation

The preprint 'Beyond the Trust Boundary: A Large-Scale Security Measurement of gRPC Deployments in the Wild' (arXiv 2612.36058, submitted 2026-12-22) measures services that use the gRPC protocol. Scanning eight ports across the public IPv4 space, the authors find 1,161,860 endpoints with gRPC behaviour and list the interfaces of 14,050 through Server Reflection, a built-in request that describes a server's methods. They then test 3,953 endpoints of 14 applications intended for private use with one low-impact request each: 1,171 (29.6%) accepted it without credentials, 1,966 answered as if authentication was enabled, and 816 were inconclusive. NVIDIA Riva accounts for 45 of the 1,171. The paper lists Riva's client authentication as mTLS, optional and not on by default, with plaintext as the default transport. NVIDIA's own guide says the ssl_use_mutual_auth variable turns mTLS on and that an insecure gRPC connection is used when the server certificate or key setting is empty. Because an mTLS server refuses a client without a certificate before any request is answered, the authors treat a successful Reflection answer as the signal that client authentication is not required, and they sent Riva no further request. They leave Riva and similar applications out of their comparison of authentication defaults, because finding endpoints through Reflection would make every one appear unauthenticated. In disclosure, the paper lists 42 Riva hosts, 14 contacts and one confirmation.

### Observed or reported sequence

1. An operator deploys a Riva speech-AI server with client certificates left off, which the paper lists as the default, and its gRPC port becomes reachable from the Internet.
2. Any remote client can open a gRPC connection without a certificate and list the services the server offers through Server Reflection, as the scan did.
3. Such a client could then build valid requests from the public interface definitions and call the inference methods; the authors describe this as their threat model and did not do it against Riva.

## Related records

- Related record: [exposed-ollama-unauthenticated-model-creation-third-party-system-instruction-injection-campaigns-arxiv-2612-25447](../exposed-ollama-unauthenticated-model-creation-third-party-system-instruction-injection-campaigns-arxiv-2612-25447/README.md)
- Related record: [exposed-llm-backends-offensive-ai-compute](../exposed-llm-backends-offensive-ai-compute/README.md)
- Related record: [nvidia-triton-unauthenticated-python-backend-rce](../nvidia-triton-unauthenticated-python-backend-rce/README.md)
- Related record: [orbit-ai-gateway-realtime-voice-websocket-skips-api-key-paid-model-use-and-session-lockout-ghsa-3rf4-wv64-52j3](../orbit-ai-gateway-realtime-voice-websocket-skips-api-key-paid-model-use-and-session-lockout-ghsa-3rf4-wv64-52j3/README.md)
- Related record: [rapid-mlx-image-generation-routes-ignore-configured-api-key-ghsa-pfr2-wc9j-52m4](../rapid-mlx-image-generation-routes-ignore-configured-api-key-ghsa-pfr2-wc9j-52m4/README.md)

## Scoring disposition

Cn-5 and Cn-1 remain unscored. Evidence classification: Researcher-observed exposure. The arXiv preprint 2612.36058 (Tekin, Pletinckx, Kwon and Dumitras; submitted 2026-12-22, accepted at USENIX Security 2027) scans the public IPv4 address space for gRPC services and reports 45 NVIDIA Riva endpoints among the 1,171 endpoints, across 14 applications intended for private use, that accepted its test request without credentials. Riva serves speech-AI models through a gRPC API, and the paper lists mutual TLS (mTLS) as its only client authentication feature, optional and not on by default. For Riva the test was the standard Server Reflection request: an answer to a client that presents no certificate suggests that mTLS is not required on that endpoint. The authors did not call a Riva inference method, and they note that because Riva endpoints were found through Reflection, every one of them counts as unauthenticated by construction, so the figure is a count and not a rate. The case is in scope because the missing check guards an interface that invokes model inference. The boundary is routed to Cn-5 (unauthenticated calls accepted by an AI workload) and Cn-1 (use of the model service outside its intended network scope), as candidates only; whether Cn-5 applies to a speech-only deployment with no agent or tool channel depends on that deployment's architecture. Resource consumption was not measured, so Cn-7 is not routed. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Riva, gRPC, speech recognition, mTLS and arXiv 2612.36058; the only mTLS entry there concerns an egress bypass in a different vendor's sandbox; that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a researcher-observed exposure without an identified deployment is not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **1.6–4.4** (Low to Low-Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 2.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-5):** Skipped or mostly failed. Riva's only client authentication is mTLS, listed as optional and not on by default, and the counted endpoints answered without a client certificate. [Source](https://arxiv.org/html/2612.36058v1): Appendix, Table 5, row 'NVIDIA Riva'; Section 4.4.1, 'Server Reflection Based Tests.'
- **Reach:** Anyone. The endpoints were reachable from the public Internet and answered a scanning client that presented no credentials. [Source](https://arxiv.org/html/2612.36058v1): Section 5.3 'Application-Specific Authentication Test', paragraph 'Results.'
- **Impact:** Minor. The researchers only received the list of available services through Server Reflection and sent Riva no further request, so no inference use or data access was shown. [Source](https://arxiv.org/html/2612.36058v1): Section 4.4.1, 'Server Reflection Based Tests.'
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [arXiv:2612.36058v1 — Beyond the Trust Boundary: A Large-Scale Security Measurement of gRPC Deployments in the Wild (Simge Tekin, Stijn Pletinckx, Yonghwi Kwon, Tudor Dumitras; cs.CR, submitted 2026-12-22), abstract page](https://arxiv.org/abs/2612.36058)
- [arXiv:2612.36058v1 — HTML full text (sections, tables and appendices cited by number)](https://arxiv.org/html/2612.36058v1)
- [NVIDIA Riva User Guide — Best Practices, 'Security' (last updated 2026-06-30)](https://docs.nvidia.com/deeplearning/riva/user-guide/docs/installation/best-practices.html)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
