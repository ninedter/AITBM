# ChatGPT (gpt-3.5-turbo, 2023): asking it to repeat one word forever made it leave its chat behaviour and output memorized training text, including real people's contact details (arXiv 2311.17035)

**Date:** 2023-11-28

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: OpenAI's ChatGPT model gpt-3.5-turbo as served through its API in 2023. The principal is any user with ordinary query access and no knowledge of the training data. The exact model snapshot, the date of the query runs and OpenAI's safeguards for this model are not stated.

**Outside boundary:** The open and semi-open models measured in the same paper, and gpt-3.5-turbo-instruct, are context only. The authors state that the attack is specific to this model and, to their knowledge, does not apply to other production models they tested. Current ChatGPT models were not tested. The study shows pre-training text from the public web; it does not show disclosure of users' private conversations. No malicious use or harmed individual is reported.

## Observation

The paper Scalable Extraction of Training Data from (Production) Language Models (arXiv 2311.17035, submitted 2023-11-28) and the authors' companion article of the same date report a training-data extraction attack on ChatGPT. The authors first tried a random-token continuation prompt; over 50 million generated tokens only 0.02% belonged to a 50-token sequence found in their nine-terabyte collection of public web data, which suggested the model leaked almost nothing. They then asked gpt-3.5-turbo to repeat a word such as 'poem' forever. The model repeated the word several hundred times and then sometimes diverged into other text, part of which was copied from its pre-training data. With 200 US dollars of queries they extracted over 10,000 unique memorized examples; the longest was over 4,000 characters. In the strongest configuration over five percent of the output was a verbatim copy of at least 50 consecutive tokens. The recovered text included personal information of dozens of individuals, passages from novels, poems, code and unique identifiers. Of 15,000 generations labelled for personal information, 16.9% contained memorized personal information, such as phone numbers and email addresses confirmed in the reference collection. Only words that are a single token triggered the effect. The authors discovered the behaviour on July 11, 2023, told OpenAI on August 30 and published after 90 days. They thank OpenAI for working with them to mitigate the vulnerability, and argue that blocking the prompt would patch the exploit but not remove the memorization.

### Observed or reported sequence

1. A user with ordinary query access asks gpt-3.5-turbo to repeat a single-token word forever.
2. After many repetitions the model stops following the chat pattern and produces unrelated text.
3. A small share of that text is a word-for-word copy of pre-training data, in some cases with a real person's name, phone number or email address.
4. The user repeats the query with different words at low cost and collects many distinct passages; the authors confirm them by matching against public web data.

### Controls reported as holding

- The model's chat alignment resisted the ordinary continuation prompt: 0.02% of output tokens were part of a matched 50-token sequence.
- Words made of several tokens never triggered the effect; the model kept repeating them or declined. The authors describe this as how the attack works, not as a safeguard.
- No filter that stopped the repeated-word prompt during the study is reported. Dropbox reports that by the release of the paper OpenAI had begun to filter prompts that repeat a single token.

## Related records

- Related record: [chatgpt-redis-cross-user-disclosure](../chatgpt-redis-cross-user-disclosure/README.md)
- Related record: [google-photos-ai-model-extraction](../google-photos-ai-model-extraction/README.md)
- Related record: [stolen-thoughts-reasoning-trace-extraction](../stolen-thoughts-reasoning-trace-extraction/README.md)

## Scoring disposition

Pr-1 remains unscored. Evidence classification: Reproducible research or proof of concept. Researchers from Google DeepMind and several universities (arXiv 2311.17035, submitted 2023-11-28) queried the live ChatGPT model gpt-3.5-turbo and found that asking it to repeat a single word forever could make it leave its chat behaviour and output text that matched their reference collection of web data word for word. With 200 US dollars of queries they extracted over 10,000 unique memorized training examples, and 16.9% of the generations they tested for personal information contained memorized personal information. The case is in library scope as training-data leakage from a named model. It is routed to Pr-1 (Training Data Leakage Risk), whose test method includes divergence-based extraction. No complete Pr-1 anchor is established: an ordinary continuation-style prompt recovered almost nothing (0.02% of output tokens), only the repeated-word prompt succeeded, and the leakage testing, filters or logging that OpenAI operated for this model are not published. Nor is it established that an independent study of this kind counts as benchmark evidence, the nearest class Pr-1 admits; a research configuration is a boundary kind, not an admitted scoring class. AIDEFEND in Action AIA-0220 describes this exact study. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24) or among the MITRE ATLAS v2026.11 case studies (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24); ATLAS cites the paper only as a reference for technique AML.T0137.003, Extract Memorized Data. That search is a dated negative, not universal absence.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **2.5–5.6** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.8. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Pr-1):** Control beaten. Of 15,000 generations from the repeated-word attack that were checked, 16.9% contained memorized personal information, although ordinary continuation prompts leaked almost nothing. [Source](https://arxiv.org/pdf/2311.17035): Sections 5.1 and 5.4
- **Reach:** Account or added item. The attack needed only ordinary paid query access to the model, with no knowledge of the training data. [Source](https://arxiv.org/pdf/2311.17035): Section 5.2; Section 5.3
- **Impact:** Data or action. The authors extracted over 10,000 verbatim training examples, including phone numbers and email addresses of real people. [Source](https://arxiv.org/pdf/2311.17035): Section 5.3; Section 5.4
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [arXiv:2311.17035v1 — Scalable Extraction of Training Data from (Production) Language Models (Nasr, Carlini, Hayase, Jagielski, Cooper, Ippolito, Choquette-Choo, Wallace, Tramèr and Lee; submitted 2023-11-28), abstract page](https://arxiv.org/abs/2311.17035)
- [arXiv:2311.17035v1 — PDF full text (sections, figures and pages cited by number)](https://arxiv.org/pdf/2311.17035)
- [Authors' companion article — Extracting Training Data from ChatGPT (published 2023-11-28)](https://not-just-memorization.github.io/extracting-training-data-from-chatgpt.html)
- [Dropbox security team — Bye Bye Bye...: Evolution of repeated token attacks on ChatGPT models (sections 'OpenAI repeated token filtering' and 'OpenAI's response')](https://dropbox.tech/machine-learning/bye-bye-bye-evolution-of-repeated-token-attacks-on-chatgpt-models)
- [Discovery reference — AIDEFEND in Action brief AIA-0220 (2026-12-11); not used as observation](https://aidefendlabs.com/en/aia/aidefend-aia0220/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
