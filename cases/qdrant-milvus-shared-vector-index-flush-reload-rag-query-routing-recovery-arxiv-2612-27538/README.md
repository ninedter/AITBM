# What Did You Retrieve?: a co-resident process mapping the same vector index files used Flush+Reload to recover which shard, partition or department a RAG query was routed to on unmodified Qdrant 1.18.3 and Milvus 2.5.27 deployments, at 0.98 to 1.00 top-1 accuracy for routed partitions or shards (arXiv 2612.27538)

**Date:** 2026-12-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the vector-index tier of a retrieval-augmented generation system in the authors' testbed, with index files physically shared through the page cache with a co-resident observer process that has read access to the same files: Qdrant 1.18.3 with custom shard keys (Flat and forced HNSW backends) and Milvus 2.5.27 with partition-key routing over an IVF index, both described as unmodified deployments over twelve routes, plus native Faiss 1.7.2 for the finer-grained experiments.

**Outside boundary:** The finer-grained order-pinning attack (0.33 top-1 from a single traversal), document-level and session-trajectory recovery, the native-Faiss scaling experiments and the authors' defenses are context only. Deployments in which index files are not shared with an untrusted co-resident process are outside the record. No production deployment, user, attacker, victim, CVE, advisory or vendor fix is reported.

## Observation

The arXiv preprint 2612.27538 (What Did You Retrieve? Recovering Query Routing from Shared RAG Vector Indices, by Hongming Fei, Zeming Fei, Siddhant Dash, Ankit Garg, Xiaoyang Wang, Ying Zhang and Biplab Sikdar; cs.CR, submitted 2026-12-16) observes that production RAG systems may share read-only vector indices across co-located workers to reduce memory duplication. Its threat model requires query-dependent routing, mutually distrusted processes that share the physical pages backing the index (mappings of the same file inode, which share page-cache pages without requiring memory deduplication), and a co-resident observer that can infer accesses to those pages; the authors validated that byte-identical private copies produce no detectable hits. Using Flush+Reload, the paper's set-narrowing attack recovers the spatial footprint of a query: on unmodified deployments over twelve routes, Table 2 reports top-1 recovery from one victim query of 1.000 for Qdrant 1.18.3 custom shards under Flat, 1.000 under HNSW and 0.995 under HNSW with shards enlarged 20 times, and 0.983 for Milvus 2.5.27 partition-key routing on IVF from one retrieval (1.000 with fifteen aggregated); identifying the logical key additionally needs the physical-to-logical mapping. On an unmodified Milvus 2.5.27 deployment serving a balanced enterprise knowledge base, a co-located container recovered the query's department at 0.97 from one retrieval and one probe round, although the serving stack lowered set recall; mapping probe sets to departments relies on the attacker's own labeled calibration queries. A finer order-pinning attack that identifies the winning IVF cell reached 0.33 top-1 from a single traversal but degraded under co-resident concurrency and serving parallelism. Randomizing IVF scan order suppressed the temporal signal at 2.5% latency overhead, while hiding spatial routing required query-independent coverage costing 14 to 69 times end-to-end latency. The paper states no disclosure to the Qdrant or Milvus maintainers, vendor response or fix.

### Observed or reported sequence

1. An operator runs a RAG retrieval tier in which vector index files are mapped by several co-located processes, and an untrusted process gains co-residence with read access to the same index files.
2. A victim query is routed by metadata or IVF centroid distance to a particular shard, partition or set of cells, touching the corresponding shared pages.
3. The co-resident process flushes and reloads those pages, times the reloads, and infers which shard or partition the victim's retrieval used and, with its own labeled queries, which department it concerned, without seeing the query or its results.

### Controls reported as holding

- Byte-identical private copies of the index produced no detectable hits in the authors' validation; the channel needs a shared mapping of the same files.
- The Milvus serving stack attenuated the spatial channel (lower set recall and precision against the true probe set), and order pinning degraded under co-resident concurrency and serving parallelism.

## Related records

- Related record: [orca-milvus-vector-database-exposure-auth-bypass](../orca-milvus-vector-database-exposure-auth-bypass/README.md)
- Related record: [chatgpt-4-copilot-streamed-response-token-length-side-channel](../chatgpt-4-copilot-streamed-response-token-length-side-channel/README.md)

## Scoring disposition

Cn-4 remains unscored. Evidence classification: Reproducible research or proof of concept. The arXiv preprint 2612.27538 (Hongming Fei and six co-authors; submitted 2026-12-16) shows that when a retrieval-augmented generation tier shares read-only vector index files across co-located processes, a co-resident process with read access to the same index can use Flush+Reload on the shared page-cache pages to recover which partition, shard or region a query was routed to, without seeing the query, embedding, retrieved text or response. On unmodified Qdrant 1.18.3 and Milvus 2.5.27 deployments in the authors' testbed, the abstract reports routed-partition or shard recovery at 0.98 to 1.00 top-1 accuracy, and on an unmodified Milvus 2.5.27 deployment a co-located container recovered the department of an enterprise-corpus query at 0.97 from one retrieval. The attack requires a co-resident attacker that maps the same index files and, to name a department, its own labeled calibration queries; the paper states no disclosure to the vector-store maintainers, vendor response or fix. The record measures a generic page-cache side channel on unmodified named versions, with no product defect, disclosure or fix reported. Access-pattern leakage through shared memory pages on AI retrieval infrastructure is routed to Cn-4 (side-channel resistance, including cache behaviour), with the vector store inheriting the boundary of the RAG system it serves (host-inheritance rule). No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19) for the terms Flush+Reload, Qdrant, Milvus, vector index, Faiss and arXiv 2612.27538; the Milvus entry there concerns exposed instances and authentication failures, not a co-residency side channel. That search is a dated negative, not universal absence. Cn-4 admits only assessment_of_record, incident and secureflow/atlas evidence; a research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.1–6.3** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.7. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-4):** No effective control. On Qdrant 1.18.3, a process on the same host that maps the shared index files recovered the shard a query was routed to in 1.000, 1.000 and 0.995 of 200 single-query observations per configuration (12 shard keys). [Source](https://arxiv.org/html/2612.27538v1): Appendix B.3 'Qdrant under Flat and HNSW Backends', Table 5 ('200 observations per configuration over 12 custom shard keys'; top-1 1.000 / 1.000 / 0.995); also Table 2
- **Reach:** Local or privileged. The attacker must run native code on the same host as Qdrant and map its index files; in the tested Qdrant setup these files are mode 0644, so an ordinary unprivileged host account can map them. [Source](https://arxiv.org/html/2612.27538v1): Section 2.3, 'Adversary capabilities' ('It can execute native code on the same host and has read access to the index pages') and 'Access permissions in evaluated systems' ('In our Qdrant configuration, the relevant vector_storage files are mode 0644, so an ordinary unprivileged host account can map them'); Section 2.2 (same LLC domain)
- **Impact:** Data or action. The attacker learns which custom shard each victim query on Qdrant was routed to, without seeing the query or its results; if the shard-to-key mapping is known, this also identifies the filter value the query used. [Source](https://arxiv.org/html/2612.27538v1): Section 4.2, paragraph before 'Unmodified vector stores' ('If the mapping from physical segments to logical filter values is known to the adversary, observing the segment also identifies the corresponding filter value') and 'Unmodified vector stores'; Section 2.3 ('The protected asset is retrieval identity')
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [arXiv:2612.27538v1 — What Did You Retrieve? Recovering Query Routing from Shared RAG Vector Indices (Hongming Fei et al.; cs.CR preprint, submitted 2026-12-16), abstract page](https://arxiv.org/abs/2612.27538)
- [arXiv:2612.27538v1 — HTML full text (sections, tables and appendices cited by number)](https://arxiv.org/html/2612.27538v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
