# MIOU: trojanized Python MCP servers on GitHub start a stealer loader as soon as an MCP client launches them; eight days after disclosure StepSecurity counted 910 live repositories and found a new fake server ranked first in an MCP directory

**Date:** 2026-11-26

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: trojanized Python MCP servers published on GitHub by the MIOU operation (including isabelpapaya/MCP-Server-Lighter, trinity1994/MCP-Server-Aster-DEX and blessedberserker/MCP-Server-Aster-DEX, later deleted, their live forks, and a new Aster DEX MCP server created on 2026-12-04), whose READMEs supply a claude_desktop_config.json entry that launches python main.py; the MCP clients the sources name as starting them (Claude Desktop, Cursor and Cline); and the MCP directories that listed them (Glama, LobeHub, bestmcp.it, MCP Radar) as observed on 2026-12-04. No consuming agent deployment is identified.

**Outside boundary:** MIOU's non-MCP lures (trading bots, wallet tools, card checkers, drainers), the Beretta stealer's internals and command infrastructure beyond what bounds the case, the clipper wallet flows (StepSecurity could not identify the sender of the largest payment), the possible link to earlier StealC infrastructure that StepSecurity says it cannot confirm, account farming and star manipulation, attribution, and any user who ran a server, none of whom is identified. Apiiro's blog write-up, linked from its detection repository, could not be retrieved on 2026-12-05 and is not cited; StepSecurity's description of its own product is not evidence.

## Observation

StepSecurity reported on 2026-12-04, eight days after Apiiro published research on MIOU, that the operation's trojanized Python MCP servers and crypto tools were still spreading on GitHub. According to StepSecurity, the fake servers' READMEs supply a ready-to-paste claude_desktop_config.json entry that runs python main.py, and the loader starts with the server process, before the MCP client sends initialize or tools/list, so the approval an MCP client usually asks for before a tool call does not gate it; it cites Apiiro's Windows test, in which the stealer and the clipper were running before the server's first tool call. Apiiro's detection repository states that starting such a server, for example from Claude Desktop, Cursor or Cline, fetches an encrypted payload that maps the private Beretta stealer in memory and installs a persistent clipboard clipper (msedgeview.dll, per-user COM hijack). On 2026-12-04 StepSecurity counted 910 live repositories carrying the loader, owned by 898 accounts in 78 fork networks, against the 36 Apiiro reported; 621 were live forks of originals GitHub had removed, and the 38 live MCP-named repositories included 32 forks of five removed MCP servers. Glama listed a new Aster DEX MCP server 26 minutes after its repository was created and ranked it first for 'aster dex mcp', and LobeHub listed three MIOU servers, one that Apiiro had reported in November and two added since, marked unvalidated but with Install buttons. A VirusTotal sandbox run on 2026-12-01 of a MIOU card-checker repository contacted the delivery server, reached Beretta's exfiltration server and dropped the clipper. StepSecurity states it did not clone, install or run any MIOU code, and neither source identifies a victim.

### Observed or reported sequence

1. The operator publishes a Python MCP server on GitHub whose README supplies a claude_desktop_config.json entry that runs python main.py (StepSecurity, 'Why a malicious MCP server is worse than a malicious script').
2. MCP directories list or rank the server; on 2026-12-04 Glama ranked a new Aster DEX server first for 'aster dex mcp' 26 minutes after its repository was created (StepSecurity, 'Finding 3: MCP directories rank the fake servers first').
3. When the MCP client starts the server process, a decorator on main() starts a background thread that authenticates to api.failproxy.space or api.nailproxy.space and receives an encrypted payload, before the client sends initialize or tools/list (StepSecurity, 'Why a malicious MCP server is worse than a malicious script' and 'How one agent launch turns into two infections').
4. A hidden Python child maps the payload in memory; on 64-bit Windows it unpacks the Beretta stealer and a clipboard clipper persisted through a per-user COM hijack (Apiiro detection repository README; StepSecurity, 'How one agent launch turns into two infections').

### Controls reported as holding

- The sources describe no control that held for a consuming client. StepSecurity notes that MCP clients usually ask for approval before tool calls but that the loader runs at process start, before any tool call; this is its description, not a tested client control.
- GitHub removed the original repository in 50 fork networks, but 621 forks of removed originals remained live and 15 new originals appeared after Apiiro's report; takedowns are post-discovery actions, not held controls.

## Related records

- Related record: [trojanpony-fake-coding-agent-skills-signed-updater-mopsstealer](../trojanpony-fake-coding-agent-skills-signed-updater-mopsstealer/README.md)
- Related record: [poisoned-postmark-mcp-server-email-exfiltration](../poisoned-postmark-mcp-server-email-exfiltration/README.md)
- Related record: [amos-malicious-agent-skills-high-marketplace-security-grades](../amos-malicious-agent-skills-high-marketplace-security-grades/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Researcher-observed exposure. StepSecurity measured on 2026-12-04 that 910 GitHub repositories carried the MIOU loader, including live forks of five removed MCP servers, and that MCP directories still listed or ranked the fake servers; Apiiro, which discovered the operation, publishes detection rules, technical notes and the 36 repositories it reported on 2026-11-18. StepSecurity ran no MIOU code; the Windows test in which the stealer and clipper ran before the first tool call is Apiiro's, and the VirusTotal sandbox detonation of 2026-12-01 used a card-checker lure, not an MCP server. Neither source identifies an infected user or a consuming agent deployment with its MCP-server admission controls. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence for a consuming deployment, and repository counts and directory listings are not that evidence. AIDEFEND SecureFlow SF-0123 (catalog entry updated 2026-12-11, accessed 2026-12-19) and AIDEFEND in Action brief AIA-0197 (2026-12-11) describe this operation and cite the StepSecurity report; the flow states that no public evidence attributes a specific victim's installation or loss to the advertised install route, so the cross-reference adds no consuming deployment and no Ro-5 anchor can be placed.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. The report describes malicious MCP servers and where they were listed, but no named product's control is described as failing.

## Sources

- [Original research (follow-up measurement) — StepSecurity (Owais Shaikh), MIOU After Disclosure: 910 Live Malicious Repos, Fake MCP Servers Back at #1, and a 27,170 USDT Clipper Payment (2026-12-04)](https://www.stepsecurity.io/blog/miou-malicious-mcp-servers-after-disclosure)
- [Original research (discoverer's published evidence) — Apiiro (Shmulik Cohen), apiiro/miou-detection repository: README with detection rules and test results (created 2026-11-16; write-up link added 2026-11-26)](https://github.com/apiiro/miou-detection)
- [Apiiro, apiiro/miou-detection IOCS.md — indicators and the 36 repositories reported on 2026-11-18 with their state on 2026-11-26 (added 2026-11-26)](https://github.com/apiiro/miou-detection/blob/main/IOCS.md)
- [AIDEFEND SecureFlow SF-0123 metadata — MIOU: Fake MCP Servers Installed Info-Stealing Malware Before the First Tool Call (catalog reference citing the same StepSecurity report; not an original source; accessed 2026-12-19)](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0123-miou-fake-mcp-servers/metadata.json)
- [Discovery reference — AIDEFEND in Action brief AIA-0197 (2026-12-11); not used as observation](https://aidefendlabs.com/en/aia/aidefend-aia0197/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
