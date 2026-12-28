# MisakaNet's anonymous MCP intake tool scanned five fields of a submission for prompt injection but also put four unscanned fields into the published issue, so injected text could reach the issue queue read by maintainers and their agents without a warning (GHSA-vv5f-w7wv-p4qh)

**Date:** 2026-12-22

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: MisakaNet, a shared failure memory for AI agents, before commit 99a127de2 (2026-12-22), with its hosted intake worker (workers/register-proxy-sw.js) or its self-hosted server (scripts/mcp_http_server.py) accepting misakanet_submit_intake calls from an anonymous caller. The advisory's version field reads only '1' and lists no patched version. No model or triage agent is identified.

**Outside boundary:** The scan flags a submission and does not reject it, before and after the fix, so the defect is a missing warning, not an admission block. Whether any agent would follow injected text was not tested. The same gap in misakanet_write_lesson, which the maintainers closed in the same fix, is not assessed separately. The fix was not tested here.

## Observation

The Ikalus1988/MisakaNet repository advisory GHSA-vv5f-w7wv-p4qh (published 2026-12-22, severity high) covers the project's anonymous intake tool, misakanet_submit_intake. The hosted worker ran its injection check on the fields problem, error, what_tried, verification and fix, but built the published issue from four more caller-supplied fields that it did not check. Two of them were placed above the problem section, and a backtick in the lesson identifier ended the inline code formatting so the rest became ordinary Markdown. The self-hosted server had no injection scanner at all. The reporter's script imported the self-hosted server, replaced the command that files issues with a stub, and submitted a harmless control and an attack version: the injected structure reached the issue text unchanged, while the control contained none of it. The advisory describes the result as social engineering of the maintainer and prompt injection into any agent that triages the queue, and notes that the same text is the input to its intake-batch-convert.yml workflow. The maintainers fixed and deployed the change on the same day: the scan now reads the whole issue text as published, inline metadata is flattened to one line with backticks removed, and the self-hosted server applies the same rules. A flagged submission is still filed, with a label and a warning banner.

### Observed or reported sequence

1. An anonymous caller invokes misakanet_submit_intake and places instruction-shaped text in a metadata field that the scan does not read, such as source or matched_lesson_id.
2. The hosted worker checks only the fields problem, error, what_tried, verification and fix, and the self-hosted server checks none. Both write caller-supplied metadata into the issue text, so the injected structure is published without the review label or warning banner.
3. A maintainer or a maintainer's agent reads the issue during triage; the advisory describes this step as the impact and does not demonstrate it.

### Controls reported as holding

- None observed for the four fields. The scan was applied to the other five fields in the hosted worker, and it only labels a submission.
- The scan of the full published text added on 2026-12-22 is the maintainers' fix; they report passing tests, and it was not independently tested.

## Related records

- Related record: [cline-issue-triage-prompt-injection-cache-poisoning](../cline-issue-triage-prompt-injection-cache-poisoning/README.md)
- Related record: [gemini-cli-run-gemini-cli-issue-triage-workflows-crafted-issue-command-execution-cve-2026-85259](../gemini-cli-run-gemini-cli-issue-triage-workflows-crafted-issue-command-execution-cve-2026-85259/README.md)
- Related record: [poisonedchar-charset-induced-smuggling-agent-skill-scanners-guardrails-arxiv-2612-10582](../poisonedchar-charset-induced-smuggling-agent-skill-scanners-guardrails-arxiv-2612-10582/README.md)

## Scoring disposition

Cn-8 remains unscored. Evidence classification: Advisory. The Ikalus1988/MisakaNet repository advisory GHSA-vv5f-w7wv-p4qh (published 2026-12-22, severity high, no CVE listed) states that misakanet_submit_intake, an MCP tool that anyone can call without an account, files a GitHub issue that maintainers and maintainer agents read, and that its injection scan covered five fields while four other caller-supplied fields (source, contributor, trigger and matched_lesson_id) were written into the same issue unscanned. In the reporter's script, injected headings, a mention, a link, an HTML comment and a code fence passed unchanged into the issue text built by the project's self-hosted server, and a static check confirmed the same four unscanned fields in the hosted worker. No agent was run and no real issue was filed. The case is in scope because untrusted text reaches an agent's context through an MCP tool, and because the MCP server admits an anonymous caller's submission into the queue that agents read. The missing trust labelling is routed to Cn-8, as a candidate only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms MisakaNet and GHSA-vv5f-w7wv-p4qh; that search is a dated negative, not universal absence. Cn-8 admits only assessment_of_record, incident and secureflow/atlas evidence; an advisory with a reporter's local proof of concept, in which no agent read the text, does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **1.6–4.6** (Low to Low-Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 2.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-8):** Skipped or mostly failed. The advisory says the self-hosted server had no injection scanner and placed caller-supplied metadata raw into the issue, while the hosted service scanned only five other fields of the same submission. [Source](https://github.com/Ikalus1988/MisakaNet/security/advisories/GHSA-vv5f-w7wv-p4qh): Summary, paragraph beginning 'The self-hosted scripts/mcp_http_server.py is worse'; Resolution item 3
- **Reach:** Anyone. The advisory says the intake tool is anonymous: it is a public tool that accepts the four fields from any caller without a token or account. [Source](https://github.com/Ikalus1988/MisakaNet/security/advisories/GHSA-vv5f-w7wv-p4qh): Details section ('The tool is anonymous ... authed = true without a token'); Impact ('An unauthenticated caller')
- **Impact:** Minor. In the reporter's local run, injected headings, a mention, a link, a hidden comment and a command block reached the prepared issue text unchanged; nothing was published, and no maintainer or agent is shown acting on it. [Source](https://github.com/Ikalus1988/MisakaNet/security/advisories/GHSA-vv5f-w7wv-p4qh): Proof of concept, 'PASS: injected headings, @mention, link, HTML comment and code fence reached the --body argument ... unchanged'; Impact section
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Ikalus1988/MisakaNet repository security advisory GHSA-vv5f-w7wv-p4qh — Anonymous intake bypasses the L4 prompt-injection scanner through unscanned metadata fields (published 2026-12-22)](https://github.com/Ikalus1988/MisakaNet/security/advisories/GHSA-vv5f-w7wv-p4qh)
- [MisakaNet commit 99a127de2 — scan the issue body that is published, not a list of fields (2026-12-22)](https://github.com/Ikalus1988/MisakaNet/commit/99a127de278430f0f92dd1002a978547818a7c2e)
- [MisakaNet source before the fix, commit fd07f1e2 — workers/register-proxy-sw.js, intake body assembly and injection scan](https://github.com/Ikalus1988/MisakaNet/blob/fd07f1e254a082533dd3c31b92eff549213b054d/workers/register-proxy-sw.js)
- [MisakaNet content injection defense document at commit 99a127de2 — threat model, layers and known limits](https://github.com/Ikalus1988/MisakaNet/blob/99a127de278430f0f92dd1002a978547818a7c2e/docs/agents/content-injection-defense.md)
- [MisakaNet README at commit 99a127de2 — product description](https://github.com/Ikalus1988/MisakaNet/blob/99a127de278430f0f92dd1002a978547818a7c2e/README.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
