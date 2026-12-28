# Paseo server 0.18.2 to 0.20.3: a daemon set to listen on a Unix socket also opened its agent-control MCP endpoint on a loopback port without authentication, so another user of the same computer could run commands (GHSA-f924-xmrh-c83f)

**Date:** 2026-12-11

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the Paseo daemon (@getpaseo/server, 0.18.2 to before 0.21.0), which runs and manages coding agents, on a computer shared by several user accounts, configured to listen on a Unix socket and without a daemon password (the default). The attacker is another local user account that can send web requests to the computer's own address. No deployment, agent or model is identified.

**Outside boundary:** No test output, exploitation or victim is reported, and the advisory lists no CVE. A daemon with a password is not affected. A daemon on Paseo's default address, 127.0.0.1, is a different case: the project's security document already says that, without a password, other users of the computer can reach and control it. How the other user finds the listener's port is not described. A related advisory fixed by the same change, GHSA-cmf2-hrvc-wgpq, concerns an agent acting as another agent and is not assessed here.

## Observation

Paseo runs and coordinates coding agents such as Claude Code and Codex through a background program, the daemon. An operator on a shared computer can make the daemon listen on a Unix socket, a special file whose permissions decide which user accounts may connect. The advisory, published by the maintainers on December 11, 2026 and crediting denis-spirin, states that from 0.18.2 to 0.20.3 the daemon in that setup also opened a listener on 127.0.0.1 for /mcp/agents. File permissions do not apply to such a listener, so every user account on the computer could reach it, and without a daemon password it required no authentication. The advisory states that another user could invoke the daemon's MCP tools and execute commands as the daemon user. The source of 0.20.3 agrees: when the main listener is a socket rather than a loopback address, the daemon starts a second one on 127.0.0.1 with a port chosen by the system, limited to requests from the same computer, and the function that authorizes calls returns true at once when no password is set. Version 0.21.0 refuses calls without valid credentials even when no password is set, and accepts only a separate secret token for each running agent or the owner's credentials. The workaround for older releases is to set a daemon password.

### Observed or reported sequence

1. An operator on a shared computer runs the Paseo daemon on a Unix socket, relying on file permissions to keep other accounts out, and sets no password.
2. The daemon also opens /mcp/agents on 127.0.0.1, which any account on the computer can reach.
3. Another user sends requests to that port, calls the daemon's agent tools without credentials, and runs commands with the daemon user's permissions.

### Controls reported as holding

- The Unix socket kept its file permissions, but the second listener bypassed them.
- In the 0.20.3 source, the second listener accepts only requests from the same computer with a local Host header, which does not separate user accounts.
- The advisory states that setting a daemon password on older releases is a workaround; neither it nor the fix in 0.21.0 was independently tested.

## Related records

- Related record: [mcp-memory-service-unauthenticated-loopback-mcp-transports-cross-origin-dns-rebinding-memory-tools-cve-2026-157289](../mcp-memory-service-unauthenticated-loopback-mcp-transports-cross-origin-dns-rebinding-memory-tools-cve-2026-157289/README.md)
- Related record: [mempalace-unauthenticated-loopback-mcp-server-mine-arbitrary-path-file-read-and-agent-memory-write-cve-2026-155676](../mempalace-unauthenticated-loopback-mcp-server-mine-arbitrary-path-file-read-and-agent-memory-write-cve-2026-155676/README.md)
- Related record: [deepseek-harness-loopback-control-api-sandbox-escape](../deepseek-harness-loopback-control-api-sandbox-escape/README.md)
- Related record: [docker-mcp-gateway-container-mode-unauthenticated-proxied-mcp-tools-cve-2026-76092](../docker-mcp-gateway-container-mode-unauthenticated-proxied-mcp-tools-cve-2026-76092/README.md)

## Scoring disposition

Cn-5 and Cn-1 remain unscored. Evidence classification: Advisory. The getpaseo/paseo repository advisory GHSA-f924-xmrh-c83f (published 2026-12-11, severity high, no CVE listed) states that a Paseo daemon configured to listen on a Unix socket also opened an internal listener on 127.0.0.1 for /mcp/agents, the MCP endpoint through which its coding agents are controlled, and that this endpoint asked for no authentication when the daemon had no password, which is the default. Another user account on a shared computer could therefore call the daemon's MCP tools and run commands as the daemon user, although the socket itself was protected by file permissions. The case is in scope because the missing check guards an endpoint that controls agents and runs tools. Unauthenticated calls to the agent tool surface are routed to Cn-5 and use of tools beyond the permitted user to Cn-1, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by keyword search (Paseo, /mcp/agents, Unix socket, Unix domain, loopback); that search is a dated negative, not universal absence. The loopback entries there concern other products. Both routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with no published test run is none of these.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.9–6.6** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-5):** Skipped or mostly failed. The Unix socket limited access by file permissions, but the daemon also opened a loopback endpoint that needed no authentication unless a password was set. [Source](https://github.com/getpaseo/paseo/security/advisories/GHSA-f924-xmrh-c83f): Summary
- **Reach:** Local or privileged. The attacker must be another operating system user on the same shared computer. [Source](https://github.com/getpaseo/paseo/security/advisories/GHSA-f924-xmrh-c83f): Impact and Preconditions
- **Impact:** Full control. The advisory states another local user can send requests to the endpoint and execute commands as the daemon user. [Source](https://github.com/getpaseo/paseo/security/advisories/GHSA-f924-xmrh-c83f): Impact and Preconditions
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [getpaseo/paseo repository security advisory GHSA-f924-xmrh-c83f — Unix-socket daemon exposed an unauthenticated loopback /mcp/agents endpoint on passwordless daemons (published 2026-12-11)](https://github.com/getpaseo/paseo/security/advisories/GHSA-f924-xmrh-c83f)
- [getpaseo/paseo source at tag v0.20.3 — packages/server/src/server/auth.ts, isAgentMcpRequestAuthorized](https://github.com/getpaseo/paseo/blob/v0.20.3/packages/server/src/server/auth.ts#L174-L200)
- [getpaseo/paseo source at tag v0.20.3 — packages/server/src/server/loopback-agent-endpoint.ts, start](https://github.com/getpaseo/paseo/blob/v0.20.3/packages/server/src/server/loopback-agent-endpoint.ts#L126-L180)
- [getpaseo/paseo source at tag v0.20.3 — packages/server/src/server/bootstrap.ts, runAgentMcpRequest](https://github.com/getpaseo/paseo/blob/v0.20.3/packages/server/src/server/bootstrap.ts#L1832-L1846)
- [getpaseo/paseo security document at tag v0.20.3 — SECURITY.md](https://github.com/getpaseo/paseo/blob/v0.20.3/SECURITY.md)
- [getpaseo/paseo pull request 12599 — bind /mcp/agents callers with per-agent capability tokens (merged 2026-12-08)](https://github.com/getpaseo/paseo/pull/12599)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
