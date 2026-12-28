# ServerBox Monitor passed free-form docker run arguments from its MCP container tool without a policy check, so a token limited to managing containers could run commands as root on the monitored machine (up to 0.5.0)

**Date:** 2026-12-20

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: ServerBox Monitor 0.5.0 and earlier serving MCP tools, running as an ordinary account that can reach the container runtime's socket, with an operator-issued MCP token that holds the container scope and either lacks the exec scope or has exec limited by a command allowlist. The advisory also lists the ServerBox app up to 1.0.2129 as affected. The AI client or agent that holds the token is not identified.

**Outside boundary:** The advisory lists no CVE and reports no deployment, exploitation or victim. The published run used the Monitor; no run against the ServerBox app is described. The agent steered by prompt injection is stated as a way the token could be misused and was not demonstrated. Access to the container runtime's socket is a precondition of the tool and is root-equivalent by itself, as the advisory acknowledges. The fixed releases were not independently tested.

## Observation

The lollipopkit/ServerBox repository advisory GHSA-mjr9-cpmc-239g (published 2026-12-20, severity high) describes a scope bypass in the MCP server of ServerBox Monitor. MCP tokens carry separate scopes: exec for run_command, which is held to a command policy, and container for container_action. In the affected versions the run action of container_action accepted extra docker run arguments, checked only that they could be parsed, applied no command policy, and placed them before the image name. A caller could therefore pass options such as privileged mode and a mount of the host file system, together with an image and command of its own. In the published run on the official 0.5.0 binary, inside an isolated container-in-container sandbox, the Monitor ran as an ordinary user in the container-socket group. A token with the read and container scopes, and no exec, started such a container and wrote a file owned by root to /root, which the Monitor's own account could not do. In the same tests the scope check refused run_command to that token, the allowlist refused a command that was not listed, a read-only token was refused container_action, and shell metacharacters stayed quoted. The advisory lists ServerBox Monitor up to 0.5.0 and the ServerBox app up to 1.0.2129 as affected, and 0.5.1 and 1.0.2155 as patched. The fix (pull request 2232) makes container_action refuse the run action and directs callers to run_command under the exec scope. A comment added to the scope definition notes that starting existing privileged containers can still give host-level privileges where the account can reach the runtime's socket.

### Observed or reported sequence

1. An operator issues an MCP token for container management only, without the exec scope or with exec limited by an allowlist, on a machine where the Monitor's account can reach the container runtime.
2. The token holder, or an agent holding the token that has been steered by prompt injection, calls container_action with the run action and extra arguments that request privileged mode, mount the host file system and name an image and command.
3. The Monitor checks only that the arguments parse and starts the container, and the command runs as root on the machine, outside the exec scope and the command allowlist.

### Controls reported as holding

- In the published tests, a token without exec was refused run_command, a token with a one-command allowlist was refused a command not on its list, a read-only token was refused container_action, and shell metacharacters in the arguments stayed quoted. None of these covered the docker run arguments.
- The maintainers list ServerBox Monitor 0.5.1 and the ServerBox app 1.0.2155 as patched; the refusal of the run action was read in the released Monitor code and not independently tested.

## Related records

- Related record: [docker-mcp-gateway-dynamic-tools-unauthorized-config-host-bind-mount-cve-2026-76099](../docker-mcp-gateway-dynamic-tools-unauthorized-config-host-bind-mount-cve-2026-76099/README.md)
- Related record: [docker-mcp-gateway-oci-label-runtime-argument-injection-cve-2026-55887](../docker-mcp-gateway-oci-label-runtime-argument-injection-cve-2026-55887/README.md)
- Related record: [mcp-memory-service-prompts-get-no-scope-check-store-scoped-token-reads-other-stores-cve-2026-157290](../mcp-memory-service-prompts-get-no-scope-check-store-scoped-token-reads-other-stores-cve-2026-157290/README.md)
- Related record: [mcp-shell-server-allowlisted-git-config-key-command-execution-cve-2026-85735](../mcp-shell-server-allowlisted-git-config-key-command-execution-cve-2026-85735/README.md)

## Scoring disposition

Cn-1 and Cn-2 remain unscored. Evidence classification: Advisory. The lollipopkit/ServerBox repository advisory GHSA-mjr9-cpmc-239g (published 2026-12-20, severity high, CVSS 3.1 7.2, CWE-88 and CWE-269, no CVE listed) states that ServerBox Monitor let an MCP token call container_action with the container scope alone, and that the tool's run action accepted a free-form docker run argument list that no command policy checked. A token without the exec scope, or with exec held to a command allowlist, could therefore start a privileged container with the host file system mounted and run commands as root on the machine. The advisory publishes a run on the official 0.5.0 binary in the reporter's own sandbox, in which a token without exec wrote a root-owned file that its scope and the Monitor's own account could not write. The advisory concedes that container access is widely understood to be root-equivalent, so part of the finding is arguably a documentation gap. No deployment, exploitation or victim is reported. The case is in scope because the arguments of an MCP tool reached host operations outside the token's declared scope. The boundary is routed to Cn-1 (tool permission scope) and Cn-2 (escalation from container management to root), as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with a sandbox proof of concept does not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **6.6–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-2):** Skipped or mostly failed. The command tool applies the scope and command policy, but the container tool passed free-form docker run arguments without any policy check. [Source](https://github.com/lollipopkit/ServerBox/security/advisories/GHSA-mjr9-cpmc-239g): 'Details', tool dispatcher and validation excerpts
- **Reach:** Anyone. The advisory names an agent that holds a container-scoped token and is steered by prompt injection as one route to the flaw. [Source](https://github.com/lollipopkit/ServerBox/security/advisories/GHSA-mjr9-cpmc-239g): 'Impact'
- **Impact:** Full control. On the official release, a token without the command scope ran a command as root and wrote a root-owned file on the Monitor's machine. [Source](https://github.com/lollipopkit/ServerBox/security/advisories/GHSA-mjr9-cpmc-239g): 'Proof of concept', 'Attack' and 'Result on the Monitor's machine'
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [lollipopkit/ServerBox repository security advisory GHSA-mjr9-cpmc-239g — A container-scoped MCP token runs arbitrary commands as root on the Monitor's host, bypassing the exec scope and command allowlist (published 2026-12-20)](https://github.com/lollipopkit/ServerBox/security/advisories/GHSA-mjr9-cpmc-239g)
- [lollipopkit/ServerBox pull request #2232 — fix(mcp): restrict container_action to lifecycle and image actions (merged 2026-12-20)](https://github.com/lollipopkit/ServerBox/pull/2232)
- [ServerBox source at tag monitor-v0.5.1: crates/sbm_mcp/src/machine/tools.rs, container_action](https://github.com/lollipopkit/ServerBox/blob/monitor-v0.5.1/crates/sbm_mcp/src/machine/tools.rs)
- [ServerBox source at tag monitor-v0.5.1: crates/sbm_mcp/src/access.rs, scope definitions](https://github.com/lollipopkit/ServerBox/blob/monitor-v0.5.1/crates/sbm_mcp/src/access.rs)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
