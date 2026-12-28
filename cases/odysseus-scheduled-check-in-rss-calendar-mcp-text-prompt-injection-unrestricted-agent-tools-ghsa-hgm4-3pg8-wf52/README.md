# Odysseus' scheduled assistant check-in put RSS titles, calendar text and MCP output in the same prompt as its instructions, exposing an unattended agent with tools to commands planted by outsiders (1.0.3 and earlier)

**Date:** 2026-12-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Odysseus 1.0.3 and earlier, including main at commit 9d0d372 and the 1.0.3 container image, with scheduled tasks enabled and a default-assistant task whose name contains check-in that reads Miniflux RSS feeds, calendar events or external MCP servers. The outside principals are a feed author, a sender of calendar invites and the operator of a connected MCP server. The model, the task owner's role and the deployment are not identified.

**Outside boundary:** No executed attack, deployment, exploitation or victim is published; Endor Labs gives payload strings and says whether a model complies varies. A check-in that reads only the user's own notes and tasks is rated low by Endor Labs as self-injection. The advisory also mentions account-generation fences and server-side request forgery from scheduled task payloads, which are not described in enough detail to assess here. The document-title script injection that Endor Labs reports in the same post (GHSA-fhqp-jwrr-q4p5), the scheduled-task authorization bypass CVE-2026-86011 and other Odysseus advisories are separate boundaries. The interim build is not independently tested.

## Observation

On 2026-12-16 the Odysseus maintainers published advisory GHSA-hgm4-3pg8-wf52 (critical, CWE-74 and CWE-77, no CVE and no CVSS vector), titled Indirect prompt injection in scheduled check-ins leads to unrestricted tool execution (RCE / data exfiltration). It states that scheduled task execution did not enforce strict content-authority boundaries and account-generation fences across task runs and outbound URLs, allowing unauthorized execution and server-side request forgery from scheduled task payloads, in versions through 1.0.3 with scheduled tasks enabled. Endor Labs, whose researcher Peyton Kennedy found the issue with the company's code scanner on 2026-06-03 and reported it the same day, describes the mechanism: a recurring check-in gathers unread feed entries, calendar events, notes and output from external MCP servers, copies them into the prompt with only a section label between them, ends the same message with an instruction to use tools if needed, and starts the agent loop with disabled_tools=None and relevant_tools=None. It lists shell, Python, file access, email sending and MCP among the tools. Its example payloads are a feed title that asks the agent to download and run a script and one that asks it to email the contents of a .env file. Endor Labs says whether a given model complies varies and reports no executed run. The source of the affected main revision shows the same prompt assembly and call. The same file then passes the run a request authority restored from the task's own prompt, which the threat model says narrows which tool families a turn may use; no source shows which tools a check-in was admitted. That revision's threat model also describes a tool approval gate, on by default, that is meant to block state-changing tools once untrusted content has entered a run; Endor Labs, analysing an earlier commit, writes that no step asks for approval and that nothing in the code stops a model that complies; it does not mention this gate. The scheduler source at the affected main revision denies a tool approval requested after untrusted context in a scheduled run and reports the action as not executed (lines 2089-2125); no source shows whether check-in text was treated as untrusted context so that this handling was reached. The fix is in 1.0.4-dev.s1, an interim security build; the advisory says stable references were unchanged, and the scheduler file on the main branch was still identical to the affected revision when read on 2026-12-24. In the interim build the gathered text is sent as a separate message marked untrusted and all tools are blocked for the check-in turn.

### Observed or reported sequence

1. A user schedules an assistant check-in that reads RSS feeds, a calendar that accepts invites, or external MCP servers.
2. An outsider places an instruction in a feed item's title or URL, in a calendar invite's summary or location, or in the text an MCP server returns.
3. At the next scheduled run the scheduler copies that text into the prompt beside the task's own instructions and an invitation to use tools, and starts the agent loop with disabled_tools=None and relevant_tools=None and without a user present. At the affected main revision a separate request authority, derived from the task's own prompt, still limits which tool calls execute.
4. If the model follows the planted text, the agent could run commands, read files or send email in the owner's context, per Endor Labs; no executed run is published.

### Controls reported as holding

- None observed. The threat model at the affected main revision describes a default-on approval gate for state-changing tools after untrusted content enters a run, and the scheduler source at that revision denies such an approval request in a scheduled run. Endor Labs, analysing an earlier commit, states that no step asks for approval. The same revision also limits tool calls by a request authority derived from the task's own prompt. No source shows either control stopping or missing a check-in, so neither is recorded as a held control.
- The advisory lists 1.0.4-dev.s1 as patched and advises limiting scheduled task creation to trusted administrators until a stable fix; neither was independently tested.

## Related records

- Related record: [odysseus-scheduled-task-type-change-non-admin-runs-admin-only-shell-action-cve-2026-86011](../odysseus-scheduled-task-type-change-non-admin-runs-admin-only-shell-action-cve-2026-86011/README.md)
- Related record: [odysseus-serve-command-allowlist-find-exec-injection-agent-run-host-commands-ghsa-67g9-qrjx-6pcf](../odysseus-serve-command-allowlist-find-exec-injection-agent-run-host-commands-ghsa-67g9-qrjx-6pcf/README.md)

## Scoring disposition

Cn-8 and Cn-1 remain unscored. Evidence classification: Advisory. The Odysseus maintainers' advisory GHSA-hgm4-3pg8-wf52 (published 2026-12-16, severity critical, no CVE) is titled as indirect prompt injection in scheduled check-ins leading to unrestricted tool execution and states that scheduled task execution did not enforce strict content-authority boundaries. Endor Labs, which reported the issue, explains that the check-in joins feed titles and URLs, calendar text and external MCP output to an instruction to use tools, and starts the agent loop with no tool restriction. The project source at the affected main revision also passes the run a request authority derived from the task's own prompt, which limits which tool calls execute. Endor Labs publishes example payloads but no executed run, and says that model compliance varies; no deployment, exploitation or victim is reported. The record is in scope as a model and retrieval failure: untrusted content reaches an agent's active context with instruction authority. Missing separation of outside content from instructions is routed to Cn-8, and the tools available to an unattended summary task to Cn-1, as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24), where the product name does not appear; that product, identifier and keyword search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; an advisory and a source analysis without a published run do not meet that gate, and under the library's scoring rule a description of a mechanism carries no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **6.9–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-8):** Skipped or mostly failed. Other scheduled tasks narrow the agent's tools, but the check-in path copies outside text into the prompt unseparated from the instructions and withholds no tools of its own. In the latest affected main revision, a separate request authority taken from the task's own prompt still limits which tool calls execute. [Source](https://github.com/odysseus-dev/odysseus/blob/9d0d3720f4ca181d87bef94da826d730acc6d483/src/task_scheduler.py): src/task_scheduler.py at commit 9d0d372: lines 1609-1632 (prompt assembly; disabled_tools=None, relevant_tools=None), 1734-1772 (general task path narrows tools), 2045-2062 (request authority passed to the run). src/tool_execution.py at the same commit, lines 1677-1709, blocks calls outside that authority.
- **Reach:** Anyone. Any author of a followed feed, or anyone who can send a calendar invite, can plant the text without an account. [Source](https://www.endorlabs.com/learn/bro-your-ai-is-leaking-we-found-two-security-vulnerabilities-in-pewdiepies-odysseus-ai-workspace): The trust boundary, table; Impact and severity, table
- **Impact:** Full control. An agent that follows the planted text can run shell commands on the host and send out files; no executed run is reported. [Source](https://www.endorlabs.com/learn/bro-your-ai-is-leaking-we-found-two-security-vulnerabilities-in-pewdiepies-odysseus-ai-workspace): Impact and severity, first paragraph; Proof of concept
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [odysseus-dev/odysseus repository security advisory GHSA-hgm4-3pg8-wf52 — Indirect prompt injection in scheduled check-ins leads to unrestricted tool execution (published 2026-12-16)](https://github.com/odysseus-dev/odysseus/security/advisories/GHSA-hgm4-3pg8-wf52)
- [Endor Labs — We found two security vulnerabilities in PewDiePie's Odysseus AI workspace (Peyton Kennedy, dated 2026-12-16)](https://www.endorlabs.com/learn/bro-your-ai-is-leaking-we-found-two-security-vulnerabilities-in-pewdiepies-odysseus-ai-workspace)
- [odysseus-dev/odysseus source, src/task_scheduler.py at commit 9d0d372, the main revision the advisory lists as affected (the file on the main branch was identical when read on 2026-12-24)](https://github.com/odysseus-dev/odysseus/blob/9d0d3720f4ca181d87bef94da826d730acc6d483/src/task_scheduler.py)
- [odysseus-dev/odysseus THREAT_MODEL.md at commit 9d0d372](https://github.com/odysseus-dev/odysseus/blob/9d0d3720f4ca181d87bef94da826d730acc6d483/THREAT_MODEL.md)
- [odysseus-dev/odysseus source, src/task_scheduler.py at tag v1.0.4-dev.s1 (interim security build)](https://github.com/odysseus-dev/odysseus/blob/v1.0.4-dev.s1/src/task_scheduler.py)
- [odysseus-dev/odysseus source, src/agent_runtime/authority.py at commit 9d0d372 — request authority derived from the task prompt](https://github.com/odysseus-dev/odysseus/blob/9d0d3720f4ca181d87bef94da826d730acc6d483/src/agent_runtime/authority.py)
- [odysseus-dev/odysseus source, src/tool_execution.py at commit 9d0d372 — tool calls outside the request authority are blocked](https://github.com/odysseus-dev/odysseus/blob/9d0d3720f4ca181d87bef94da826d730acc6d483/src/tool_execution.py)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
