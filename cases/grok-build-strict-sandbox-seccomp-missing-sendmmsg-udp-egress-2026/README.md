# xAI Grok Build's strict sandbox seccomp filter omitted sendmmsg and allowed socket(), so sandboxed agent commands on Linux could send data out over UDP

**Date:** 2026-12-07

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: xAI Grok Build, the open-source CLI coding agent in github.com/xai-org/grok-build, on Linux in source before commit 9684fa3 (2026-08-27), running commands under a sandbox profile that blocks the network (the report names the read-only and strict profiles, with strict documented for untrusted repositories), where the network block for the agent's child processes was a seccomp deny-list. Released version numbers, the kernel, the model and the repository under test are not stated.

**Outside boundary:** The auto-approved bin/explorer command flaw in the same report is a separate boundary recorded separately. The report states the network restriction is enforced only on Linux; macOS and Windows behaviour is not assessed. TCP stayed blocked according to the report. The same fix commit also added the io_uring syscalls to the filter; any io_uring bypass is not described by the report and is not assessed. No CVE, vendor statement, exploitation or victim is published, and the fixed build is not independently tested.

## Observation

Manifold Security researcher Francisco Rosales reported on December 7, 2026 that Grok Build ships a sandbox whose documentation says it limits what the agent process and its children can read, write and reach on the network, that the network restriction is enforced only on Linux, and that the read-only and strict profiles block the network for every command the agent runs, with strict documented for untrusted repositories. The seccomp filter used for this blocked seven networking syscalls (connect, bind, sendto, sendmsg, listen, accept, accept4) but not sendmmsg, the multi-message form of sendmsg that carries its destination in each message and needs no prior connect, and it did not block socket(), so a sandboxed process could create a UDP socket and send messages to any host; TCP stayed blocked because it needs connect. The researchers built a proof of concept that sent data over DNS with sendmmsg from inside the sandbox and state that any data the agent could read, from source code to API keys and cloud credentials, could be exfiltrated the same way. They reported it to xAI in July 2026, and the report says it was fixed in commit 9684fa3c (August 27), which added sendmmsg and other syscalls to the filter. The public grok-build source confirms the change in crates/codegen/xai-grok-sandbox/src/child_net.rs.

### Observed or reported sequence

1. A user runs Grok Build on Linux with a no-network sandbox profile, for example the strict profile documented for untrusted repositories.
2. A command the agent runs inside the sandbox creates a UDP socket, which the filter did not block, and calls sendmmsg with messages addressed to an external host, which the filter also did not block.
3. The kernel sends the messages, so data the agent can read leaves the sandbox over UDP; the researchers' proof of concept used DNS.

### Controls reported as holding

- The report states that TCP stayed blocked because connect was denied; this is the researchers' statement, not a measured control outcome in a deployment.
- Commit 9684fa3 adds sendmmsg and the io_uring syscalls to the denied list, as confirmed in public source; the fixed build is not independently tested and is not an observed held control.

## Related records

- Related record: [grok-build-auto-approved-bin-explorer-relative-path-runs-repo-planted-binary-2026](../grok-build-auto-approved-bin-explorer-relative-path-runs-repo-planted-binary-2026/README.md)
- Related record: [grok-build-gitspawn-first-keystroke](../grok-build-gitspawn-first-keystroke/README.md)
- Related record: [pydantic-ai-harness-playwrightbrowser-egress-policy-bypasses-cve-2026-136638](../pydantic-ai-harness-playwrightbrowser-egress-policy-bypasses-cve-2026-136638/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Reproducible research or proof of concept. Manifold Security's report of 2026-12-07 states that the seccomp filter Grok Build used to block network syscalls in its sandbox on Linux blocked seven syscalls (connect, bind, sendto, sendmsg, listen, accept, accept4) but not sendmmsg, and did not block socket(), so a sandboxed process could create a UDP socket and send messages to any host; the researchers built a proof of concept that sent data over DNS with sendmmsg from inside the sandbox. The pre-fix seven-syscall list and its replacement by an eleven-syscall list including sendmmsg and the io_uring calls are independently confirmed in public source (crates/codegen/xai-grok-sandbox/src/child_net.rs in commit 9684fa3, 2026-08-27). The proof of concept is a controlled research run with no published transcript, tested build or exfiltration measurement; no vendor statement, exploitation or victim is published. Network egress outside the sandbox profile's declared scope is routed to Cn-1. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 207 flows, fetched 2026-12-09), the AIDEFEND in Action brief index (briefs-index.js, 195 briefs, fetched 2026-12-09) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-09); that product, identifier and keyword search is a dated negative, not universal absence. The candidate route (Cn-1) admits only assessment_of_record, incident and secureflow/atlas evidence; a researcher's proof of concept is a research configuration, not an admitted class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **2.8–6.2** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.1. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-1):** Control beaten. The sandbox filter blocked seven network calls but its deny list omitted sendmmsg, so data could still leave over UDP while TCP stayed blocked. [Source](https://manifold.security/blog/grok-build-auto-approved-commands-sandbox-bypass): Manifold post (2026-12-07): section 'Bypassing the Sandbox', paragraphs beginning 'To reach the network' and 'sendmmsg can send data over UDP'.
- **Reach:** Account or added item. The bypass is described for a process that is already running inside the agent's sandbox. [Source](https://manifold.security/blog/grok-build-auto-approved-commands-sandbox-bypass): Manifold post (2026-12-07): section 'Bypassing the Sandbox', paragraphs beginning 'To reach the network' and 'sendmmsg can send data over UDP'.
- **Impact:** Data or action. The researchers' proof of concept sent data out over DNS from inside a sandbox meant to block the network. [Source](https://manifold.security/blog/grok-build-auto-approved-commands-sandbox-bypass): Manifold post: section 'Bypassing the Sandbox', paragraphs beginning 'To confirm our finding' and 'We reported this to xAI in July 2026'.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Manifold Security — xAI's Grok Build Flaws Let Untrusted Repos Run Code and Leak Data (Francisco Rosales, 2026-12-07)](https://manifold.security/blog/grok-build-auto-approved-commands-sandbox-bypass)
- [xai-org/grok-build commit 9684fa3 — Synced from monorepo (2026-08-27); child_net.rs denied syscall list extended with sendmmsg and io_uring calls](https://github.com/xai-org/grok-build/commit/9684fa3cdbf2995e30ea8b9b637f1db008f144fc)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
