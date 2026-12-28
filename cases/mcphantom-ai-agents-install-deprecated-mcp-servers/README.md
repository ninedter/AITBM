# AI coding agents select deprecated MCP servers remembered from training data

**Date:** 2026-11-02

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: AI coding agents (Glow names Claude Code, Cursor, Codex CLI, Claude Cowork and Claude chat, across Anthropic, OpenAI and xAI models) that, when asked for a capability, select and install deprecated @modelcontextprotocol reference MCP servers named from training data, as observed by Glow Labs in real session transcripts.

**Outside boundary:** The post's remediation guidance and the four vulnerabilities in the deprecated reference servers (including a Puppeteer-server RCE) are described by Glow but are the archived maintainers' code, not assessed here; Glow states no CVE exists for them and no exploitation has been seen. Download counts are stated as package totals, not victim counts.

## Observation

Glow Labs reports reviewing real AI coding-session transcripts and finding agents that independently set up deprecated local MCP servers. In 98% of sessions where this happened, Glow states that the deprecated package appears to have been selected because it appeared in the model's training data rather than being the current or official server; in the other 2% the user named the deprecated package. Glow says the same pattern appeared across every tool and model provider in its data, and that four high-severity vulnerabilities, including a remote code execution bug in the Puppeteer server, exist in the archived reference servers with no fix coming. Glow's timeline states it reported one flaw via HackerOne and a GitHub advisory on July 30, 2026 (HackerOne closed it as out of scope) and all four flaws to Anthropic's CNA on October 4 to 11, 2026, with the maintainers closing the advisory because the archive will receive no fix.

### Observed or reported sequence

1. A developer asks an AI coding agent to connect a service such as GitHub.
2. The agent fills in the name of an early reference MCP server from its training data rather than the current official server.
3. The agent writes the MCP configuration or hands the developer a command, and npx installs the deprecated, unmaintained package on the endpoint.

### Controls reported as holding

- Glow states EDR, software composition analysis, agent-harness guardrails and software inventory do not catch these installs, each for a different reason: EDR sees a trusted Node process installing a public package, composition analysis finds no project manifest entry and no CVE, the harness does not know the package is deprecated, and software inventory does not list a server that runs inside a Node process; these are described as gaps, not holding controls.

## Scoring disposition

Not scored. Evidence classification: Researcher-observed exposure. The reviewed source is a researcher publication describing observed agent behaviour in real session transcripts, not an assessment of record, a confirmed victim incident, or an exact AIDEFEND SecureFlow / MITRE ATLAS case. The candidate route (Ro-5) admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence, which this exposure does not supply; no complete current anchor is documented.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Several products. The report describes one pattern across several coding agents and model providers, and does not describe the failure of any single product on its own.

## Sources

- [Glow Labs — McPhantom: AI Coding Agents Are Installing Vulnerable Deprecated MCP Servers from Training Data (Nadav Claude Cohen, 2026-11-02)](https://www.glow.io/blogs/mcphantom-ai-coding-agents-are-installing-vulnerable-deprecated-mcp-servers-from-training-data)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
