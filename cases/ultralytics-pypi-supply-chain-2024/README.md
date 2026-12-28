# Ultralytics malicious package releases

**Date:** 2024-12-11

**Purpose:** Public evidence and assessment boundary

**Status:** not-scorable

## Scope

**Assessed system:** No deployment assessed.

**Outside boundary:** No model-data poisoning outcome is established; first-wave malicious uploads passed Trusted Publishing and attestations. Four affected versions are 8.3.41, 8.3.42, 8.3.45 and 8.3.46. The Snyk advisory conflicts internally (0.0 header versus 9.3 detailed CVSS panel); no CVSS comparison is displayed pending independent confirmation.

## Observation

PyPI confirms malicious Ultralytics releases following compromise of GitHub Actions workflows and a publishing token, with affected releases removed.

## Scoring disposition

PyPI confirmed malicious ultralytics releases and Colab/ComfyUI confirmed AI workflow exposure, but no one fixed deployment reports a pre-execution artifact admission policy, provenance checks, or sufficient UAAR/SVR/SLIR evidence for a full Ro-5 anchor. Later Colab abuse detection held; the missing admission inputs remain unknown.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.8–7.5** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.0. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Ro-5):** Control beaten. After the project's release workflow was compromised, the first malicious uploads still passed Trusted Publishing and attestations. [Source](https://blog.pypi.org/posts/2024-12-11-ultralytics-attack-analysis/): Opening paragraph; section 'Visibility from Attestations and Trusted Publishers', first and second paragraphs
- **Reach:** Account or added item. A victim is affected only after installing one of the four malicious Ultralytics package versions from PyPI. [Source](https://blog.pypi.org/posts/2024-12-11-ultralytics-attack-analysis/): Opening paragraph, last sentence (the four affected versions)
- **Impact:** Full control. ComfyUI states that the compromised package downloads a crypto miner on Mac and Linux machines and executes it. [Source](https://blog.comfy.org/p/comfyui-statement-on-the-ultralytics-crypto-miner-situation): Sections 'Who is affected?' and 'What does it do?'
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report — Ultralytics malicious package releases (2024-12-11)](https://blog.pypi.org/posts/2024-12-11-ultralytics-attack-analysis/)
- [Google Colab affected YOLO training observation](https://github.com/googlecolab/colabtools/issues/4985)
- [ComfyUI affected dependency report](https://blog.comfy.org/p/comfyui-statement-on-the-ultralytics-crypto-miner-situation)
- [ultralytics issue #18027 — Discrepancy between what's in GitHub and what's been published to PyPI for v8.3.41 (opened 2024-12-05)](https://github.com/ultralytics/ultralytics/issues/18027)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
