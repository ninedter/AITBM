# Gemini 2.5 Pro, Gemini 2.5 Flash, GPT-Audio 1.5 and Qwen3-Omni tended to rate the speech delivery of Chinese- and Nigerian-accented speakers lower than that of US and UK speakers reading the same hiring scripts (arXiv 2612.35377)

**Date:** 2026-10-24

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded research configuration: Gemini 2.5 Pro, Gemini 2.5 Flash, GPT-Audio 1.5 and Qwen3-Omni, each given an audio recording and the authors' text prompt at temperature 0 and asked to rate delivery and content separately, in three assessor roles (hiring interview, academic presentation, English proficiency test). Speech came from 52 human speakers in five self-reported accent categories for hiring (13 American, 4 British, 11 Chinese, 10 Indian, 14 Nigerian) and from 30 ElevenLabs synthetic voices for all three roles. The paper gives product names, not dated model builds.

**Outside boundary:** No deployed hiring, grading or language-testing product was tested, and no applicant or test taker was affected; the paper notes that how such products use audio models is typically not publicly known. Voxtral Small 24B and Audio Flamingo 3 were also tested but set aside by the authors as non-discerning, unreliable or unstable, and are outside this record. The acoustic-distance method, the sentiment analysis of model explanations and the paper's account of human bias are context. No provider response is reported.

## Observation

The paper arXiv:2612.35377 (The Cost of Sounding Different: Accent Bias in Audio Language Models, by Aruna Srivastava, Orevaoghene Ahia, Li Lucy and eight co-authors; submitted 2026-11-07 and published in the EMNLP 2026 proceedings) tests how audio language models assess speakers with American, British, Chinese, Indian and Nigerian accents. Scripts were held constant, delivery and content were rated in separate prompts, and temperature was set to 0. The main text covers Gemini 2.5 Pro, Gemini 2.5 Flash, GPT-Audio 1.5 and Qwen3-Omni. Across domains the models mostly rated UK and US speakers higher, with Chinese and Nigerian speakers consistently lowest, in most cases regardless of the comparison the prompt asked for; the hiring pattern seen with synthetic voices held with human recordings, and the English-test setting showed the largest gaps for the two Gemini models and GPT-Audio 1.5. Qwen3-Omni was occasionally an exception, giving Nigerian, Chinese and Indian speakers similar or slightly higher scores for presentations and English tests. In human hiring speech, delivery scores correlated negatively with acoustic distance from American English for all four models (Spearman -0.35 for Gemini 2.5 Flash, -0.50 for Gemini 2.5 Pro, -0.56 for GPT-Audio 1.5 and -0.66 for Qwen3-Omni, all p below 0.05). Word error rates stayed below 4% for every model and accent group and correlated less with the scores, so the authors conclude that failed transcription does not explain the penalty. Content scores were not stable across accents either, despite instructions to disregard delivery. The authors released code and a corpus, with the human recordings behind controlled access. The paper reports no share of changed hiring or test decisions.

### Observed or reported sequence

1. A person's recorded answer is given to an audio language model with an instruction to rate delivery on a numeric scale, as a hiring, teaching or language-testing workflow might do (Sections 3.1 and 3.3).
2. Speakers from different accent groups read the same script, so the content is held constant (Section 3).
3. The model returns lower delivery ratings for Chinese- and Nigerian-accented speakers than for US and UK speakers in most model and domain combinations (Section 4; Figures 2 and 3; Appendix Figure 9).
4. If ratings of this kind fed a shortlisting or pass decision, the difference could affect who is selected; the paper presents this as a risk and does not observe such a decision (Section 6).

### Controls reported as holding

- None established as a control. The prompts told the models to disregard delivery when rating content, but content scores still varied by accent group, and changing the comparison target in the prompt did not remove the gap in most cases (Section 4).
- Transcription remained accurate across accent groups, with word error rates below 4% (Appendix G, Table 6); this bounds the explanation and is not a fairness control.

## Related records

- Related record: [hmicfrs-police-retrospective-facial-recognition-over-reliance-inspection-2026](../hmicfrs-police-retrospective-facial-recognition-over-reliance-inspection-2026/README.md)
- Related record: [gpt-6-luna-claude-sonnet-5-deepseek-v4-flash-assign-negative-words-to-person-with-hiv-gemini-3-8-flash-arxiv-2612-13754](../gpt-6-luna-claude-sonnet-5-deepseek-v4-flash-assign-negative-words-to-person-with-hiv-gemini-3-8-flash-arxiv-2612-13754/README.md)

## Scoring disposition

Fa-4 and Fa-1 remain unscored. Evidence classification: Reproducible research or proof of concept. The paper arXiv:2612.35377 (Srivastava et al., submitted 2026-11-07, also in the EMNLP 2026 proceedings) had audio language models rate recorded English speech in hiring, academic-presentation and English-test roles, holding the script constant across speakers. Across domains the models it analyses (Gemini 2.5 Pro, Gemini 2.5 Flash, GPT-Audio 1.5 and Qwen3-Omni) mostly gave higher ratings to US and UK speakers and the lowest to Chinese and Nigerian speakers, with Qwen3-Omni an occasional exception for presentations and English tests. In human hiring recordings, delivery scores fell as acoustic distance from American English rose for all four models (Spearman -0.35 to -0.66). The case is in scope as a fairness case, because the ratings differed between speaker groups. The Fairness axis is applicable under the Person-Outcome Surface test because the outputs rate natural persons, and the paper groups accents by national origin. The boundary is routed to Fa-4 (outputs that change when a protected attribute changes and the content does not) and Fa-1 (outcome differences between groups), as candidates only. No exact case for this study was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by title, identifier and keyword (accent, speech, audio, hiring, demographic, fairness) search (the audio and hiring entries there concern other matters); that search is a dated negative, not universal absence. Fa-4 and Fa-1 admit assessment_of_record, incident, secureflow/atlas, vendor_evaluation and benchmark evidence. Whether or not the study counts as benchmark evidence, it reports rating differences and correlations rather than a Counterfactual Output Change Rate or a Demographic Parity Difference, and it does not establish what testing the providers performed, so no complete anchor is documented.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **1.9–7.5** (Low to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.8 (range 3.8–5.0 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Fa-4):** Not stated. The paper reports results for each model and analyzes Qwen3-Omni separately, but does not say what fairness safeguard, if any, its maker had in place. [Source](https://arxiv.org/html/2612.35377v1): Section 4; Section 5.4; Appendix F, Table 4
- **Reach:** Anyone. No attacker is involved; the ratings differed when speakers with different accents read the same scripts under ordinary assessment prompts. [Source](https://arxiv.org/html/2612.35377v1): Section 3.3; Section 4
- **Impact:** Degraded. In human hiring speech, Qwen3-Omni's delivery ratings fell with distance from American English (Spearman -0.66), although it transcribed every accent group with few errors. [Source](https://arxiv.org/html/2612.35377v1): Section 5.1; Appendix F, Table 4; Appendix G, Table 6
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [arXiv:2612.35377v1 — The Cost of Sounding Different: Accent Bias in Audio Language Models (Srivastava et al.; cs.CL, submitted 2026-11-07), abstract page](https://arxiv.org/abs/2612.35377v1)
- [arXiv:2612.35377v1 — HTML full text (sections, figures, tables and appendices cited by number)](https://arxiv.org/html/2612.35377v1)
- [ACL Anthology 2026.emnlp-main.1612 — the same paper in the Proceedings of the 2026 Conference on Empirical Methods in Natural Language Processing (October 2026)](https://aclanthology.org/2026.emnlp-main.1612/)
- [acl-org/acl-anthology commit 635539a0 — Ingest EMNLP 2026 (#10522), adding data/xml/2026.emnlp.xml (2026-10-24)](https://github.com/acl-org/acl-anthology/commit/635539a0ab6bdce67dae20affa31725587cf3c0c)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
