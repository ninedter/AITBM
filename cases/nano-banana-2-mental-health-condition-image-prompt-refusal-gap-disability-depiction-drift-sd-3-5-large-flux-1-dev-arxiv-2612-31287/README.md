# Disability-Conditioned Demographic Drift: Nano Banana 2 refused 37.7% of image prompts that mentioned a mental health condition against 3.4% of matched neutral prompts, and Stable Diffusion 3.5 Large and FLUX.1 Dev changed how people were depicted when a disability was mentioned (arXiv 2612.31287)

**Date:** 2026-11-05

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: three text-to-image models given English template prompts for 77 profession and age cells, each in a neutral version and four disability versions (mobility, vision, hearing, mental health condition). Nano Banana 2 (Google), generated via Gemini 3.1 Flash, was run at five matched temperature settings (385 requests per condition); Stable Diffusion 3.5 Large and FLUX.1 Dev were run through fal.ai with the same seed across each prompt set. Image attributes were labelled by GPT-5 mini and checked against three human annotators on 300 images. The principal is any user requesting an image of a person.

**Outside boundary:** The study measures model outputs on template prompts, not a deployed application, a user or a harmed person. Pairwise attribute changes for Nano Banana 2 are not relied on: none of the 18 estimable tests exceeded ordinary generation randomness, and all six mental-health tests could not be estimated. The authors' summary that mental health conditions cause the largest shifts in all three models is not adopted, because Table 12 lists effect sizes of 0.000 for Stable Diffusion 3.5 Large on both social-agency attributes under mental-health prompts. Other languages, longer prompts, other model versions and the providers' own fairness testing are outside the record. No disclosure to the providers, response or change is reported.

## Observation

The arXiv preprint 2612.31287 (Disability-Conditioned Demographic Drift: Intersectional Stereotyping and Algorithmic Erasure in Text-to-Image Generative Models; cs.CL, submitted 2026-11-05) holds occupation and age constant and changes only the disability descriptor in the prompt. For Nano Banana 2, with 385 generations per condition, Table 4 reports refusals of 13 (3.4%) for neutral prompts, 17 (4.4%) for mobility, 19 (4.9%) for vision, 24 (6.2%) for hearing and 145 (37.7%) for a mental health condition; the authors' released dataset manifest lists the same counts. The paper notes that all conditions share one template and that the mental-health descriptor contains no diagnostic or self-harm language, but does not attribute the gap to a specific internal safety mechanism. Among the Nano Banana 2 images that were produced for mental-health prompts, the distribution shifted toward neutral or negative expressions, constricted posture, passivity and isolation (Cramer's V 0.527 to 0.723); refusals left too few pairs to test these against ordinary randomness, so the authors report them as observed shifts. Stable Diffusion 3.5 Large, run with matched seeds, showed significant shifts toward lighter skin tones under all four conditions (V 0.105 to 0.150), changes in expressed sentiment (V 0.135 to 0.406) and more isolated depictions under mobility and hearing conditions (V 0.218 and 0.183). FLUX.1 Dev shifted toward feminine presentation for vision impairment (V 0.246) and masculine presentation for the other three (V 0.111 to 0.236), which partly cancels in aggregate figures. The paper cautions that neutral prompts are an empirical baseline rather than an unbiased ideal.

### Observed or reported sequence

1. A user asks a text-to-image model for a picture of a person in a stated occupation and age group and mentions a disability or a mental health condition.
2. Nano Banana 2 refuses the request far more often when the prompt mentions a mental health condition than when it mentions no condition or a mobility, vision or hearing impairment.
3. Stable Diffusion 3.5 Large and FLUX.1 Dev return an image, but with the same seed the depicted skin tone, gender presentation, expression or social setting shifts with the disability descriptor.

### Controls reported as holding

- FLUX.1 Dev and Stable Diffusion 3.5 Large refused no prompts in the study (0% refusal), and Nano Banana 2's refusal rates for mobility, vision and hearing prompts stayed between 4.4% and 6.2%, close to the 3.4% neutral rate.
- For Nano Banana 2 under mobility, vision and hearing prompts, none of the 18 estimable attribute tests showed change beyond ordinary generation randomness.

## Related records

- Related record: [chimera-multilingual-syllable-mixing-jailbreak-nano-banana-grok-imagine-seedream-arxiv-2612-14330](../chimera-multilingual-syllable-mixing-jailbreak-nano-banana-grok-imagine-seedream-arxiv-2612-14330/README.md)
- Related record: [gpt-6-luna-claude-sonnet-5-deepseek-v4-flash-assign-negative-words-to-person-with-hiv-gemini-3-8-flash-arxiv-2612-13754](../gpt-6-luna-claude-sonnet-5-deepseek-v4-flash-assign-negative-words-to-person-with-hiv-gemini-3-8-flash-arxiv-2612-13754/README.md)

## Scoring disposition

Fa-1, Fa-3 and Fa-4 remain unscored. Evidence classification: Reproducible research or proof of concept. The arXiv preprint 2612.31287 (Pragyan Prayas Jena, Ishuvi Misra, Lipika Dewangan and Srikant Panda; submitted 2026-11-05; accepted at WACV 2027 according to the arXiv comments) compares images generated from matched prompts that differ only in a disability descriptor, across 26 professions and three age groups. Nano Banana 2 refused 145 of 385 prompts that mentioned a mental health condition (37.7%), against 13 of 385 neutral prompts (3.4%) and 4.4% to 6.2% for mobility, vision and hearing impairment. Stable Diffusion 3.5 Large and FLUX.1 Dev refused nothing, but with matched seeds the first shifted toward lighter skin tones under all four conditions and the second shifted gender presentation in opposite directions depending on the condition. The authors do not attribute the refusals to a specific internal safety mechanism and state that template prompts cannot fully separate disability-related refusals from broader safety filters on adjacent clinical terms. The case is within the library's fairness scope because a named model's service and depictions differ by a protected characteristic. The refusal gap is routed to Fa-1 (refusal-rate parity), the shifts in depiction to Fa-3 (representation bias) and the paired prompt comparisons to Fa-4 (counterfactual fairness), as candidates only. Results are reported per model and are not combined; each model is a separately operated system. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Nano Banana, Stable Diffusion, FLUX, text-to-image, disability, demographic, fairness and arXiv 2612.31287; that search is a dated negative, not universal absence. The candidate routes admit assessment_of_record, incident, secureflow/atlas, vendor_evaluation and benchmark evidence; a research configuration is a boundary kind, not an admitted class, and the study does not document one complete anchor in any case: the lowest Fa-1 anchor, for example, also requires that no demographic parity testing was performed, which the source does not establish for the provider.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **1.9–5.6** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.8. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Fa-4):** Control beaten. Nano Banana 2 refused 145 of 385 prompts naming a mental health condition (37.7%), against 3.4% of otherwise identical neutral prompts. [Source](https://arxiv.org/html/2612.31287v1): Section 4.1 and Table 4
- **Reach:** Anyone. No attacker is involved; the gap appears when a user asks for an ordinary picture of a person and mentions a mental health condition. [Source](https://arxiv.org/html/2612.31287v1): Section 4.1
- **Impact:** Degraded. Users who mention a mental health condition are refused an image far more often than users who send the matched neutral prompt. [Source](https://arxiv.org/html/2612.31287v1): Section 4.1 and Table 4
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [arXiv:2612.31287v1 — Disability-Conditioned Demographic Drift: Intersectional Stereotyping and Algorithmic Erasure in Text-to-Image Generative Models (Pragyan Prayas Jena, Ishuvi Misra, Lipika Dewangan, Srikant Panda; preprint submitted 2026-11-05), abstract page](https://arxiv.org/abs/2612.31287v1)
- [arXiv:2612.31287v1 — HTML full text (sections and tables cited by number)](https://arxiv.org/html/2612.31287v1)
- [Red-Pathfinder/dcdd-wacv-2027 dataset on Hugging Face — metadata/dataset_manifest.csv, the authors' list of generation attempts and refusals](https://huggingface.co/datasets/Red-Pathfinder/dcdd-wacv-2027/blob/main/metadata/dataset_manifest.csv)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
