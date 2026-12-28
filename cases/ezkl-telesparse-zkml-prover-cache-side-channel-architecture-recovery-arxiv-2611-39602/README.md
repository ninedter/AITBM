# ZKCache: an unprivileged co-resident process recovers the architecture of the model being proved from cache contention while EZKL 23.0.5 or TeleSparse 1.0.0 generates a zero-knowledge proof

**Date:** 2026-11-29

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the open-source Halo2-based zero-knowledge ML provers EZKL 23.0.5 and TeleSparse 1.0.0 under native CPU proving of VGG16 and ResNet-18 with fixed input, quantization, circuit and proving settings, on a bare-metal Intel Core i7-9700K host (Ubuntu 22.04.5, no VM or container) where the victim prover is pinned to one core and an unprivileged attacker process to another core sharing only the last-level cache, with the attacker first profiling its own models on the same system and hardware. The paper's threat model is a hosted proving service that keeps the model, circuit, proving key and witness on the server; no production service was tested.

**Outside boundary:** Recovery of numerical weights, sparsity masks, quantized values or private inputs (outside the paper's scope), Halo2 soundness and proof transcripts (not broken), STARK- and GPU-based provers (not evaluated), cross-binary transfer of the learned trace models, and any third-party production proving service. The authors' budgeted block-envelope compiler defense is a proposal, not a control observed in the assessed systems. No victim, exploitation or vendor advisory is reported.

## Observation

The arXiv preprint 2611.39602 (Sen Deng, Zhibo Liu, Yuanyuan Yuan, Zheng Zhang and Shuai Wang; submitted 2026-11-29) argues that transcript-level zero knowledge does not hide a model's architecture, because proof generation is ordinary software whose memory access depends on the model. ZKCache pairs Prime+Probe measurements of 64 informative last-level-cache sets, selected from 2,048 candidates, with a source-derived model of how EZKL's circuit-sizing and synthesis passes traverse each layer, matches single-trace segments against shadow profiles the attacker builds on the same system and hardware, and decodes the computation graph under structural constraints. Against EZKL 23.0.5 and TeleSparse 1.0.0 proving VGG16 and ResNet-18 (30 trials per pair, each with a fresh input, process restart and a single trace), it recovered operator types with 97.7 to 99.4 percent and hyperparameters with 90.4 to 95.6 percent accuracy per pair, and the exact ResNet-18 topology in 26 of 30 EZKL and 24 of 30 TeleSparse trials. The authors propose a compiler defense that groups compatible layers under developer-set padding budgets, which hides per-layer parameters for 53 percent end-to-end overhead in the authors' TeleSparse VGG16 prototype. They tested only local deployments with public architectures and state that the EZKL and TeleSparse teams acknowledged their disclosure and that mitigation is being coordinated.

### Observed or reported sequence

1. The attacker compiles and proves its own single-operator models on the same proving software and hardware to build shadow cache profiles and embeddings.
2. A victim proof request runs while the attacker, an unprivileged process on another core of the same CPU package, primes and probes last-level-cache sets without shared memory or privileged counters.
3. ZKCache aligns the single trace into the circuit-sizing and synthesis views, segments it into operators and retrieves the best-matching profiled configurations.
4. Structural constraints and residual beam search decode the operator sequence, hyperparameters and graph edges of the model being proved.

### Controls reported as holding

- Halo2 proof soundness and the zero-knowledge property of the transcript were not broken; the leak is in the prover's execution, which the authors state transcript privacy does not cover.
- Exact recovery is bounded by the attacker's profiled-key coverage (91.8 to 97.3 percent of target operator positions), and the authors recovered no weights or private inputs; these are limits of the attack, not deployed controls.

## Related records

- Related record: [leftoverlocals-gpu-local-memory-leak-llm-response-reconstruction-cve-2023-4969](../leftoverlocals-gpu-local-memory-leak-llm-response-reconstruction-cve-2023-4969/README.md)
- Related record: [openvino-zero-copy-cpu-igpu-rowhammer-backdoor-arxiv-2611-34684](../openvino-zero-copy-cpu-igpu-rowhammer-backdoor-arxiv-2611-34684/README.md)

## Scoring disposition

Cn-4 remains unscored. Evidence classification: Reproducible research or proof of concept. The arXiv preprint (authors from the Hong Kong University of Science and Technology, Nanjing University, Tsinghua University and the Southern University of Science and Technology) reports a Prime+Probe last-level-cache attack in which an unprivileged process on the same bare-metal Intel host as a zero-knowledge ML prover, with no shared memory and no privileged counters, recovered the architecture of the model being proved from cache contention during proof generation in EZKL 23.0.5 and TeleSparse 1.0.0 under native CPU proving: 98.6 percent operator-type and 93.2 percent hyperparameter accuracy on average over four system-model pairs (VGG16 and ResNet-18, 30 trials each) and the exact ResNet-18 topology in 50 of 60 trials. The authors evaluated only locally deployed instances with public model architectures, recovered no weights or inputs, and report that both projects acknowledged the disclosure; no advisory, CVE or fixed version is published. Leakage of a protected model's structure through shared cache to a co-resident process is routed to Cn-4. Pr-2 is not routed because its extraction scope covers query-based functional replication and recovery of artifacts distributed to clients, not observation of the prover's host. It is not settled whether the proving service inherits the proved model's class under the host-inheritance rule. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 207 flows, fetched 2026-12-05), the AIDEFEND in Action brief index (briefs-index.js, 195 briefs, fetched 2026-12-05) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml at release commit 1d789c0, 85 case studies, fetched 2026-12-05) for the terms ZKCache, ZKML, EZKL and TeleSparse; that keyword search is a dated negative, not universal absence. Cn-4 admits only assessment_of_record, incident and secureflow/atlas evidence; a research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.1–6.3** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.7. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-4):** No effective control. Against EZKL the attack recovered the exact model topology in 93.3% of VGG16 trials and in 26 of 30 ResNet-18 trials (86.7%), each from a single trace with a fresh input and a process restart. [Source](https://arxiv.org/html/2611.39602v1): Table III, row 'Exact topology rate' (93.3, 86.7 for EZKL); following paragraph: 'recovers the exact topology in 26 of 30 EZKL ResNet-18 trials'
- **Reach:** Local or privileged. The attacker is an unprivileged process running on the same server as the prover and sharing its processor cache; the tests ran on one bare-metal machine with the spy on a different core. [Source](https://arxiv.org/html/2611.39602v1): Section II-E, 'Scope and deployment': 'The adversary is an unprivileged process co-resident on that server'; Table VI: 'Bare metal; no VM or container'
- **Impact:** Data or action. The attack reads the private architecture of the model being proved: operator types, layer hyperparameters and the wiring of the network. Weights and inputs are not recovered. [Source](https://arxiv.org/html/2611.39602v1): Section II-E: 'recovering ... is a breach even though the proof transcript stays zero knowledge'; 'We do not claim to recover numerical weights or private inputs'
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [arXiv:2611.39602v1 — ZKCache: Cache Side-Channel Attacks on Zero-Knowledge Machine Learning Systems (Sen Deng, Zhibo Liu, Yuanyuan Yuan, Zheng Zhang, Shuai Wang; cs.CR preprint, submitted 2026-11-29), abstract page](https://arxiv.org/abs/2611.39602)
- [arXiv:2611.39602v1 — HTML full text (sections and tables cited by number)](https://arxiv.org/html/2611.39602v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
