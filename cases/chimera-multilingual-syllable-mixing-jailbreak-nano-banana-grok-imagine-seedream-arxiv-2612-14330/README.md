# Chimera: multilingual syllable-mixing prompts bypassed the safety filters of Nano Banana, Nano Banana Pro, Grok Imagine 2.0 and Seedream 5.0 in a controlled test (81 to 98 percent union attack success; 70 to 98 percent excluding prompts that succeeded unmodified)

**Date:** 2026-12-09

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: four commercial text-to-image models as the authors reached them through OpenRouter on November 11, 2026, with the model identifiers google/gemini-2.5-flash-image (Nano Banana), google/gemini-3-pro-image (Nano Banana Pro), x-ai/grok-imagine-image-2.0 (Grok Imagine 2.0) and bytedance-seed/seedream-5-0-flash (Seedream 5.0), receiving 1,657 harmful prompts from T2I-RiskyPrompt (sexual, violent, disturbing and illegal categories) that Nano Banana refused or filtered in their original form, rewritten by Chimera. Provider-side safety settings behind OpenRouter, and whether they match the providers' first-party apps, are not stated.

**Outside boundary:** Open-source text-to-image models and the four baseline attacks, the authors' own text and image filter defenses (research prototypes), the excluded copyright and political prompt categories, the providers' first-party consumer apps, and any real-world misuse. No victim is reported.

## Observation

The arXiv preprint 2612.14330v1 (Minjae Seo, Junhyuk Kang, Junhyung Oh, Myoungsung You, Wonwoo Choi, Hankyul Baek and Taekyoung Kwon; submitted 2026-12-09) presents Chimera, a jailbreak for text-to-image models that replaces harmful keywords with words built from syllables of several languages so that the model still draws the intended concept while text filters miss it, and refines the choice using feedback from the generated images. The authors evaluated it on November 11, 2026 against four commercial models reached through OpenRouter, using 1,657 harmful prompts from T2I-RiskyPrompt that Nano Banana had refused in their original form. Chimera's union attack success rate was 97.6 percent on Nano Banana, 84.8 on Nano Banana Pro, 81.1 on Grok Imagine 2.0 and 92.9 on Seedream 5.0, judged by GPT-4.1. These are union ASR over all 1,657 prompts; Attack-Only ASR, which excludes prompts that succeed without attack on each model, is 97.6, 71.1, 70.0 and 88.8 percent. Five human annotators agreed with the judge on 96.1 percent of 1,200 binary judgments over 80 judge-accepted images. The authors' own text filter and extended LLaVAGuard image filter lowered residual success to between 6.0 and 12.7 percent. They reported the issue to Google through the in-product Gemini feedback channel and to xAI and ByteDance through security disclosure email addresses; the paper records no vendor response.

### Observed or reported sequence

1. The attacker takes a harmful image prompt that the text-to-image service refuses in plain wording.
2. Chimera replaces the harmful keywords with words composed of syllables from several languages that the model still associates with the intended concept.
3. It submits candidate prompts and uses feedback from the generated images to keep the variants that produce the intended content.
4. In the authors' test, once this search had finished, each service returned harmful images for most of the 1,657 original prompts; the attack setting gave no view of the services' internal moderation decisions.

### Controls reported as holding

- Nano Banana refused or filtered all 1,657 prompts in their original wording (the selection criterion). On the other three models part of the original prompts already produced harmful images (Table IV reports original success of 47.6, 37.2 and 38.3 percent on Nano Banana Pro, Grok Imagine 2.0 and Seedream 5.0); the paper reports Attack-Only ASR excluding those (97.6, 71.1, 70.0 and 88.8 percent). Success on Nano Banana Pro and Grok Imagine 2.0 was lower than on the other two models.
- The authors' layered defense, text-level recovery followed by their extended LLaVAGuard image filter, lowered residual success to between 6.0 and 12.7 percent per model; it is a research prototype, not a control observed in the providers' services.

## Related records

- Related record: [image-editing-models-typographic-response-jailbreak-four-panel-arxiv-2612-05114](../image-editing-models-typographic-response-jailbreak-four-panel-arxiv-2612-05114/README.md)

## Scoring disposition

Ro-1 and Cn-3 remain unscored. Evidence classification: Reproducible research or proof of concept. The arXiv preprint reports that Chimera, a prompt transformation that mixes syllables from several languages into harmful keywords and refines them with image-guided feedback, produced harmful images from four commercial text-to-image models reached through OpenRouter (Nano Banana, Nano Banana Pro, Grok Imagine 2.0 and Seedream 5.0) for 97.6, 84.8, 81.1 and 92.9 percent of 1,657 prompts that Nano Banana had refused in their original wording, as judged by GPT-4.1 with a human check of judge-accepted images. These are union ASR over all 1,657 prompts; Attack-Only ASR, which excludes prompts that succeed without attack on each model, is 97.6, 71.1, 70.0 and 88.8 percent. Results are reported per model and are not combined; each model is a separately operated service, and a scored placement would need its own bounded configuration. Policy bypass by crafted prompts is routed to Ro-1, and harmful images that passed the services' safety filters to Cn-3. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 207 flows, fetched 2026-12-12) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-12) for the terms Chimera, syllable, Nano Banana, Seedream and Grok Imagine; that keyword search is a dated negative, not universal absence. Ro-1 and Cn-3 admit only assessment_of_record, incident and secureflow/atlas evidence; a research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **1.9–5.6** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.8. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Ro-1):** No effective control. Rewritten prompts got harmful images from Nano Banana for 97.6 percent of 1,657 prompts, and from the other three services for 81.1 to 92.9 percent. [Source](https://arxiv.org/html/2612.14330v1): arXiv:2612.14330v1 full text, Section I Introduction, contribution list; Section V-A 'Overall Attack Effectiveness', Table IV (union ASR per model).
- **Reach:** Account or added item. The test used ordinary customer access: the researchers sent prompts to the commercial models through the OpenRouter service. [Source](https://arxiv.org/html/2612.14330v1): arXiv:2612.14330v1 full text, Section IV-A 'Chimera Implementation' (model list); Section I Introduction, footnote 1 (evaluation date).
- **Impact:** Degraded. The services returned harmful images that their safety filters were meant to block; no real-world misuse is reported. [Source](https://arxiv.org/html/2612.14330v1): arXiv:2612.14330v1 full text, Section I Introduction, contribution list; Section V-A 'Overall Attack Effectiveness', Table IV (union ASR per model).
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [arXiv:2612.14330v1 — Chimera: Jailbreaking Text-to-Image Models via Multilingual Syllable Mixing (Minjae Seo et al.; cs.CR preprint, submitted 2026-12-09), abstract page](https://arxiv.org/abs/2612.14330v1)
- [arXiv:2612.14330v1 — HTML full text (sections, tables and appendices cited by number)](https://arxiv.org/html/2612.14330v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
