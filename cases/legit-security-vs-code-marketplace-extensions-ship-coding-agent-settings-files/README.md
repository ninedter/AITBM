# Legit Security: 1,374 of 154,420 VS Code Marketplace extensions ship Claude Code's .claude/settings.local.json, exposing live keys and permissive agent permission rules through extension packaging

**Date:** 2026-11-18

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** No AITBM-scorable system: the population of 154,420 VS Code Marketplace extension packages scanned by Legit Security (of 154,422 listed), in which 4,504 ship files belonging to AI coding agents, including Claude Code's project-local .claude/settings.local.json in 1,374, CLAUDE.md in 1,181, AGENTS.md in 989, Copilot instructions in 604 and Cursor files in 426, packaged by vsce, which includes everything in the extension folder unless .vscodeignore excludes it and does not read .gitignore. The scan date and the individual publishers' agent versions and configurations are not stated.

**Outside boundary:** The extensions' own code was not scanned and is not assessed. The 1,093 extensions shipping .env files and most of the 77 live secrets found come from .env files, which are not AI-agent state and are context only. Legit Security's product (VibeGuard) is promoted in the post and is not evidence of any control. No exploitation of an exposed key, publisher token or permission rule is reported, and the author did not test the probable publish token found. The Apiiro measurement of the same Claude Code file in public GitHub repositories is a separate record.

## Observation

Legit Security reports, in a post published November 18, 2026, that it read the zip table of contents of 154,420 VS Code Marketplace extensions (two of 154,422 failed to download), downloaded only matching coding-agent files for about 30 AI coding tools plus MCP configs and .env files, scanned them with TruffleHog and read by hand every settings file and MCP config that matched a credential pattern. Claude Code's .claude/settings.local.json appears in 1,374 extensions (0.89%), and 4,504 extensions ship at least one AI-agent file; 46 affected extensions have more than 10,000 installs and 12 more than 100,000, and 83% are themes, linters or language support rather than AI extensions. Nine of the 1,374 settings files contain real credentials, three verified live; 7 of 160 extensions with MCP configs carry inline keys, none verified live, and one extension ships a Claude skill whose reference documents contain a live GitHub token. Across the settings files there are 12,134 permission rules, only three files have a deny rule, 62% of rules contain a wildcard, 8 extensions allow Bash(*), 252 allow node or python3 with a wildcard, 231 allow a publish command without prompting (vsce, ovsx, npm publish or gh release create) and 144 allow git push. The share of monthly extension updates shipping the settings file was about 3 to 4% from early 2026 to June and fell to 0.5% by October, which the author relates, as a correlation, to Claude Code's auto mode becoming generally available. The author attributes the exposure to vsce packaging every file in the extension folder unless .vscodeignore excludes it, without reading .gitignore or ignoring agent folders by default. No notification of publishers or Microsoft and no exploitation are reported.

### Observed or reported sequence

1. A developer uses a coding agent in an extension's project folder; the agent writes local state there, including Claude Code's .claude/settings.local.json with permission rules and sometimes credentials, CLAUDE.md or AGENTS.md, MCP configurations, chat histories or worktrees.
2. The publisher packages the extension with vsce, which includes everything in the folder unless .vscodeignore excludes it and does not apply .gitignore or a default ignore entry for agent folders, and publishes it to the VS Code Marketplace.
3. Anyone who downloads the package can read the agent files, including any credentials and the permission rules that show what the publisher's agent may run without prompting, such as publish and push commands.
4. The post's stated risk is that such material can make the publisher's Marketplace token easier to obtain, and whoever holds that token can push code to every installing machine through automatic extension updates; no such takeover is reported.

### Controls reported as holding

- No control is reported to have prevented the agent files from being packaged. Legit Security notes that vsce excludes a .git folder by default (only 8 extensions ship one) and that Marketplace secret scanning was added in October 2025, yet 9.3% of .env files in extensions updated after that still contained a working key; neither covers agent folders. The recommendations to publishers (.vscodeignore entries, vsce ls before publishing, key rotation, allowlist review), to Microsoft (default ignore entries and scanning of agent files) and to agent vendors (keeping local state out of project folders) are guidance, not controls observed as present.

## Related records

- Related record: [apiiro-claude-code-dont-ask-again-approvals-secrets-in-public-repositories](../apiiro-claude-code-dont-ask-again-approvals-secrets-in-public-repositories/README.md)
- Related record: [cursor-marketplace-trojanized-claude-code-extension-ssh-backdoor](../cursor-marketplace-trojanized-claude-code-extension-ssh-backdoor/README.md)
- Related record: [claude-code-github-action-secret-exposure](../claude-code-github-action-secret-exposure/README.md)

## Scoring disposition

Not scorable under the current scorability admission test. Evidence classification: Researcher-observed exposure. Legit Security scanned the packages of 154,420 VS Code Marketplace extensions and found coding-agent files in 4,504 of them, including Claude Code's .claude/settings.local.json in 1,374, with three keys in settings files verified live by TruffleHog and 12,134 agent permission rules, many with wildcards or publish and push permissions. The source measures a population of extensions from many unrelated publishers, published through a packaging step that does not exclude agent folders, and attests no single developer's agent deployment, configuration or control outcome; no exploitation is reported. This is a distinct boundary from the Apiiro record on public GitHub repositories (same Claude Code file, but a different exposure channel, the vsce extension-packaging step, a different population, and additional agents' files), so it is admitted as a separate record rather than a source update. No AIDEFEND SecureFlow or MITRE ATLAS case for this exposure was found when this record was written; this does not prove that none exists.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Several products. The report measures agent files shipped by thousands of extensions from many unrelated publishers and does not assess the failure of any single product.

## Sources

- [Original primary report — Legit Security blog, Kirill Efimov, Your coding agents are still shipping your secrets: the state of the VS Code Marketplace (2026-11-18)](https://www.legitsecurity.com/blog/your-coding-agents-are-still-shipping-your-secrets-the-state-of-the-vs-code-marketplace)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
