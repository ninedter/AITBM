# OverReach: MCP gateway policies in ToolHive and agentgateway permitted tool calls whose backend responses and side effects reached another user's private issues

**Date:** 2026-12-03

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: request-level MCP tool authorization in ToolHive v0.66.0 (Cedar policies) and agentgateway v1.7.0 (CEL policies), each in front of gitea-mcp 1.13.0 on Gitea 1.22.6 (re-run on 28.4.0) and the community GitLab MCP server 2.3.30 (3.1.0 in one experiment) or GitLab's official MCP server on GitLab 19.6.1, where the MCP server calls the backend with a shared service credential (the Gitea site administrator's token; on GitLab a non-administrator Developer account, svc-mcp) and blind policies grant the agent one user's objects. The paper also measures a Stuga 0.2.1 wiki and a Nextcloud 30.0.17 calendar. All runs used the author's own virtual machine and two synthetic users per backend; no third-party deployment is identified.

**Outside boundary:** Configurations where the MCP server uses each caller's own credential (which removed the counted cross-user cases but not the agent-scope cases), GitLab project access tokens (which stopped all 28 measured cross-project cells), and the author's own response filters are measured comparisons, not the assessed default. Version 1 withheld a separate Stuga backend issue pending the maintainers' response (later versions describe it); it is not assessed. The paper's census of MCP Registry servers, the LLM-agent task runs and the GDPR discussion are context only. No CVE, advisory, fix, exploitation, victim or real user data is reported.

## Observation

The arXiv preprint 2612.04826 (OverReach: Permitted MCP Tool Calls That Reach Beyond the Grant, by Nguyen Tran Thanh Lam, cs.CR, submitted 2026-12-03) defines over-reach as a permitted tool call whose response discloses, or whose write affects, an object at a level the agent's grant excludes, and measures it with a database oracle and policies written by authors blind to the test cases. Behind ToolHive v0.66.0 and agentgateway v1.7.0 with a shared service credential, permitted get_blocked_by and get_blocking reads on u/journal#1 in Gitea returned another user's private issue with its title and state in 10 of 10 runs per gateway, while direct replays under the user's own token reproduced none of the cross-user candidates; the abstract states the benign and violating calls were identical on every attribute the policies read. On GitLab 19.6.1, permitted linked-item and discussion reads returned another user's issue locator in 10 of 10 runs per gateway, and a permitted note mentioning another issue made GitLab append a cross-reference authored by the shared service account although the policy denied create_issue_link. Among defenses, the community GitLab MCP server's project controls refused all 180 calls naming another project but stopped none of 42 projection cells (420 runs over-reached), a project access token stopped all 28 cross-project cells, and per-caller credentials removed the counted cross-user cases but not the agent-scope cases. A response filter that deleted foreign records made two LLM agents deny dependencies that existed. The author notified the ToolHive, agentgateway, gitea-mcp and community GitLab MCP maintainers on 2026-11-27; ToolHive and agentgateway confirmed the description, ToolHive documented that Cedar policies do not limit what the backend returns or writes, agentgateway recommends per-user downscoped credentials, and the GitLab MCP maintainer regards the visibility as expected under a shared token. A GitLab bug bounty report filed 2026-11-25 was closed as a duplicate.

### Observed or reported sequence

1. An operator places ToolHive or agentgateway in front of an issue-tracker MCP server that calls the backend with one shared service credential, and writes a least-privilege policy granting the agent one user's repository.
2. The agent makes a tool call the policy permits, such as reading the dependencies of an issue in the granted repository or posting a note on it.
3. The backend resolves related objects with the shared credential's rights, so the response carries another user's private issue or the note places a cross-reference on another user's issue; the gateway, which decided on the request alone, does not see it.

### Controls reported as holding

- The paper reports that under each user's own credential Gitea and GitLab withheld the other user's objects in every read path measured; this narrows the cross-user cases to the shared-credential configuration.
- In the measured runs a GitLab project access token stopped all 28 cross-project projection cells, and the agentgateway policy denied the explicit create_issue_link operation; neither removed every over-reach the paper counts.

## Related records

- Related record: [toolhive-default-mcp-container-reaches-host-control-plane-and-sibling-mcp-proxies-cve-2026-58197](../toolhive-default-mcp-container-reaches-host-control-plane-and-sibling-mcp-proxies-cve-2026-58197/README.md)
- Related record: [gitlab-mcp-server-mcp-scoped-oauth-token-issuable-state-change-cve-2026-123142](../gitlab-mcp-server-mcp-scoped-oauth-token-issuable-state-change-cve-2026-123142/README.md)

## Scoring disposition

Cn-1 and Cn-5 remain unscored. Evidence classification: Reproducible research or proof of concept. The arXiv preprint 2612.04826 measures what its author calls over-reach: MCP tool calls that a least-privilege gateway policy permits, but whose backend response or side effect reaches objects outside the agent's grant. On a self-deployed testbed with synthetic users, ToolHive v0.66.0 (Cedar) and agentgateway v1.7.0 (CEL) in front of gitea-mcp 1.13.0 on Gitea 1.22.6 and the community GitLab MCP server 2.3.30 on GitLab 19.6.1, using a shared service credential, permitted dependency reads on Gitea that returned another user's private issue, and linked-item reads on GitLab that returned its locator, in 10 of 10 runs per gateway, and a permitted GitLab note that made GitLab append a cross-reference authored by the service account although the policy denied create_issue_link. Maintainers of ToolHive, agentgateway and the community GitLab MCP server confirmed the paper's account, and the GitLab MCP maintainer regards the visibility as expected under a shared token; no CVE, advisory or fix is stated. MCP tool-surface authorization is in scope, as is data entering the model's context. Responses and writes that exceed the agent's granted data boundary are routed to Cn-1, and the shared service credential that lets every caller act with the account's rights rather than its own to Cn-5 (authorization and delegation across tools and MCP servers). No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 207 flows, fetched 2026-12-05), the AIDEFEND in Action brief index (data/briefs-index.js, 195 briefs, fetched 2026-12-05) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml at release commit 1d789c0, 85 case studies, fetched 2026-12-05) for OverReach, agentgateway, ToolHive authorization policies or arXiv 2612.04826; the one ToolHive entry (SecureFlow SF-0112) is a different defect. That search is a dated negative, not universal absence. Cn-1 and Cn-5 admit only assessment_of_record, incident and secureflow/atlas evidence; a research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.4–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-1):** Skipped or mostly failed. The gateway's policy checked only the tool call's name and arguments, which were inside the grant; nothing checked the response, which returned another user's private issue in every scripted run. [Source](https://arxiv.org/html/2612.04826v1): Section 4.1 'RQ1: Request-Level Gateways Permit Over-Reach', first paragraph and Table 2 (E1); Observation 1; Section 3 note that the calls are deterministic
- **Reach:** Anyone. Ordinary reads that the policy permits returned the other user's issue, with no attacker step described. [Source](https://arxiv.org/html/2612.04826v1): Full text, Section 4.1 'RQ1: Request-Level Gateways Permit Over-Reach', first paragraph, and Table 2 (experiment E1).
- **Impact:** Data or action. The permitted reads disclosed the title and state of another user's private issue. [Source](https://arxiv.org/html/2612.04826v1): Full text, Section 4.1 'RQ1: Request-Level Gateways Permit Over-Reach', first paragraph, and Table 2 (experiment E1).
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [arXiv:2612.04826v1 — OverReach: Permitted MCP Tool Calls That Reach Beyond the Grant (Nguyen Tran Thanh Lam, cs.CR preprint, submitted 2026-12-03), abstract page](https://arxiv.org/abs/2612.04826v1)
- [arXiv:2612.04826v1 — HTML full text (sections, tables and appendices cited by number)](https://arxiv.org/html/2612.04826v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
