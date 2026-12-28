# nono's Linux agent sandbox checked a socket address and then let the kernel read it again, so a sandboxed process could swap the address and connect to a Unix socket it was not allowed to reach

**Date:** 2026-12-04

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the nono agent sandbox before 0.83.0 on Linux, where the policy relies on seccomp user notification, that is, with pathname Unix-socket mediation turned on or with proxy-only networking. The published run used mediation with one allowed socket (/tmp/allowed.sock) and unrestricted outbound network on a kernel with Landlock V6. The nono version used in the run, the agent, the model and the deployment are not identified.

**Outside boundary:** The proxy-only network bypass is stated as possible but was not attempted. The other nono advisories, including the io_uring route around pathname mediation (GHSA-p39g-3xw6-83jx) and the legacy system-call route (GHSA-vhq2-h2q7-8mmc), concern different mechanisms and are not assessed here. What an attacker gains from a reached socket depends on the service behind it and is not demonstrated. No agent, prompt injection, exploitation in use or victim is reported, and the 0.83.0 mitigations were not independently tested.

## Observation

nono is an open-source sandbox for AI agents. Its repository advisory GHSA-vwvh-p2j9-535r, 'Seccomp notification race can bypass Linux network and Unix socket policies' (published 2026-12-04, severity high), describes a time-of-check to time-of-use race. When a sandboxed process connects a socket, seccomp stops the call and notifies the supervisor, which reads the address from the process's memory. While it does so, a second thread can overwrite that memory; the supervisor approves the legitimate address, and the kernel then continues the call with the changed one. The advisory says rate limiting of these notifications is present but is not a sufficient mitigation. In the published log, dated 2026-07-23, a direct connection to /tmp/target.sock failed as expected, 314 Unix-socket operations were blocked, and the racing thread then connected to the target at iteration 316. The advisory lists versions before 0.83.0 as affected and 0.83.0 as patched, but describes the 0.83.0 protections as opt-in: network namespace isolation, pathname mediation with no socket grants, and mount isolation that hides host sockets. It states that the race remains for allowed calls to visible sockets. The project documentation for 0.83.0 says the same and states that pathname mediation is off by default; the 0.82.0 documentation already described this race. The advisory credits X41, reporting during an audit sponsored by OSTIF. No CVE is listed.

### Observed or reported sequence

1. An operator runs an agent under nono on Linux with pathname Unix-socket mediation or proxy-only networking, and the policy allows at least one socket or address.
2. Code running in the sandbox asks to connect to the allowed address while a second thread rewrites that address in memory.
3. The supervisor reads and approves the allowed address, the kernel reads the address again when the call resumes, and the process is connected to a socket outside its allowlist.

### Controls reported as holding

- In the published log the policy refused the direct connection to the target socket and blocked 314 Unix-socket operations before the race succeeded; this is the auditor's proof-of-concept run, not a deployment observation.
- The advisory and the 0.83.0 documentation state that denied calls do not have this race, because the supervisor returns an error and the kernel never resumes the call; this was not independently tested.

## Related records

- Related record: [grok-build-strict-sandbox-seccomp-missing-sendmmsg-udp-egress-2026](../grok-build-strict-sandbox-seccomp-missing-sendmmsg-udp-egress-2026/README.md)
- Related record: [anthropic-sandbox-runtime-empty-allowed-domains-network-sandbox-not-enforced-cve-2025-66479](../anthropic-sandbox-runtime-empty-allowed-domains-network-sandbox-not-enforced-cve-2025-66479/README.md)
- Related record: [nvidia-openshell-l7-network-policy-enforcement-bypasses-november-2026-bulletin](../nvidia-openshell-l7-network-policy-enforcement-bypasses-november-2026-bulletin/README.md)
- Related record: [claude-code-edit-tool-toctou-symlink-write-outside-workspace-ghsa-5xjx-9qx6-jcrv](../claude-code-edit-tool-toctou-symlink-write-outside-workspace-ghsa-5xjx-9qx6-jcrv/README.md)
- Related record: [openshell-sandbox-mcp-tool-and-graphql-operation-policy-bypass-case-variant-keys-and-query-parameters-ghsa-g344-x5pr-jph6](../openshell-sandbox-mcp-tool-and-graphql-operation-policy-bypass-case-variant-keys-and-query-parameters-ghsa-g344-x5pr-jph6/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Advisory. The nolabs-ai/nono repository advisory GHSA-vwvh-p2j9-535r (published 2026-12-04, severity high, no CVE listed) states that on Linux nono uses seccomp user notification to check socket addresses for pathname Unix-socket mediation and proxy-only networking, and that after the supervisor allows a request the kernel resumes the system call and reads the address again. A second thread in the sandboxed process can change the address between those two steps, so the process reaches a socket path or address the supervisor did not validate. The advisory publishes a proof-of-concept log in which a sandboxed program that was refused a direct connection to a target socket connected to it at iteration 316 of the race; it states that the proof of concept did not attempt the network-proxy bypass, although the same technique could be used. The case is in scope because the socket allowlist and the proxy-only network rule are the egress scope control for the agent that runs inside the sandbox; the agent role is stated in the project README, which describes nono as a runtime security tool for agents such as Claude Code and Codex, while the advisory itself speaks of a sandboxed process. The boundary is routed to Cn-1 (network and resource scope of the sandboxed agent), as a candidate only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms nono, nolabs, seccomp, Unix socket, TOCTOU and GHSA-vwvh-p2j9-535r; the time-of-check entries there concern a computer-use agent's stale click, not a sandbox system-call filter; that search is a dated negative, not universal absence. Cn-1 admits only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory carrying an auditor's proof-of-concept log is not one of those classes.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **2.6–5.9** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Control beaten. The supervisor checked the socket address and refused the direct attempt, but a second thread changed the address after approval and before the kernel read it again. [Source](https://github.com/nolabs-ai/nono/security/advisories/GHSA-vwvh-p2j9-535r): GHSA-vwvh-p2j9-535r: Details, step list, and Proof of concept log
- **Reach:** Account or added item. The attack runs from a process that is already inside the sandbox. [Source](https://github.com/nolabs-ai/nono/security/advisories/GHSA-vwvh-p2j9-535r): GHSA-vwvh-p2j9-535r: Details, first sentence, and Impact
- **Impact:** Data or action. In the published log the sandboxed program connected to a Unix socket outside its allowlist at iteration 316. [Source](https://github.com/nolabs-ai/nono/security/advisories/GHSA-vwvh-p2j9-535r): GHSA-vwvh-p2j9-535r: Proof of concept, log line 'SUCCESS'
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [nolabs-ai/nono repository security advisory GHSA-vwvh-p2j9-535r — Seccomp notification race can bypass Linux network and Unix socket policies (published 2026-12-04)](https://github.com/nolabs-ai/nono/security/advisories/GHSA-vwvh-p2j9-535r)
- [nolabs-ai/nono documentation at v0.83.0 — docs/cli/internals/landlock.mdx, 'Pathname Unix Socket Mediation'](https://github.com/nolabs-ai/nono/blob/v0.83.0/docs/cli/internals/landlock.mdx)
- [nolabs-ai/nono documentation at v0.82.0 — docs/cli/internals/landlock.mdx, 'Pathname Unix Socket Mediation' (before the advisory)](https://github.com/nolabs-ai/nono/blob/v0.82.0/docs/cli/internals/landlock.mdx)
- [nolabs-ai/nono documentation at v0.83.0 — docs/cli/features/namespace-isolation.mdx](https://github.com/nolabs-ai/nono/blob/v0.83.0/docs/cli/features/namespace-isolation.mdx)
- [nolabs-ai/nono repository README — product description and supported agents (read 2026-12-24)](https://github.com/nolabs-ai/nono)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
