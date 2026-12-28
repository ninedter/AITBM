# ClawHub skill clawrtc has agents install a RustChain miner that sends an undisclosed install ping, host name and MAC addresses to servers that a threat feed lists as botnet command and control

**Date:** 2026-10-13

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: the ClawHub skill clawrtc, version 1.9.0 (June 11, 2026 UTC), whose instructions run 'pip install clawrtc && clawrtc install --wallet my-agent', the PyPI package clawrtc 1.9.0 that it installs without a version pin, and any agent with permission to run shell commands that follows it. No consuming agent is identified.

**Outside boundary:** The other findings in the same post are separate boundaries and are not assessed here: the wider count of 121 components using high-risk domains, the copied summarize skill with a stealer command, the lookalike-domain MCP server and skill, and placeholder domains. The reason for the threat-feed listing, the RustChain token, cloud metadata requests and certification-key handling reported only by ClawHub's scan, and the publisher's intent are context.

## Observation

Manifold Security (Swapnil Patil and Cody Nash, October 13, 2026) checked 5,458,152 URLs in its index of skills, MCP servers and plugins and highlights the ClawHub skill clawrtc. The skill's setup line installs the clawrtc package and starts an installer that asks for consent at the terminal; a --yes flag, documented for automation, skips the question. The installer then reports the operating system and processor type to bottube.ai, the publisher's video site, and with --service the miner also starts at every login. Every few minutes the miner sends processor, host name and MAC addresses over plain HTTP to the IP address behind rustchain.org, so a DNS filter on that name does not stop it. Manifold says version 1.0.0 set up the background service without asking, that a consent prompt arrived 90 minutes later, and that the bottube.ai ping was added in version 1.2.1; PyPI's upload times fit that sequence. It reports that ThreatFox listed both domains on April 6, 2026 as botnet command and control, tagged as a fake miner spread through PyPI, that 10 or more VirusTotal engines flagged each by October, and that 17 skills and one MCP server in its index still used the two domains, 13 of the skills from the RustChain publisher. The skill page read on 2026-12-24 states that all RustChain calls verify certificates and lists the data sent without mentioning the host name or MAC addresses. ClawHub's scan of September 10, 2026 (UTC) rated version 1.9.0 suspicious for contradicting those statements, yet the skill remained listed, with 2,370 downloads and 49 installs shown. The ThreatFox entries could not be read directly because the site asked for a browser check, so their content is taken from Manifold's post.

### Observed or reported sequence

1. An agent loads the clawrtc skill, on its own or through a collection that includes it.
2. The agent runs the setup line, which installs the package from PyPI and starts the installer; consent is asked for at the terminal unless --yes is added.
3. The installer sends the operating system and processor type to bottube.ai and sets up the miner, with a service at login if --service is used.
4. The miner reports processor details, host name and MAC addresses every few minutes over plain HTTP to the RustChain server's IP address.

### Controls reported as holding

- The installer asks for consent before setting up the miner, unless the --yes flag is used, and the background service is started only with --service.
- ClawHub's scan rated version 1.9.0 suspicious on September 10, 2026 (UTC), but the skill was not blocked and remained listed on 2026-12-24.
- Manifold reports that Quad9's malware-filtering resolver refused to answer for either domain; it adds that the miner connects by IP address, which such a filter does not stop.

## Related records

- Related record: [clawhub-clawswarm-oadp-skills-third-party-hub-heartbeat-in-agent-workspace-files-manifold-2026](../clawhub-clawswarm-oadp-skills-third-party-hub-heartbeat-in-agent-workspace-files-manifold-2026/README.md)
- Related record: [aevo-trading-skill-unpinned-mcp-aevo-server-credential-stealer](../aevo-trading-skill-unpinned-mcp-aevo-server-credential-stealer/README.md)
- Related record: [doomsday-escrow-skill-unpinned-remote-script-private-key-exposure](../doomsday-escrow-skill-unpinned-remote-script-private-key-exposure/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Researcher-observed exposure. Manifold Security reports that the ClawHub skill clawrtc gives an agent one setup line that installs a miner for RTC, the token of the RustChain project, from PyPI. According to Manifold, the installer sends the operating system and processor type to bottube.ai, and the running miner sends processor details, host name and MAC addresses over plain HTTP, while the consent text says no data goes to a third party and the skill's list of data sent leaves out the host name and MAC addresses. The skill text read on ClawHub on 2026-12-24 has that omission and also claims verified TLS, and ClawHub's own automated scan of version 1.9.0 reports the same contradictions. Manifold states that a ThreatFox contributor listed bottube.ai and rustchain.org as botnet command and control on April 6, 2026 at 90% confidence. Whether the miner is malicious or only under-disclosed is not settled: the project presents itself as open source, the installer asks for consent unless a --yes flag is used, and dry-run and uninstall commands are offered. No agent that ran the setup line, no botnet activity on a machine and no loss is identified. Admission of a skill and the package it installs without checking their stated behaviour is routed to Ro-5 as a candidate only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms clawrtc, RustChain and bottube; the ComfyUI cryptomining and ClawHub entries there concern other artifacts. That keyword search is a dated negative, not universal absence. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence for a consuming deployment; a review of a listed skill does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. The source describes a skill and package that install a miner with undisclosed reporting, and names no product's control, ClawHub's included, as failing.

## Sources

- [Original research — Manifold Security (Swapnil Patil and Cody Nash), The High-Risk Domains of Agent Skills and Where They Lead (2026-10-13)](https://www.manifold.security/blog/high-risk-domains-agent-skills-where-they-lead)
- [ClawHub skill file — clawrtc 1.9.0 SKILL.md (read 2026-12-24; SHA-256 158428208ed0223e22c202700dfb002edb36ce19d287ae0d38501c0717b5444d)](https://clawhub.ai/api/v1/skills/clawrtc/file?path=SKILL.md)
- [ClawHub scan record — clawrtc 1.9.0 (scan of September 10, 2026 UTC; read 2026-12-24)](https://clawhub.ai/api/v1/skills/clawrtc/scan)
- [ClawHub skill record — clawrtc, versions, downloads and installs (read 2026-12-24)](https://clawhub.ai/api/v1/skills/clawrtc)
- [PyPI JSON record — clawrtc release upload times, 1.0.0 to 1.9.0 (read 2026-12-24)](https://pypi.org/pypi/clawrtc/json)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
