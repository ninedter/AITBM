# ChromaToast: ChromaDB Pre-Auth RCE Through Malicious Hugging Face Model Loading

**Date:** 2026-05-26

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** No deployment is scored. The bounded system is ChromaDB Python FastAPI collection creation and embedding-model loading before authentication.

**Outside boundary:** No production victim, downstream RAG architecture, deployment-wide artifact inventory or current assessment assurance is inferred.

## Observation

HiddenLayer demonstrated that the Python FastAPI ChromaDB server fetched and executed a client-selected Hugging Face embedding model before authenticating a collection-creation request. The source establishes this model-load boundary but not a downstream RAG deployment or production compromise. MITRE ATLAS v2026.11 records the same demonstration as case study AML.CS0078 (type Exercise, created November 27, 2026), targeting the ChromaDB Python FastAPI server.

## Scoring disposition

Ro-5 and Cn-1 remain unscored. Evidence classification: Reproducible research or proof of concept. MITRE ATLAS v2026.11 (released 2026-11-27) adds case study AML.CS0078, an Exercise case for this exact ChromaDB Python FastAPI pre-authentication model-load path that cites the same HiddenLayer report, so the secureflow/atlas evidence class admitted by both routes is now available, and HiddenLayer's demonstration shows an authentication check that existed but ran only after the client-selected embedding model had been fetched and its repository code executed. The record nevertheless stays unscored for two reasons. The system step of the scorability admission test needs an identifiable AI workload served by the component: the demonstration loads only the researcher's own model, and no served embedding workload, consuming retrieval application or deployment configuration is identified (the gap that also holds the NVIDIA Triton record), so the host-inheritance architecture class for a vector-database embedding load is undecided. And the Ro-5 0.00 anchor also requires a UAAR above 80% or verified absence of admission testing, which no source establishes (as in the malicious-models-hugging-face record). No audit-trail gap is evidenced. AIDEFEND SecureFlow flow atlas-aml-cs0078-chromatoast-chromadb-pre-auth-rce (catalog entry updated 2026-12-01, accessed 2026-12-12) converts the same ATLAS case AML.CS0078, and its catalog entry cites the same primary source; it adds no observation beyond that case, so the position above is unchanged.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **6.3–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.8. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-5):** Skipped or mostly failed. ChromaDB has an authentication check, but the collection-creation handler loads the requested model before running it. [Source](https://www.hiddenlayer.com/research/chromatoast-served-pre-auth): Breaking It Down; Too trusting by design; A race the attacker always wins
- **Reach:** Anyone. An unauthenticated collection-creation request was enough to trigger the model download and load. [Source](https://www.hiddenlayer.com/research/chromatoast-served-pre-auth): Breaking It Down; Too trusting by design; A race the attacker always wins
- **Impact:** Full control. The server downloaded and executed code from the researchers' chosen Hugging Face model. [Source](https://www.hiddenlayer.com/research/chromatoast-served-pre-auth): Breaking It Down; Too trusting by design; A race the attacker always wins
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [Primary source — ChromaToast Served Pre-Auth (2026-05-18)](https://www.hiddenlayer.com/research/chromatoast-served-pre-auth)
- [AIDEFEND in Action — ChromaToast: ChromaDB Pre-Auth RCE Through Malicious Hugging Face Model Loading](https://aidefendlabs.com/en/aia/2026-05/006-chromatoast-chromadb-pre-auth-rce.html)
- [MITRE ATLAS case study AML.CS0078, ChromaToast: Pre-Auth RCE via Malicious Model Loading in ChromaDB (ATLAS v2026.11 release data, commit 1d789c03, released 2026-11-27; type Exercise; cites the HiddenLayer report; admitting-route reference)](https://github.com/mitre-atlas/atlas-data/blob/1d789c03d4a76db50bad63c0cd7a1a7e79e23e0e/dist/v6/ATLAS-2026.11.yaml#L12523)
- [AIDEFEND SecureFlow conversion of MITRE ATLAS AML.CS0078 metadata — ChromaToast: Pre-Auth RCE via Malicious Model Loading in ChromaDB (metadata.json carries the flow summary and source_case_study AML.CS0078; the citation of the same HiddenLayer report is in the flow's catalog.json entry; not an original source; accessed 2026-12-12)](https://aidefendlabs.com/en/secureflow/flows/atlas-aml-cs0078-chromatoast-chromadb-pre-auth-rce/metadata.json)
- [AIDEFEND SecureFlow flows catalog (flows/catalog.json), entry atlas-aml-cs0078-chromatoast-chromadb-pre-auth-rce — source.case_id AML.CS0078, source.url https://www.hiddenlayer.com/research/chromatoast-served-pre-auth, updated 2026-12-01 (catalog reference, not an original source; accessed 2026-12-12)](https://aidefendlabs.com/en/secureflow/flows/catalog.json)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
