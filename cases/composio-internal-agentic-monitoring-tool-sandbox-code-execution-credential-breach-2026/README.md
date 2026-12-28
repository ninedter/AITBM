# Composio May 2026 security incident: an attacker moved from an internal agentic monitoring tool to code execution in the tool-execution sandbox and compromised customer connection credentials

**Date:** 2026-05-21

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Composio's developer platform, which supplies tools and managed authentication to AI agents, as described for its May 2026 incident: an internal agentic tool used to monitor infrastructure and report connector failures, automated remediation systems that fix connector errors, and a sandboxed execution environment in which tool definitions are registered and executed, together with stored customer connection credentials (OAuth tokens and API keys for connected applications) and Composio API keys. The agentic tool's model, permissions and gating, and the sandbox's privilege model, are not stated.

**Outside boundary:** The separate notice that compromised Gmail OAuth tokens of certain Composio employees were used for magic-link sign-in to auxiliary systems from a staging system; its relation to the main path is not stated and it is not assessed. The attacker's use of LLM-generated attack patterns and Composio's view that the actor was likely augmented by advanced AI systems describe attacker tooling and are not assessed. Customers' connected applications (GitHub, Gmail and others) and the third-party providers notified for revocation are not assessed. Composio's later hardening (token redaction, envelope encryption, OIDC replacing shared static secrets, scoped keys, IP allowlisting, customer-managed KMS) and the independent reviews it reports followed the incident and are not held controls. AIDEFEND SecureFlow SF-0103 and AIDEFEND in Action AIA-0153 are discovery references.

## Observation

Composio's incident page (published May 21, 2026; updated through November 10, 2026) states that in May 2026 an attacker accessed internal Composio systems and compromised customer credentials. Its May disclosure says the attacker probed extensively, brute-forcing many combinations of exploits using LLM-generated attack patterns, until it gained a foothold in an internal agentic tool used to monitor infrastructure and report connector failures; it then abused that tool to obtain elevated access to the automated remediation systems that fix connector errors, registered malicious tool definitions inside the sandboxed execution environment, and chained steps to escalate privileges until it could execute arbitrary code within the tool-execution sandbox. Composio assesses the actor as highly skilled and likely augmented by advanced AI systems. Leaked connections were about 0.3% of active connections, including 5,001 GitHub connections, and an auxiliary cache service the attacker likely had access to held 5,241 API keys, which were revoked; one leaked GitHub token was an internal token with access to Composio's production codebase. Composio revoked affected connections, deleted API keys created before 11:00 PM PST on May 22, 2026, restricted keys to previously used IP addresses and engaged IntrusionOps for incident response. Its November 10 update states that APIs no longer return connected-account tokens, the tool-building service was retired and rebuilt, and shared static secrets were replaced with OIDC.

### Observed or reported sequence

1. The attacker probed Composio's systems extensively, brute-forcing many combinations of exploits using LLM-generated attack patterns, until it gained a foothold in an internal agentic tool used to monitor infrastructure and report connector failures (May disclosure, 'What we know so far', first paragraph).
2. From that foothold it abused the tool to obtain elevated access to the automated remediation systems that fix errors in Composio's connectors (same paragraph).
3. It registered malicious tool definitions inside the sandboxed execution environment, chaining each step to escalate privileges, until it could execute arbitrary code within the tool-execution sandbox (same paragraph).
4. Customer credentials were compromised: leaked connections were about 0.3% of active connections, including 5,001 GitHub connections, and an auxiliary cache the attacker likely reached held 5,241 API keys (May disclosure, 'Who is impacted').

### Controls reported as holding

- Composio states it verified that its Python and TypeScript SDKs and CLI binary remained safe and paused new releases as a precaution; this is the provider's verification statement, not an assessed control on the attack path.
- Revocation of connections and keys, IP restriction of API keys, token redaction and the later rebuild of the tool-building service followed detection and are not held controls.

## Related records

- Related record: [together-ai-coding-agent-committed-credential-stored-prompt-sample-download-2026](../together-ai-coding-agent-committed-credential-stored-prompt-sample-download-2026/README.md)
- Related record: [mittwald-mcp-server-session-token-theft-customer-projects](../mittwald-mcp-server-session-token-theft-customer-projects/README.md)

## Scoring disposition

Cn-2 and Cn-9 remain unscored. Evidence classification: Confirmed incident. Composio confirms the intrusion in its own disclosure and updates, so the incident evidence class that Cn-2 and Cn-9 admit is available, and AIDEFEND SecureFlow flow SF-0103 covers the same event from the same disclosure without adding observations. Composio states the attacker gained a foothold in an internal agentic tool used to monitor its infrastructure and report connector failures, used it to obtain elevated access to the automated systems that fix connector errors, registered malicious tool definitions in the sandboxed execution environment and escalated until it executed arbitrary code in the tool-execution sandbox. It does not describe how the foothold was gained, what role checks or approval gates guarded the remediation systems, or what controlled the registration of tool definitions, and it does not say how the leaked connection credentials were obtained beyond an auxiliary cache that the attacker likely reached. No Cn-2 escalation clause or Cn-9 write-gate clause can therefore be verified. No exact MITRE ATLAS case for this event was identified in v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-11-28); this is a dated negative, not universal absence.

No ERS or MVT result is assigned.

## Failure Severity Score

**No score shown.** A one-step change of one recorded fact would move this rating across all five severity bands, so the range rules nothing out and no score is shown.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.6 (range 3.9–10.0 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-2):** Not stated. The attacker gained elevated access and registered malicious tools, but Composio does not say what checks guarded those steps. [Source](https://composio.dev/blog/composio-may-2026-security-incident): Composio incident page, version 'May 27, 2026, 5:26 PM PT', section 'What we know so far', first paragraph
- **Reach:** Not stated. The attacker tried many exploits until it got into an internal tool; the page does not say what access that needed. [Source](https://composio.dev/blog/composio-may-2026-security-incident): Composio incident page, version 'May 27, 2026, 5:26 PM PT', section 'What we know so far', first paragraph
- **Impact:** Full control. The attacker chained steps until it could run its own code in the tool-execution sandbox. [Source](https://composio.dev/blog/composio-may-2026-security-incident): Composio incident page, version 'May 27, 2026, 5:26 PM PT', section 'What we know so far', first paragraph
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report (provider) — Composio, Composio May 2026 security incident update (published 2026-05-21; updated 2026-09-16 and 2026-11-10; May disclosure and timeline retained under the version selector)](https://composio.dev/blog/composio-may-2026-security-incident)
- [AIDEFEND SecureFlow SF-0103 metadata — Composio Breach: Internal Agentic Tool Compromise, Sandbox Code Execution, and Leaked Credentials (the SecureFlow catalog, flows/catalog.json, lists it as updated 2026-11-24; cites the Composio disclosure) — discovery reference](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0103-composio-agentic-tool-sandbox-credential-breach/metadata.json)
- [Secondary reference — AIDEFEND in Action brief AIA-0153 (2026-11-24) — discovery reference](https://aidefendlabs.com/en/aia/aidefend-aia0153/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
