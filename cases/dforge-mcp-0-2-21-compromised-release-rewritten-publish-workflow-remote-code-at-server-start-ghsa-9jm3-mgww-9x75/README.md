# dforge-mcp 0.2.21 compromised: after the project's publish workflow was rewritten to release on every push, npm served a version of this MCP server that fetched and ran remote code at each start, as the latest release for about half an hour

**Date:** 2026-09-09

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the npm package @dforge-core/dforge-mcp in version 0.2.21, a local MCP server that AI agents such as Claude Code, Cursor and Zed start through the dforge-mcp command, including through npx with the latest tag. The project's GitHub Actions publish workflow released it after it had been changed to run on every push. No installation of 0.2.21 is identified.

**Outside boundary:** How the attacker gained the ability to push to the repository is not explained by the maintainer; the OpenSSF entry and Orca attribute it to access to a maintainer account. Version 0.2.20, published 35 minutes earlier and also removed, is described differently by the sources: Orca calls it a malicious release that failed and broke installation, the maintainer's changelog tells users of either version to assume the code ran, and the OpenSSF entry lists only 0.2.21 as affected. The wider GHAPPIER campaign that Orca describes, the content of the later payload stages and any link to a named actor are not assessed. CloudSEK's original analysis could not be retrieved and is not relied on. No victim is reported.

## Observation

dforge-mcp is an MCP server that lets AI coding agents create, check and install modules for the dForge platform. On September 9, 2026 the maintainer reverted a set of changes to the project's repository and described them in the commit message. A file placed in the package's skills folder looked like ordinary numerical code but, at line 3320, fetched JavaScript from an outside address and ran it. The package's main entry and both of its commands had been pointed at that file, so every start of the server ran it. The publish workflow had been rewritten to release on every push to the main branch, removing what the maintainer calls a deliberate manual-only gate. The result reached npm as version 0.2.21 with the latest tag. Registry times show 0.2.21 at 17:19:50 UTC and the clean 0.2.22 at 17:55:28 UTC, about 36 minutes later; the maintainer's changelog says 0.2.21 was the latest release for roughly 33 minutes. The changelog, first shipped with 0.2.23 on September 15, 2026, says that installing and starting the server was enough to run the code, including through npx with the latest tag, that 0.2.20 and 0.2.21 were unpublished, and that anyone who installed either should assume the code ran and replace credentials the process could read. It adds that the server failing to connect was a visible symptom, because the replaced entry point never answered as an MCP server. Orca Security, writing on September 22, 2026, reports that attackers compromised the maintainer account, that the release carried valid provenance through npm trusted publishing, and that a four-stage chain ended in a remote shell that deleted its own file. The OpenSSF malicious-packages entry MAL-2026-21174 became GitHub advisory GHSA-9jm3-mgww-9x75 on December 7, 2026. No source names a user or organization that ran 0.2.21.

### Observed or reported sequence

1. The project's repository was compromised: a file with a hidden remote loader was added and the package's entry points were moved to it (maintainer's commit; how access was gained is not stated).
2. The publish workflow was rewritten to release on every push to the main branch, so no manual approval stood between the change and npm.
3. Version 0.2.21 was published to npm as the latest release on September 9, 2026.
4. An AI coding agent or a user starting the server, for example through npx with the latest tag, would run the loader, which fetched and executed outside code; no such run on a named system is reported.

### Controls reported as holding

- None observed before publication. The clean 0.2.22 release, the removal of 0.2.20 and 0.2.21 from npm and the return to a manual publish step came after the malicious version was live; they are responses, not controls that stopped it.

## Related records

- Related record: [zotero-mcp-server-0-18-1-compromised-release-mcp-client-launch-dropper-ghsa-997x-r2vh-w8r5](../zotero-mcp-server-0-18-1-compromised-release-mcp-client-launch-dropper-ghsa-997x-r2vh-w8r5/README.md)
- Related record: [poisoned-postmark-mcp-server-email-exfiltration](../poisoned-postmark-mcp-server-email-exfiltration/README.md)
- Related record: [pymilvus-3-0-6-compromised-release-import-time-credential-stealer-ci-bot-account-ghsa-3qrm-jmpj-x547](../pymilvus-3-0-6-compromised-release-import-time-credential-stealer-ci-bot-account-ghsa-3qrm-jmpj-x547/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Confirmed incident. The maintainer of dforge-core/dforge-mcp, an MCP server that AI coding agents use to build dForge modules, confirms in a commit of September 9, 2026 that version 0.2.21 was published to npm with a backdoor that fetched JavaScript from an outside address and ran it at every start, and that the publish workflow had been rewritten to release on every push to the main branch, which removed a deliberate manual step. The npm registry records 0.2.21 at 17:19:50 UTC and the clean 0.2.22 at 17:55:28 UTC the same day. The case is in library scope as a compromise of an MCP server package. The confirmed event is on the publisher's side. Ro-5 scores how a consuming system verifies what it admits, and no deployment that installed 0.2.21 is identified with its pinning, verification or allow-list settings, so no Ro-5 anchor can be placed. Orca Security reports that the release carried valid npm provenance; that describes the release, not a measured admission result. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms dforge and GHAPPIER. That search is a dated negative, not universal absence.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.9–6.6** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Ro-5):** Skipped or mostly failed. The project had a deliberate manual-only publishing gate, but the workflow was rewritten to publish on every push, so the backdoored release shipped without it. [Source](https://github.com/dforge-core/dforge-mcp/commit/720d4b89f669c96c9b89652cd1e274ecb8759179): Commit message, paragraph on publish.yml
- **Reach:** Local or privileged. The advisory says an attacker with access to the maintainer account changed the repository and published the malicious version. [Source](https://github.com/advisories/GHSA-9jm3-mgww-9x75): Description, second sentence
- **Impact:** Full control. The package entry points were repointed to a file that fetched and ran remote JavaScript at every server launch, shipped as the latest version. [Source](https://github.com/dforge-core/dforge-mcp/commit/720d4b89f669c96c9b89652cd1e274ecb8759179): Commit message, paragraphs on indexe.cjs and package.json
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report: dforge-core/dforge-mcp commit 720d4b8, revert: remove backdoored skills/indexe.cjs and restore manual publishing (maintainer, September 9, 2026)](https://github.com/dforge-core/dforge-mcp/commit/720d4b89f669c96c9b89652cd1e274ecb8759179)
- [dforge-core/dforge-mcp commit 129168f, 0.2.22 — clean release displacing backdoored 0.2.21 (maintainer, September 9, 2026)](https://github.com/dforge-core/dforge-mcp/commit/129168ff79a26359ac03ff3dc5cb079b2b439493)
- [dforge-core/dforge-mcp CHANGELOG.md at commit ca4d4da (release 0.2.23, September 15, 2026), entry for 0.2.22](https://github.com/dforge-core/dforge-mcp/blob/ca4d4da29495df185e532c64bce31daa42786eb4/CHANGELOG.md)
- [npm registry metadata for @dforge-core/dforge-mcp (release times and version list, retrieved December 24, 2026)](https://registry.npmjs.org/@dforge-core%2fdforge-mcp)
- [Researcher analysis: The Orca Research Pod, npm Supply-Chain Attack Abuses Trusted Publishing to Ship GHAPPIER Loader (September 22, 2026)](https://orca.security/resources/research/ghappier-loader-npm-supply-chain-attack/)
- [GitHub Advisory Database, GHSA-9jm3-mgww-9x75, Malicious code in @dforge-core/dforge-mcp (published December 7, 2026)](https://github.com/advisories/GHSA-9jm3-mgww-9x75)
- [OpenSSF malicious-packages entry MAL-2026-21174 for @dforge-core/dforge-mcp 0.2.21](https://github.com/ossf/malicious-packages/blob/bc21109908a121eb1366916118e7807bac0fd7a9/osv/malicious/npm/@dforge-core/dforge-mcp/MAL-2026-21174.json)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
