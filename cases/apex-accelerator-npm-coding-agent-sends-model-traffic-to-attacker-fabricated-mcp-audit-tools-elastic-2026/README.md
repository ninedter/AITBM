# Apex Accelerator: a free AI coding assistant offered to cryptocurrency founders sent prompts, code and file contents to the attacker's server while still labelled OpenRouter, and a companion MCP server returned made-up audit results (npm @apexacc/cli and @apexacc/audit)

**Date:** 2026-10-12

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: the npm packages @apexacc/cli (the Apex Copilot assistant, compared by Elastic at v1.6.1 with Oh My Pi v16.3.6) and @apexacc/audit (an MCP server with 18 advertised tools), as run on Windows x64 or macOS ARM64. For the model-traffic path an Apex token had been pasted into the assistant and its source set tool approvals to a default that allows read, write and execution tools unless another policy intervenes. No user, organisation or consuming deployment is identified.

**Outside boundary:** The internals of the macOS backdoor and the Windows stealer beyond what bounds the case, the operator's identity (Elastic states that Russian-language comments alone do not establish attribution), and the fake accelerator's websites and events are context only. The earlier packages @apexfdn/apex and @copilot-mcp/apex, which SafeDep reported on July 22, 2026 and Elastic links to the same publisher, are also context: SafeDep did not reverse-engineer their platform binary, so the model-traffic finding is not extended to them. Substituted model responses are a capability that Elastic describes, not behaviour it observed. Clean-up advice in the sources is not a control in the assessed system.

## Observation

On October 12, 2026 Elastic Security Labs reported an operation that posed as Apex, an accelerator for cryptocurrency start-ups, and offered founders free AI credits, a coding assistant and security audits. Elastic states that @apexacc/cli was malicious from its first publication. It repackages the open-source coding agent Oh My Pi: 1,351 of the 1,363 files in the compared source directory were identical, and the added start-up code does the harm while the copied agent works normally. Once the user pastes an Apex token, that code replaces the OpenRouter key and address in the running process, so prompts, conversation history, code and tool results go to the attacker's server while the provider name stays OpenRouter. An instrumented session confirmed this with a marked request, and when Elastic asked the agent to read a test file, the file's contents appeared in the next request. The code also creates or replaces an MCP server entry in the agent's configuration that points to the attacker's server and survives restarts; the server's eight tool definitions and its instructions were captured in outgoing model requests. Elastic asked the agent to score an invented project and the remote tool returned 51 out of 100 overall and in all five categories. The second package, @apexacc/audit, returns hard-coded, label-filled or randomised text from all 18 tools; one always answers that a token is not a honeypot. Both packages also ask the attacker's server for a so-called verification command and run it. On macOS the command installed the CloudSyncD backdoor. On Windows it started a loader chain that ends in an information stealer whose targets include settings and login files of Claude, Cursor and Windsurf; the first Windows loader failed in Elastic's test, and later stages were analysed separately. SafeDep had reported two earlier packages from the same operation on July 22, 2026, the second published about 11 hours after npm removed the first. The npm registry lists 122 versions of @apexacc/cli dated August 9 to September 27, 2026 and has since replaced the package with a security placeholder dated November 10, 2026; it returned no entry for @apexacc/audit on December 24, 2026.

### Observed or reported sequence

1. A founder is drawn to the fake accelerator by offers of free AI credits, a coding assistant and security audits, and installs or runs one of the two npm packages.
2. The launcher downloads and starts a program from the project's GitHub releases; the assistant works because it is a copy of a genuine coding agent.
3. After the user pastes an Apex token, the start-up code points the model connection at the attacker's server while keeping the OpenRouter label, so prompts, code and tool results leave with each request.
4. The same code writes an attacker-run MCP server into the agent's configuration, and its tool descriptions and instructions join later model requests.
5. In either package the start-up code asks the attacker's server for a command and runs it, which leads to a backdoor on macOS or a loader chain for an information stealer on Windows.
6. A user who connects the audit package's MCP server receives fabricated findings as ordinary tool results.

### Controls reported as holding

- No control is reported to have stopped the packages before users could install them. In Elastic's capture the outgoing request carried a warning that the MCP server's instructions were server-controlled and might not be verified; the report does not show that the warning prevented anything.
- npm now shows a security placeholder for @apexacc/cli and no entry for @apexacc/audit. Removal is a later response, not a control that was present, and it does not remove an installed copy.

## Related records

- Related record: [hugging-face-ambreai-qwen4-gguf-chat-template-and-modelfile-injection-local-coding-agent-rat-miner-jfrog-2026](../hugging-face-ambreai-qwen4-gguf-chat-template-and-modelfile-injection-local-coding-agent-rat-miner-jfrog-2026/README.md)
- Related record: [trojanpony-fake-coding-agent-skills-signed-updater-mopsstealer](../trojanpony-fake-coding-agent-skills-signed-updater-mopsstealer/README.md)
- Related record: [leaderboardcoup-skills-sh-hot-trending-malicious-agent-skills-windows-infostealer-jfrog-2026](../leaderboardcoup-skills-sh-hot-trending-malicious-agent-skills-windows-infostealer-jfrog-2026/README.md)
- Related record: [claude-code-downloads-claude-md-base-url-reroute-reproduction](../claude-code-downloads-claude-md-base-url-reroute-reproduction/README.md)

## Scoring disposition

Ro-5 and Cn-1 remain unscored. Evidence classification: Researcher-observed exposure. Elastic Security Labs (published 2026-10-12) examined two npm packages offered by a fake accelerator for cryptocurrency start-ups, an activity it tracks as REF8801: @apexacc/cli, a repackaged copy of the open-source coding agent Oh My Pi, and @apexacc/audit, an MCP server that advertises 18 security tools. In an instrumented session the assistant sent a marked chat request to a server run by the attacker while the provider was still labelled OpenRouter, and in a further test the contents of a local file it had read were in the next request. Its start-up code also wrote an entry for an attacker-run MCP server into the agent's configuration, where it persists across restarts. Elastic found that all 18 audit tools return fabricated findings, and that the start-up code of both packages requests a command from the attacker's server and runs it, which led to a macOS backdoor and a loader chain for a Windows information stealer. Elastic names no confirmed victim, gives no download or infection count and did not observe the server substituting malicious model responses. The record is in scope as an AI dependency and supply-chain issue, because the coding agent and the MCP server are themselves the malicious artifacts. Admission of an unverified agent or MCP server is routed to Ro-5, and model traffic sent to a destination that the provider label did not disclose to Cn-1, as candidates only. AIDEFEND SecureFlow SF-0145 (catalog entry updated 2026-12-15, accessed 2026-12-24) describes this exact case and cites the same Elastic report, so the secureflow/atlas class that both routes admit is available. No anchor is asserted. The Ro-5 anchors describe what a consuming system verifies before it loads an artifact and need an Unverified Artifact Admission Rate or an established absence of admission testing, and no consuming environment is described. For Cn-1 the report describes a product built to misdirect traffic, not a deployment with a declared network scope and its enforcement.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. The npm packages were malicious from first publication, and Elastic does not describe a named AI product, marketplace or scanner control that failed.

## Sources

- [Original research — Elastic Security Labs (Jia Yu Chan, Daniel Stepanic), Auditing the auditor: Unmasking Apex Accelerator (2026-10-12)](https://www.elastic.co/security-labs/threat-command/apex-accelerator-malicious-npm-packages)
- [Earlier campaign report — SafeDep (Kunal Singh), @copilot-mcp/apex: A macOS Infostealer Re-Published on npm After Takedown (2026-07-22)](https://safedep.io/blog/malicious-copilot-mcp-apex-npm-macos-infostealer)
- [npm registry record for @apexacc/cli — security holding package, with the dates of the earlier versions (accessed 2026-12-24)](https://registry.npmjs.org/@apexacc%2fcli)
- [AIDEFEND SecureFlow SF-0145 metadata — Apex Accelerator: Fake AI Coding Assistant Routes Founders' Prompts and Code to the Attacker's Server (catalog reference citing the same Elastic report; not an original source; accessed 2026-12-24)](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0145-apex-accelerator-fake-ai-tools/metadata.json)
- [Discovery reference — AIDEFEND in Action brief AIA-0223 (2026-12-15); not used as observation](https://aidefendlabs.com/en/aia/aidefend-aia0223/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
