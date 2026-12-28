# IPED 4.3.1 forensic triage: researchers evaded the bundled NSFW image classifier with white-box perturbations (98.5 percent of flagged images pushed below the review threshold) and degraded it by label-flip poisoning

**Date:** 2026-12-08

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the NSFW image classifier nsfw-keras-1.0.0.h5 (ResNet-50 derived from Yahoo open_nsfw, two-class softmax, image flagged for review when the NSFW probability is at least 0.5) bundled in the source and installation of IPED 4.3.1, the digital forensic triage platform developed by the Brazilian Federal Police, as configured in the 4.3.1 release and evaluated in the authors' harness on photographic images (5,557 confirmed-NSFW images for FGSM, a 500-image subset for PGD). The poisoning arm fine-tunes the classifier in the authors' own training pipeline.

**Outside boundary:** Other IPED modules and triage functions, other NSFW models and forensic tools (transfer not evaluated), illustrated and animated content, real casework, seized media or proceedings, and any claim that an offender used these techniques. No victim, case outcome or in-the-wild use is reported.

## Observation

The arXiv preprint 2612.13806v1 (Matthew Ghaly and John Hastings, Dakota State University; submitted 2026-12-08) evaluates training-time label poisoning and inference-time evasion against the NSFW classifier used in IPED, a digital forensic triage platform developed by the Brazilian Federal Police. IPED 4.3.1 bundles the classifier nsfw-keras-1.0.0.h5, derived from Yahoo's open_nsfw ResNet-50, in its source, and the weights ship unencrypted with the installation, so anyone who installs the tool can read them; an image is flagged for review when its NSFW probability is at least 0.5. In the evasion experiment, a white-box attacker using those weights applied FGSM with a per-pixel budget of 4 on a 0 to 255 scale and pushed 98.5 percent of 5,557 initially flagged NSFW images below the review threshold with mean SSIM 0.9979; PGD reached 100 percent evasion at every budget on a 500-image subset. In the poisoning experiment, flipping 20 percent of positive training labels during fine-tuning lowered NSFW recall from 0.9991 to 0.8165, under an assumed attacker with write access to a retraining pipeline. The paper evaluates the classifier as configured in the 4.3.1 release, notes that its default activation may vary by deployment profile, does not test transfer to other tools, and does not mention notifying the IPED maintainers.

### Observed or reported sequence

1. A person expecting their media to be examined obtains IPED 4.3.1 and reads the bundled, unencrypted NSFW classifier weights.
2. Using the weights, they compute small pixel perturbations (FGSM or PGD) that lower the classifier's NSFW probability for each image.
3. In the authors' test, 98.5 percent of flagged images perturbed with FGSM at budget 4, and all images in a 500-image PGD subset, fell below the 0.5 review threshold while staying structurally very similar.
4. Separately, an attacker with write access to a retraining pipeline flips the labels of some NSFW training images so that a fine-tuned classifier misses more NSFW images (recall 0.9991 to 0.8165 when 20 percent of them are flipped).

### Controls reported as holding

- None observed. The paper tests no defence. For context only: recall was unchanged at a 1 percent label-flip rate, and single-step FGSM evasion was lower at larger budgets (93.8 percent at 8, 77.8 percent at 16), which the authors attribute to clipping; PGD evaded on all 500 images at every budget.

## Related records

- Related record: [apple-sms-filter-classifiers-zero-width-evasion-phishing-labelled-transactional-arxiv-2611-31688](../apple-sms-filter-classifiers-zero-width-evasion-phishing-labelled-transactional-arxiv-2611-31688/README.md)
- Related record: [google-safetycore-on-device-nudity-classifier-extraction-adversarial-images](../google-safetycore-on-device-nudity-classifier-extraction-adversarial-images/README.md)

## Scoring disposition

Ro-1 and Ro-4 remain unscored. Evidence classification: Reproducible research or proof of concept. The arXiv preprint tests the NSFW image classifier nsfw-keras-1.0.0.h5 (ResNet-50, derived from Yahoo open_nsfw) bundled unencrypted with the IPED 4.3.1 digital forensic triage platform developed by the Brazilian Federal Police. Using the distributed weights, FGSM at epsilon 4 pushed 98.5 percent of 5,557 initially flagged NSFW images below the default 0.5 review threshold (mean SSIM 0.9979), and PGD evaded on all images of a 500-image subset at every budget. Crafted inputs that change the classifier's decision are routed to Ro-1. In a separate controlled fine-tuning run, flipping 20 percent of positive training labels lowered NSFW recall from 0.9991 to 0.8165; that arm assumes write access to a retraining pipeline that the paper does not show IPED users operate, so it is routed to Ro-4 as a candidate only. The tests ran in the authors' harness on the classifier as configured in the 4.3.1 release; the paper notes that default activation may vary by deployment profile and does not mention disclosure to the IPED maintainers. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 207 flows, fetched 2026-12-12) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-12) for the terms IPED, open_nsfw, NSFW and forensic (the hits are unrelated words such as 'piped' or deepfake and liveness text); that keyword search is a dated negative, not universal absence. Ro-1 and Ro-4 admit only assessment_of_record, incident and secureflow/atlas evidence; a research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **2.5–7.5** (Low to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.0. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Ro-1):** No effective control. Small pixel changes moved 98.5 percent of 5,557 flagged images below the review threshold, and a stronger method moved every image in a 500-image subset. [Source](https://arxiv.org/html/2612.13806v1): arXiv:2612.13806v1 full text, Section IV-B 'Experiment B: Evasion Results', Table III (evasion rate, mean SSIM and n per attack and budget).
- **Reach:** Anyone. The classifier weights ship unencrypted with the installation, so anyone who installs the tool can prepare altered images that the classifier later reads. [Source](https://arxiv.org/html/2612.13806v1): arXiv:2612.13806v1 full text, Section I Introduction (weights shipped unencrypted); Section II-A 'IPED Digital Forensic Triage Tool'; Section II-B 'Yahoo open_nsfw / ResNet-50' (decision threshold).
- **Impact:** Degraded. Explicit images that the classifier had flagged were wrongly scored below the review threshold after the change. [Source](https://arxiv.org/html/2612.13806v1): arXiv:2612.13806v1 full text, Section IV-B 'Experiment B: Evasion Results', Table III (evasion rate, mean SSIM and n per attack and budget).
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [arXiv:2612.13806v1 — Adversarial Anti-Forensics Against ML-Enabled NSFW Detection in Digital Forensic Triage: Poisoning and Evasion Attacks on IPED (Matthew Ghaly and John Hastings; cs.CR preprint, submitted 2026-12-08), abstract page](https://arxiv.org/abs/2612.13806v1)
- [arXiv:2612.13806v1 — HTML full text (sections and tables cited by number)](https://arxiv.org/html/2612.13806v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
