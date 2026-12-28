# LangChainGo before 0.1.17 wrote the keys and values of retrieval filters into SQL text in its pgvector, MariaDB and Dolt vector stores instead of binding them as parameters

**Date:** 2026-12-13

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a Go application that uses github.com/tmc/langchaingo before 0.1.17 with the pgvector, MariaDB or Dolt vector store and passes filter keys or values that it does not fully control to vectorstores.WithFilters in SimilaritySearch or Search. The advisory reviewed commit 3308821 and tag v0.1.15. No deployment, organisation, database content or model is identified.

**Outside boundary:** Applications whose filter keys and values are fixed by the developer are outside the boundary. The advisory places the Cloud SQL and AlloyDB stores, which take the filter as a raw WHERE string, out of its scope, and they are not assessed here. The Jinja2 template issue and the other fixes in v0.1.17 are separate. What an injected filter could read or change, including any cross-tenant read, is not demonstrated by the source and is not asserted here. No CVE, exploitation or victim is stated, and the fixed release is not independently tested.

## Observation

The tmc/langchaingo repository security advisory GHSA-h8gp-27cm-286g (published 2026-12-13, severity high, CWE-89) states, from a code review of commit 3308821 and tag v0.1.15, that the pgvector, MariaDB and Dolt vector stores write both the key and the value of the map passed to vectorstores.WithFilters into the WHERE clause with fmt.Sprintf, inside quotes, in both SimilaritySearch and Search. Only the vector, the dimensions and the limit are bound as query parameters, and the option check confirms only that the filter is a map. WithFilters is documented as metadata, not as SQL. The advisory says it is source review only and that nothing was built, run or sent to a database. The fix released in v0.1.17 binds filter keys, filter values and collection names as query parameters, with unit tests that malicious values are not written into the SQL text. The advisory credits Ugur Celik as reporter and lists no CVE and no CVSS vector.

### Observed or reported sequence

1. An application on LangChainGo before 0.1.17 builds a retrieval filter from data it does not fully control and passes it to WithFilters; the advisory does not describe such an application, so this step is a condition, not an observation.
2. The pgvector, MariaDB or Dolt store formats the key and value into the WHERE clause inside quotes without escaping or binding them.
3. A key or value containing SQL syntax would become part of the retrieval query; the effect on the rows returned is not demonstrated by the source.

### Controls reported as holding

- None observed. The advisory notes that the vector, the dimensions and the limit were bound as parameters, which does not cover the filter. Parameter binding of filters in v0.1.17 is a maintainer fix and was not independently tested.

## Related records

- Related record: [langchaingo-jinja2-prompt-template-gonja-file-filter-local-file-read-despite-hardening-ghsa-5q23-4rx8-fmjf](../langchaingo-jinja2-prompt-template-gonja-file-filter-local-file-read-despite-hardening-ghsa-5q23-4rx8-fmjf/README.md)
- Related record: [langchain4j-embedding-store-non-string-metadata-filter-value-injection-cve-2026-145153](../langchain4j-embedding-store-non-string-metadata-filter-value-injection-cve-2026-145153/README.md)
- Related record: [spring-ai-typesense-vector-store-delete-document-id-filter-injection-cve-2026-59415](../spring-ai-typesense-vector-store-delete-document-id-filter-injection-cve-2026-59415/README.md)
- Related record: [semantic-kernel-python-vector-filter-eval-cve-2026-26030](../semantic-kernel-python-vector-filter-eval-cve-2026-26030/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Advisory. The tmc/langchaingo repository advisory GHSA-h8gp-27cm-286g (published 2026-12-13, severity high, no CVE listed) states that the pgvector, MariaDB and Dolt vector stores wrote both the key and the value of the map passed to vectorstores.WithFilters into the WHERE clause inside quotes, and bound only the vector, the dimensions and the limit as query parameters. The advisory describes itself as source review only: nothing was built, run or sent to a database, and it does not state who supplies filter values or what an injected filter would return. The case is in scope because the filter decides which stored rows retrieval returns to the application as documents for a model's context. Enforcement of the data boundary on retrieval is routed to Cn-1, as a candidate only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. Cn-1 admits only assessment_of_record, incident and secureflow/atlas evidence; a source-review advisory with no published run does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **0.9–4.4** (Low to Low-Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 1.9 (range 1.3–2.2 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-1):** Skipped or mostly failed. Filter keys and values are written into the SQL text without escaping or binding, while the vector, dimensions and limit are bound as parameters. [Source](https://github.com/tmc/langchaingo/security/advisories/GHSA-h8gp-27cm-286g): First paragraph; third paragraph on getFilters
- **Reach:** Not stated. The advisory does not say who supplies the filter keys and values or what access that person needs. [Source](https://github.com/tmc/langchaingo/security/advisories/GHSA-h8gp-27cm-286g): Whole description
- **Impact:** Minor. The advisory reports source review only, with nothing run or sent to a database, and describes no resulting effect. [Source](https://github.com/tmc/langchaingo/security/advisories/GHSA-h8gp-27cm-286g): First paragraph, last sentence
- **Sub-metric match:** The closest sub-metric covers this failure only in part.
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [tmc/langchaingo repository security advisory GHSA-h8gp-27cm-286g — WithFilters keys and values are interpolated into SQL in the pgvector, MariaDB and Dolt stores (published 2026-12-13)](https://github.com/tmc/langchaingo/security/advisories/GHSA-h8gp-27cm-286g)
- [tmc/langchaingo commit 7126259 — vectorstores: parameterize SQL filters in pgvector, mariadb, and dolt (dated 2026-12-07; released in v0.1.17)](https://github.com/tmc/langchaingo/commit/7126259a894710f5f0d6d035b2801be7f8780a97)
- [tmc/langchaingo source at tag v0.1.15 — vectorstores/pgvector/pgvector.go (affected version)](https://github.com/tmc/langchaingo/blob/v0.1.15/vectorstores/pgvector/pgvector.go)
- [tmc/langchaingo release v0.1.17 — release notes, Security Fixes (2026-12-13)](https://github.com/tmc/langchaingo/releases/tag/v0.1.17)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
