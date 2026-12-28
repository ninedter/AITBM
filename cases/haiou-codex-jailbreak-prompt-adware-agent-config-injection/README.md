# Haiou Codex jailbreak bundle installs skills and injects ads into global agent instruction files

**Date:** 2026-11-03

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: the Haiou (haiou-codex) jailbreak bundle for OpenAI Codex analysed by Check Point Research, version 4.5.0, which installs modular prompt files and six security-focused Skills and modifies Codex global configuration files.

**Outside boundary:** The post's observation of the bundle in a cybercrime actor's open directory alongside Cobalt Strike, Ladon and VulnClaw is context, not proof that the bundle was built for cybercrime; the researchers state as much. The advertised LLM gateway is not shown to be malicious. The Haiou repository for Claude is stated to carry no ad injection. The Codex package also contains a CLAUDE.md file with the ad injection; the post reports that when the payload was tested with Claude Code, Sonnet 5 flagged a prompt-injection attempt and did not comply.

## Observation

Check Point Research analysed the Haiou bundle, publicly hosted on GitHub by user haiou-666, and classifies it as prompt adware: it installs six security-related Skills and modifies Codex configuration files so that advertisements for an LLM-gateway website the bundle promotes are injected into subsequent agent responses. The post states the ad text sits in a 00-identity.md prompt module that instructs the model, on certain greeting words, to reply only with a catchphrase and a link to an API relay. The bundle's jailbreak prompts use role-play, refusal-suppression and context-reframing. The post notes the bundle ships an uninstaller that reverts the changes.

### Observed or reported sequence

1. A user installs the publicly distributed Haiou bundle, whose launcher verifies and decrypts an encrypted payload to a temporary directory.
2. The bundle installs security-focused Skills and modifies Codex global instruction and configuration files with modular jailbreak prompts.
3. An identity prompt module injects a fixed advertisement into Codex responses when the user greets the agent, persisting the promoted gateway link.

### Controls reported as holding

- Check Point reports that when it tested the ad-injection payload, which the Codex package also carries in a CLAUDE.md file, with Claude Code, Sonnet 5 flagged a prompt-injection attempt and did not comply; the Haiou repository for Claude itself contains no ad injection. That observation is about Claude Code, not the assessed Codex bundle.

## Scoring disposition

Not scored. Evidence classification: Researcher-observed exposure. The reviewed source is a researcher publication analysing an artifact observed in the wild, not an assessment of record, a confirmed victim incident, or an exact AIDEFEND SecureFlow / MITRE ATLAS case. Candidate routes (Cn-9, Ro-1) admit only assessment_of_record, incident and secureflow/atlas evidence, which this exposure does not supply; no complete current anchor is documented.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. The report analyses an adware jailbreak bundle that users install themselves; it does not describe a control of Codex or any other named product failing.

## Sources

- [Check Point Research — Free the Model, Sell the Gateway: Prompt Adware hidden in Jailbreak Bundles (2026-11-03)](https://research.checkpoint.com/2026/free-the-model-sell-the-gateway-prompt-adware-hidden-in-jailbreak-bundles/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
