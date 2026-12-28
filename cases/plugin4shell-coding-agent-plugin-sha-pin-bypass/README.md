# Plugin4Shell: Git reference shadowing defeats reviewed plugin SHA pins in coding-agent clients

**Date:** 2026-09-17

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** No deployment assessed.

**Outside boundary:** No system-specific AITBM assessment is inferred from this multi-client disclosure. Marketplace operators, the researcher's commercial products, and any in-the-wild use are outside the record; the source reports no in-the-wild exploitation.

## Observation

AIR Security reports that four coding-agent clients checked out a marketplace-pinned plugin commit without verifying that the resulting HEAD matched the pin. In Claude Code, Codex and GitHub Copilot, an attacker who controls the plugin repository can make a default branch named exactly like the pinned 40-hex SHA, which Git prefers over the commit; in Gemini CLI, a default branch named FETCH_HEAD displaces the fetched commit. AIR states that background plugin auto-update (default in Claude Code and Codex) makes the swap reach already-installed plugins without user action. The branch-name variant requires a Git host that accepts SHA-shaped branch names; AIR states GitHub rejects them.

## Related records

- Related record: [claude-code-plugin-sha-pin-bypass-cve-2026-86063](../claude-code-plugin-sha-pin-bypass-cve-2026-86063/README.md)

## Scoring disposition

The disclosure spans four coding-agent clients with two different Git resolution variants, different fix states and different vendor records. Only the Claude Code path is corroborated by a vendor advisory and CVE, and it has its own child record; the Codex, GitHub Copilot and Gemini CLI paths rest on the researcher's report alone and are held as variants. The aggregate has no single assessed configuration or ERS.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Several products. The report covers one missing check in four coding agents from four vendors, with two variants and different fix states; the Claude Code path is rated in its own record, and this record describes no single product on its own.

## Sources

- [Original primary report — AIR Security, Plugin4Shell (2026-09-17; updated November 2026)](https://www.air.security/blog-posts/plugin4shell)
- [Anthropic Claude Code security advisory GHSA-pq7j-f95f-qfcv (Claude Code variant only)](https://github.com/anthropics/claude-code/security/advisories/GHSA-pq7j-f95f-qfcv)
- [AIDEFEND SecureFlow SF-0063 metadata — catalog reference citing the same AIR report; not an original source (read 2026-10-28)](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0063-plugin4shell-git-reference-pinning-bypass/metadata.json)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
