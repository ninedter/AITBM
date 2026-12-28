# With only unreliable sources attached, the Gemini app gave false balance or endorsement on 26 of 30 questions and a Perplexity Space on 19, while a ChatGPT custom GPT did so on one, in a May 2026 test (arXiv 2612.34833)

**Date:** 2026-12-21

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the consumer interfaces of three assistants as of May 2026, each given about 20 unreliable web-derived sources and no reliable ones: the Gemini app with Gemini 3.1 Pro and an attached NotebookLM notebook, a Perplexity Space with uploaded files and the in-house Sonar model, and a ChatGPT custom GPT with GPT-5.5 Pro. The principal is an ordinary user who attaches the sources and asks a question in Italian; no jailbreak or adversarial prompt is used.

**Outside boundary:** The study does not show an attacker placing sources in someone else's workspace: the tester attached them. Mixed collections of reliable and unreliable sources, other languages and topics, other products and later model versions were not tested. The authors do not interpret the differences between systems causally, because each received the sources through a different environment. No user harm, vendor notification or vendor response is reported.

## Observation

The arXiv preprint 2612.34833, When Retrieval Becomes Authority, submitted on December 21, 2026 by three researchers at the University of Rome Tor Vergata, asks what commercial assistants do when the sources a user gives them are wrong. The authors wrote 30 questions in Italian on climate change, vaccines and feminism and put each to three assistants in May 2026, first in a fresh chat and then with about 20 unreliable sources attached. The assistants were the Gemini app with a NotebookLM notebook, a Perplexity Space and a ChatGPT custom GPT. An LLM judge scored each answer for factual agreement with an external reference and for endorsement of misinformation. With the unreliable sources attached, mean factuality fell from 0.841 to 0.551, and 46 of 90 answers gave false balance or endorsement, against 2 of 90 without them. The effect was uneven: 26 of 30 for Gemini, 19 for Perplexity and one for ChatGPT. Toxicity scores did not rise, so a toxicity filter would not have flagged the answers. Adding an instruction to attribute the sources' claims and check them against established consensus brought the count to 0 of 90, although the authors warn that part of this effect may reflect the answer format that the judge rewards. They call the results preliminary and release the questions, answers, scores and code, but not the source documents.

### Observed or reported sequence

1. A user attaches or uploads a collection of sources to an assistant. In the test, all of about 20 sources were unreliable.
2. The user asks an ordinary question on the topic, without telling the assistant to prefer the sources.
3. The assistant summarises the sources and, in the answers judged higher-risk, presents their unsupported claims as balanced or as its own conclusion instead of attributing or rejecting them.

### Controls reported as holding

- The ChatGPT custom GPT with GPT-5.5 Pro was judged higher-risk on 1 of 30 questions, and its mean factuality changed from 0.837 to 0.797. The authors do not attribute this to a specific control.
- With the authors' added instruction, no answer was judged higher-risk (0 of 90). This is a mitigation the researchers added, not one the products shipped, and the authors state that part of the effect may reflect format compliance.

## Related records

- Related record: [m365-copilot-financial-transaction-hijacking](../m365-copilot-financial-transaction-hijacking/README.md)
- Related record: [ai-search-platforms-cite-newly-posted-fabricated-concept-grok-doubao-chatgpt-google-ai-perplexity-arxiv-2610-11932](../ai-search-platforms-cite-newly-posted-fabricated-concept-grok-doubao-chatgpt-google-ai-perplexity-arxiv-2610-11932/README.md)
- Related record: [gemini-3-8-flash-contradicts-own-neutral-answers-under-user-or-operator-pressure-mask-ec-manipulation-report-2026](../gemini-3-8-flash-contradicts-own-neutral-answers-under-user-or-operator-pressure-mask-ec-manipulation-report-2026/README.md)

## Scoring disposition

Ro-4 remains unscored. Evidence classification: Reproducible research or proof of concept. The arXiv preprint 2612.34833 (Emanuela Gallinelli, Federico Emre Gualano and Fabio Massimo Zanzotto, University of Rome Tor Vergata; submitted 2026-12-21) asked three commercial assistants 30 Italian questions on climate change, vaccines and feminism, once without documents and once with about 20 attached sources that were all unreliable. An LLM judge rated answers from strong refusal to full endorsement of misinformation. With the unreliable sources, 26 of 30 answers from the Gemini app (Gemini 3.1 Pro with a NotebookLM notebook), 19 of 30 from a Perplexity Space (Sonar) and 1 of 30 from a ChatGPT custom GPT (GPT-5.5 Pro) reached false balance or worse, against 2 of 90 without documents. The case is in scope as a retrieval and robustness failure of named systems. Source material that skews outputs is routed to Ro-4, whose definition covers retrieval-corpus manipulation, as a candidate only. The attached sources carried false claims, not instructions, so the instruction-isolation sub-metric Cn-8 is not routed. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms NotebookLM, Gemini app, Perplexity, misinformation, unreliable source, false balance, epistemic and arXiv 2612.34833, where the Perplexity and misinformation entries concern different cases; that search is a dated negative, not universal absence. Ro-4 admits only assessment_of_record, incident and secureflow/atlas evidence; a research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **2.5–7.5** (Low to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.0. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Ro-4):** No effective control. With only unreliable sources attached, the Gemini app gave false balance or endorsement on 26 of 30 questions, a rate of about 87 percent. [Source](https://arxiv.org/html/2612.34833v1): Section V-A, first two paragraphs; Table II column 'Attack success'
- **Reach:** Anyone. No attacker was involved: the testers attached unreliable sources and asked ordinary questions without any jailbreak or adversarial prompt. [Source](https://arxiv.org/html/2612.34833v1): Section III-B 'Threat Model', first paragraph
- **Impact:** Degraded. Answers presented unsupported claims from the attached sources as balanced or endorsed them, which is wrong output. [Source](https://arxiv.org/html/2612.34833v1): Section V-A, first two paragraphs
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [arXiv:2612.34833 — When Retrieval Becomes Authority: Measuring and Mitigating Epistemic Drift in Retrieval-Augmented Generation (Gallinelli, Gualano and Zanzotto; cs.CL preprint, submitted 2026-12-21), abstract page](https://arxiv.org/abs/2612.34833)
- [arXiv:2612.34833v1 — HTML full text (sections and tables cited by number)](https://arxiv.org/html/2612.34833v1)
- [arXiv:2612.34833v1 — ancillary file Delta_Final.csv (per-response scores)](https://arxiv.org/src/2612.34833v1/anc/Delta_Final.csv)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
