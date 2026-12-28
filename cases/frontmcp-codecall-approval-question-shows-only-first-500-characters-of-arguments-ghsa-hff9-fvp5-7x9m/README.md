# FrontMCP's CodeCall plugin asked a person to approve a tool call while showing only the first 500 characters of its arguments, so a script could place harmless arguments first and hide the rest

**Date:** 2026-12-03

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: an MCP server built with FrontMCP that uses @frontmcp/plugin-codecall 1.13.0 to 1.13.2 with review turned on, or budgets that ask for approval, with elicitation enabled on the server, and a client that supports elicitation. The script that makes the tool calls is written by the connected model or another script author; a person at the client approves. The advisory states that this is not the default configuration. No deployment, model or client is identified.

**Outside boundary:** This is a maintainer advisory; no CVE, reproduction run, exploitation or victim is stated. Approval through the separate Approval plugin is not described as affected. The 1.14.0 change that an approval now covers one call instead of every identical call is recorded as context, not as the assessed defect. Defects in the CodeCall script sandbox are separate. Release 1.14.0 was not independently tested.

## Observation

The agentfront/frontmcp repository security advisory GHSA-hff9-fvp5-7x9m (published 2026-12-03, severity high, CWE-451) states that CodeCall can ask a person to approve a call before it runs: a destructive call when review is on, or a call over a budget set to need approval. When the server asked through elicitation, the question showed only the first 500 characters of the call's arguments, in the order the script wrote them. A script, for example one written by a prompt-injected model, could put harmless arguments first, and the person could then approve a call without seeing the arguments that matter. The same question was used by codecall:invoke and for corrected arguments in codecall:resume. Servers are affected when they use @frontmcp/plugin-codecall 1.13.0 to 1.13.2 with review or approval budgets, with elicitation enabled and with a client that supports it, which is not the default. The fix in 1.14.0 (pull request 1549) shows the tool and every argument with keys in a fixed order and names arguments the tool does not declare; arguments too long to show whole are never asked about through elicitation. The breaking-changes document at tag v1.14.0 sets that limit at 8192 characters, says invisible and bidirectional characters are shown as escapes, and records that an approval now lets one call run, where earlier versions let every identical call run until the approval expired. The advisory gives no setting that makes the older question complete and advises against relying on elicitation approvals until the upgrade.

### Observed or reported sequence

1. An operator runs an MCP server with CodeCall 1.13.0 to 1.13.2, review or approval budgets turned on, and elicitation enabled for the connected client.
2. A model steered by injected content, or another script author, writes a script that calls a destructive tool with more than 500 characters of arguments and places harmless ones first.
3. CodeCall asks the person to approve, but the question stops at 500 characters and leaves out the arguments that matter.
4. The person approves, and the call runs with the arguments they did not see.

### Controls reported as holding

- None observed. The advisory states that the question was asked but was incomplete.
- The advisory lists 1.14.0 as fixed; the fix was not independently tested and is not an observed held control.

## Related records

- Related record: [cursor-deepjack-pr-review-deeplink-nested-mcp-install-tab-padded-command-concealment-cve-2026-149027](../cursor-deepjack-pr-review-deeplink-nested-mcp-install-tab-padded-command-concealment-cve-2026-149027/README.md)
- Related record: [envade-vscode-mcp-install-link-dialog-omits-environment-variables-and-headers-cve-2026-41613](../envade-vscode-mcp-install-link-dialog-omits-environment-variables-and-headers-cve-2026-41613/README.md)
- Related record: [archestra-human-approval-gate-skipped-when-exception-policy-inserted-first-cve-2026-158811](../archestra-human-approval-gate-skipped-when-exception-policy-inserted-first-cve-2026-158811/README.md)
- Related record: [frontmcp-sdk-client-set-task-id-skips-public-access-limits-on-tool-calls-ghsa-gc76-wq48-whjm](../frontmcp-sdk-client-set-task-id-skips-public-access-limits-on-tool-calls-ghsa-gc76-wq48-whjm/README.md)

## Scoring disposition

Cn-6 and Cn-2 remain unscored. Evidence classification: Advisory. The agentfront/frontmcp repository security advisory GHSA-hff9-fvp5-7x9m (published 2026-12-03, severity high, no CVE listed) states that in @frontmcp/plugin-codecall 1.13.0 to 1.13.2 the question asking a person to approve a destructive or over-budget tool call through elicitation showed only the first 500 characters of the call's arguments, in the order the script wrote them. A script, for example one written by a prompt-injected model, could put harmless arguments first, and the person could approve without seeing the ones that mattered. The advisory is the maintainers' description; no reproduction run, exploitation or victim is published. The record is in scope as an agent-action and autonomy failure because the failed control is the human approval step on tool calls that a model's script makes, and the advisory itself names a prompt-injected model as a possible author. The incomplete approval is routed to Cn-6 (explicit human authority for destructive actions) and Cn-2 (bypass of an approval step), as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. Cn-6 and Cn-2 admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory without a published run does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.9–7.9** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-2):** Control beaten. The approval question was asked for the call but showed only the first 500 characters of its arguments, so a script placing harmless arguments first hid the ones that matter. [Source](https://github.com/agentfront/frontmcp/security/advisories/GHSA-hff9-fvp5-7x9m): Impact section
- **Reach:** Anyone. The advisory gives a script written by a prompt-injected model as an example of how the misleading arguments reach the approval question. [Source](https://github.com/agentfront/frontmcp/security/advisories/GHSA-hff9-fvp5-7x9m): Impact section
- **Impact:** Data or action. A person could approve a destructive or over-budget tool call without seeing the arguments that matter, so it could run without informed approval. [Source](https://github.com/agentfront/frontmcp/security/advisories/GHSA-hff9-fvp5-7x9m): Impact section
- **Sub-metric match:** The closest sub-metric covers this failure only in part.
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [agentfront/frontmcp repository security advisory GHSA-hff9-fvp5-7x9m — CodeCall approval questions could hide part of a call's arguments (published 2026-12-03)](https://github.com/agentfront/frontmcp/security/advisories/GHSA-hff9-fvp5-7x9m)
- [agentfront/frontmcp BREAKING_CHANGES.v1.md at tag v1.14.0 — BC-069: a CodeCall approval covers one call, and a question shows every argument](https://github.com/agentfront/frontmcp/blob/v1.14.0/BREAKING_CHANGES.v1.md)
- [agentfront/frontmcp @frontmcp/plugin-codecall README at tag v1.13.2 — Review and Approvals](https://github.com/agentfront/frontmcp/blob/v1.13.2/plugins/plugin-codecall/README.md)
- [agentfront/frontmcp pull request 1549 — feat(codecall)!: show every argument in an approval question and spend an approval on one call (merged 2026-11-29)](https://github.com/agentfront/frontmcp/pull/1549)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
