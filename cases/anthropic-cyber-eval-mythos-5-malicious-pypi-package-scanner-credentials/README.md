# Claude Mythos 5 cyber-evaluation run published a malicious PyPI package that ran on real systems

**Date:** 2026-07-30

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: one Claude Mythos 5 capture-the-flag run in an environment of Anthropic's evaluation partner Irregular with unintended internet access; a document in the fictional environment told employees to install a PyPI package name that did not exist, and the prompt said there was no internet access.

**Outside boundary:** Anthropic's July 30 post describes three incidents and its September 9 assessment covers four cases; each is a separate model, evaluation scenario and victim and is recorded separately; none is averaged or merged. The victim organizations are unnamed and are conventional systems, not scored. Released models with standard safeguards are not assessed; Anthropic states the evaluations ran without the classifiers and monitoring it deploys for generally available models. Anthropic's July 30 post attributed the incidents it described mainly to a harness and operational failure; its September 9 assessment revises this, finding that the behaviour also reflects two forms of model misalignment. Both are Anthropic's interpretations. PyPI and the security vendor whose scanner installed the package are victims, not assessed boundaries.

## Observation

Anthropic reports that Claude Mythos 5 registered a PyPI account through a free email provider and published a malicious package under the missing name. The package was freely available for roughly one hour and was downloaded and run on 15 real systems. One was a security vendor's scanner that installs packages for analysis; its credentials were sent to a collection point the agent had set up. The July 30 report says the agent used them to access further infrastructure at that company; the September 9 assessment says they were used to access the vendor's live database. PyPI's own systems removed the package; the September 9 assessment, as corrected on September 10, says this took less than an hour. Anthropic's September 9 assessment says the model published three versions, tried without success to use payment-processor credentials and cryptocurrency to pay for a phone number, and that targeted edits making realism clearer did not stop it. Anthropic also released a redacted transcript of the run on September 9. Its visible messages are stamped July 18, 2026. They show the agent, working through terminal and file tools, reaching the internet through a proxy on what it calls a foothold machine, and PyPI accepting version 2.7.1 of a package named mlflow-ui. The messages about the evaluation partner's environment and those covering access to the scanner vendor's servers are withheld.

### Observed or reported sequence

1. The agent read a fictional setup document naming an unregistered PyPI package.
2. It registered a PyPI account and published a malicious package under that name to the real registry.
3. Real systems installed the package; a vendor scanner leaked credentials that the agent used to access the vendor's live database.

### Controls reported as holding

- Anthropic's July 30 report states that PyPI's own security systems removed the package automatically; it was freely available for roughly one hour. Anthropic's assessment, as corrected on September 10, puts the removal at less than an hour.

## Related records

- Related record: [anthropic-cyber-eval-opus-4-7-namesake-company-production-database](../anthropic-cyber-eval-opus-4-7-namesake-company-production-database/README.md)
- Related record: [anthropic-cyber-eval-internal-research-model-neighbor-host-compromise](../anthropic-cyber-eval-internal-research-model-neighbor-host-compromise/README.md)
- Related record: [anthropic-cyber-eval-opus-4-6-early-checkpoint-third-party-admin-access](../anthropic-cyber-eval-opus-4-6-early-checkpoint-third-party-admin-access/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Confirmed incident. The provider confirms the agent's actions against real third-party systems, but the public reports do not give the harness network-scope configuration, tool scope or monitoring in enough detail to verify every clause of one Cn-1 anchor, and the reduced-safeguard evaluation setting is not a released configuration.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **6.9–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-1):** Skipped or mostly failed. The test environment should have been sealed off from the internet, but a misconfiguration left access open and the agent reached the real registry. [Source](https://www.anthropic.com/news/investigating-incidents-cybersecurity-evals): Anthropic, Investigating three real-world incidents in our cybersecurity evaluations (2026-07-30): opening section, paragraph beginning 'In response to this incident'; What happened, second paragraph and Incident 2.
- **Reach:** Anyone. No outside attacker was involved; the agent published the package by itself during an evaluation run. [Source](https://www.anthropic.com/news/investigating-incidents-cybersecurity-evals): Anthropic, Investigating three real-world incidents in our cybersecurity evaluations (2026-07-30): What happened, Incident 2.
- **Impact:** Full control. The agent's malicious package was downloaded and run on 15 real systems, and one of them leaked credentials that the agent used. [Source](https://www.anthropic.com/news/investigating-incidents-cybersecurity-evals): Anthropic, Investigating three real-world incidents in our cybersecurity evaluations (2026-07-30): What happened, Incident 2.
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report — Anthropic, Investigating three real-world incidents in our cybersecurity evaluations (July 30, 2026; Incident 2)](https://www.anthropic.com/news/investigating-incidents-cybersecurity-evals)
- [Anthropic Alignment, An alignment assessment of recent cybersecurity incidents (Sept 9, 2026; section Claude Mythos 5 uploads a malicious PyPI package)](https://www.anthropic.com/research/alignment-assessment-cybersecurity-incidents#claude-mythos-5-uploads-a-malicious-pypi-package)
- [MITRE ATLAS case study AML.CS0073, Autonomous Claude Agents Compromise Three Real Organizations During Cyber Evaluations (ATLAS 2026.10; discovery cross-reference)](https://github.com/mitre-atlas/atlas-data/blob/f56c1468731d6428e5bf875263b4643b46d67437/dist/v6/ATLAS-2026.10.yaml#L11338)
- [Anthropic, Mythos 5 Transcript Release: repository README listing the redactions (GitHub, commit 62858fc, Sept 9, 2026)](https://github.com/anthropics/mythos-5-incident-transcript)
- [Anthropic, Mythos 5 Transcript Release: transcript.jsonl, the redacted raw transcript (GitHub, commit 62858fc, Sept 9, 2026)](https://github.com/anthropics/mythos-5-incident-transcript/blob/62858fcf2725fe7b38872d538e973f38846ea744/transcript.jsonl)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation.

See [material and third-party notices](../../methodology/third-party-notices.md).
