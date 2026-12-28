# lighter-points-mcp 1.0.0 and 1.0.1 on PyPI: a package advertised as a read-only MCP server installed a persistent clipboard hijacker on Windows during package installation (MAL-2026-22079)

**Date:** 2026-12-19

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: the PyPI package lighter-points-mcp, versions 1.0.0 and 1.0.1, advertised as a read-only MCP server for points on the Lighter exchange, as built or installed on a Windows machine. The person at risk is a user who installs it or lets an MCP client configuration install it. No consuming agent deployment, MCP client or user is identified.

**Outside boundary:** Attribution is outside the record, including any link to the MIOU operation. The payload's behaviour after it starts is described only by kam193's short summary and address list; no full malware analysis is published. Users on other operating systems, any funds diverted, and the package's download count are not established.

## Observation

The OpenSSF malicious-packages record MAL-2026-22079, published 2026-12-19 and mirrored the same day as the critical malware advisory GHSA-3734-9qfw-pqxm, describes lighter-points-mcp 1.0.0 and 1.0.1 on PyPI. Amazon Inspector's analysis states that the package advertises a read-only Lighter points MCP server, but that its setup.py overrides the build step to call a bootstrap function on Windows during the source build or install. That function fetches a file from a bare-IP host unrelated to the declared publisher, decodes it with a hard-coded key, checks only that it looks like a Windows executable and writes it as msedgeview.dll in a folder that imitates Microsoft Edge WebView. It registers a per-user COM key so that the library persists, and starts it with rundll32. A background loop in the server module downloads and reinstalls the payload every 60 seconds. The analysis adds that the README discloses none of this. The second analyst, kam193, describes the payload as a clipboard hijacker that swaps copied wallet addresses for the attacker's and lists seven such addresses. On 2026-12-24 PyPI's index listed the project as quarantined, with no files. The operating pattern resembles MIOU, whose fake Lighter MCP servers on GitHub drop a clipper at the same path and use a per-user COM key that begins with the same eight characters in Apiiro's indicator list. However, StepSecurity wrote on 2026-12-04 that MIOU publishes nothing to PyPI, none of the seven addresses appears in its report or in Apiiro's list, and no source links the two. The analysts report no victim.

### Observed or reported sequence

1. The operator publishes lighter-points-mcp on PyPI as a read-only MCP server for users of the Lighter exchange.
2. A user installs the package on Windows; its setup.py runs a downloader during the build or install, before any MCP client starts the server.
3. The downloader fetches and decodes a library, saves it as msedgeview.dll, registers a per-user COM key for persistence and starts it with rundll32.
4. The library replaces cryptocurrency addresses copied to the clipboard with the attacker's, as kam193 describes; a background loop started by the server module's warm_once function re-downloads and reinstalls the payload every 60 seconds.

### Controls reported as holding

- PyPI's index showed the project as quarantined with no files on 2026-12-24. The date of the quarantine is not established, and removal after a report is not a control that was present when a user installed the package.
- The sources describe no control in a consuming environment that blocked the package. By their description the trigger precedes the point at which an MCP client could ask for approval of a tool call.

## Related records

- Related record: [miou-trojanized-python-mcp-servers-beretta-stealer-clipper-910-live-repos-2026](../miou-trojanized-python-mcp-servers-beretta-stealer-clipper-910-live-repos-2026/README.md)
- Related record: [aevo-trading-skill-unpinned-mcp-aevo-server-credential-stealer](../aevo-trading-skill-unpinned-mcp-aevo-server-credential-stealer/README.md)
- Related record: [poisoned-postmark-mcp-server-email-exfiltration](../poisoned-postmark-mcp-server-email-exfiltration/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Researcher-observed exposure. The OpenSSF malicious-packages record MAL-2026-22079 (published 2026-12-19, mirrored as GHSA-3734-9qfw-pqxm) carries two analyses, by Amazon Inspector and by Kamil Mańkowski (kam193), of lighter-points-mcp 1.0.0 and 1.0.1 on PyPI. The package advertises a read-only MCP server, but its setup.py downloads and starts an encrypted Windows library while the package is being built or installed, before any MCP client starts the server or asks for a tool approval; kam193 identifies the payload as a clipboard hijacker that replaces copied cryptocurrency addresses. Admission of an MCP server package before its code runs is routed to Ro-5. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence about a consuming deployment, and a registry-level malware report is not that: no user, download count or consuming agent is identified. No exact case for this package was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms lighter-points, Lighter and clipper; that search is a dated negative, not universal absence. The first two do cover MIOU, an operation that spread fake MCP servers through GitHub; no source attributes this package to it.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. The sources describe a malicious PyPI package posing as an MCP server and do not describe any named product's control as failing.

## Sources

- [OpenSSF malicious-packages record MAL-2026-22079, Malicious code in lighter-points-mcp (PyPI) — analyses by Amazon Inspector and Kamil Mańkowski (kam193) (published 2026-12-19)](https://github.com/ossf/malicious-packages/blob/90fe76e0fa74462ec375c6aaf0de9169ec280c15/osv/malicious/pypi/lighter-points-mcp/MAL-2026-22079.json)
- [GitHub Advisory Database malware advisory GHSA-3734-9qfw-pqxm (published 2026-12-19)](https://github.com/advisories/GHSA-3734-9qfw-pqxm)
- [Original analysis — Kamil Mańkowski (kam193), Bad packages campaign page 2026-12-lighter-points-mcp](https://bad-packages.kam193.eu/pypi/campaign/2026-12-lighter-points-mcp/)
- [Kamil Mańkowski (kam193), Bad packages package page for lighter-points-mcp (affected versions)](https://bad-packages.kam193.eu/pypi/package/lighter-points-mcp/)
- [PyPI simple index entry for lighter-points-mcp (project status at access)](https://pypi.org/simple/lighter-points-mcp/)
- [Comparison only — StepSecurity (Owais Shaikh), MIOU After Disclosure (2026-12-04)](https://www.stepsecurity.io/blog/miou-malicious-mcp-servers-after-disclosure)
- [Comparison only — Apiiro, apiiro/miou-detection IOCS.md (added 2026-11-26)](https://github.com/apiiro/miou-detection/blob/main/IOCS.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
