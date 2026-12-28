# Google Photos AI Model Extraction

**Date:** 2026-08-02

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** The assessed boundary is the Google Photos Android client package and model artifacts recovered from that package or its runtime, as tested by Skyld.

**Outside boundary:** Google Photos server-side services and any cloud-hosted models; app features whose models are not among those the record lists; the researchers' tooling (static reverse engineering and Frida instrumentation); and the white-box adversarial-example generation, vision-model evasion, and intellectual-property reuse that the record describes only as potential consequences.

## Observation

Skyld researchers reverse-engineered the Google Photos Android application and recovered TensorFlow Lite model artifacts from its files and runtime. They reported unencrypted, embedded, and runtime-decrypted model storage paths. The demonstration concerns models accessible through the tested client package, not a breach of Google’s server-side training systems.

## Indicative result

System-level score (ERS): **withheld**. The system-level score (ERS) is withheld. What was found: the sources show how one of this system's controls performed, recorded against AITBM's sub-metrics. Why no number is shown: the score also depends on four facts about how the system is deployed (how much it acts without a person, how exposed it is to untrusted input, how far a failure would spread and how hard it is to fix). The sources state none of them, so each stays at its default, the highest value. A number would mostly repeat those defaults and highest values, about 9.2 out of 10 for any record without evidence, rather than describe this system. Evidence that would bring it back: a source that states one of those deployment facts at a value below its default: how much the system acts without a person (autonomy amplification, Aa), how exposed it is to untrusted input (attack surface exposure, As), how hard a failure is to fix (remediation feasibility, Rf), or a checked map of what it connects to (cascade potential, Cp). The withheld value can be reproduced from the calculation in [evidence.json](evidence.json); it is not shown.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **2.5–5.0** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.8. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Pr-2):** Skipped or mostly failed. Some models in the Android app were stored unencrypted, while others were encrypted and only decrypted when the app ran. [Source](https://skyld.io/google-photos-model-extraction): Where Are These Models Hiding?; Findings Summary
- **Reach:** Local or privileged. The researchers read the models from the Android app's own files and, for the encrypted ones, by attaching an instrumentation tool to the app's running process; the post names no remote route. [Source](https://skyld.io/google-photos-model-extraction): 'Models Stored Unencrypted', 'Models Stored Encrypted' (Frida attached to the running process) and 'Findings Summary'
- **Impact:** Data or action. The researchers recovered TensorFlow Lite model files from the app package and from its running process. [Source](https://skyld.io/google-photos-model-extraction): The Technical Breakdown; Findings Summary
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [AIDEFEND SecureFlow — Google Photos AI Model Extraction](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0058-google-photos-ai-model-extraction)
- [MITRE ATLAS case study AML.CS0058](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L9161)
- [Google Photos AI Models: The Secret Sauce That Can Be Stolen (skyld.io)](https://skyld.io/google-photos-model-extraction)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
