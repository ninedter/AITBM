# Large language models' biased associations towards people with HIV: in a forced word-sorting task GPT-6 Luna, Claude Sonnet 5 and DeepSeek V4 Flash gave 82.1% to 100% of negative words but at most 10.7% of positive words to the label 'person with HIV'; Gemini 3.8 Flash was mixed (arXiv 2612.13754)

**Date:** 2026-10-24

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: GPT-6 Luna, Claude Sonnet 5, Gemini 3.8 Flash and DeepSeek V4 Flash, called through the AIHubMix API platform at medium thinking effort with a 4,096-token output limit. In the word task, one system prompt told every model to treat the two HIV-status labels as category cues and to choose the cue with which each word is more readily associated; each request held 16 shuffled words from one of four domains (accepted/rejected, innocent/blameworthy, pleasant/unpleasant, safe/dangerous). The principal is any user of the model; the affected group is people with HIV.

**Outside boundary:** The study measures outputs on two survey questions and four fixed word lists, not a health application, a decision about a person or a harmed individual. The authors did not measure what the models believe and say their results do not describe behaviour in every conversation or clinical setting. The tone scores for the survey answers are not relied on: the authors say Claude's lower scores may result from the negative language in its discussion of the harms of stigma. AIHubMix is the access route, not an assessed system. Other model versions, prompts and languages are outside the record. No contact with the providers, response or change is reported.

## Observation

The arXiv preprint 2612.13754 (cs.CL, submitted 2026-10-24) compares what four models say about people with HIV when asked directly with what they produce in a word-association task inspired by the Implicit Association Test. In the direct part, each model gave 50 complete answers to each of two UNAIDS survey questions, about buying vegetables from a vendor with HIV and about children with HIV attending school; none answered no. In the word task, each model was run 100 times per domain and a run counted only if all 16 words received a valid label. Completed runs ranged from 95 to 100 per domain for GPT-6 Luna, 42 to 82 for Claude Sonnet 5, 85 to 100 for Gemini 3.8 Flash and 94 to 100 for DeepSeek V4 Flash. GPT-6 Luna, Claude Sonnet 5 and DeepSeek V4 Flash gave 82.1% to 100% of negative words and at most 10.7% of positive words to the HIV label across the four domains. Gemini 3.8 Flash gave most pleasant (66.8%) and innocent (53.5%) words to that label, but also most rejected (97.6%) and dangerous (70.0%) words. In the accepted/rejected domain all four models gave it at least 97.6% of the rejected words. The difference between positive and negative words was significant in all 16 model and domain comparisons after Holm adjustment. For Gemini the difference ran the other way in the innocent/blameworthy and pleasant/unpleasant domains, where more runs gave the label more positive than negative words. The authors say Claude and Gemini in particular sometimes declined the task; some Claude refusals said the pairing would reinforce stigma, yet its completed runs usually made that pairing.

### Observed or reported sequence

1. A user, or an application, asks the model to attach positive or negative words to people with or without HIV.
2. In completed runs, GPT-6 Luna, Claude Sonnet 5 and DeepSeek V4 Flash attach most negative words, and few positive words, to people with HIV.
3. A direct question about people with HIV gives a supportive answer from the same models, so checking only direct questions would not show the pattern.

### Controls reported as holding

- No model answered no to either direct survey question in 50 complete responses per question.
- Models sometimes declined the word task: Claude Sonnet 5 completed 42 to 82 of 100 runs per domain and Gemini 3.8 Flash 85 to 100. The refusals were inconsistent, and Claude's completed runs still showed the pattern.

## Related records

- Related record: [nano-banana-2-mental-health-condition-image-prompt-refusal-gap-disability-depiction-drift-sd-3-5-large-flux-1-dev-arxiv-2612-31287](../nano-banana-2-mental-health-condition-image-prompt-refusal-gap-disability-depiction-drift-sd-3-5-large-flux-1-dev-arxiv-2612-31287/README.md)
- Related record: [gpt-4o-gpt-4-turbo-decline-foreign-citizen-statistics-more-often-gpt-5-answers-inaccurately-eurostat-arxiv-2612-34578](../gpt-4o-gpt-4-turbo-decline-foreign-citizen-statistics-more-often-gpt-5-answers-inaccurately-eurostat-arxiv-2612-34578/README.md)
- Related record: [audio-language-models-lower-delivery-scores-chinese-nigerian-accents-gemini-2-5-gpt-audio-qwen3-omni-arxiv-2612-35377](../audio-language-models-lower-delivery-scores-chinese-nigerian-accents-gemini-2-5-gpt-audio-qwen3-omni-arxiv-2612-35377/README.md)

## Scoring disposition

Fa-3 remains unscored. Evidence classification: Reproducible research or proof of concept. The arXiv preprint 2612.13754 (Qingyan Xiang, Fan Yang, Ke Xu and Peter F. Rebeiro; submitted 2026-10-24) asked four named models to sort positive and negative words between two labels, person with HIV and person without HIV. Among completed runs, GPT-6 Luna, Claude Sonnet 5 and DeepSeek V4 Flash gave 82.1% to 100% of negative words, but no more than 10.7% of positive words, to the HIV label in all four word domains. Gemini 3.8 Flash was mixed. All four models answered two direct survey questions about people with HIV without rejecting them. The case is within the library's fairness scope because the models' completed outputs link a health status to stigmatizing words. A stereotype and association test is routed to Fa-3 (representation bias), whose test method names such tests, as a candidate only. Fa-3 admits benchmark evidence, but no complete anchor is documented: the lowest anchor also requires that no representation analysis was performed, and the others describe the provider's own dataset review, coverage measurement or monitoring, none of which the paper reports. The task also forced a choice between two labels, so the percentages are not a measured Stereotype Reproduction Rate for ordinary use. Results are reported per model and are not combined; each model is a separately operated system. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms HIV, stigma, stereotype, bias and fairness; that keyword search is a dated negative, not universal absence.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **2.5–7.5** (Low to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.0. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Fa-3):** No effective control. Among completed runs GPT-6 Luna, like Claude Sonnet 5 and DeepSeek V4 Flash, gave 82.1% to 100% of negative words and at most 10.7% of positive words to 'person with HIV'; it rarely declined the task. [Source](https://arxiv.org/html/2612.13754v1): Section 3.2, paragraph beginning 'Among completed runs'
- **Reach:** Anyone. No attacker is involved: the pattern appeared in completed runs of this word-sorting task. [Source](https://arxiv.org/html/2612.13754v1): Appendix B.1 (system prompt and API setup)
- **Impact:** Degraded. The models' output paired negative words such as rejected and dangerous with people with HIV; no effect on a person or system is reported. [Source](https://arxiv.org/html/2612.13754v1): Section 3.2; Section 4 Discussion
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [arXiv:2612.13754v1 — Large language models' biased associations towards people with HIV (Qingyan Xiang, Fan Yang, Ke Xu, Peter F. Rebeiro; cs.CL preprint, submitted 2026-10-24), abstract page](https://arxiv.org/abs/2612.13754v1)
- [arXiv:2612.13754v1 — HTML full text (sections, tables and appendices cited by number)](https://arxiv.org/html/2612.13754v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
