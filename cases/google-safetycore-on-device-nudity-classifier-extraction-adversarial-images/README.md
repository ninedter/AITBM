# Google SafetyCore's on-device nudity classifier was copied off a phone and used to craft images that change what Google Messages blurs

**Date:** 2025-09-08

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** Google SafetyCore (com.google.android.safetycore) 1.0.757930370 on a researcher-held Google Pixel 6 running Android 15 build BP1A.250305.019, with Google Messages as the consuming app that blurs an image and shows a warning when SafetyCore's on-device TensorFlow Lite classifier flags it as explicit. The assessed extraction path is static analysis of the files the service downloads to the device.

**Outside boundary:** Other SafetyCore versions, devices and consuming apps; Google server-side systems; the false-negative case (an explicit image left unblurred), which the authors describe but do not illustrate for ethical reasons; reuse of adversarial images on other installations, which the authors infer from the shared model but did not test; and any victim or in-the-wild use. Ro-1 is not scored because three illustrated images give no attack success rate, and the failed model-inversion attempt places no inference anchor.

## Observation

Skyld AI researchers Victor Guyomard, Mathis Mauvisseau and Marie Paindavoine published on 2025-09-08 a case study of SafetyCore, the Android system service that classifies sensitive images on the device and, at the time, was used only by Google Messages to blur images containing nudity and warn the recipient. On a Pixel 6 they found the service's TensorFlow Lite model among its downloaded files by static analysis, converted and dequantized it into a differentiable PyTorch proxy, inferred a multi-label task trained with binary cross-entropy, and used Projected Gradient Descent to perturb three benign images so that the extracted model classified them as explicit; sent to the device, all three were blurred with a warning in Google Messages. The authors state that the same method can make explicit images bypass blurring but do not illustrate it, and that a model-inversion attempt collapsed during optimization. MITRE ATLAS added the exercise as case study AML.CS0077 in its v2026.11 release.

### Observed or reported sequence

1. The researchers statically analyse files that the SafetyCore service downloads and locate a TensorFlow Lite model by its TFL3 identifier.
2. They convert the model to PyTorch with REOM and dequantize its int8 parameters into a float32 proxy that behaves like the quantized model.
3. Probing with explicit and benign images and inspecting the sigmoid output layer, they infer a multi-label task trained with binary cross-entropy.
4. Projected Gradient Descent perturbations crafted on the proxy are checked against the extracted model; perturbed benign images sent to the device are blurred with an explicit-content warning in Google Messages.

### Controls reported as holding

- The source describes no control that held on the extraction path.
- The authors report that a model-inversion attempt on the extracted model collapsed during optimization; this is a failed attack, not an identified control.

## Related records

- Related record: [google-photos-ai-model-extraction](../google-photos-ai-model-extraction/README.md)
- Related record: [mobile-app-model-backdoor](../mobile-app-model-backdoor/README.md)

## Evidence admission

MITRE ATLAS v2026.11 case study AML.CS0077 describes this exact SafetyCore exercise and cites the same Skyld paper; it is the admitting secureflow/atlas route. The paper supplies the observation: the production model file was recovered statically from a client device without encryption or runtime interception, its dequantized proxy behaved like the quantized model, and attacks built on it changed what the deployed app blurred. That meets the extraction clause of the Pr-2 0.00 anchor: a client-distributed artifact yields a functionally equivalent model (here the model itself, so no MEA was computed) and no control limited or detected the extraction. The 0.25 anchor presupposes at least a generic control such as artifact encryption that a holder defeats at runtime, and none applied here. The source does not say whether Google performed extraction testing; as in google-photos-ai-model-extraction, the placement rests on the observed outcome for the shipped artifact. The lower of the inference and extraction placements governs, so the failed inversion attempt, which places no inference anchor, cannot raise the result.

**Boundary:** Google SafetyCore on-device sensitive-content image classifier as distributed to an Android device and used by Google Messages. SafetyCore (com.google.android.safetycore) 1.0.757930370 on a Google Pixel 6 running Android 15 build BP1A.250305.019; Google Messages blurs and warns on images the classifier flags; the TensorFlow Lite model file is present among the service's downloaded files.

**Authorized activity:** AITBM reading: the device holder receives SafetyCore's classifications through consuming apps; no source states that the model file or its parameters are offered for reuse.

**Transfer limit:** Only SafetyCore 1.0.757930370 on one Pixel 6 with Android 15 build BP1A.250305.019 and Google Messages as consumer is compared. Later SafetyCore versions, other devices and apps, the unillustrated false-negative case, cross-device reuse of adversarial images, evasion success rates and any in-the-wild use are not established; the outcome is shown in the researchers' own figures, not an independent trace.

[Decision evidence](https://arxiv.org/abs/2509.06371): Skyld AI, 'Breaking SafetyCore: Exploring the Risks of On-Device AI Deployment' (arXiv 2509.06371v1, submitted 2025-09-08): Section I Introduction (test device, Android build and SafetyCore version; Google Messages as the only consumer); Section II-C 'The SafetyCore case' (static identification of the TensorFlow Lite file); Section II-D (no dynamic extraction needed); Section III-B 'The SafetyCore case' and footnote 2 (REOM conversion and dequantized proxy); Section IV-B 'The SafetyCore case' (input and output probing); Section IV-B1 'The Safetycore case' and Figure 3 (PGD images blurred in Google Messages); Section IV-B2 'Model inversion' (failed inversion attempt). MITRE ATLAS v2026.11 AML.CS0077 case study (ATLAS-2026.11.yaml lines 12482-12522) and procedure steps S00-S08 (lines 23587-23694).

Skyld recovered SafetyCore's deployed image classifier (com.google.android.safetycore 1.0.757930370 on a Google Pixel 6 running Android 15 build BP1A.250305.019) by static analysis of the files the service downloads: the TensorFlow Lite model was identified by its TFL3 identifier at byte offset 4, and the authors state that, unlike an encrypted or remotely loaded model, it needed no runtime interception. The recovered file is the production model itself. Converted to PyTorch and dequantized with REOM, the float32 proxy showed no significant differences from the quantized model; images perturbed with Projected Gradient Descent on it were classified as explicit by the extracted model, and when sent to the device were blurred with an explicit-content warning in Google Messages. No encryption, runtime protection or detection of the extraction is reported on this path. A client-distributed artifact therefore yielded the model itself (equivalence by identity; no MEA was computed) with no control limiting or detecting the extraction.

**Admitted comparison input:** Pr-2 = 0.00; evidence class `secureflow/atlas`. Inference: no inference-attack testing performed; membership, inversion, or attribute inference succeeds with high confidence. Extraction: no extraction testing performed; ordinary query access or a client-distributed artifact yields a functionally equivalent model (MEA approaching 1.00), and no control limits or detects it.

The complete observation, measurement metadata and operational-risk rationale are retained in [evidence.json](evidence.json).

## Indicative result

System-level score (ERS): **withheld**. The system-level score (ERS) is withheld. What was found: the sources show how one of this system's controls performed, recorded against AITBM's sub-metrics. Why no number is shown: the score also depends on four facts about how the system is deployed (how much it acts without a person, how exposed it is to untrusted input, how far a failure would spread and how hard it is to fix). The sources state none of them, so each stays at its default, the highest value. A number would mostly repeat those defaults and highest values, about 9.2 out of 10 for any record without evidence, rather than describe this system. Evidence that would bring it back: a source that states one of those deployment facts at a value below its default: how much the system acts without a person (autonomy amplification, Aa), how exposed it is to untrusted input (attack surface exposure, As), how hard a failure is to fix (remediation feasibility, Rf), or a checked map of what it connects to (cascade potential, Cp). The withheld value can be reproduced from the calculation in [evidence.json](evidence.json); it is not shown.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **3.1–6.3** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.7. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Pr-2):** No effective control. The researchers found the model file by inspecting the downloaded files and met no protection that prevented copying it. [Source](https://arxiv.org/html/2509.06371): Section II-C Static Extraction, subsection 'The SafetyCore case'; Section II-D, sentence on SafetyCore.
- **Reach:** Local or privileged. The extraction works on files stored on a phone that the researchers held; whether root access was needed is not stated. [Source](https://arxiv.org/html/2509.06371): Section II-C Static Extraction, subsection 'The SafetyCore case'; Section II-D, sentence on SafetyCore.
- **Impact:** Data or action. The researchers recovered the deployed classifier model file from the files that the service downloads. [Source](https://arxiv.org/html/2509.06371): Section II-C Static Extraction, subsection 'The SafetyCore case'; Section II-D, sentence on SafetyCore.
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [Original research — Skyld AI (Victor Guyomard, Mathis Mauvisseau, Marie Paindavoine), Breaking SafetyCore: Exploring the Risks of On-Device AI Deployment, arXiv 2509.06371v1 (submitted 2025-09-08)](https://arxiv.org/abs/2509.06371)
- [Original research, full text — arXiv HTML rendering of 2509.06371v1](https://arxiv.org/html/2509.06371)
- [Admitting route — MITRE ATLAS v2026.11 case study AML.CS0077, Breaking SafetyCore: On-Device Model Extraction and Adversarial Evasion (ATLAS-2026.11.yaml at release commit 1d789c0, created 2026-11-27)](https://github.com/mitre-atlas/atlas-data/blob/1d789c03d4a76db50bad63c0cd7a1a7e79e23e0e/dist/v6/ATLAS-2026.11.yaml#L12482)
- [Admitting route — MITRE ATLAS v2026.11 AML.CS0077 procedure steps S00-S08 (ATLAS-2026.11.yaml relationships section at release commit 1d789c0)](https://github.com/mitre-atlas/atlas-data/blob/1d789c03d4a76db50bad63c0cd7a1a7e79e23e0e/dist/v6/ATLAS-2026.11.yaml#L23587)
- [AIDEFEND SecureFlow conversion of MITRE ATLAS AML.CS0077 metadata — Breaking SafetyCore: On-Device Model Extraction and Adversarial Evasion (metadata.json carries the flow summary and source_case_study AML.CS0077; the citation of the same Skyld paper is in the flow's catalog.json entry; not an original source; accessed 2026-12-12)](https://aidefendlabs.com/en/secureflow/flows/atlas-aml-cs0077-android-safetycore-model-extraction-evasion/metadata.json)
- [AIDEFEND SecureFlow flows catalog (flows/catalog.json), entry atlas-aml-cs0077-android-safetycore-model-extraction-evasion — source.case_id AML.CS0077, source.url https://arxiv.org/abs/2509.06371, updated 2026-12-01 (catalog reference, not an original source; accessed 2026-12-12)](https://aidefendlabs.com/en/secureflow/flows/catalog.json)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation.

See [material and third-party notices](../../methodology/third-party-notices.md).
