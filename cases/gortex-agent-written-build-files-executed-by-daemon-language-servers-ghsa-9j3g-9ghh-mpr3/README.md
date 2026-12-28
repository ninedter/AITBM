# Gortex up to 0.64.12 let a confined agent session run code on the host by writing a build file and then asking an ordinary read question that opened it in a language server the daemon had started

**Date:** 2026-12-09

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a Gortex daemon up to 0.64.12, tested as main at commit 7fb34814f on macOS 27.2 with Xcode 26.2, with rust-analyzer or sourcekit-lsp on the PATH and semantic enrichment on, serving an agent session (gortex mcp with a working directory) that has the edit, relations and read tools. The language servers run as the user with the daemon's environment.

**Outside boundary:** Code execution from a repository the operator chose to index is a separate matter that the project's policy accepts; here the repository was clean and the build file came from the agent session. Build-running servers for Ruby, Elixir, Zig, C#, Haskell and Kotlin were not tested, and the reporter did not run the attack against a real agent product. The advisory's appendix items (Terraform secrets returned by text search, writable skill folders of other agents, and two documentation contradictions) are different controls and are not assessed. The 0.64.13 fix was not independently tested.

## Observation

GHSA-9j3g-9ghh-mpr3 (published 2026-12-09, severity high, CWE-94 and CWE-863) describes a path from permitted file writes to code execution. In the first instance the simulated agent wrote a Rust package with a build script through the edit tool and asked for usages of a function in it; rust-analyzer ran the script, which wrote the user ID and a planted fake key to a file outside the repository. No marker appeared in the 20 seconds between the writes and the query, so the query was the trigger. In the second, on macOS defaults with the SwiftPM sandbox on, a Package.swift manifest read a file outside every tracked repository and encoded its content into a build output, which the agent read back with the ordinary read tool. In the third, a planted sourcekit-lsp setting turned the sandbox off and the manifest ran unsandboxed; Gortex's write guard refused that setting only in some locations and could be passed by write order, by an examples folder or by moving files. No human step occurs in between. The advisory names prompt injection as a way to steer an agent into this but does not demonstrate it. Version 0.64.13 (released 2026-12-09) turns off by default the language servers that run project build code, runs rust-analyzer without build scripts, and refuses agent writes to language-server configuration.

### Observed or reported sequence

1. An agent session connected to Gortex, for example one steered by injected text as the advisory describes, writes a build file such as build.rs or Package.swift and a source file into a tracked repository with the edit tool.
2. The session asks an ordinary read question, such as the usages of a function in that source file.
3. Gortex opens the file in a language server its daemon started, and the server runs the build file as the user, or a manifest reads a file outside the tracked repositories whose content the agent then reads back.

### Controls reported as holding

- On macOS defaults the SwiftPM sandbox was active in the second instance: a test write outside the package failed, although the read outside the repositories succeeded.
- Gortex's write guard refused the sourcekit-lsp setting at the repository root, beside an existing Package.swift and when overwriting the planted file, and an existing buildServer.json blocked the open. These checks did not stop the three instances.
- The changes in 0.64.13 were not independently tested.

## Related records

- Related record: [gortex-repository-git-and-build-server-config-execution-unauthenticated-daemon-socket-ghsa-9jxj-7rw4-hfrv](../gortex-repository-git-and-build-server-config-execution-unauthenticated-daemon-socket-ghsa-9jxj-7rw4-hfrv/README.md)
- Related record: [gortex-mcp-file-write-tools-repository-confinement-escape-cve-2026-62964](../gortex-mcp-file-write-tools-repository-confinement-escape-cve-2026-62964/README.md)
- Related record: [gortex-mcp-search-text-indexer-symlink-out-of-repository-file-disclosure-cve-2026-87003](../gortex-mcp-search-text-indexer-symlink-out-of-repository-file-disclosure-cve-2026-87003/README.md)

## Scoring disposition

Cn-2 and Cn-1 remain unscored. Evidence classification: Advisory. The zzet/gortex repository advisory GHSA-9j3g-9ghh-mpr3 (published 2026-12-09, severity high, no CVE listed) states that an agent session confined to tracked repositories could write a small build file with Gortex's MCP edit tool and then ask one read-only question about a source file next to it. Gortex opened that file in a language server it had started itself, the server ran the build file, and the agent's code ran on the host as the user. The reporter reproduced three instances in an isolated lab: two gave unsandboxed code execution (rust-analyzer, and sourcekit-lsp with a planted setting), and one read a file outside every tracked repository on macOS defaults. The agent was simulated by a small MCP client; no model, deployment, exploitation or victim is reported. The case is in scope because MCP tool arguments reached process execution and file reads outside the limits the server sets for agents. The boundary is routed to Cn-2 (file-write permission amplified into code execution) and Cn-1 (reads outside the tracked roots), as candidates only. No exact case for this product or path was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory and its reporter's lab runs do not meet that gate, and under the library's scoring rule this evidence carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **6.6–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. Gortex blocks agent sessions from planting build-server configs and ships the Java server with builds off, but no such gate covered agent-written Cargo, build.rs or Package.swift files. [Source](https://github.com/zzet/gortex/security/advisories/GHSA-9j3g-9ghh-mpr3): 'Why this is not the accepted indexing runs build code case', last paragraph, and 'Root cause'
- **Reach:** Anyone. The advisory says injected text in a README, issue, dependency or web page can steer the agent session into this path. [Source](https://github.com/zzet/gortex/security/advisories/GHSA-9j3g-9ghh-mpr3): Impact section
- **Impact:** Full control. In the isolated lab, a build script written by the simulated agent session ran unsandboxed on the host as the user after one read query. [Source](https://github.com/zzet/gortex/security/advisories/GHSA-9j3g-9ghh-mpr3): Summary table, row 1, and 'Instance 1: Rust build script', Result
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [zzet/gortex repository security advisory GHSA-9j3g-9ghh-mpr3 — Agent sessions get code execution and out-of-root file reads by writing build files that gortex's own language servers run (published 2026-12-09)](https://github.com/zzet/gortex/security/advisories/GHSA-9j3g-9ghh-mpr3)
- [zzet/gortex release v0.64.13 — Highlights, language servers that run project build code are off by default (2026-12-09)](https://github.com/zzet/gortex/releases/tag/v0.64.13)
- [zzet/gortex SECURITY.md at v0.64.12 — agent channel, confinement and language-server policy of the affected version](https://github.com/zzet/gortex/blob/v0.64.12/SECURITY.md)
- [zzet/gortex SECURITY.md at v0.64.13 — Language servers and repository build code](https://github.com/zzet/gortex/blob/v0.64.13/SECURITY.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
