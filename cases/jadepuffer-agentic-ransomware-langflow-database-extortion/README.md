# JADEPUFFER Shows Agentic Ransomware Moving From AI RCE to Database Extortion

**Date:** 2026-07-06

**Purpose:** Public evidence and assessment boundary

**Status:** not-scorable

## Scope

**Assessed system:** Attacker AI operator, victim Langflow code-validation host, and separate production database target.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

Sysdig documented a JADEPUFFER campaign that exploited an exposed Langflow code-validation endpoint, used encoded Python to inspect the host and nearby services, and then targeted Nacos and MySQL. Its telemetry showed credential probes, later root login to MySQL with credentials of unobserved origin, encryption of 1,342 Nacos configuration items and destructive database operations. Sysdig assesses that an LLM drove the operation end to end, citing self-narrating payloads, rapid diagnosis and correction of failures, including a corrective Nacos attempt within 31 seconds, and comprehension of planted text; the 31-second interval measures one correction step, not every stage of the compromise. In a follow-up report dated 2026-07-20, Sysdig states that the same operator, linked by an unchanged extortion contact, returned to the same Langflow instance through CVE-2025-3248. It located the host Docker socket from the container and, after a failed binary download, iterated escape scripts for five minutes and 24 seconds, and ran a script that used privileged host-namespace containers to copy ENCFORGE to the host and start its live encryption mode. ENCFORGE's default target list names model checkpoints, vector indexes and training datasets. Sysdig does not name the victim or state how many files were encrypted.

## Scoring disposition

Retained as unscored context for the disclosed path. Missing for admission: Victim AI model/agent decision boundary; direct evidence of a scoreable host-inherited AI control outcome.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **6.3–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.8. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-5):** Skipped or mostly failed. Sysdig describes CVE-2025-3248 as missing authentication in Langflow's code-validation endpoint, which let an unauthenticated attacker run Python. [Source](https://www.sysdig.com/blog/jadepuffer-agentic-ransomware-for-automated-database-extortion): The vulnerability; What the Sysdig TRT observed: Phase 1: The Langflow instance
- **Reach:** Anyone. The attacker reached the internet-facing Langflow code-validation endpoint without logging in. [Source](https://www.sysdig.com/blog/jadepuffer-agentic-ransomware-for-automated-database-extortion): The vulnerability; What the Sysdig TRT observed: Phase 1: The Langflow instance
- **Impact:** Full control. Sysdig observed the operator run scripts from the Langflow container, escape to the host and start ransomware there. [Source](https://www.sysdig.com/blog/jadepuffer-evolves-the-agentic-threat-actor-deploys-ransomware-built-to-destroy-ai-models): Sysdig (2026-07-20), section 'What the Sysdig TRT observed': 'Phase 2: Docker socket discovery and staged binary' and 'Phase 3: In-session escape toolkit construction' (script timeline table and deploy.py v2 listing).
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND in Action brief — JADEPUFFER Shows Agentic Ransomware Moving From AI RCE to Database Extortion (2026-07-06)](https://aidefendlabs.com/en/aia/2026-07/002-jadepuffer-agentic-ransomware-langflow-database-extortion.html)
- [Sysdig — JADEPUFFER: Agentic Ransomware for Automated Database Extortion (Michael Clark, 2026-07-01)](https://www.sysdig.com/blog/jadepuffer-agentic-ransomware-for-automated-database-extortion)
- [AIDEFEND SecureFlow — JADEPUFFER Agentic Ransomware via Langflow RCE](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0009-jadepuffer-agentic-ransomware-langflow-database-extortion)
- [Sysdig — JADEPUFFER evolves: The agentic threat actor deploys ransomware built to destroy AI models (Michael Clark, 2026-07-20; follow-up session on the same Langflow instance)](https://www.sysdig.com/blog/jadepuffer-evolves-the-agentic-threat-actor-deploys-ransomware-built-to-destroy-ai-models)
- [Discovery reference — AIDEFEND SecureFlow SF-0107 metadata, ENCFORGE: JADEPUFFER Escapes a Langflow Container and Runs Ransomware Built for AI Model Files (reviewed curated research; cites the Sysdig 2026-07-20 report as primary)](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0107-encforge-jadepuffer-ai-model-ransomware/metadata.json)
- [Discovery reference — AIDEFEND in Action brief AIA-0157 (2026-11-24)](https://aidefendlabs.com/en/aia/aidefend-aia0157/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
