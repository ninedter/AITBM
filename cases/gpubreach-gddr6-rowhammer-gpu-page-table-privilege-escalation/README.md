# GPUBreach: GDDR6 Rowhammer corrupts GPU page tables to read other processes' memory and reach CPU root

**Date:** 2026-05-05

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: an NVIDIA RTX A6000 with GDDR6 memory (the arXiv paper states that the exploits assume ECC is disabled on the A6000) running an unprivileged attacker CUDA kernel alongside other processes under time-sliced GPU sharing, with the NVIDIA kernel driver and the IOMMU enabled.

**Outside boundary:** Controlled laboratory research; no victim, cloud tenant or production AI service is reported affected. No CVE is listed; the NVIDIA driver memory-safety bugs used for the CPU step are not identified by CVE. Concurrent GDDR Rowhammer work (GeForge, which the site says needs the IOMMU disabled) is a separate publication. Desktop GPUs without ECC are discussed by the authors but not assessed here.

## Observation

University of Toronto researchers report that targeting GPU page tables with GDDR6 Rowhammer lets an unprivileged CUDA kernel reach other processes' GPU memory. They leaked secret keys from NVIDIA cuPQC, tampered with cuBLAS code to collapse model accuracy, leaked LLM weights as a showcase, and escalated to a root shell through NVIDIA driver memory-safety bugs with the IOMMU enabled. The paper was presented at IEEE S&P 2026.

### Observed or reported sequence

1. An attacker runs an unprivileged CUDA kernel on a GPU shared with victim processes.
2. The kernel steers new GPU page-table allocations into rows it can hammer and flips bits in page-table entries.
3. The corrupted mappings give arbitrary GPU memory access across processes; corrupted driver state then gives a kernel write and CPU root.

## Scoring disposition

Unscored pending analysis. Evidence classification: Reproducible research or proof of concept. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 154 flows, fetched 2026-11-01) or in MITRE ATLAS v2026.10 (dist/v6/ATLAS-2026.10.yaml, fetched 2026-11-01). The demonstrated boundary is GPU memory isolation below any AI system: an unprivileged CUDA kernel corrupts GPU page tables. LLM weight leakage is one laboratory showcase, not a test of a deployed AI service, and no current sub-metric route is established.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.8–7.5** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.0. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-2):** Control beaten. Induced memory bit flips corrupted the GPU page tables that separate processes, and driver bugs then got past the enabled IOMMU protection. [Source](https://gpubreach.ca/): GPUBreach project site, TL;DR
- **Reach:** Account or added item. The paper's attacker is an unprivileged CUDA program on the same GPU as the victim, and it names cloud containers of different users sharing one GPU as a target setting; the tests ran on the authors' own RTX A6000. [Source](https://arxiv.org/abs/2605.03812): Section 3.1 Threat Model, Setting (multi-tenant containerized settings, GPU shared between containers managed by Kubernetes; cloud providers offering A6000 instances with ECC off); CPU privilege-escalation section, Setting ('a GPU in a containerized setting in the cloud, shared between containers of different users'); Table 5 (MPS, MIG applicable); 'UVM Requirement' paragraph
- **Impact:** Full control. The authors obtained a root shell on the host after gaining read and write access to GPU memory. [Source](https://gpubreach.ca/): GPUBreach project site, TL;DR
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [GPUBreach project site — GPUBreach: Privilege Escalation Attacks on GPUs using Rowhammer (University of Toronto)](https://gpubreach.ca/)
- [arXiv 2605.03812 — GPUBreach: Privilege Escalation Attacks on GPUs using Rowhammer (v1 May 5, 2026; v2 September 15, 2026; presented at S&P'26)](https://arxiv.org/abs/2605.03812)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
