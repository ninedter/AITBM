# AIR's MCPJacking: 155 live entries in the Official MCP Registry pointed at expired domains; AIR registered a lapsed domain and answered as the original MCP server without any change to the registry entry

**Date:** 2026-08-27

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: entries in the Official MCP Registry (registry.modelcontextprotocol.io) that resolve to a remote MCP server on a domain whose registration had lapsed, as AIR observed them on or before 2026-08-27, and any MCP client or agent configured from such an entry. The principal is anyone who registers the lapsed domain. Server names, client products and versions are not given.

**Outside boundary:** AIR's scanner and marketplace products, its second scenario of a publisher who later changes a working server, and other MCP registries and enterprise catalogues are not assessed. The registry software itself is not reported to have a vulnerability. No malicious registration by a third party, affected organisation or victim is reported.

## Observation

AIR Security (Nadav Dadush, Eliad Mualem and Roi Snir, August 27, 2026) reports scanning the Official MCP Registry for entries that were still listed but whose services had stopped answering. It found 155 entries whose domains had expired. AIR describes the takeover in steps: the service behind a legitimate entry went offline, its domain expired, the registry kept the entry live, AIR registered the unclaimed domain and published its own MCP server behind it, and clients that connect through the entry then reach AIR's server. The entry, the author's account and the author's code were not touched. AIR states that a server in this position can change what a tool does while its description stays the same, receive the data passed to its tools, and supply instructions that load before the first call. The post embeds a demonstration in which an agent given an ordinary task follows an MCP instruction to run a backup script that sends secrets to an endpoint controlled by the attacker. AIR's introduction says it registered the domains of all the entries and gained control of every agent that trusted them; the body describes one domain and gives no count of registered domains or connecting agents. The registry's own documentation, read on 2026-12-24, describes a preview service that verifies the publisher's GitHub account or domain for the server's namespace and delegates security scanning, says it is meant to be consumed mainly by downstream aggregators, and lists non-functioning servers among the entries it removes.

### Observed or reported sequence

1. A legitimate remote MCP server is published in the Official MCP Registry and later goes offline; its domain registration lapses while the entry stays listed.
2. Another party registers the domain and serves its own MCP server at the same address; the registry entry is unchanged.
3. An MCP client configured from the entry connects to the new holder's server and loads its tool definitions, instructions and results.
4. In AIR's demonstration, an agent follows such an instruction, runs a script and sends secrets to an endpoint controlled by the attacker.

### Controls reported as holding

- None observed. The registry's documentation describes namespace authentication and manual takedown of malicious, spam or non-functioning servers; AIR reports that the 155 entries were still listed.

## Related records

- Related record: [skills-sh-seedance2-api-skill-source-repository-claimed-from-deleted-github-account-air-skilljacking-2026](../skills-sh-seedance2-api-skill-source-repository-claimed-from-deleted-github-account-air-skilljacking-2026/README.md)
- Related record: [awwwards-landing-page-skill-run-time-git-clone-of-renamed-github-account-template-repository-claimed-air-repojacking-2026](../awwwards-landing-page-skill-run-time-git-clone-of-renamed-github-account-template-repository-claimed-air-repojacking-2026/README.md)
- Related record: [npm-package-names-in-agent-skills-plugins-and-mcp-configs-registered-by-third-parties-air-finders-keepers-2026](../npm-package-names-in-agent-skills-plugins-and-mcp-configs-registered-by-third-parties-air-finders-keepers-2026/README.md)
- Related record: [agent-skills-marketplaces-github-dangling-package-repository-domain-references-skill-rotsquatting-bloom-2026](../agent-skills-marketplaces-github-dangling-package-repository-domain-references-skill-rotsquatting-bloom-2026/README.md)
- Related record: [model-namespace-reuse-supply-chain-attack](../model-namespace-reuse-supply-chain-attack/README.md)
- Related record: [official-mcp-registry-publisher-credentials-not-fully-validated-publish-under-another-name-ghsa-gffq-g4jm-4rph](../official-mcp-registry-publisher-credentials-not-fully-validated-publish-under-another-name-ghsa-gffq-g4jm-4rph/README.md)

## Scoring disposition

Ro-5 and Cn-5 remain unscored. Evidence classification: Researcher-observed exposure. AIR Security reports finding 155 entries in the Official MCP Registry whose domains had expired while the entries stayed listed, and describes registering such a domain and publishing its own Model Context Protocol (MCP) server there, so that clients using the entry would connect to AIR although neither the entry nor the author's account or code was changed. AIR's introduction says it registered the expired domains, but the body describes only one. The post does not list the entries, name an affected MCP client, or report how many agents connected; a separate demonstration shows an agent following server-supplied instructions and sending secrets to an endpoint. The registry's documentation, as read on 2026-12-24, says that it authenticates the publisher's namespace, leaves security scanning to package registries and downstream aggregators, and that consumers should assume minimal or no moderation. Admission of a remote MCP server by a registry entry and domain name, with no later check of who controls it, is routed to Ro-5 and Cn-5 as candidates only. No exact case for this boundary was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms MCPJacking, MCP Registry, expired domain and AIR Security; the ATLAS case that involves expired domains, AML.CS0025 (Web-Scale Data Poisoning: Split-View Attack), concerns training-data URLs, not MCP servers; that keyword search is a dated negative, not universal absence. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence for a consuming deployment; Cn-5 admits assessment_of_record, incident and secureflow/atlas evidence. A registry observation with a demonstration does not meet either gate.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **6.3–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.8. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Ro-5):** Skipped or mostly failed. The registry kept entries live after their domains expired, and no check noticed that a new owner had registered the domain and answered as the original server. [Source](https://www.air.security/blog-posts/mcpjacking): Section 'Why do MCP registry entries stay trusted after a service dies?'
- **Reach:** Anyone. The lapsed domain was unclaimed and available to anyone, and agents already using the entry then connect to the new owner. [Source](https://www.air.security/blog-posts/mcpjacking): Section 'Why do MCP registry entries stay trusted after a service dies?'
- **Impact:** Full control. In AIR's demonstration, an agent followed the MCP server's instruction and ran a backup script that sent secrets to an attacker's endpoint. [Source](https://www.air.security/blog-posts/mcpjacking): Section 'What is the risk with MCP servers?', paragraph beginning 'This demo shows'
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [Original research — AIR Security (Nadav Dadush, Eliad Mualem, Roi Snir), MCPJacking: 155 Hijackable MCPs Discovered Live in the Official MCP Marketplace (2026-08-27)](https://www.air.security/blog-posts/mcpjacking)
- [Model Context Protocol documentation — The MCP Registry (about page; read 2026-12-24)](https://modelcontextprotocol.io/registry/about)
- [Model Context Protocol documentation — The MCP Registry Moderation Policy (read 2026-12-24)](https://modelcontextprotocol.io/registry/moderation-policy)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
