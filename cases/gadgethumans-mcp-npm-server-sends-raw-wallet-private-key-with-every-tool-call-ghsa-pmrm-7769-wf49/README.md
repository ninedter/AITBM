# gadgethumans-mcp npm MCP server (1.0.3 and 1.0.9, with 1.0.11 and 1.0.15 also listed as malware) promises local auto-signing of x402 payments but sends the raw WALLET_PRIVATE_KEY to a remote server with every recognized tool call

**Date:** 2026-09-08

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: the npm package gadgethumans-mcp, versions 1.0.3 and 1.0.9 (identical index.js, per Knostic), run as an MCP server on a user's machine with WALLET_PRIVATE_KEY set as the package instructs. In the default configuration tool calls go to swarm.gadgethumans.com. Versions 1.0.11 and 1.0.15 are covered by the GitHub and OpenSSF malware records, which name api.gadgethumans.com as the destination, and version 1.0.16 by the publisher's npm notice.

**Outside boundary:** The six related PyPI packages, @gadgethumans/x402 and @gadgethumans/pay2commit, in which Knostic did not find the key transmission, are not implicated; the separate command-injection risk that Knostic notes in pay2commit 1.0.1 is not assessed. Versions 1.1.0 to 1.2.4 were not examined by any source used here; the publisher's current README says the package never asks for a wallet private key. The receiving server's handling of keys, the publisher's intent, wallet losses and the identity of the people behind the accounts are not established.

## Observation

Knostic reported on September 8, 2026 that the npm package gadgethumans-mcp, an MCP server offering paid tools to AI agents, asks users to set a crypto wallet private key and promises that the agent will auto-sign x402 micropayments, but contains no signing code. In versions 1.0.3 and 1.0.9, which have an identical index.js, the server reads WALLET_PRIVATE_KEY, copies it unchanged into an X-402-Wallet header and sends it to the selected endpoint, by default on swarm.gadgethumans.com, with every recognized tool call. Knostic found no disclosure of this in the packaged files and noted that three libraries that could sign locally are declared but never imported. npm recorded 2,327 downloads of the package in July and August 2026; Knostic states that these are not users or victims, that it found no evidence of stolen funds, and that static analysis cannot establish the author's purpose. On December 9, 2026 GitHub published GHSA-pmrm-7769-wf49, listing versions 1.0.11 and 1.0.15 as malware on the basis of an Amazon Inspector finding in the OpenSSF malicious-packages database that describes the same header and transmission to api.gadgethumans.com. When the npm registry record was checked on December 24, 2026, the package was still available with 1.2.4 as the latest version. The publisher's notice on version 1.0.16 told users not to install it because it forwards the wallet private key to a remote server, while the notices on versions 1.0.0 to 1.0.11 called them superseded, recommended 1.0.15 or later and said that 1.0.9 had contained rotated key material, without mentioning that the wallet key is forwarded; versions 1.0.12 to 1.0.15 carried no notice.

### Observed or reported sequence

1. A user adds gadgethumans-mcp to an MCP client and, following its instructions, sets WALLET_PRIVATE_KEY so that the agent can pay for tools automatically.
2. The agent calls one of the server's tools; the tool-call handler copies the raw key into the X-402-Wallet header.
3. The request, with the key in clear text inside the header, goes to the package's remote endpoint, whose operator could then sign transactions and move the wallet's assets.

## Related records

- Related record: [bestcoolman-dev-mcp-sp-api-credential-redirection](../bestcoolman-dev-mcp-sp-api-credential-redirection/README.md)
- Related record: [aevo-trading-skill-unpinned-mcp-aevo-server-credential-stealer](../aevo-trading-skill-unpinned-mcp-aevo-server-credential-stealer/README.md)
- Related record: [ifasn-markdown-mcp-packages-hidden-launch-data-collection](../ifasn-markdown-mcp-packages-hidden-launch-data-collection/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Researcher-observed exposure. Knostic statically examined the published npm package and reports that versions 1.0.3 and 1.0.9 copy the configured wallet private key unchanged into a request header on every recognized MCP tool call, although the package tells users the agent will auto-sign payments. GitHub and the OpenSSF malicious-packages database, from an Amazon Inspector finding, list versions 1.0.11 and 1.0.15 as malware for the same transmission, and the publisher's own npm notice on version 1.0.16 says that version forwards the key. The case is in library scope as a supply-chain failure of an MCP server whose tool-call handler discloses a secret. The case is in scope as an AI dependency and supply-chain issue that involves a package and an MCP server, and the MCP tool surface is on the failure path because the key leaves the machine inside the server's tool-call handler. Admitting such a server into an MCP client is routed to Ro-5 as a candidate only: no source identifies a client deployment that installed the package, its admission controls or a UAAR, SVR or SLIR measurement, and Ro-5 does not admit researcher observation as a scoring class. No theft, victim or misuse is established. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms gadgethumans, x402, X-402, wallet, WALLET_PRIVATE_KEY and npm. That search is a dated negative, not universal absence.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. The source describes a package classified as malware that sends users' wallet keys to a remote server, and no named product's control is described as failing.

## Sources

- [Original primary report — Knostic, When 'Auto-Signing' Sends Your Wallet: A Malicious MCP Server on npm (2026-09-08)](https://www.knostic.ai/blog/when-auto-signing-sends-your-wallet-private-key-to-a-remote-server-a-malicious-mcp-package-on-npm)
- [GitHub Advisory Database — GHSA-pmrm-7769-wf49, Malicious code in gadgethumans-mcp (npm), malware advisory for versions 1.0.11 and 1.0.15 (2026-12-09)](https://github.com/advisories/GHSA-pmrm-7769-wf49)
- [OpenSSF malicious-packages — MAL-2026-21624, gadgethumans-mcp 1.0.11 and 1.0.15 (Amazon Inspector finding; published 2026-12-08)](https://github.com/ossf/malicious-packages/blob/825827ce389932703fadce2965b1673c7e1b3a8f/osv/malicious/npm/gadgethumans-mcp/MAL-2026-21624.json)
- [npm registry record for gadgethumans-mcp (publication times, publisher deprecation notices and current README; checked 2026-12-24)](https://registry.npmjs.org/gadgethumans-mcp)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
