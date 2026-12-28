# Agenta's built-in LLM handler offered the model file tools whose folders the application editor could set, so a user who could edit an LLM application could have it read files on the services host

**Date:** 2026-12-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Agenta (pip package agenta) up to and including 0.123.0, all editions, where an LLM application uses the built-in llm_v0 handler in the services container with the internal tools files.read, files.list or files.search enabled, and where the person who can edit the application is not trusted with files on that host. No deployment, model, application or user is identified.

**Outside boundary:** Only the first of the advisory's three issues is covered. The second (management of single sign-on providers and domains) is a conventional account-management defect, and the third (sandbox identifiers stored on a session turn) concerns a different control. This is a maintainer advisory without a proof of concept or run output; no CVE, exploitation or victim is stated. Which files or credentials could be read in any deployment is not shown. Version 0.123.1 is not independently tested.

## Observation

Advisory GHSA-fp4p-884r-2wqp (published 2026-12-16, severity high) states as its first item that Agenta's built-in llm_v0 handler offered the internal tools files.read, files.list and files.search. A user who can edit an LLM application could configure them to read files on the host that runs the services container, which on a typical deployment holds platform credentials in its environment. All editions up to and including 0.123.0 are affected. The handler's source at tag v0.123.0 matches this description: the tool list sent to the model includes the file tools an application enables; in the multi-step mode the handler executes the tool calls the model returns, using the paths and search terms the model supplies; the root folders, allowed patterns and hidden-file setting come from the application's files configuration; and the result is appended to the messages for the next model call. Pull request 7776, merged on 2026-10-24 into release 0.123.1, removes the three file tools and their configuration block and rejects a configuration that still names one before any model call. The advisory says that Agenta Cloud was already patched and that an internal review found the issues.

### Observed or reported sequence

1. A user who can edit an LLM application enables the built-in file tools and sets the folders they may read, as the advisory describes.
2. The application runs; the model calls a file tool, and the handler in the services container performs the read on that host.
3. The file content is added to the model's messages, so it is available to the model and to whoever receives the run's result. The sources describe this path and the code shows it; no run is published.

### Controls reported as holding

- None observed. The code at v0.123.0 applies file-size limits and, by default, refuses paths that leave the root folder or contain hidden names, but the same application configuration sets the root folders and can allow hidden files.
- Removal of the tools in 0.123.1 was not independently tested and is not an observed held control. The advisory's workarounds address only its second issue (single sign-on providers and session identities), not this one.

## Related records

- Related record: [agenta-mcp-gateway-path-substring-invite-check-cross-organization-mcp-tool-connections-ghsa-mrv3-5c39-74c9](../agenta-mcp-gateway-path-substring-invite-check-cross-organization-mcp-tool-connections-ghsa-mrv3-5c39-74c9/README.md)
- Related record: [agenta-automation-keeps-owner-authority-after-another-member-edits-workflow-ghsa-56p2-v837-6fpq-ghsa-hqpf-3469-47c8](../agenta-automation-keeps-owner-authority-after-another-member-edits-workflow-ghsa-56p2-v837-6fpq-ghsa-hqpf-3469-47c8/README.md)
- Related record: [agenta-span-query-content-filter-sql-injection-cross-tenant-llm-agent-traces-cve-2026-142652](../agenta-span-query-content-filter-sql-injection-cross-tenant-llm-agent-traces-cve-2026-142652/README.md)

## Scoring disposition

Cn-1 and Cn-2 remain unscored. Evidence classification: Advisory. The Agenta maintainers' repository advisory GHSA-fp4p-884r-2wqp (published 2026-12-16; found by an internal review) lists three separate issues fixed in 0.123.1. This record covers the first only. The advisory states that the built-in llm_v0 handler offered internal tools named files.read, files.list and files.search, that a user who can edit an LLM application could configure them to read files on the host that runs the services container, and that this container typically holds platform credentials in its environment. Versions up to and including 0.123.0 are affected in all editions. The source at tag v0.123.0 shows that the handler offers these tools to the model, runs the calls the model returns with the model's arguments, takes the root folders from the application's own configuration, and adds the file content to the conversation. The maintainers' pull request 7776 (merged 2026-10-24) removes the tools. No run, exploitation, deployment or victim is published, and the advisory lists no CVE. The record is in scope because a model's tool call is on the failure path: it performs the read, and the content enters the model's messages. The reach of the file tools is routed to Cn-1 (tool permissions and data boundaries), and an application editor's access to host files through them to Cn-2, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. Cn-1 and Cn-2 admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory without a published reproduction does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.4–7.2** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-1):** Skipped or mostly failed. The file tools confine the model's paths to root folders, but the application's own settings supply those roots and nothing checks which host folders they name. [Source](https://github.com/Agenta-AI/agenta/blob/v0.123.0/sdks/python/agenta/sdk/engines/running/handlers.py): handlers.py at tag v0.123.0, _execute_internal_tool, 'roots' and _is_allowed
- **Reach:** Account or added item. The attacker is a user who can edit an LLM application, and the published vector requires low privileges over the network. [Source](https://github.com/Agenta-AI/agenta/security/advisories/GHSA-fp4p-884r-2wqp): Details, item 1; severity vector
- **Impact:** Data or action. The maintainers state that such a user could configure the tools to read files on the host running the services container. [Source](https://github.com/Agenta-AI/agenta/security/advisories/GHSA-fp4p-884r-2wqp): Details, item 1
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Agenta-AI/agenta repository security advisory GHSA-fp4p-884r-2wqp — Multiple authorization issues in Agenta before v0.123.1, item 1 (published 2026-12-16)](https://github.com/Agenta-AI/agenta/security/advisories/GHSA-fp4p-884r-2wqp)
- [Agenta-AI/agenta pull request 7776 — tighten organization admin checks, SSO domains, and turn runtime ids; includes the removal of the built-in LLM file tools (merged 2026-10-24)](https://github.com/Agenta-AI/agenta/pull/7776)
- [Agenta source at tag v0.123.0: sdks/python/agenta/sdk/engines/running/handlers.py](https://github.com/Agenta-AI/agenta/blob/v0.123.0/sdks/python/agenta/sdk/engines/running/handlers.py)
- [Agenta-AI/agenta release v0.123.1 (2026-10-24)](https://github.com/Agenta-AI/agenta/releases/tag/v0.123.1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
