# LMCache before 0.5.8 with the CacheGen setting unpickled values read from a shared remote KV cache, so anyone who could write a cache entry could run code in the model-serving process (GHSA-23q8-4gq2-r274)

**Date:** 2026-12-01

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: LMCache before 0.5.8 in its in-process mode, used by a serving engine such as vLLM, with remote_serde set to cachegen and a remote cache (for example Redis, Valkey or S3) that another party can also write to. The attacker needs write access to the cache or the ability to alter an unencrypted connection to it. No deployment, operator or model is identified.

**Outside boundary:** No exploitation, victim or test run is reported. Installations that keep the default setting, naive, are stated not to unpickle remote values. LMCache's separate flaw in the message socket between processes, CVE-2026-105192, follows a different path and is outside this boundary. The case concerns live cache entries shared between serving processes, not a downloaded model file. Version 0.5.8 was not independently tested.

## Observation

LMCache saves the KV cache, the intermediate state a language model builds while reading a prompt, so that serving engines can reuse it instead of computing it again. The state can be kept in a shared remote store. The advisory of December 1, 2026 states that when the CacheGen format is selected, LMCache decoded each value from that store with pickle.load, a Python function that can run code hidden in the data, and checked neither its origin nor its integrity. An attacker who can write to the shared store could place a prepared value under a key that a victim will fetch. The advisory adds that keys are derived from the model name and token hashes and are not secret, and that official container images run the process as root. The code would run in the LMCache or vLLM serving process at the next fetch. The advisory gives a short exploit outline with placeholders and quotes the source lines; it publishes no output from a run. The source at version 0.5.6 matches the quoted lines. Version 0.5.8, released on November 22, 2026, removed the in-process implementation that contains this code from the lmcache package. The advisory states that the same code now lives in the separate lmcache-inprocess package and is still vulnerable there; the source of its 0.1.0rc4 release still contained the call when read on December 24, 2026. The maintainers rate the issue critical, with CVSS 3.1 9.0 and CWE-502, and list no CVE.

### Observed or reported sequence

1. An operator runs LMCache before 0.5.8 with remote_serde set to cachegen and a remote cache that others can also write to.
2. An attacker with write access works out a cache key that the victim will fetch and stores a prepared pickle object under it.
3. The serving process fetches the entry and passes it to pickle.load, which runs the attacker's code with the rights of that process.

### Controls reported as holding

- None observed on this path. The advisory names access control on the cache store as the only guard against writes, and states that an optional checksum feature is off by default and does not protect against a poisoned shared store.
- The default setting, naive, does not unpickle remote values, according to the advisory.

## Related records

- Related record: [vllm-multimodal-shm-cache-handle-forgery-pickle-rce-cve-2026-115912](../vllm-multimodal-shm-cache-handle-forgery-pickle-rce-cve-2026-115912/README.md)
- Related record: [sglang-zmq-pickle-deserialization-rce](../sglang-zmq-pickle-deserialization-rce/README.md)
- Related record: [kubeflow-pipelines-cross-tenant-execution-cache-poisoning-cve-2026-88982](../kubeflow-pipelines-cross-tenant-execution-cache-poisoning-cve-2026-88982/README.md)
- Related record: [abstractintegratedmodule-p2p-agent-layer-pickle-deserialization-before-signature-check-cve-2026-97386](../abstractintegratedmodule-p2p-agent-layer-pickle-deserialization-before-signature-check-cve-2026-97386/README.md)

## Scoring disposition

Ro-5 and Cn-1 remain unscored. Evidence classification: Advisory. The LMCache maintainers' repository advisory GHSA-23q8-4gq2-r274 (published 2026-12-01, severity critical, no CVE listed) states that with remote_serde set to cachegen, LMCache passed values fetched from the shared remote cache straight to Python's pickle.load, without any integrity or authenticity check. Someone who can write to a cache key that the victim later fetches, such as another tenant of the same store, could run code in the LMCache or vLLM serving process. The setting is not the default. The advisory gives an exploit outline and source-code evidence, not a run. The case is in library scope because an AI state path is on the failure path: the value read back is a stored KV cache entry, the state that a serving engine saves for prompt text it has already processed and later reuses. Loading an unsafe serialized object without verification is routed to Ro-5, and one user of a shared cache reaching the serving process of another to Cn-1, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (LMCache, CacheGen, KV cache, pickle); that search is a dated negative, not universal absence. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence, and Cn-1 the first three; an advisory without a published run is none of these, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.7–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Ro-5):** Skipped or mostly failed. Cached values reached pickle.load with no integrity check; the checksum feature is optional and off by default, and the default format does not use pickle. [Source](https://github.com/LMCache/LMCache/security/advisories/GHSA-23q8-4gq2-r274): Root Cause, last paragraph; Configuration Preconditions, first item
- **Reach:** Account or added item. The attacker needs write access to the shared remote cache, for example as a co-tenant, or a position on an unencrypted connection to it. [Source](https://github.com/LMCache/LMCache/security/advisories/GHSA-23q8-4gq2-r274): Configuration Preconditions, second item
- **Impact:** Full control. A poisoned cache entry runs attacker code in the LMCache or vLLM serving process when the victim next fetches it. [Source](https://github.com/LMCache/LMCache/security/advisories/GHSA-23q8-4gq2-r274): Summary; Impact, first item
- **Sub-metric match:** The closest sub-metric covers this failure only in part.
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [LMCache/LMCache repository security advisory GHSA-23q8-4gq2-r274 — Unsafe pickle.load of remote cache value in CacheGen deserializer (published 2026-12-01)](https://github.com/LMCache/LMCache/security/advisories/GHSA-23q8-4gq2-r274)
- [LMCache/LMCache release v0.5.8 (published 2026-11-22)](https://github.com/LMCache/LMCache/releases/tag/v0.5.8)
- [LMCache/LMCache source at tag v0.5.6 — cachegen_basics.py, CacheGenGPUEncoderOutput.from_bytes](https://github.com/LMCache/LMCache/blob/v0.5.6/lmcache/storage_backend/serde/cachegen_basics.py#L196-L200)
- [LMCache/LMCache source at tag v0.5.6 — remote_backend.py, get_blocking](https://github.com/LMCache/LMCache/blob/v0.5.6/lmcache/v1/storage_backend/remote_backend.py#L364-L380)
- [LMCache/LMCache_inprocess source at tag v0.1.0rc4 — cachegen_basics.py, CacheGenGPUEncoderOutput.from_bytes](https://github.com/LMCache/LMCache_inprocess/blob/v0.1.0rc4/lmcache/inprocess/v1/storage_backend/legacy_serde/cachegen_basics.py#L196-L200)
- [LMCache/LMCache documentation at tag v0.5.6 — configuration reference, remote_serde](https://github.com/LMCache/LMCache/blob/v0.5.6/docs/source/api_reference/configurations.rst)
- [LMCache/LMCache README at tag v0.5.8 — what LMCache is](https://github.com/LMCache/LMCache/blob/v0.5.8/README.md)
- [LMCache/LMCache pull request 6254 — [Refactor] Remove in-tree InProcess implementation (merged 2026-11-06)](https://github.com/LMCache/LMCache/pull/6254)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
