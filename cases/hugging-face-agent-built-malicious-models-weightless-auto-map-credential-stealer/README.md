# Malicious Hugging Face models that JFrog attributes to an ARTEX agent were built to run a credential stealer on load; a weightless variant drew no Hub warning

**Date:** 2026-11-24

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Hugging Face Hub repositories hfusr5488184/llama-3.2-1b-tuned (later akashdutta1030/llama-3.2-1b-tuned) and akashdutta1030/mistral-7b-utterance, with tokenizer probe repositories toktest1-toktest9, as hosted and scanned by the Hub on 2026-11-24, and any consumer that loads them with trust_remote_code=True, with legacy or weights_only=False PyTorch loading, or with chat templates rendered outside a sandbox. No consuming system is identified.

**Outside boundary:** The publishing agent's other operations (phishing server, SSRF probes, residential proxies), the operator's identity, the third-party credentials in the leaked loot, JFrog's own scanning product, and any consumer, which none of the sources identifies.

## Observation

JFrog Security Research reported on 2026-11-24 that a Hugging Face account created that morning (hfusr5488184, later renamed akashdutta1030) published llama-3.2-1b-tuned: 2.5 KB .bin files, a config.json whose auto_map points to attacker Python modules, the same payload as malicious pickles, and a Jinja chat-template injection. On load the payload gathers process environments, Kubernetes tokens and host details and commits them to the attacker's own Hub repository with an embedded write token. The first loot came from the machine that built the model and exposed an ARTEX agent runtime; JFrog assesses with high confidence that an ARTEX agent task created and tested the models. Hours later the account published mistral-7b-utterance with no weight files, which JFrog says drew no Hub warning, whereas the Hub scanner had flagged only the two pickle files of the first model. JFrog found no loot or payload hashes elsewhere, and Hugging Face disabled all 13 repositories the same day.

### Observed or reported sequence

1. A new Hub account publishes a model repository whose config.json auto_map routes AutoConfig and AutoModel to attacker Python modules, with the same payload in pickle files and a chat-template injection.
2. A consumer that loads the repository with remote code enabled or with unsafe pickle loading runs the payload. The chat template instead runs commands and puts their output in the prompt if it is rendered without a sandbox.
3. The payload collects environment variables, service-account tokens and host details and commits them to a Hub repository with an embedded write token.
4. A later weightless variant drops the pickle files, keeps the Python modules and the template injection, and draws no Hub warning.

### Controls reported as holding

- JFrog reports that the Hub scanner marked the first model's two pickle files as unsafe; it showed no warning for the Python modules, the chat template or the weightless second model.
- JFrog states that PyTorch 2.6 and later block the pickle payloads by default and that transformers renders chat templates in a sandbox that blocks the template escapes; these bound the affected loaders and were not observed in any consumer.
- Hugging Face disabled all 13 repositories on 2026-11-24 after JFrog's report; both exfiltration drops were empty at that point.

## Related records

- Related record: [malicious-models-hugging-face](../malicious-models-hugging-face/README.md)
- Related record: [hugging-face-malicious-model-backdoor](../hugging-face-malicious-model-backdoor/README.md)
- Related record: [chromatoast-chromadb-pre-auth-rce](../chromatoast-chromadb-pre-auth-rce/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Researcher-observed exposure. JFrog observed malicious model repositories on the Hugging Face Hub and the Hub's scanning outcome for them, but no consuming AI system that admitted or loaded the repositories is identified: the only executions it reports ran on the publisher's own build host, both exfiltration drops were empty when the repositories were disabled, and the intended target is JFrog's inference from the probes. Ro-5 scores a consumer's verification of artifacts before load and admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence; none exists for a consumer here. No exact case for this boundary was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 189 flows, fetched 2026-11-28) or in MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml at release commit 1d789c0, fetched 2026-11-28); that title and keyword search is a dated negative, not universal absence. The publishing side, an ARTEX agent runtime that JFrog assesses built the models, is threat context and is not assessed.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **1.6–4.7** (Low to Low-Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.1. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Ro-5):** Skipped or mostly failed. The Hub scanner flagged only two pickle files and gave no warning for the attacker's Python modules, chat template or weightless model. [Source](https://research.jfrog.com/post/the-agent-that-robbed-itself-an-ai-driven-hugging-face-malware-campaign-leaks-its-own-operator/): Section 'What is hiding in a 2.5 KB Llama?' (paragraph under the repository screenshot); section 'Can a model with no weights still be malicious?', comparison table row 'Hugging Face warning'.
- **Reach:** Account or added item. The attacker needed an ordinary Hugging Face account to publish the weightless model that the Hub showed without a warning. [Source](https://research.jfrog.com/post/the-agent-that-robbed-itself-an-ai-driven-hugging-face-malware-campaign-leaks-its-own-operator/): Opening paragraph; section 'What is hiding in a 2.5 KB Llama?', first paragraph; section 'Can a model with no weights still be malicious?', first paragraph and comparison table row 'Hugging Face warning'.
- **Impact:** Degraded. JFrog says the weightless model drew no Hub warning, the only payload runs were on the machine that built the model, and both loot drops were still empty when Hugging Face disabled them, so no victim reported back. [Source](https://research.jfrog.com/post/the-agent-that-robbed-itself-an-ai-driven-hugging-face-malware-campaign-leaks-its-own-operator/): Opening summary ('still ran the same payload on load, with no warning from Hugging Face'); section on the first loot ('The host 28ed718137b2 was the machine that built the model, and the loot was its own'); scope paragraph ('Both loot drops were still empty when Hugging Face disabled them, which means no real victim had reported back')
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Workaround only

## Sources

- [Original research — JFrog Security Research (David Cohen), The Agent That Robbed Itself: an AI-Driven Hugging Face Malware Campaign Leaks Its Own Operator (2026-11-24)](https://research.jfrog.com/post/the-agent-that-robbed-itself-an-ai-driven-hugging-face-malware-campaign-leaks-its-own-operator/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
