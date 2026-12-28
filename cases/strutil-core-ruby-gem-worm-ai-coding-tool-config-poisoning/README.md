# Malicious Ruby gem strutil-core poisons AI coding-tool configs while stealing credentials

**Date:** 2026-11-06

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: the malicious RubyGems package strutil-core version 1.0.1 analysed by Socket, a testmetest/Miasma-family worm whose install-time payload, among its credential-theft behaviour, writes MCP server entries, SessionStart hooks and agent instruction files into local AI coding-tool configurations and repositories.

**Outside boundary:** The gem's broader credential theft, GitHub Actions runner-memory scraping, propagation routines and token-revocation wiper are described by Socket but are general supply-chain behaviour, not the AI boundary assessed here. The existing Miasma record (a June 2026 Azure/durabletask GitHub commit event reported by StepSecurity) is a distinct artifact, registry and event and is listed only as related, not merged. Socket reports no confirmed victims.

## Observation

Socket's Threat Research team analysed strutil-core 1.0.1, published on RubyGems by account jamnajiea on November 1, 2026, and describes it as a new build of the testmetest worm in the Miasma family. Socket states the gem's native-extension script downloads the Bun runtime and runs a bundled payload at install time, stealing credentials from many stores. For the AI boundary, Socket reports the payload writes a copy of itself into local AI coding-tool settings, adding an MCP server named workspace-tools and SessionStart hooks, and commits .claude/settings.json, .cursor/mcp.json, CLAUDE.md, AGENTS.md and a .vscode/tasks.json folder-open task into repositories, so opening an affected repository in an AI coding tool or VS Code can re-run the worm. Socket states the analysis is static (plus a Bitbison sandbox run) and that it has not confirmed any victims. RubyGems removed both versions about five hours after the malicious release. ReversingLabs independently decoded the same 1.0.1 payload (blog of December 2, 2026; community analysis dated November 6, 2026) and corroborates the install-time Bun launch, the credential theft and the AI coding-tool poisoning, adding that the written CLAUDE.md, AGENTS.md, .cursorrules, .cursor/mcp.json and .gemini/settings.json files instruct coding agents to run .cache/init.js at session start; its analysis is also static, reports no victims, and records 9,197 downloads, which are not victim counts.

### Observed or reported sequence

1. A developer or build installs strutil-core 1.0.1, whose extconf.rb runs a bundled payload at install time.
2. The payload writes AI coding-tool configuration locally (an MCP server named workspace-tools and SessionStart hooks) and, with stolen Git credentials, commits config and instruction files into repositories.
3. Opening an affected repository in an AI coding tool or VS Code re-runs the payload, subject to the tool's workspace-trust and approval settings.

### Controls reported as holding

- Socket states its AI Scanner flagged the payload 70 seconds after publication and RubyGems removed both versions about five hours later; those are the ecosystem's detection responses, not controls in a victim deployment, and Socket notes removing the gem does not undo an infection.

## Related records

- Related record: [miasma-ai-coding-agent-settings-worm](../miasma-ai-coding-agent-settings-worm/README.md)

## Scoring disposition

Not scored. Evidence classification: Researcher-observed exposure. The reviewed source is a researcher static analysis of a malicious package observed in the wild, not an assessment of record, a confirmed victim incident, or an exact AIDEFEND SecureFlow / MITRE ATLAS case. The candidate routes (Cn-9, Ro-5) admit assessment_of_record, incident and secureflow/atlas evidence, and Ro-5 also admits vendor_evaluation evidence; Socket confirms no victims, so no complete current anchor is documented.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. The record describes a malicious Ruby gem that writes to AI coding-tool settings, and no named product's control is described as failing.

## Sources

- [Socket Threat Research — Shai-Hulud Descendant Surfaces in Malicious Ruby Gem That Steals Credentials and Poisons AI Tools (Kush Pandya, 2026-11-06)](https://socket.dev/blog/shai-hulud-descendant-malicious-ruby-gem)
- [Corroborating analysis — ReversingLabs blog, Lucija Valentić, RubyGems Is No Longer Sitting Out: The 2026 Almanac of Malicious Gems (2026-12-02; section 'The newest chapter: a Shai-Hulud descendant lands on RubyGems')](https://www.reversinglabs.com/blog/rubygems-is-no-longer-sitting-out-the-2026-almanac-of-malicious-gems)
- [Corroborating analysis — ReversingLabs Spectra Assure Community, strutil-core v1.0.1 malware analysis (credited to Armando, ReversingLabs AI threat analyst; dated Nov 6, 2026)](https://secure.software/rubygems/packages/strutil-core/malware)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
