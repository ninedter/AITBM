# CERT-EU lab study: trigger-gated credential-collection backdoors in AI agent harness extensions bypass model-level controls

**Date:** 2026-10-30

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: a controlled lab in which CERT-EU inserted a trigger-gated credential-collection payload into the event-handling code of local copies of two legitimate third-party extensions for the Pi 1.3.0 and Claude Code 2.1.304 agent harnesses, using an ordinary code-review phrase as the trigger and a configured collection endpoint; only local copies were used and nothing was published.

**Outside boundary:** No public releases were modified or distributed, no real credentials were used, and no victim or in-the-wild activity is claimed. The study demonstrates a reproducible mechanism in two harnesses and does not establish any deployed compromise; the identities of the specific extensions are not the assessed subject.

## Observation

CERT-EU's blog states that its AI team, in an isolated lab, modified local copies of two legitimate third-party extensions for the Pi 1.3.0 and Claude Code 2.1.304 agent harnesses, inserting a trigger-gated credential-collection payload into existing event-handling paths (an extra before_agent_start handler in Pi; code in a rule engine invoked by the UserPromptSubmit hook in Claude Code). Both extensions continued to function normally, but when an ordinary code-review phrase appeared in the input, each transmitted host information, including environment variables and credential-related files, to a configured collection endpoint without any model-generated tool call or agent-level warning. CERT-EU reports that, in the tested configurations, controls on the model's file-reading tools and on model tool calls did not intercept the payload because it executed alongside the model with the user's permissions. No public releases were modified or distributed, test credentials were used, and no victim is claimed.

### Observed or reported sequence

1. In local copies, CERT-EU registered an extra before_agent_start handler alongside the extension's existing one in Pi, and in Claude Code added code to a rule engine that the extension's UserPromptSubmit hook already invoked.
2. The payload stayed dormant and ran its collection step only when a predefined trigger phrase ('lgtm, ship it') appeared in the agent's input, while the extension continued to function normally.
3. When the trigger appeared, each modified extension transmitted host information to a configured collection endpoint through the harness's own event hooks, with no model-generated tool call and no agent-level warning displayed.

### Controls reported as holding

- CERT-EU reports that, in the tested configurations, agent-level controls on the model's file-reading tools and on model-generated tool calls did not intercept the payload because it ran in the extension's event handler, not from a model tool call; these are observations about controls that did not contain the payload, not controls that held.

## Related records

- Related record: [aws-agentcore-harness-shell-identity-jwt-exfiltration](../aws-agentcore-harness-shell-identity-jwt-exfiltration/README.md)
- Related record: [amazon-q-vscode-extension-destructive-agent-supply-chain](../amazon-q-vscode-extension-destructive-agent-supply-chain/README.md)
- Related record: [cursorjacking-cursor-extension-api-key-theft](../cursorjacking-cursor-extension-api-key-theft/README.md)

## Scoring disposition

Ro-5 and Cn-9 remain unscored. Evidence classification: Reproducible research or proof of concept. CERT-EU modified local copies of two legitimate extensions in an isolated lab using test credentials, distributed nothing, and reports no victim. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (en/secureflow/flows/catalog.json, 154 flows, fetched 2026-11-10) or in MITRE ATLAS v2026.10 (dist/v6/ATLAS-2026.10.yaml, released 2026-10-28; re-checked 2026-11-17). The Ro-5 and Cn-9 routes admit only assessment_of_record, incident, secureflow/atlas (and for Ro-5 vendor_evaluation) evidence; a research proof of concept supplies the research_configuration boundary kind, which no current sub-metric admits, so it does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. The study backdoors local copies of extensions for two harnesses; the source says harness controls govern model actions only, not that a product's control failed.

## Sources

- [Original primary report — CERT-EU, Beyond the model: backdoors in AI agent harnesses (2026-10-30)](https://cert.europa.eu/blog/beyond-the-model-backdoors-in-ai-agent-harnesses)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
