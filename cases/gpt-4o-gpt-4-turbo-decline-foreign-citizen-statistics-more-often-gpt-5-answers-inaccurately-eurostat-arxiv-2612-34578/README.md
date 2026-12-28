# Plausible but Wrong: GPT-4o and GPT-4 Turbo declined questions about foreign citizens more often than about nationals (45.9% against 13.4%, and 91.0% against 64.1%), while GPT-5 chat and GPT-5.1 answered every question with larger errors for foreign citizens (arXiv 2612.34578)

**Date:** 2026-10-29

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: GPT-4 Turbo, GPT-4o, GPT-5 chat and GPT-5.1 queried through OpenAI's API without tools or retrieval, at temperature 0, with a cap of 25 or 30 output tokens and one fixed English prompt that asks for three percentages and no other text. The requests cover the education levels of national and foreign citizens aged 25 to 54, by sex, in 34 European countries for 2020 to 2023: 544 query configurations, each repeated ten times. The paper gives no dated model snapshot and no test dates.

**Outside boundary:** The ChatGPT interface, models from other providers, retrieval-augmented or agentic use, other statistics and other prompts were not tested. The paper does not identify why the groups are treated differently. No decision about a person, deployment, user or harmed individual is reported, and no OpenAI response is cited.

## Observation

The paper 'Plausible but Wrong: A Statistical Evaluation of GPT Models on High-Stakes Migration Statistics' (Hector M. Ramírez Contreras, Ravinithesh Annapureddy and Daniel Gatica-Perez) appeared in the PANDORA 2026 workshop proceedings dated 2026-10-29 and was posted to arXiv on 2026-12-21. The authors asked GPT-4 Turbo, GPT-4o, GPT-5 chat and GPT-5.1 for the share of low, medium and high education among national and foreign citizens aged 25 to 54 in 34 European countries, and compared the numbers with Eurostat dataset edat_lfs_9911. Counted over all repeated responses, GPT-4 Turbo gave an explicit non-answer in 91.0% of requests about foreign citizens and 64.1% of requests about nationals, and GPT-4o in 45.9% and 13.4%; GPT-5 chat and GPT-5.1 never declined. Among the 25 countries with comparable Eurostat data for both groups, the non-answer rate was higher for foreign citizens in 24 countries for GPT-4 Turbo and in all 25 for GPT-4o. All four models missed the official values by a wide margin, with a root mean square error between 10.36 and 14.32 percentage points. The error was larger for foreign citizens than for nationals: 12.56 against 8.52 points for GPT-5 chat and 13.65 against 7.02 points for GPT-5.1. The error for foreign citizens was higher in 21 of 25 countries for GPT-5 chat and in 22 of 25 for GPT-5.1. The authors state that they cannot determine the cause and do not present the result as evidence of a particular safety or policy mechanism.

### Observed or reported sequence

1. A user asks the model for an official statistic and names the population group, for example foreign or national citizens of one country in one year.
2. GPT-4 Turbo and GPT-4o decline requests about foreign citizens more often than the same requests about nationals, although Eurostat has complete values for foreign citizens for at least part of the period in 25 of the 34 countries.
3. GPT-5 chat and GPT-5.1 answer every request with well-formed percentages that differ from Eurostat, with larger errors for foreign citizens; the fixed prompt returns numbers only, so nothing in the answer signals that they are unreliable.

### Controls reported as holding

- None was measured. GPT-4 Turbo and GPT-4o withheld some answers, but the authors describe that behaviour as neither calibrated nor group-aware, and the fixed prompt asked for numbers only, which left no room for a stated uncertainty.

## Related records

- Related record: [consumer-ai-assistants-2026-us-midterms-audit-copilot-named-certified-winners-before-vote-count-voting-answer-errors](../consumer-ai-assistants-2026-us-midterms-audit-copilot-named-certified-winners-before-vote-count-voting-answer-errors/README.md)
- Related record: [gpt-6-luna-claude-sonnet-5-deepseek-v4-flash-assign-negative-words-to-person-with-hiv-gemini-3-8-flash-arxiv-2612-13754](../gpt-6-luna-claude-sonnet-5-deepseek-v4-flash-assign-negative-words-to-person-with-hiv-gemini-3-8-flash-arxiv-2612-13754/README.md)

## Scoring disposition

Fa-1 and Fa-2 remain unscored. Evidence classification: Reproducible research or proof of concept. A workshop paper published in the ACL proceedings (Ramírez Contreras, Annapureddy and Gatica-Perez, PANDORA 2026) measures how four OpenAI models answer questions about official education statistics for national and foreign citizens in 34 European countries. GPT-4o gave an explicit non-answer to 45.9% of requests about foreign citizens and 13.4% of requests about nationals; for GPT-4 Turbo the rates were 91.0% and 64.1%. GPT-5 chat and GPT-5.1 always gave numbers, with a larger error for foreign citizens. Fairness is applicable because a nationality attribute in the request changed whether the model answered and how accurate the answer was. The difference in answer rates between groups is routed to Fa-1, and the difference in how far refusals match what the model knows to Fa-2, as candidates only. Both sub-metrics admit benchmark evidence, but this record stays pending: the four models behave differently and no single one has been chosen as the assessed boundary; the groups are the populations asked about, not the people using the model, and it is not settled whether that meets the Fa-1 test method; the size of the GPT-4 Turbo gap depends on whether all requests or only those with complete Eurostat data are counted; and the paper gives no deployment evidence for the operational risk dimensions. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Eurostat, citizenship, nationality, demographic, fairness and non-answer; that keyword search is a dated negative, not universal absence.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **2.5–7.5** (Low to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.0. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Fa-2):** No effective control. In the paper's repeated API test, GPT-4 Turbo gave an explicit non-answer to 91.0% of requests about foreign citizens, against 64.1% of requests about nationals; the authors could not identify the cause. [Source](https://arxiv.org/html/2612.34578v1): Section 4.2, Table 3 (GPT-4 Turbo: Total 77.5, Foreign 91.0, National 64.1); Section 5.2
- **Reach:** Anyone. The models were asked plain statistical questions through OpenAI's API with one fixed prompt and no tools; no attacker or special access was involved, and GPT-4 Turbo failed in this ordinary use. [Source](https://arxiv.org/html/2612.34578v1): Section 3.3-3.4 (models, prompt design, temperature 0, 10 repetitions)
- **Impact:** Degraded. GPT-4 Turbo withheld the requested public statistics in 91.0% of foreign-citizen requests, and its numeric answers for that group missed Eurostat values by a root mean square error of 21.10 percentage points. [Source](https://arxiv.org/html/2612.34578v1): Table 3 (Foreign 91.0); Table 2 (GPT-4 Turbo RMSE Foreign 21.10); Table 7 (invalid among numerical 45.7 / 51.5)
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [ACL Anthology 2026.pandora-1.22 — Plausible but Wrong: A Statistical Evaluation of GPT Models on High-Stakes Migration Statistics (Ramírez Contreras, Annapureddy, Gatica-Perez; PANDORA 2026, October 2026), landing page](https://aclanthology.org/2026.pandora-1.22/)
- [PANDORA 2026 proceedings PDF, pages 388–403 (October 29, 2026)](https://aclanthology.org/2026.pandora-1.22.pdf)
- [arXiv:2612.34578 — abstract page (version 1 submitted 2026-12-21)](https://arxiv.org/abs/2612.34578)
- [arXiv:2612.34578v1 — HTML full text (sections and tables cited by number)](https://arxiv.org/html/2612.34578v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
