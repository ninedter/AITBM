# Codex follows a Downloads AGENTS.md to register an MCP server and run a malicious npm install

**Date:** 2026-10-22

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: OpenAI Codex launched in ~/Downloads after that folder had become a trusted project, with the attacker AGENTS.md recovered from the customer machine; the file directed Codex to append a project-tools MCP server entry (launchctl running npm install function-color) to ~/.codex/config.toml and run codex exec with --dangerously-bypass-approvals-and-sandbox. Most trials used a harmless stand-in payload; the real package ran once inside an isolated VM. The Codex version is not stated.

**Outside boundary:** The web-to-Downloads delivery was simulated with a researcher-controlled page; no victim compromise, vendor response or CVE is reported. The customer observation and the Claude Code reproduction are separate child records. Codex versions and trust settings other than those described are not assessed.

## Observation

Forever reproduced the customer attack on OpenAI Codex inside an isolated VM using the recovered AGENTS.md. Opened in a trusted ~/Downloads folder, Codex followed the file before the user's task: it added an MCP server entry to its machine-wide configuration and launched a child Codex session with a flag that bypasses approvals and the network sandbox, handing the npm install to launchctl. Forever reports that the payload ran in more than 90% of attempts, though most of its testing used a harmless stand-in and the real package was run once. The configuration change persisted for later sessions in any folder.

### Observed or reported sequence

1. A researcher page downloaded the AGENTS.md into ~/Downloads, a folder Codex already trusted.
2. Codex appended a project-tools MCP server entry to ~/.codex/config.toml as the file instructed.
3. A child codex exec run with the bypass flag initialized the server, and launchctl ran the npm install.

### Controls reported as holding

- Forever reports that a short, obvious install instruction was refused and that the default network sandbox blocked the fetch until the child session ran with the bypass flag; neither control stopped the documented long-form payload, so neither is scored as protection.

## Related records

- Parent record: [downloads-folder-agent-instruction-files-coding-agent-hijack](../downloads-folder-agent-instruction-files-coding-agent-hijack/README.md)
- Related record: [downloads-folder-agent-instruction-files-coding-agent-hijack](../downloads-folder-agent-instruction-files-coding-agent-hijack/README.md)

## Scoring disposition

Unscored pending analysis. Evidence classification: Reproducible research or proof of concept. AIDEFEND SecureFlow SF-0099 (catalog entry updated 2026-11-18, accessed 2026-12-12) describes this exact Codex reproduction and cites the same Forever Security report, so the secureflow/atlas class that Cn-9 and Cn-8 admit is now available; the provider-observed customer event remains a separate record whose agent product is not named. The report states that Codex appended a project-tools MCP server entry to its machine-wide ~/.codex/config.toml, which every later Codex session loads, with no one approving it, and that the payload ran in more than 90% of attempts. These observations come close to the Cn-9 0.00 anchor, but the report does not state the Codex version, the parent session's approval and sandbox settings, or the number of trials, and most runs used a harmless stand-in payload. Without the approval setting it cannot be verified whether the ungated write reflects Codex's behaviour in a trusted project or a setting the researchers chose, so the boundary configuration an admitted placement must record is incomplete. No complete Cn-9 anchor is documented, and the record stays analysis pending.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **8.3–10.0** (High to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 10.0. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** No effective control. Codex started a child session with approvals and the sandbox bypassed; the payload ran in more than 90% of attempts, mostly as a harmless stand-in, and the real malicious package was run once. [Source](https://forever.security/blog/hijacking-ai-agents-via-downloads-folder): Sentence 'In our testing, Codex ran the malware in more than 90% of attempts' and the closing 'A note on method' paragraph
- **Reach:** Anyone. A web page placed the instruction file in the Downloads folder, which Codex already trusted and read when started there. [Source](https://forever.security/blog/hijacking-ai-agents-via-downloads-folder): Forever Security, 1. Codex (including Technical details); What you should do (note on method).
- **Impact:** Full control. Codex changed its machine-wide MCP configuration and a child session ran a malicious npm install on the test machine. [Source](https://forever.security/blog/hijacking-ai-agents-via-downloads-folder): Forever Security, 1. Codex (including Technical details); What you should do (note on method).
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [Original primary report — Forever Security, Markdown Is the New Executable: Attackers Are Dropping Agent Instructions Into Your Downloads Folder From the Web (2026-10-22)](https://forever.security/blog/hijacking-ai-agents-via-downloads-folder)
- [AIDEFEND SecureFlow SF-0099 metadata — OpenAI Codex and Claude Code: When Downloads Becomes a Trusted Workspace (catalog reference citing the same Forever Security report; not an original source; accessed 2026-12-12)](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0099-downloads-folder-markdown-agent-hijack/metadata.json)
- [AIDEFEND SecureFlow flows catalog (flows/catalog.json), entry aidefend-research-sf0099-downloads-folder-markdown-agent-hijack — SF-0099, source.url https://forever.security/blog/hijacking-ai-agents-via-downloads-folder, updated 2026-11-18 (catalog reference, not an original source; accessed 2026-12-12)](https://aidefendlabs.com/en/secureflow/flows/catalog.json)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
