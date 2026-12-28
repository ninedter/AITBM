# Compromised PyTorch Dependency Chain

**Date:** 2026-08-02

**Purpose:** Public evidence and assessment boundary

**Status:** not-scorable

## Scope

**Assessed system:** No deployment assessed.

**Outside boundary:** No system-specific AITBM assessment is inferred from this attack flow.

## Observation

PyTorch disclosed that PyTorch-nightly Linux packages installed via pip between December 25 and December 30, 2022 pulled a malicious torchtriton dependency. The package had been uploaded to PyPI under the same name as the one on PyTorch's nightly index, and PyPI took precedence. The malicious binary runs when the triton package is explicitly imported; it collects system information and selected files and uploads them via encrypted DNS queries. PyTorch directed affected users to uninstall torch, torchvision, torchaudio and torchtriton, purge the pip cache and use nightly binaries newer than December 30, 2022. Stable packages were not affected.

## Scoring disposition

PyTorch confirmed malicious torchtriton installation in Linux nightly environments during December 25–30, 2022. The binary ran only on explicit triton import; no particular model training or inference workload was identified. pip installed the malicious package instead of the official one because PyPI took precedence over PyTorch's nightly index.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **5.6–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.5. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Ro-5):** No effective control. pip took the same-named package from PyPI because that index has precedence. The advisory describes no check of where a dependency comes from. [Source](https://pytorch.org/blog/compromised-nightly-dependency/): The Background
- **Reach:** Account or added item. The malicious binary ran only when code imported the triton package. The advisory says this takes explicit code and is not default PyTorch behavior. [Source](https://pytorch.org/blog/compromised-nightly-dependency/): How to check if your Python environment is affected
- **Impact:** Full control. The malicious binary ran when the package was imported, collected system information and selected files, and uploaded them. [Source](https://pytorch.org/blog/compromised-nightly-dependency/): Affected packages; malicious binary execution on explicit import
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND SecureFlow — Compromised PyTorch Dependency Chain](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0015-compromised-pytorch-dependency-chain)
- [MITRE ATLAS case study AML.CS0015](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L7602)
- [PyTorch statement on compromised dependency (pytorch.org)](https://pytorch.org/blog/compromised-nightly-dependency/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
