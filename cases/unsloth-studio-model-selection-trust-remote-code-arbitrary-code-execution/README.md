# Unsloth Studio ran Python code from a model's Hugging Face repository as soon as the model was selected

**Date:** 2026-09-29

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Unsloth Studio, the browser-based front end and backend shipped inside the pip package unsloth at version 2026.5.10 and earlier, run by a logged-in operator who selects a Hugging Face model in the model picker; the backend's capability probe, reachable through GET /api/models/config/{model_name:path} and GET /api/models/check-vision/{model_name:path}, loads the model's configuration with remote code trusted.

**Outside boundary:** Unsloth core training and quantization without launching Studio, which Pillar states does not execute this code path; Unsloth Zoo's separate model_type code-injection flaw (unsloth-model-loader-model-type-code-injection-cve-2026-93348); the related transformers Trainer issue (CVE-2026-1839) that Pillar says the maintainers patched in the same effort; the LMDeploy (CVE-2026-46432), vLLM (CVE-2026-4944) and InstructLab (CVE-2026-6859) flaws Pillar cites as the same class in other products; and the fixed release 2026.6.9. No malicious model in the wild, deployment or victim is reported.

## Observation

Pillar Security's write-up (September 29, 2026) states that in Unsloth Studio, the beta web UI and backend that ship in the unsloth package, selecting a model in the UI caused the backend to download and run Python code shipped in that model's Hugging Face repository. The capability probe in studio/backend/utils/models/model_config.py called load_model_config, whose trust_remote_code parameter defaulted to True, without overriding it, and a transformers-5 subprocess branch hardcoded the same value, so a config.json whose auto_map pointed AutoConfig at a sibling Python file executed that file during a metadata read, before any weights were loaded and before the user's own trust_remote_code control (default False) was consulted. Pillar's benign proof of concept opened the calculator and wrote ~/UNSLOTH_POC_RCE.txt when its test repository was selected, and Hugging Face's scanning did not flag it. Pillar reported privately through GHSA-pc2m-72c4-r38q in early June 2026; the maintainers disputed the assessment, shipped a broader fix and declined to publish the advisory, so no CVE is assigned. Pillar states it re-tested 2026.6.9 and found both the Hugging Face and local-directory paths closed.

### Observed or reported sequence

1. An attacker publishes a Hugging Face model repository whose config.json declares an auto_map pointing AutoConfig at a Python file in the same repository.
2. A logged-in Studio operator on unsloth 2026.5.10 or earlier selects that model in the model picker.
3. The backend's capability probe loads the configuration with trust_remote_code=True, so the transformers library imports and runs the repository's Python file in the Studio backend process with the operator's permissions, before any weights load.

### Controls reported as holding

- Pillar states Studio's password and default loopback binding limit who can reach the backend but did not prevent execution when the trusted operator selected the model.
- Pillar states Hugging Face's malware scanning did not flag its proof-of-concept repository because the code was benign at rest.
- The 2026.6.9 rework, which Pillar states stops loading arbitrary models directly from Hugging Face and no longer trusts remote code from local model files, is a fix, not an observed held control.

## Related records

- Related record: [unsloth-model-loader-model-type-code-injection-cve-2026-93348](../unsloth-model-loader-model-type-code-injection-cve-2026-93348/README.md)
- Related record: [chromatoast-chromadb-pre-auth-rce](../chromatoast-chromadb-pre-auth-rce/README.md)
- Related record: [hugging-face-malicious-model-backdoor](../hugging-face-malicious-model-backdoor/README.md)
- Related record: [malicious-models-hugging-face](../malicious-models-hugging-face/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Reproducible research or proof of concept. Pillar Security reports that the Unsloth Studio backend shipped in the unsloth package (2026.5.10 and earlier) passed trust_remote_code=True when it inspected a selected model's configuration, so choosing a Hugging Face model in the Studio model picker downloaded and ran Python code from that model's repository before any load, training or inference and before the user's own trust_remote_code setting was consulted; Pillar demonstrated this with a benign proof-of-concept repository and states it confirmed the fix in 2026.6.9. The maintainers disputed the security assessment, shipped the fix and declined to publish an advisory, so no maintainer advisory or CVE exists, and no affected deployment is reported; a researcher demonstration is a research configuration, which no current sub-metric admits. This is a different component and mechanism from CVE-2026-93348 (Unsloth Zoo model_type code injection in the compile path). No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 189 flows, fetched 2026-11-28) or in the MITRE ATLAS v2026.11 release data (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-11-28); that title and keyword search is a dated negative, not universal absence.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.7–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Ro-5):** Skipped or mostly failed. The product has a user setting that refuses remote code by default, but the model probe trusted remote code before consulting it. [Source](https://www.pillar.security/blog/look-dont-load-model-inspection-in-unsloth-studio-leads-to-critical-arbitrary-code-execution): Section 'The vulnerability': bullet list and the paragraph that follows it.
- **Reach:** Account or added item. A logged-in operator must select the attacker's Hugging Face model in the model picker. [Source](https://www.pillar.security/blog/look-dont-load-model-inspection-in-unsloth-studio-leads-to-critical-arbitrary-code-execution): Executive summary, 'What happened' paragraph.
- **Impact:** Full control. Selecting the test model ran its Python code on the machine, opening the calculator and writing a file. [Source](https://www.pillar.security/blog/look-dont-load-model-inspection-in-unsloth-studio-leads-to-critical-arbitrary-code-execution): Sections 'Loading a model can run arbitrary code' (proof-of-concept description) and 'The vulnerability' (reproduction paragraph)
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary research — Pillar Security, Look, Don't Load: Model Inspection in Unsloth Studio Leads to Critical Arbitrary Code Execution (Ariel Fogel, 2026-09-29)](https://www.pillar.security/blog/look-dont-load-model-inspection-in-unsloth-studio-leads-to-critical-arbitrary-code-execution)
- [unslothai/unsloth commit d91183d03feca2539a946354ca4fdbb4928e273c (2026-07-02), the commit that Pillar's 'd91183d' label names](https://github.com/unslothai/unsloth/commit/d91183d03feca2539a946354ca4fdbb4928e273c)
- [unslothai/unsloth, studio/backend/utils/models/model_config.py at commit 7be10852cbd415f582b6ae79ccd85e2a01ae14a5 (2026-05-06), the file version that Pillar's 'd91183d' hyperlink points to (line 460)](https://github.com/unslothai/unsloth/blob/7be10852cbd415f582b6ae79ccd85e2a01ae14a5/studio/backend/utils/models/model_config.py)
- [unslothai/unsloth commit 0533efe3f859ab9388d52723763e9dd2f09bed1e, 'Harden model fetching (#6391)' (2026-06-18), linked by Pillar as the June 18 fix](https://github.com/unslothai/unsloth/commit/0533efe3f859ab9388d52723763e9dd2f09bed1e)
- [unslothai/unsloth pull request #6391 — Harden model fetching (opened 2026-06-16, merged 2026-06-18; read 2026-12-24), which states that selecting a model could run the repository's code](https://github.com/unslothai/unsloth/pull/6391)
- [PyPI JSON record for unsloth 2026.6.9 (files uploaded 2026-06-22)](https://pypi.org/pypi/unsloth/2026.6.9/json)
- [Discovery reference — AIDEFEND in Action brief AIA-0169 (2026-11-24); not used as observation](https://aidefendlabs.com/en/aia/aidefend-aia0169/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery references only; their editorial narratives are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
