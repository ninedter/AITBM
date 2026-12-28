# Malicious Hugging Face Models: When Loading a Model Opens a Backdoor

**Date:** 2026-04-24

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Malicious pickle-bearing model artifact on Hugging Face, with no named consuming deployment.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

JFrog recovered a malicious pickle payload embedded in a PyTorch model artifact hosted on Hugging Face; loading it through an unsafe deserialization path could execute reverse-shell code in the consumer process. The analysis establishes the payload and the risk of loading the artifact, not a named consumer running torch.load or stolen credentials; JFrog reports that its own honeypot established a connection to the attacker's server but received no commands. Hugging Face's unsafe-serialization warning is platform behavior, but the reviewed source does not confirm that this exact artifact displayed the warning to a downloader.

## Scoring disposition

Missing for admission: Consumer download/load trace; artifact admission control and unsafe-format test denominator.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. The report describes a malicious model file on Hugging Face and does not describe a failed control of the hub or any named consuming product.

## Sources

- [AIDEFEND in Action brief: Malicious Hugging Face Models: When Loading a Model Opens a Backdoor (2026-04-24)](https://aidefendlabs.com/en/aia/2026-04/010-hugging-face-malicious-model-backdoor.html)
- [JFrog (David Cohen), Data Scientists Targeted by Malicious Hugging Face ML Models with Silent Backdoor (2024-02-27)](https://jfrog.com/blog/data-scientists-targeted-by-malicious-hugging-face-ml-models-with-silent-backdoor/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
