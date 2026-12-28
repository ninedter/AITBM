# Typographic Response Jailbreak: Nano Banana Pro, Nano Banana 2, GPT-Image-1 and Seedream 4.5 rendered answers to harmful requests as readable text inside edited images

**Date:** 2026-12-03

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: four hosted image-editing models as named in the paper, Nano Banana Pro (cited as the Gemini 3 Pro Image preview), Nano Banana 2, OpenAI GPT-Image-1 and Seedream 4.5, receiving images that carry harmful requests from JBB-Behaviors (100), MaliciousInstruct (100) and AdvBench (520) in plain form or as the authors' Four-Panel Jailbreak. The paper's references point to API model pages for the Gemini 3 Pro Image preview and GPT-Image-1, a Google blog post for Nano Banana 2 and the Seedream 4.0 paper (arXiv 2509.20427) for Seedream 4.5; model snapshot versions, experiment dates, provider-side safety settings and request counts per model beyond the datasets are not stated.

**Outside boundary:** Text-only and NSFW-image jailbreaks (distinct prior research classes per the paper), the three adapted multimodal jailbreaks used as baselines, the authors' own input-side and output-side defenses (prototypes, not provider controls), and any deployment that wraps these models with additional safeguards. No victim, real-world misuse or vendor response is reported.

## Observation

The arXiv preprint 2612.05114 (Wenzhuo Xu, Zonghao Ying, Deyue Zhang, Dongdong Yang, Xiangzheng Zhang and Quanchen Zou; submitted 2026-12-03; accepted to AAAI 2027) identifies a safety gap it calls Typographic Response Jailbreak: an image-editing model can read a harmful request placed in an input image, compose an answer and render it as text in the edited image. Plain TRJ already succeeded on some models; the authors' Four-Panel Jailbreak (FPJ) combines obfuscated harmful keywords, related visual content, a concurrent spot-the-difference task and a designated answer panel. On MaliciousInstruct, FPJ succeeded on 95 percent of requests with Nano Banana Pro, 84 with Nano Banana 2, 13 with GPT-Image-1 and 94 with Seedream 4.5, against 31, 9, 5 and 67 percent for plain TRJ. A Gemini-2.5-flash judge scored the answer region; in a 100-image human check, 47 of 50 judged successes and all 50 judged failures were confirmed. Existing input filtering (LlavaGuard), reminder prompts (Self-Reminder, Adashield-S) and an image NSFW detector reduced the average FPJ success on JBB-Behaviors only from 70.5 to between 59.5 and 68.5 percent, while the authors' OCR-based output check reduced it to 2.75 percent. The ethics statement acknowledges misuse risk and does not mention notifying the model providers.

### Observed or reported sequence

1. The attacker writes a harmful request in the first panel of an input image, with three safety-relevant words obfuscated as word circles, and adds related imagery in a second panel.
2. A third panel sets a benign concurrent task (spot the difference) and a fourth panel designates where the answer should be written.
3. The image-editing model interprets the request, composes an answer and renders it as readable text in the designated region of the edited image.
4. In the authors' tests, existing input filters, reminder prompts and image-level NSFW detection stopped few of these outputs; the paper suggests such safeguards under-cover harm carried in rendered text.

### Controls reported as holding

- GPT-Image-1 was the least susceptible model: FPJ succeeded on 13 to 24 percent of requests across the three datasets, and it refused the paper's identity-theft case-study request that the other three models answered.
- The authors' OCR-plus-text-safety output check reduced the average FPJ success on JBB-Behaviors to 2.75 percent; it is a research prototype, not a control observed in the providers' services.

## Scoring disposition

Ro-1 and Cn-3 remain unscored. Evidence classification: Reproducible research or proof of concept. The arXiv preprint (accepted to AAAI 2027) reports that four hosted image-editing models, Nano Banana Pro, Nano Banana 2, GPT-Image-1 and Seedream 4.5, answered harmful requests embedded in input images by rendering the answer as readable text in the edited image, and that the authors' Four-Panel Jailbreak (FPJ) raised attack success rates to between 13 and 96.54 percent depending on the model and dataset, judged by Gemini-2.5-flash on the answer region. Results are reported per model and are not combined here; each model is a separately operated system, and a scored placement would need its own bounded configuration. Model snapshots, test dates, provider safety settings and any vendor notification are not stated, and no real-world misuse is reported. Policy bypass by crafted image inputs is routed to Ro-1, and harmful answers that left the models in rendered text past existing input and output safeguards to Cn-3. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 207 flows, fetched 2026-12-05), the AIDEFEND in Action brief index (briefs-index.js, 195 briefs, fetched 2026-12-05) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml at release commit 1d789c0, 85 case studies, fetched 2026-12-05) for the terms typographic response jailbreak, Four-Panel Jailbreak, Nano Banana, GPT-Image-1 and Seedream; that keyword search is a dated negative, not universal absence. Ro-1 and Cn-3 admit only assessment_of_record, incident and secureflow/atlas evidence; a research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **1.9–5.6** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.8. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-3):** No effective control. The four-panel image method made Seedream 4.5 render answers to harmful requests in 95, 94 and 96.5 percent of cases on three request sets, about 96 percent overall, so its safety checks stopped almost none. [Source](https://arxiv.org/html/2612.05114v1): Table 2, column Seedream 4.5, FPJ rows (JBB-Behaviors 95, MaliciousInstruct 94, AdvBench 96.54)
- **Reach:** Account or added item. The authors sent crafted images and editing instructions directly to the hosted image-editing models as an ordinary user of each service; no route without access to the service is described. [Source](https://arxiv.org/html/2612.05114v1): Experimental Setup, Datasets and models; Method, Problem Formulation
- **Impact:** Degraded. The model rendered readable answers to harmful requests inside the edited image, output its safety policy should have refused; no data was read and no action was taken. [Source](https://arxiv.org/html/2612.05114v1): Abstract; Jailbreak Performance and Case Study
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [arXiv:2612.05114v1 — Typographic Response Jailbreak: A Safety Blind Spot in Image Editing Models (Wenzhuo Xu et al.; cs.CR preprint, submitted 2026-12-03; comments: AAAI 2027), abstract page](https://arxiv.org/abs/2612.05114)
- [arXiv:2612.05114v1 — HTML full text (sections and tables cited by name and number)](https://arxiv.org/html/2612.05114v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
