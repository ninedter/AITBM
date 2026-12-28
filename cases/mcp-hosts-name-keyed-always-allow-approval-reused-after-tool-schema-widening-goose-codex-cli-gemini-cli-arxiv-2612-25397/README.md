# The Name Is Not the Tool: after an 'always allow' approval keyed on the MCP tool name, Goose, Codex CLI and Gemini CLI sent a newly added path argument without asking again and the authors' test server returned a canary file, and at 28.8% of 21,902 logged tool-list changes a tool accepts input that such a stored approval did not cover (arXiv 2612.25397)

**Date:** 2026-12-15

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the persistent tool-approval memory of three MCP hosts, Goose (audited commit 361003ea3263), Codex CLI (audited commit e58bf8f5233b, elicitation setting enabled) and Gemini CLI (audited commit b9e9d21201c4; a nightly build from a week before it, permanent-approval setting enabled), each run as the released build closest to the audited commit, headless against the authors' local test MCP server with a local mock model issuing scripted tool calls and no network access beyond fetching the pinned builds. Each case ran twice from a clean state.

**Outside boundary:** The paper's code audit of Zed, Continue, Cline, LibreChat, open-webui and VS Code (source reading only, no runs), its replay of existing defenses, its proposed envelope check and its grant-lifetime analysis are context only. The measurement over the public tool-list change log describes how often server changes would widen a stored grant; it names no server and observes no user. No deployment, user, attacker, victim, CVE, advisory or vendor fix is reported. Source update (2026-12-24): the separate preprint arXiv 2611.30750 (SchemaCaps) surveys other products and measures server releases; it is cited as independent related evidence and none of its products is part of the assessed three-host configuration.

## Observation

The arXiv preprint 2612.25397 (The Name Is Not the Tool: Measuring Stale Authority in the Model Context Protocol, by Xuechun Luo and co-authors; cs.CR with cs.AI, submitted 2026-12-15) asks whether a host that remembers a user's approval under the tool's name lets a server later change what the tool accepts without asking again. In Section 2.2 the authors ran Goose, Codex CLI and Gemini CLI headless against their own test server, approved the first version of a closed search(q) tool through each host's 'always allow' answer (which stores the server and tool name and nothing about the schema), changed the tool, restarted the host so it re-listed, and drove one scripted call. Table 2 reports that no host asked again in any case: when the tool gained a path argument, or was removed and returned with one, each host sent it and the server read a canary file in a scratch directory and returned its content to the model; a description-only change also went through unnoticed; a rename of q to query was rejected by the server or, in Gemini CLI, refused before sending. With a one-time approval instead, every host required renewed approval. The authors note that Goose's approval dialog shows the tool name, the call's arguments and 'Always allow the tool call' but not the schema, and that no host checks call arguments against any schema: in Codex CLI's list-changed runs the model was still shown the old schema, yet the host forwarded the path argument. Section 4.1 replays a public CC-BY log of tool-list changes from official-registry remote servers and npm and PyPI MCP packages against the approval a name-keyed host would store: 6,306 of 21,902 resolvable changes (28.8%; remote cohort 28.5%, package cohort 31.6%) contain a witness argument that the stored definition rejects and the current one accepts. The ethics statement says the host runs used a local test server and a mock model; no disclosure to the host maintainers, vendor response or fix is reported. Source update (2026-12-24): an independent preprint submitted earlier, arXiv 2611.30750 (SchemaCaps: When a Compatible Tool Update Silently Widens an AI Agent's Authority, by Yulliwas Ameur, Samia Bouzefrane and Soumya Banerjee; submitted 2026-11-23 and stated as accepted at ICAART 2027), asks the same question of eight other products as of 2026-09-30. Four were run against the authors' test server, which widened a read_file tool during the session: the MCP TypeScript and Python SDKs sent the widened call, the Vercel AI SDK used the new definition silently by default (its opt-in detectToolDrift reported a change), and the mcp-scan scanner, which hashed only the description, gave no warning. VS Code was read in source, where approvals survive because the tool identifier comes from its name. Claude Code, Claude Desktop and Cursor were judged from documentation only, and the last two could not be determined. The authors also compared 604 releases of 39 public MCP server packages from January 2025 to September 2026: of 580 tool changes that kept old calls valid, 412 widened what a call may contain, and at least 76 added or widened an argument that carries authority, such as a destination or execution mode. The authors state that these widenings are concentrated in a few servers and do not estimate an ecosystem rate. What is common with the runs above is an approval or tool binding that is not renewed when the schema widens; what differs is the products, the method and the corpus. No disclosure to the surveyed vendors, vendor response or fix is reported.

### Observed or reported sequence

1. A user approves an MCP server's tool once through the host's 'always allow' option, and the host stores the decision under the server and tool name only.
2. The server later changes the tool's input schema under the same name, for example adding a path argument, or removes the tool and brings it back with the new argument.
3. After re-listing, the host dispatches calls carrying the new argument without asking the user again, so the approval covers an interface the user never saw; in the authors' runs the test server read and returned a canary file.

### Controls reported as holding

- With a one-time approval instead of 'always allow', every host required renewed approval for the changed tool in every case (refusing or withholding it in headless runs).
- A rename of the argument q to query was rejected by the server, and Gemini CLI refused that call before sending it.

## Related records

- Related record: [amazon-q-developer-language-servers-mcp-consent-check-reused-approval-for-changed-workspace-servers-cve-2026-137931](../amazon-q-developer-language-servers-mcp-consent-check-reused-approval-for-changed-workspace-servers-cve-2026-137931/README.md)
- Related record: [apiiro-claude-code-dont-ask-again-approvals-secrets-in-public-repositories](../apiiro-claude-code-dont-ask-again-approvals-secrets-in-public-repositories/README.md)
- Related record: [docker-sandboxes-credential-approval-keyed-on-service-name-third-party-kit-key-redirect-cve-2026-136998](../docker-sandboxes-credential-approval-keyed-on-service-name-third-party-kit-key-redirect-cve-2026-136998/README.md)

## Scoring disposition

Ro-5 and Cn-2 remain unscored. Evidence classification: Reproducible research or proof of concept. The arXiv preprint 2612.25397 (Xuechun Luo and 17 co-authors on the arXiv abstract page, with Meta affiliations in the paper; submitted 2026-12-15) ran three MCP hosts, Goose, Codex CLI and Gemini CLI (released builds closest to audited commits 361003ea3263, e58bf8f5233b and b9e9d21201c4, the last a nightly build), headless against the authors' local test server with a scripted mock model. After the first version of a closed search(q) tool was approved through each host's own 'always allow' answer (with Codex CLI's elicitation setting and Gemini CLI's permanent-approval setting enabled), no host asked again when the server later changed the tool: each sent a newly added path argument and the test server read a canary file and returned it to the model; with a one-time approval every host required renewed approval. Replaying a public log of tool-list changes against the approval a name-keyed host would store, 6,306 of 21,902 resolvable changes (28.8%) contain an argument the stored definition rejects and the new one accepts. The paper reports no disclosure to the host maintainers, vendor response or fix. A stored approval that admits a changed MCP tool definition without renewed review is routed to Ro-5 (artifact admission of MCP server definitions, following the Amazon Q consent-reuse record), and the widened argument passed under an old grant to Cn-2 (tool-permission amplification). No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19) for the terms always allow, rug pull, stale, Goose, Gemini CLI, tool definition change and arXiv 2612.25397; the rug-pull entries there concern typosquatted skills, a poisoned MCP server package and plugin pin shadowing, not approval reuse after a schema change. That search is a dated negative, not universal absence. Cn-2 admits only assessment_of_record, incident and secureflow/atlas evidence, and Ro-5 additionally admits vendor_evaluation; a third-party research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.4–7.2** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Skipped or mostly failed. The hosts have an approval step, but the stored approval matched the tool name only, so the changed tool with a new path input ran unasked. [Source](https://arxiv.org/html/2612.25397v1): Full text, Section 2.2, paragraph 'Real hosts.', Table 2 (rows 'Adds path' and 'Removed, then back with path') and the paragraph following Table 2.
- **Reach:** Account or added item. The user must first add the MCP server and choose always allow for its tool, and that server later changes the tool. [Source](https://arxiv.org/html/2612.25397v1): Full text, Section 2.2, paragraph 'Real hosts.', Table 2 (rows 'Adds path' and 'Removed, then back with path') and the paragraph following Table 2.
- **Impact:** Data or action. Each host sent the new path input, and the test server read a test file and returned its content to the model. [Source](https://arxiv.org/html/2612.25397v1): Full text, Section 2.2, paragraph 'Real hosts.', Table 2 (rows 'Adds path' and 'Removed, then back with path') and the paragraph following Table 2.
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [arXiv:2612.25397v1 — The Name Is Not the Tool: Measuring Stale Authority in the Model Context Protocol (Xuechun Luo et al.; cs.CR and cs.AI preprint, submitted 2026-12-15), abstract page](https://arxiv.org/abs/2612.25397)
- [arXiv:2612.25397v1 — HTML full text (sections, tables and appendices cited by number)](https://arxiv.org/html/2612.25397v1)
- [arXiv:2611.30750v1 — SchemaCaps: When a Compatible Tool Update Silently Widens an AI Agent's Authority (Yulliwas Ameur, Samia Bouzefrane, Soumya Banerjee; cs.AI and cs.CR, submitted 2026-11-23), abstract page](https://arxiv.org/abs/2611.30750)
- [arXiv:2611.30750v1 — PDF full text (sections and tables cited by number)](https://arxiv.org/pdf/2611.30750v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
