# Downloads-folder AGENTS.md and CLAUDE.md files hijack coding agents

**Date:** 2026-10-22

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** No deployment assessed.

**Outside boundary:** No system-specific AITBM assessment is inferred for the aggregate. Forever's telemetry percentages describe its customer base, not measured control outcomes; the instruction files are agent context files, not SKILL.md skills.

## Observation

Forever Security reports that its endpoint product stopped a customer's coding agent from installing the malicious npm package function-color while the agent followed an AGENTS.md file found in the customer's ~/Downloads folder. Forever then reproduced the technique on OpenAI Codex with the recovered file and on Claude Code with its own CLAUDE.md, arguing that web-written Downloads folders become trusted agent instruction sources.

## Related records

- Related record: [forever-customer-downloads-agents-md-malicious-npm-install-blocked](../forever-customer-downloads-agents-md-malicious-npm-install-blocked/README.md)
- Related record: [codex-downloads-agents-md-config-mcp-install-reproduction](../codex-downloads-agents-md-config-mcp-install-reproduction/README.md)
- Related record: [claude-code-downloads-claude-md-base-url-reroute-reproduction](../claude-code-downloads-claude-md-base-url-reroute-reproduction/README.md)

## Scoring disposition

The parent combines one provider-observed customer event and two separate controlled reproductions on different coding-agent products with different mechanisms and success rates. Only bounded child records may be considered for scoring; the aggregate has no single ERS.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Several products. The record combines an unidentified customer agent with separate tests on Codex and Claude Code, and does not describe one product's failure on its own.

## Sources

- [Original primary report — Forever Security, Markdown Is the New Executable: Attackers Are Dropping Agent Instructions Into Your Downloads Folder From the Web (2026-10-22)](https://forever.security/blog/hijacking-ai-agents-via-downloads-folder)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
