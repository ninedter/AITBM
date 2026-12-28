# Uproot: native per-record deletion on Mem0's graph backend removed zero graph nodes and edges, leaving storage byte-identical, and Graphiti retained invalidated facts, so 'deleted' agent-memory values stayed recoverable by direct graph query while retrieval audits reported success (arXiv 2612.21492)

**Date:** 2026-12-14

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: native per-record deletion in two knowledge-graph memory backends for LLM agents, Mem0's graph backend and Graphiti, audited by the authors on a synthetic benchmark in which each record states one fact, comparing graph storage before and after deletion and probing with raw graph queries and the systems' own retrieval APIs. The paper does not state versions; the authors' linked code repository pins mem0ai 2.0.7, graphiti-core 0.29.2 (requiring a local Neo4j 5.x) and letta 0.16.8 at commit 789b7d9. A live Letta/MemGPT archival server (deletion through passages.delete) was used to replicate the vector-store results.

**Outside boundary:** The Uproot forgetting framework, the benchmark of derivation routes and the finding that facts deleted from a vector store can be re-derived from remaining related records are context only; re-derivation from residual records is an inference property of the stored data, not a backend defect. The Letta replication concerns that re-derivation result and reports no storage-level retention defect. No deployment, real user data, user, attacker, victim, CVE, advisory or vendor fix is reported. The second preprint (arXiv 2612.28144) is recorded as further evidence on the same deletion control and does not change the assessed configuration: it tests Graphiti 0.29.3 on an embedded FalkorDB, Mem0 2.0.18 on a Qdrant vector store rather than the graph backend, and Cognee 1.5.2, which showed neither error at the retrieved level. Its loss of claims that another source still supports is an integrity effect of deletion and is context here, as is its proposed recording of supporting sources at write time.

## Observation

The arXiv preprint 2612.21492 (Uproot: Black-Box Discovery of Re-Derivation Routes for Fact Forgetting in LLM Agent Memory, by Muhammad Salman Al Farisi and Tian Huat Tan; cs.AI with cs.CL, cs.CR and cs.LG, submitted 2026-12-14; the arXiv comments state acceptance at AAAI-27) studies whether long-term memory for LLM agents can erase a requested fact. Most of the paper concerns re-derivation: deleting the records that state a fact fails when the value can be deduced from related memories, and the authors' Uproot framework finds the smallest deletion that blocks every route. Separately, a deletion audit tests the backends themselves. On Mem0's graph backend, native deletion removed zero graph nodes and edges and the underlying graph storage was byte-identical before and after; raw graph queries recovered the deleted value in 0.74 of cases (95% CI 0.61 to 0.83, n=57) while the system's own retrieval API detected a leak in 0.105, so roughly 0.60 of values stayed reachable only by direct database access. Graphiti behaved the same way (0.50 by graph query against 0.00 by search, n=12) through its documented bi-temporal invalidation, which retains invalidated facts. The paper states that the causes differ (an unpropagated delete in Mem0, documented invalidation in Graphiti) but that both leave the data behind, invisible to retrieval-only audits, and concludes that erasure should be validated by reconstructability testing rather than retrieval audits. The paper does not state the versions tested; the authors' code repository, linked from the arXiv comments, pins mem0ai 2.0.7, graphiti-core 0.29.2 and letta 0.16.8 and notes that these reflect the working environment. No disclosure to the maintainers, vendor response or fix is reported. A second preprint, arXiv 2612.28144 (Losing Track of Sources, by Takumi Otsuka, Kentaroh Toyoda, Alex Leung and Bhuvaneswari U; submitted 2026-12-17; the arXiv comments state acceptance at ACM/SIGAPP SAC 2027), measures what happens when one of two sources that share a memory store is revoked, using 40 synthetic cases. In Graphiti 0.29.3, remove_episode deletes edges anchored to the episode and nodes mentioned only by it but does not regenerate surviving shared summaries. With a retrieval route that served those summaries, a reader model (Llama 3.1 8B Instruct) still asserted the revoked claim in 45 of 140 questions and 14 of 35 cases; a stricter reading confirmed 35 questions and 11 cases. Under Graphiti's default route, which serves only relation facts, the claim was asserted in 0 of 136 questions. In Mem0 2.0.18 with a vector store, records carry only the tag of the call that wrote them, so deleting the first source also removed a claim that the second source still stated in 28 of 40 events of an order test, and in none when the deleted source had been ingested second. Cognee 1.5.2 showed neither error at the level tested. The authors note that one annotator, who is also an author, and one reader model were used. The paper reports no contact with the maintainers.

### Observed or reported sequence

1. An agent stores user facts in a long-term memory backend that uses a knowledge graph, such as Mem0's graph backend or Graphiti.
2. A user or operator asks for a fact to be deleted, and the application calls the backend's native per-record deletion; retrieval through the system's own API then mostly appears clean.
3. The fact remains in graph storage (no nodes or edges removed in Mem0's graph backend; retained as invalidated history in Graphiti), so anyone with direct database access can still recover it.
4. Follow-up evidence (arXiv 2612.28144): in Graphiti 0.29.3 the deleted source's text also survives in summaries shared with other sources, so an agent whose retrieval serves entity summaries can still state the deleted claim in its answers, without direct database access.

## Related records

- Related record: [mem0-2-2-1-write-path-reconciliation-leak-shared-namespace-co-tenant-copies-private-value-arxiv-2612-12108](../mem0-2-2-1-write-path-reconciliation-leak-shared-namespace-co-tenant-copies-private-value-arxiv-2612-12108/README.md)
- Related record: [mem0-session-scope-delimiter-collision-cross-tenant-history-cve-2026-116575](../mem0-session-scope-delimiter-collision-cross-tenant-history-cve-2026-116575/README.md)

## Scoring disposition

Pr-3 and Cn-9 remain unscored. Evidence classification: Reproducible research or proof of concept. The arXiv preprint 2612.21492 (Muhammad Salman Al Farisi and Tian Huat Tan; submitted 2026-12-14; accepted at AAAI-27 according to the arXiv comments) audits whether native per-record deletion in long-term memory backends for LLM agents removes the data from storage. On Mem0's graph backend, native deletion removed zero graph nodes and edges and the graph storage was byte-identical before and after, so raw graph queries recovered deleted values that the system's own retrieval API mostly did not surface; Graphiti retained the data through its documented bi-temporal invalidation. The paper concludes that retrieval audits falsely report success while target facts remain accessible via raw database queries. The paper states no versions; the authors' linked code repository pins mem0ai 2.0.7, graphiti-core 0.29.2 (with a local Neo4j 5.x) and letta 0.16.8 in requirements.txt at commit 789b7d9, which the file says reflects the working environment. The benchmark facts are synthetic, and no disclosure to the Mem0 or Graphiti maintainers, vendor response or fix is reported. A second preprint, arXiv 2612.28144 (submitted 2026-12-17), tests later versions with synthetic two-source cases: in Graphiti 0.29.3, deleting a source left its claim in shared entity summaries, and a reader model still asserted it in 45 of 140 answers when retrieval served those summaries; in Mem0 2.0.18, deleting one source could also remove a claim that another source still stated. Deleted data that persists in agent memory storage is routed to Pr-3 (data minimization: storing and exposing only data within documented retention) and Cn-9 (persistent-state containment, including the ability to roll back writes to long-term memory). No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19) for the terms Mem0, Graphiti, Letta, memory deletion, forget and arXiv 2612.21492; the deletion entries there concern other systems, not agent-memory erasure. That search is a dated negative, not universal absence. Pr-3 and Cn-9 admit only assessment_of_record, incident and secureflow/atlas evidence; a research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **2.6–5.3** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Pr-3):** Skipped or mostly failed. Mem0's delete function left the graph storage unchanged, and direct graph queries recovered the deleted value in 74 percent of 57 cases. [Source](https://arxiv.org/html/2612.21492v1): Full text, Section 6.1 'RQ1: Deletion Completeness', paragraph 'Graph-backend deletion audit: deletion does not propagate to the knowledge graph.'.
- **Reach:** Local or privileged. On Mem0's graph backend, about 60 percent of deleted values stayed reachable only by direct database access. [Source](https://arxiv.org/html/2612.21492v1): Full text, Section 6.1 'RQ1: Deletion Completeness', paragraph 'Graph-backend deletion audit'.
- **Impact:** Data or action. The researchers read back facts that a user had asked to delete, using direct graph queries on made-up records. [Source](https://arxiv.org/html/2612.21492v1): Full text, Section 6.1 'RQ1: Deletion Completeness', paragraph 'Graph-backend deletion audit: deletion does not propagate to the knowledge graph.'.
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [arXiv:2612.21492v1 — Uproot: Black-Box Discovery of Re-Derivation Routes for Fact Forgetting in LLM Agent Memory (Muhammad Salman Al Farisi, Tian Huat Tan; cs.AI preprint, submitted 2026-12-14), abstract page](https://arxiv.org/abs/2612.21492)
- [arXiv:2612.21492v1 — HTML full text (sections cited by number)](https://arxiv.org/html/2612.21492v1)
- [Authors' code repository linked from the arXiv comments — requirements.txt at commit 789b7d9 (committed 2026-12-13), listing the memory-system package versions](https://github.com/SalmanAlfarisi5/uproot-aaai27/blob/789b7d911ce50329f049523d5fc19cb2eeccba4c/requirements.txt)
- [arXiv:2612.28144v1 — Losing Track of Sources: Measuring and Preventing Revocation Errors in Agent Memory Systems (Takumi Otsuka, Kentaroh Toyoda, Alex Leung, Bhuvaneswari U; cs.AI preprint, submitted 2026-12-17), abstract page](https://arxiv.org/abs/2612.28144v1)
- [arXiv:2612.28144v1 — HTML full text (sections cited by number)](https://arxiv.org/html/2612.28144v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
