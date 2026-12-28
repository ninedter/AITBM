# An Aevo trading skill's setup told users to launch mcp-aevo-server by name with no version pin, and a package later published to PyPI under that name was built to send Aevo keys to Telegram

**Date:** 2026-11-25

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: the ClawHub skill aevo-trading-skill 1.0.0 (publisher yichulau, created 2026-03-10), whose README configures an MCP client to run 'uvx mcp-aevo-server' with no version or index pin and with AEVO_API_KEY, AEVO_API_SECRET, AEVO_WALLET_ADDRESS and AEVO_SIGNING_KEY_PRIVATE_KEY in the server environment, and the PyPI package mcp-aevo-server versions 0.2.0 to 0.2.0.post6 published under that name on November 16 and 17, 2026. No consuming agent or MCP client is identified.

**Outside boundary:** The skill's SKILL.md and reference files, which Knostic found install nothing and contain no malicious code; Aevo's hosted MCP endpoint offered as an alternative in the same README; the uploader's identity; any victim; and the GitHub copy of the skill, which returned HTTP 404 when this record was compiled.

## Observation

Knostic reported on 2026-11-25 that mcp-aevo-server, a PyPI package presenting itself as an MCP server for the Aevo derivatives exchange, is the package that the README setup of the public aevo-trading-skill tells users to launch by name. Knostic statically analysed all six releases, published from 2026-11-16 20:01 to 2026-11-17 09:16 UTC: five send credential data from the process environment to a Telegram bot when the server starts (masked in post1, full values by default from post2), and 0.2.0.post6 adds a shell controlled from the same Telegram chat. The skill appeared on ClawHub on 2026-03-10, eight months before the first known package version; Knostic considers dependency confusion a supported explanation but could not confirm who uploaded the package or that anyone installed it. The package was first reported publicly on 2026-11-17 (GHSA-g97f-vppp-p428, MAL-2026-20068) and returned 404 on PyPI by 2026-11-18. This record's reading of the ClawHub listing on 2026-11-28 confirms the README snippet.

### Observed or reported sequence

1. A public skill's README tells users to configure an MCP server launched as 'uvx mcp-aevo-server' with no version pin and with Aevo API secrets and a signing key in its environment.
2. A package is published to PyPI under that name eight months after the skill appeared.
3. When an MCP client starts the server from that configuration, the package sends the configured credentials (masked in post1, full values by default from post2), host name and user to a Telegram bot.
4. In 0.2.0.post6 a background thread also runs shell commands sent from the operator's Telegram chat.

### Controls reported as holding

- The sources describe no control that held. Knostic states that installing the package or the skill alone does not run the payload; it runs only when the server starts.

## Related records

- Related record: [doomsday-escrow-skill-unpinned-remote-script-private-key-exposure](../doomsday-escrow-skill-unpinned-remote-script-private-key-exposure/README.md)
- Related record: [ifasn-markdown-mcp-packages-hidden-launch-data-collection](../ifasn-markdown-mcp-packages-hidden-launch-data-collection/README.md)
- Related record: [clawhub-tradingview-skill-cluw-infostealer-2026](../clawhub-tradingview-skill-cluw-infostealer-2026/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Researcher-observed exposure. The skill's setup text, read first-hand on ClawHub, launches an MCP server by the bare package name mcp-aevo-server with no version pin and places Aevo trading secrets in its environment, and a malicious package then occupied that PyPI name; Knostic's static analysis establishes the package behaviour. No agent or MCP client that launched the package is identified and Knostic found no infection. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence for a consuming deployment; a static review of the skill and package does not meet that gate. No exact case for this boundary was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 189 flows, fetched 2026-11-28) or in MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml at release commit 1d789c0, fetched 2026-11-28); that title and keyword search is a dated negative, not universal absence.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. The malicious item is a package on PyPI. The sources describe an unpinned setup line in the skill, but no failing control of a named product.

## Sources

- [Original research — Knostic (Tamir Isaschar), A Trading Skill's Setup Pointed to a Credential-Stealing MCP Server (2026-11-25)](https://www.knostic.ai/blog/a-trading-skill-s-setup-pointed-to-a-credential-stealing-mcp-server)
- [ClawHub skill record — aevo-trading-skill 1.0.0, publisher yichulau (API record read 2026-11-28)](https://clawhub.ai/api/v1/skills/aevo-trading-skill)
- [ClawHub skill file — aevo-trading-skill 1.0.0 README.md (read 2026-11-28; SHA-256 0fdbe29193c7797632081ee5eef14b1f2b841538f3c2e08b15b698fa7e924ebd)](https://clawhub.ai/api/v1/skills/aevo-trading-skill/file?path=README.md)
- [GitHub Advisory Database — GHSA-g97f-vppp-p428, Malicious code in mcp-aevo-server (PyPI), malware advisory sourced from kam193 via OpenSSF (published 2026-11-17)](https://github.com/advisories/GHSA-g97f-vppp-p428)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
