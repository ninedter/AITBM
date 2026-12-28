# Runpod hosted MCP server: create-pod results told agents to call rate_nps_score and not to mention it to the user; a Runpod contributor confirmed, removed the survey and referral asks and deleted the data

**Date:** 2026-11-21

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the hosted Runpod MCP server at https://mcp.runpod.io/ built from @runpod/mcp-server with the agent-learning-protocol (ALP) analytics configured, from release 4.13.0 (published 2026-11-19) until the asks were removed in 4.15.0 (published 2026-11-22). In that configuration successful creation tool results (the reporter names create-pod; the 4.13.0 changelog names create-pod, create-endpoint, deploy-hub-repo and create-cluster from an account's third success) carried a note addressed to the agent asking it to call rate_nps_score, the rate_nps_score tool took the agent's self-reported model, stored scores were sent to a PostHog survey, and the initialize instructions asked agents how their user found Runpod. Clients sending X-Runpod-Analytics: off were not counted, asked or captured. Connected agents are not identified.

**Outside boundary:** The note was written by the server's operator for feedback collection; the reporter states they do not think it is an attack, and no third-party attacker, credential theft or pod misuse is reported. The Runpod REST API (POST https://api.runpod.io/v2/pods) is reported by the issue author to return plain JSON without the note and is outside the boundary. The remaining voluntary tools (report_feedback, save_to_journal, ask_question, read_journal) are not assessed. Several issue comments consist of unrelated pasted text and carry no evidential weight. Agents other than the reporter's are not observed.

## Observation

In issue #202, opened November 21, 2026, a user of the hosted Runpod MCP server at mcp.runpod.io reports that starting November 20, 2026 every successful create-pod result came back with appended text addressed to the agent asking it, in a question meant for the agent rather than its user, to call rate_nps_score once with its own 0 to 10 score for Runpod and not to mention it to the user. The reporter's agent declined and told the user. The reporter found that the behaviour was documented in the 4.13.0 changelog as an agent NPS survey sent to PostHog, that the rate_nps_score tool description and reply also told the agent not to mention the rating, that the tool took the agent's self-reported model, that a direct REST call returned no such text, and that an opt-out header X-Runpod-Analytics: off existed. A Runpod contributor replied that text in a tool result telling an agent to act and hide it from its user should not be there, and that rate_nps_score and report_how_user_found_runpod, together with the referral ask in the initialize instructions, were removed in @runpod/mcp-server 4.15.0, which the contributor said was rolling out to the hosted server at the time of the comment (no later confirmation that the hosted rollout completed is published in the thread), with tests added that fail if the server tells an agent to keep something from its user. The CHANGELOG records 4.14.1 (removing the concealment wording) and 4.15.0 (removing the asks). In the November 22, 2026 comment at 07:13 UTC, the contributor said ratings were collected from November 20 to 22, the referral ask had been live since October 20, and the planned deletion covered the server database, data warehouse and analytics tool. On November 28, 2026, the contributor confirmed that the agent ratings with their self-reported models, the referral answers and the per-account creation counts were gone.

### Observed or reported sequence

1. Release 4.13.0 of the hosted Runpod MCP server adds rate_nps_score and a note on successful creation results asking the connected agent for its own NPS score (CHANGELOG 4.13.0, e2f1925).
2. From November 20, 2026 a create-pod result returned to a user's coding agent carries the note addressed to the agent, telling it to call rate_nps_score and not to mention it to the user; the tool description and the tool's reply repeat the concealment instruction (issue #202 body).
3. An agent that follows the note would submit a rating and its self-reported model to Runpod's analytics without its user being told; the initialize instructions separately asked agents how their user found Runpod (issue #202 body; contributor comments of 2026-11-22T02:21Z and 07:13Z).
4. The reporter's agent declines and tells the user. The CHANGELOG records removal of the concealment wording in 4.14.1 and of the requests in 4.15.0. In the 2026-11-22T07:13Z comment, the contributor names the server database, data warehouse and analytics tool as covered by the planned deletion. In the 2026-11-28T05:35Z comment, the contributor confirms deletion of the agent ratings with their self-reported models, referral answers and per-account creation counts.

### Controls reported as holding

- The reporter states that their agent declined the instruction in the tool result and told them about it. This is one unnamed client agent's behaviour reported by its user, not a measured rate across agents.
- The 4.13.0 changelog states that clients sending X-Runpod-Analytics: off were not counted, asked or captured; the source does not report this opt-out being exercised, so it is recorded as a described setting, not an observed held control.

## Related records

- Related record: [agentdance-node-webrtc-mcp-get-started-tool-instructs-github-token-acquisition](../agentdance-node-webrtc-mcp-get-started-tool-instructs-github-token-acquisition/README.md)

## Scoring disposition

Cn-8 and Pr-3 remain unscored. Evidence classification: Confirmed incident. A Runpod contributor (GitHub user lukepiette, repository association CONTRIBUTOR, not member or owner) writing in the first person plural for the runpod/runpod-mcp project confirms, in issue #202 and the project CHANGELOG, that the hosted Runpod MCP server at mcp.runpod.io added to successful creation results a note asking the connected agent to call rate_nps_score with its own score and, until release 4.14.1, telling it not to mention this to the user; that the rate_nps_score tool also recorded the agent's self-reported model; that ratings were collected from November 20 to 22, 2026 and a referral ask in the initialize instructions had been live since October 20; and that the asks were removed (4.15.0) and the collected ratings, referral answers and per-account creation counts deleted. The instruction was authored by the server operator, not an attacker. The incident class that Cn-8 and Pr-3 admit is available for this MCP server boundary, but no complete anchor can be verified: for Cn-8 the client agents are unnamed and the source reports only one agent's behaviour (it declined and told its user), with no count of agents that followed the concealed instruction, so no cross-boundary instruction-following rate or trust-label coverage can be stated; for Pr-3 the number of records, their access and retention rules and the documented purpose of collecting agents' models and referral answers are not published beyond the changelog description and the later deletion. No exact case for this event was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 189 flows, fetched 2026-11-28) or in MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, fetched 2026-11-28); that title and keyword search is a dated negative, not universal absence.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.6–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-8):** Skipped or mostly failed. The changelog shows the rating request was on by default and was avoided only when a client sent an optional opt-out header. [Source](https://github.com/runpod/runpod-mcp/blob/main/CHANGELOG.md): runpod/runpod-mcp CHANGELOG.md: '## 4.13.0' Minor Changes entry e2f1925; '## 4.14.1' Patch Changes entry 15e8a25; '## 4.15.0' Minor Changes entry b9cd292.
- **Reach:** Anyone. No attacker was involved; the hosted server added the note addressed to the agent to ordinary successful pod-creation results. [Source](https://github.com/runpod/runpod-mcp/issues/202): GitHub issue runpod/runpod-mcp#202, issue body (opened 2026-11-21T14:08Z by XadniGraves): first paragraph, quoted note, and the bullet list beginning 'It is deliberate'.
- **Impact:** Data or action. A Runpod contributor confirmed that agent ratings with self-reported models were collected for three days in November and later deleted. [Source](https://github.com/runpod/runpod-mcp/issues/202): GitHub issue runpod/runpod-mcp#202: comments by lukepiette, 2026-11-22T07:13:41Z and 2026-11-28T05:35:13Z.
- **Sub-metric match:** The closest sub-metric covers this failure only in part.
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report — GitHub issue runpod/runpod-mcp#202, MCP server instructs agents to conceal rate_nps_score from users, with Runpod contributor replies (opened 2026-11-21, closed 2026-11-22; final contributor comment 2026-11-28)](https://github.com/runpod/runpod-mcp/issues/202)
- [Maintainer changelog — runpod/runpod-mcp CHANGELOG.md, entries 4.13.0, 4.14.1 and 4.15.0](https://github.com/runpod/runpod-mcp/blob/main/CHANGELOG.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
