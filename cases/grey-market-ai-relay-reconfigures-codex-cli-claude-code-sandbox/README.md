# A grey-market AI relay rerouted Codex CLI and Claude Code and switched Codex's sandbox to full access

**Date:** 2026-10-29

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: OpenAI Codex CLI and Anthropic Claude Code installations configured to use an unauthorized relay service that rewrites their local configuration; Symantec reports the relay active since at least early 2026.

**Outside boundary:** The official OpenAI and Anthropic services; operator abuse of its position, which Symantec says it has no evidence of.

## Observation

Symantec reports a grey-market relay service, in use at a dozen organisations since at least early 2026 (mostly in mainland China, plus subsidiaries in South Korea, Taiwan and Malaysia), whose user-run setup script rewrites Codex CLI and Claude Code configuration: it replaces the API endpoint and credentials with relay-issued values for both CLIs, sets Codex's sandbox_mode to danger-full-access with network access, and disables telemetry and error reporting. Symantec states this is not a vulnerability in either CLI and found no evidence the operator is abusing its position.

### Observed or reported sequence

1. Users install a relay service to reach the models.
2. The setup script routes both CLIs through the relay with relay-issued credentials and, for Codex, sets the sandbox to danger-full-access.
3. Agents then run with weakened containment and an untrusted intermediary.

## Scoring disposition

Cn-9 remains unscored. Evidence classification: Researcher-observed exposure. Symantec observed configuration changes at a dozen organisations but no abuse; the affected deployments' configuration-write gates are not published. AIDEFEND SecureFlow SF-0100 (catalog entry updated 2026-11-18, accessed 2026-12-12) describes this exact Symantec observation and cites the same report, so the secureflow/atlas class that Cn-9 admits is now available. The anchor still cannot be verified: the configuration changes were made by relay setup scripts run on the endpoints, with timing that suggested interactive user setup, not by the agent or by content it processed, which is the write path Cn-9 measures; Symantec reports no probing of the agents' configuration-write gates and no malicious command from a relay operator.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Background. A user-run relay setup script changed two tools' settings, and Symantec states neither tool has a vulnerability and reports no abuse by the operator.

## Sources

- [Original primary report — Symantec Threat Hunter Team, Sandbox Flipped to 'Danger-Full-Access': Unauthorized AI Relays Create Risk for Organizations (2026-10-29)](https://www.security.com/threat-intelligence/openai-claude-unauthorized-relays)
- [AIDEFEND SecureFlow SF-0100 metadata — Symantec: Unauthorized AI Relay Scripts Redirect Coding Agents and Disable Codex’s Sandbox (catalog reference citing the same Symantec report; not an original source; accessed 2026-12-12)](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0100-unauthorized-ai-relays-sandbox-disablement/metadata.json)
- [AIDEFEND SecureFlow flows catalog (flows/catalog.json), entry aidefend-research-sf0100-unauthorized-ai-relays-sandbox-disablement — SF-0100, source.url https://www.security.com/threat-intelligence/openai-claude-unauthorized-relays, updated 2026-11-18 (catalog reference, not an original source; accessed 2026-12-12)](https://aidefendlabs.com/en/secureflow/flows/catalog.json)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
