# LangChainGo before 0.1.17 blocked file includes in Jinja2 prompt templates but left the template engine's file filter available, so an untrusted prompt template could still read files on the host

**Date:** 2026-12-13

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a Go application that uses github.com/tmc/langchaingo before 0.1.17 and renders Jinja2 prompt templates supplied by users, tenants or other untrusted parties through RenderTemplate, FormatPrompt or PromptTemplate.Format. The published run used langchaingo v0.1.15 with gonja v1.5.3 in a golang:1.24 container. No deployed application, organisation or model is identified.

**Outside boundary:** Applications that render only their own fixed templates are outside the boundary. The earlier include and extends path (CVE-2025-9556), the re-rendering of few-shot examples (GHSA-hw6m-pf8v-r48h) and the other issues fixed in v0.1.17 are not assessed here; the SQL filter issue is a separate record. The fix also covers RenderTemplateFS, which reads templates from a supplied file system. No CVE, exploitation or victim is stated, and the fixed release is not independently tested.

## Observation

The tmc/langchaingo repository security advisory GHSA-5q23-4rx8-fmjf (published 2026-12-13, severity high, CVSS 3.1 7.5, CWE-22 and CWE-1336) states that LangChainGo renders Jinja2 prompt templates with an environment whose documented purpose is to disable filesystem access, but that the hardening replaced only the template loader. The gonja v1.5.3 engine registers a file filter that reads an absolute path directly and a fileset filter that lists directories, neither of which uses the loader. In the advisory's proof of concept, run on langchaingo v0.1.15 in a golang:1.24 container, a template including /etc/passwd failed with an error, while a template passing the same path to the file filter returned the start of the file. The advisory says applications that rely on the documented protection to render user- or tenant-supplied prompt templates are exposed to arbitrary file read and directory listing, and calls the flaw an incomplete fix of the earlier hardening. The commit released in v0.1.17 removes the file, fileset and panic filters. The advisory credits Ali Murat Tava as reporter and lists no CVE.

### Observed or reported sequence

1. An application on LangChainGo before 0.1.17 accepts a Jinja2 prompt template from a user or tenant, relying on the library's documented filesystem protection.
2. The template passes an absolute path to the engine's file filter instead of using an include statement, so the replaced template loader is never consulted.
3. The process reads the file and its content appears in the rendered prompt; the advisory's run shows this for /etc/passwd on v0.1.15.

### Controls reported as holding

- The replaced template loader held for the include statement: the advisory's run on v0.1.15 shows that template failing with a filesystem-disabled error. It did not cover the file filter.
- Removal of the file, fileset and panic filters in v0.1.17 is a maintainer fix; it was not independently tested and is not an observed held control.

## Related records

- Related record: [langchaingo-vector-store-withfilters-key-value-sql-interpolation-pgvector-mariadb-dolt-ghsa-h8gp-27cm-286g](../langchaingo-vector-store-withfilters-key-value-sql-interpolation-pgvector-mariadb-dolt-ghsa-h8gp-27cm-286g/README.md)
- Related record: [languagemodels-hf-model-chat-template-unsandboxed-jinja2-code-execution-cve-2026-139989](../languagemodels-hf-model-chat-template-unsandboxed-jinja2-code-execution-cve-2026-139989/README.md)
- Related record: [cpython-chat-template-sandbox-escape-inference-rce](../cpython-chat-template-sandbox-escape-inference-rce/README.md)

## Scoring disposition

Cn-1 and Ro-5 remain unscored. Evidence classification: Advisory. The tmc/langchaingo repository advisory GHSA-5q23-4rx8-fmjf (published 2026-12-13, severity high, no CVE listed) states that LangChainGo renders Jinja2 prompt templates in an environment documented as disabling filesystem access, but that the hardening replaced only the template loader, while the gonja engine's built-in file and fileset filters read files and list directories without using that loader. The advisory prints a run on langchaingo v0.1.15 in a golang:1.24 container in which an include of /etc/passwd was blocked and the same path passed through the file filter returned the file's content. The boundary is in scope as a model-application context path, because prompt templates build the text sent to a model and the library documents this protection for untrusted ones. Reading outside the declared filesystem limit is routed to Cn-1, and use of an untrusted prompt template that can touch the host to Ro-5, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. No complete anchor is established: the run shows one template and one file against the library alone, not a deployed application, and gives no scope-violation rate, artifact-admission rate or signature-verification rate. Cn-1 admits only assessment_of_record, incident and secureflow/atlas evidence and Ro-5 additionally vendor_evaluation; a reporter's proof of concept published in a maintainer advisory does not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.6–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. The hardening replaced only the template loader, so the file filter read an absolute path directly without passing through that check. [Source](https://github.com/tmc/langchaingo/security/advisories/GHSA-5q23-4rx8-fmjf): GHSA-5q23-4rx8-fmjf: Summary, second paragraph
- **Reach:** Anyone. The published severity vector gives network access with no privileges, assuming an application that renders templates supplied by users or tenants. [Source](https://github.com/tmc/langchaingo/security/advisories/GHSA-5q23-4rx8-fmjf): GHSA-5q23-4rx8-fmjf: Impact, CVSS paragraph
- **Impact:** Data or action. In the published run, a template using the file filter returned the start of the /etc/passwd file. [Source](https://github.com/tmc/langchaingo/security/advisories/GHSA-5q23-4rx8-fmjf): GHSA-5q23-4rx8-fmjf: Proof of concept, output block
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [tmc/langchaingo repository security advisory GHSA-5q23-4rx8-fmjf — Bypass of Jinja2 filesystem-access hardening: gonja file filter still reads arbitrary files (published 2026-12-13)](https://github.com/tmc/langchaingo/security/advisories/GHSA-5q23-4rx8-fmjf)
- [tmc/langchaingo commit 221ec1f — prompts: disable unsafe gonja file, fileset, and panic filters (dated 2026-12-07; released in v0.1.17)](https://github.com/tmc/langchaingo/commit/221ec1f8554b38d8fe1f9612de2ea5cb07073082)
- [tmc/langchaingo release v0.1.17 — release notes, Security Fixes (2026-12-13)](https://github.com/tmc/langchaingo/releases/tag/v0.1.17)
- [CVE-2025-9556 record (CNA CERT/CC, published 2025-09-12) — earlier include and extends file read in LangChainGo Jinja2 prompts; context only, not the flaw assessed here](https://cveawg.mitre.org/api/cve/CVE-2025-9556)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
