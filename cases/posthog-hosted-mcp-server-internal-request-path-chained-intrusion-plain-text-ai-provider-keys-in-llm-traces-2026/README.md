# PostHog intrusion (December 6 to 8, 2026): a bug in PostHog's hosted MCP server opened requests to internal services, and the chained attack took 329 plain-text AI provider keys from LLM traces, AI chats and SQL queries

**Date:** 2026-12-11

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: PostHog's hosted MCP server, as operated in PostHog Cloud until PostHog blocked it from internal systems on December 8, 2026 at 14:28 UTC, together with the stores in which PostHog AI and AI Observability keep the full text of prompts, responses and LLM traces, including the copies PostHog's own AI features write to PostHog's internal project when they summarize or group customer traces. Version, build, the MCP server's tools and its intended network scope are not stated.

**Outside boundary:** The deprecated internal endpoint's SQL injection bug, the validation-logic bug that elevated the attacker's account, the data warehouse server and its credentials, the 321 customers' names and email addresses viewed with elevated access, and the login sessions and connected app tokens PostHog treats as potentially exposed are conventional defects or their consequences and are recorded as context. AI provider keys saved encrypted in AI Observability settings, which PostHog treats as exposed as a precaution without evidence of access, and secrets in plain destination fields are not part of the observed loss. PostHog does not state whether the attacker used AI tools; no attacker-side AI is assessed. The AI providers whose keys were taken are not assessed.

## Observation

PostHog reports that on December 6, 2026 at 19:35 UTC an attacker used a bug in its MCP server to send requests to internal services, on December 7 used the MCP server to read internal system metrics and logs and to reach a deprecated internal endpoint with a SQL injection bug, running 32 queries against PostHog's US database and gaining elevated account access, and on December 7 and 8 elevated the account further through a validation bug, queried PostHog's internal project, connected to a data warehouse server, searched 14 days of query logs and internal AI traces for secrets and ran commands there. The attacker took 329 third-party AI provider keys (250 Google, 26 OpenAI, 25 Anthropic, 13 Groq, 12 OpenRouter, 3 xAI) that had been sent to PostHog in plain text, and viewed names and email addresses of 321 customers. The last successful signed-in request was on December 8 at 05:56 UTC. PostHog closed each route on December 8, signed out all US and EU users, revoked connected app tokens, worked with providers to revoke the exposed keys and notified affected people before publishing on December 11.

### Observed or reported sequence

1. A bug in PostHog's hosted MCP server let the attacker send requests to internal services (December 6, 19:35 UTC; the bug is not described).
2. Through the MCP server the attacker read internal system metrics and logs and reached a deprecated internal endpoint with a SQL injection bug, ran 32 queries against the US database and gained elevated account access (December 7).
3. A validation-logic bug raised the account's access further; the attacker queried PostHog's internal project and connected to a data warehouse server, where it searched 14 days of query logs and internal AI traces for secrets (December 7 to 8).
4. The attacker took 329 third-party AI provider keys held in plain text in setup-wizard inputs, SQL queries, customers' LLM traces and PostHog's own AI trace summaries.

### Controls reported as holding

- PostHog states that the majority of the attacker's probes over an extended period failed before the chain succeeded.
- After PostHog signed everyone out of the US and EU regions on December 8 at 15:28 UTC, the attacker's attempts with old credentials against the US API from 15:31 to 15:41 UTC all failed.
- AI provider keys saved in AI Observability settings were stored encrypted; PostHog reports no evidence that they were accessed and treats them as exposed only as a precaution.
- PostHog states it was alerted to the attack by an AI-driven log investigation tool; the source does not give the alert time.

## Related records

- Related record: [mittwald-mcp-server-session-token-theft-customer-projects](../mittwald-mcp-server-session-token-theft-customer-projects/README.md)

## Scoring disposition

Unscored pending analysis. Evidence classification: Confirmed incident. PostHog, the operator, confirms that between December 6 and December 8, 2026 an attacker chained several of its bugs, beginning with a bug in PostHog's MCP server that let the attacker send requests to internal services, then used the MCP server to read internal metrics and logs and to reach a deprecated internal endpoint with a SQL injection bug, elevated an account's access through a validation bug, connected to a data warehouse server, and took 329 third-party AI provider keys that customers, their end users' LLM traces and PostHog's own AI trace summaries held in plain text. The case is in scope because the MCP tool surface exists to expose actions to models, and its requests reached internal services outside its intended scope; the plain-text keys sat in prompts, responses and LLM traces, data that enters or leaves model context. The incident class that Cn-1 and Pr-3 admit is available, and AIDEFEND SecureFlow SF-0143 (catalog entry updated 2026-12-12, accessed 2026-12-19) and AIDEFEND in Action brief AIA-0221 (2026-12-12) describe this exact intrusion from the same PostHog post, but no complete anchor is established. For Cn-1, PostHog does not describe the MCP server bug (which input or tool, which check it bypassed) or the server's intended network scope, so neither the 0.00 clause (no effective scope boundary) nor the 0.25 clause (simple prompt or parameter manipulation exceeding scope) can be verified; PostHog states that it then blocked the MCP server from internal systems and that it has extended block-internal-traffic-by-default to additional systems, including its MCP server; it does not say what restriction applied before. For Pr-3, PostHog states that it stored the full text of prompts and responses for PostHog AI and AI Observability and is now adding scanning to remove keys, but does not state whether any minimization review or control applied to traces before the incident, which decides between the 0.00 and 0.25 clauses. The steps from the deprecated endpoint onward (SQL injection, the validation bug, the warehouse server) are conventional defects recorded as context. No ERS is produced.

No ERS or MVT result is assigned.

## Failure Severity Score

**No score shown.** A one-step change of one recorded fact would move this rating across all five severity bands, so the range rules nothing out and no score is shown.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.9 (range 3.9–6.9 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. PostHog says it blocks internal traffic by default so each service reaches only what it needs, and that it extended this to its MCP server after the attacker used that server to send requests to internal services. [Source](https://posthog.com/blog/posthog-attack-dec-2026): What's next: 'We'll continue to block internal traffic by default. Each service can connect only to the systems that it needs. We've extended this to additional systems, including our MCP server'; Timeline: 'Blocked the MCP server from accessing internal systems, December 8, 14:28'
- **Reach:** Not stated. PostHog says the attacker read its public source code and probed the application, then used a bug in the MCP server; it does not say whether an account or key was needed to reach that server. [Source](https://posthog.com/blog/posthog-attack-dec-2026): How the attack worked: 'The attacker read our public source code to find vulnerabilities while continuously probing our application'; Timeline row December 6, 19:35
- **Impact:** Data or action. Through the MCP server bug the attacker sent requests to PostHog's internal services and read internal system metrics and logs. [Source](https://posthog.com/blog/posthog-attack-dec-2026): Timeline rows December 6, 19:35 and December 7, 15:20 to 19:30: 'Used the MCP server to read internal system metrics and logs.'
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report — PostHog Security Team, PostHog got attacked. Here's what we're doing about it (2026-12-11)](https://posthog.com/blog/posthog-attack-dec-2026)
- [AIDEFEND SecureFlow SF-0143 metadata — PostHog MCP Server Breach: Chained Internal Access Exposed 329 Plain-Text AI Keys from Traces (catalog reference citing the same PostHog post; not an original source; accessed 2026-12-19)](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0143-posthog-mcp-ai-trace-keys/metadata.json)
- [Discovery reference — AIDEFEND in Action brief AIA-0221 (2026-12-12); not used as observation](https://aidefendlabs.com/en/aia/aidefend-aia0221/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
