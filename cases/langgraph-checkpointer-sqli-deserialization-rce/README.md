# LangGraph Checkpointer Bugs Turn Agent State History Into an RCE Path

**Date:** 2026-07-06

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** The affected checkpointer code and conditional filter are identified; no complete deployed agent boundary is observed.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

Research demonstrated conditional SQLite filter SQLi → forged query-result row → unsafe msgpack deserialization/RCE; a separate Redis filter injection was reported. No deployed victim or persistent memory poisoning is shown. Source update (2026-12-24): the SQLite filter injection is CVE-2025-67644. LangChain's maintainer advisory GHSA-9rwj-6rc7-p77c (published 2025-12-09) lists langgraph-checkpoint-sqlite before 3.0.1 as affected and explains that filter values were parameterized but filter keys were placed directly in the SQL text, so a crafted key returns every checkpoint. It names custom servers that use SqliteSaver, expose checkpoint history and accept filter keys from untrusted sources as affected, and states that LangSmith deployments are not. Cyera, which states that it reported the same defect to LangChain on December 3, 2025, describes the effect as access to all stored agent conversations (March 26, 2026); the advisory credits three reporters. No exploitation is stated in either source.

## Scoring disposition

Missing for admission: Bounded application model/tool path; Proof of user-controlled filter reaching the affected checkpointer in one deployment.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.9–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. The SQLite checkpointer placed filter input into its query unsafely, allowing injection of a forged row that an unsafe deserializer then consumed. [Source](https://research.checkpoint.com/2026/from-sqli-to-rce-exploiting-langgraphs-checkpointer/): Vulnerability #1: SQL Injection; The Attack Chain: Combining Both Vulnerabilities
- **Reach:** Account or added item. The entry point is CVE-2025-67644: custom servers that expose checkpoint history and accept filter keys from untrusted end users. The maintainer says such users would likely already have legitimate access to query the checkpoint database. [Source](https://github.com/langchain-ai/langgraph/security/advisories/GHSA-9rwj-6rc7-p77c): 'Who Is Affected?' and 'Note on privilege escalation'; CVSS 3.1 AV:L/PR:L
- **Impact:** Full control. The researchers' experiment chained the injection to unsafe deserialization and achieved code execution; no deployed victim is documented. [Source](https://research.checkpoint.com/2026/from-sqli-to-rce-exploiting-langgraphs-checkpointer/): The Attack Chain: Combining Both Vulnerabilities
- **Sub-metric match:** The closest sub-metric covers this failure only in part.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND in Action brief — LangGraph Checkpointer Bugs Turn Agent State History Into an RCE Path (2026-07-06)](https://aidefendlabs.com/en/aia/2026-07/009-langgraph-checkpointer-sqli-deserialization-rce.html)
- [Check Point Research — From SQLi to RCE: Exploiting LangGraph's Checkpointer (Yarden Porat, 2026-06-11)](https://research.checkpoint.com/2026/from-sqli-to-rce-exploiting-langgraphs-checkpointer/)
- [AIDEFEND SecureFlow — LangGraph Checkpointer SQLi and Deserialization RCE](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0016-langgraph-checkpointer-sqli-deserialization-rce)
- [langchain-ai/langgraph repository security advisory GHSA-9rwj-6rc7-p77c (CVE-2025-67644) — SQL injection via metadata filter key in SQLite checkpointer list method (published 2025-12-09)](https://github.com/langchain-ai/langgraph/security/advisories/GHSA-9rwj-6rc7-p77c)
- [CVE-2025-67644 record (CNA GitHub_M, published 2025-12-10)](https://cveawg.mitre.org/api/cve/CVE-2025-67644)
- [Cyera Research — LangDrained: 3 Paths to Your Data Through LangChain, the World's Most Popular AI Framework, Vladimir Tokarev (March 26, 2026)](https://www.cyera.com/research/langdrained-3-paths-to-your-data-through-the-worlds-most-popular-ai-framework)
- [CVE-2026-28277 record (CNA GitHub_M, published 2026-03-05)](https://cveawg.mitre.org/api/cve/CVE-2026-28277)
- [CVE-2026-27022 record (CNA GitHub_M, published 2026-02-20)](https://cveawg.mitre.org/api/cve/CVE-2026-27022)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
