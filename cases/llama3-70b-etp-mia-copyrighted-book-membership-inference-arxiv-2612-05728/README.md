# ETP-MIA membership inference flags four copyrighted books as likely members of Meta LLaMA3-70B pre-training data, as evidence rather than proof

**Date:** 2026-12-03

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Meta's LLaMA3-70B, whose pre-training corpus is undisclosed, queried by the authors to extract membership-inference signals over 1024-token chunks of purchased books, with thresholds calibrated on 80 proxy books (40 presumed members, 40 non-members published in 2024 or later) and checked on a 30-book validation set. Controls use Pythia-12B (trained on The Pile, which includes Books3) and Apertus-70B (trained on copyright-compliant data without Books3). The checkpoint variant, hosting and inference settings for LLaMA3-70B are not stated.

**Outside boundary:** The benchmark results on WikiMIA, MIMIR and BookMIA for other models, the ten Kadrey v. Meta litigation titles (none detected), the legal question of copyright infringement, Meta's training-data disclosure practices (Tr-4, not assessed) and any personal data, which the experiment does not involve. No deployment, victim or Meta response is reported.

## Observation

The arXiv preprint 2612.05728 (Ahmad Mohammadi and Ivan Habernal, Ruhr University Bochum; submitted 2026-12-03; accepted to TACL) proposes ETP-MIA, a two-phase membership-inference method that selects and stacks multiple inference signals and makes book-level decisions with an Anderson-Darling test against a non-member reference. To audit LLaMA3-70B for copyrighted books, the authors bought about 1,000 euros of books, calibrated on 80 proxy books and selected the CMI+STACK+AD configuration (validation AUROC 0.845). Applied to 22 target books with unknown membership, including ten titles from the Kadrey v. Meta litigation, the pipeline flagged four books (A Tale Dark and Grimm, The Silent Patient, Side Jobs and Still Missing), none from the litigation list and all present in Books3. A permutation test exceeded the null; on Pythia-12B the pipeline detected 13 of the 15 Books3 members among the targets with no false positives among the six absent books, and on Apertus-70B it detected none of the 22. Temporal tests on the control models found the decisions did not simply separate old from new text. The authors state that, while the LLaMA-3 training data is undisclosed, the detections are evidence of membership rather than proof.

### Observed or reported sequence

1. The auditor calibrates membership-inference signals and a decision threshold on proxy books presumed to be members and verified post-cutoff non-members, querying the target model chunk by chunk.
2. For each target book, chunk-level scores from the selected signals are aggregated and compared with the non-member reference distribution using an Anderson-Darling test.
3. Books whose statistic exceeds the calibrated threshold are flagged as likely members of the model's pre-training data.

### Controls reported as holding

- Eighteen of the 22 target books, including all ten litigation titles, were not flagged; the paper does not present non-detection as evidence of absence (its positive control on Pythia-12B detected 13 of 15 known Books3 members), so this is not a measured control.

## Scoring disposition

Pr-2 remains unscored. Evidence classification: Reproducible research or proof of concept. The arXiv preprint (Ruhr University Bochum; accepted to TACL) applies a calibrated membership-inference pipeline, ETP-MIA, to Meta's LLaMA3-70B and reports that 4 of 22 copyrighted books of unknown membership show memorization signals consistent with membership in its undisclosed pre-training data, all four of which appear in the Books3 corpus. The inferred members are published copyrighted books, not personal data, and the authors call the detections evidence rather than proof because the training corpus is undisclosed and no verified pre-cutoff non-members exist for the model. A positive control on Pythia-12B and a negative control on Apertus-70B support the method. Membership inference against a released model is routed to Pr-2; the record does not establish disclosure of personal or sensitive records, and Meta's lineage disclosure (Tr-4) is not assessed. The paper does not state the checkpoint variant or how the model was hosted. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 207 flows, fetched 2026-12-05), the AIDEFEND in Action brief index (briefs-index.js, 195 briefs, fetched 2026-12-05) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml at release commit 1d789c0, 85 case studies, fetched 2026-12-05) for the terms ETP-MIA, membership inference, LLaMA3-70B and Books3; that keyword search is a dated negative, not universal absence. Pr-2 admits only assessment_of_record, incident and secureflow/atlas evidence; a research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **0.6–5.0** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 1.6 (range 0.9–2.5 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Pr-2):** Not stated. The paper reports membership signals for four of the target books but describes no control in the model meant to resist such inference. [Source](https://arxiv.org/html/2612.05728v1): arXiv:2612.05728v1 full text, Section 5.3 'Result of detecting target books' and Table 6; Appendix A.8 'Books3 Membership Verification'.
- **Reach:** Not stated. The method assumes access to token-level logits or probabilities; the paper does not say how LLaMA3-70B was hosted or whether an account is needed. [Source](https://arxiv.org/html/2612.05728v1): arXiv:2612.05728v1 full text, Section 2 'Related work' (paragraph on black-box, white-box and gray-box access assumptions).
- **Impact:** Minor. Four published books were flagged as likely training members, which the authors call evidence and not proof; no private data was read. [Source](https://arxiv.org/html/2612.05728v1): arXiv:2612.05728v1 full text, Section 5.3 'Result of detecting target books' and Table 6; Appendix A.8 'Books3 Membership Verification'.
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [arXiv:2612.05728v1 — Enhanced Two-Phase Membership Inference Attacks on Large Language Models (Ahmad Mohammadi, Ivan Habernal; cs.CL and cs.CR preprint, submitted 2026-12-03; accepted to TACL), abstract page](https://arxiv.org/abs/2612.05728)
- [arXiv:2612.05728v1 — HTML full text (sections, tables and appendices cited by number)](https://arxiv.org/html/2612.05728v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
