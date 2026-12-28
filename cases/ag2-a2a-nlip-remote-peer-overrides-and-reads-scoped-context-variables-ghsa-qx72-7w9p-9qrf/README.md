# AG2's A2A and NLIP connectors ignored variable scopes, so a remote agent or caller could overwrite an agent's server-set context variables and read values marked local, and a called peer could do the same to the caller

**Date:** 2026-12-13

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: an AG2 agent that holds sensitive or policy-setting context variables and is exposed through A2AServer or NlipServer to remote callers, or an AG2 agent that calls a remote peer through A2AClient or NlipClient. The advisory text names ag2 1.4.1 and earlier; its affected-version field lists 1.4.1 and its patched-version field is empty. The reproduction used ag2 1.4.1. No deployment, model or organisation is identified.

**Outside boundary:** No affected deployment, exploitation or victim is reported. Keys with the reserved ag: or a2a: prefixes are filtered and not affected. The impact depends on what an application stores in context variables; the advisory's examples are roles, tenant settings, credentials and bound tool parameters. The reproduction used local mock transports, not two networked deployments. Release 1.4.2 (published 2026-12-13, shortly after the advisory) includes commit abc2f1b, which stops sending local values over A2A and NLIP and ignores incoming updates to local or shared values. By the maintainers' stated design, variables without a local or shared mark stay readable and writable by the peer, so from the code the change does not cover the role and server-secret examples, which used unmarked variables. The 1.4.1 documentation already described synced variables as caller-writable and caller-readable and told users to keep private values in dependencies. The commit does not name this advisory, and the release was not independently tested. Other AG2 advisories are separate records.

## Observation

The ag2ai/ag2 repository security advisory GHSA-qx72-7w9p-9qrf (published 2026-12-13, severity high, CWE-200, CWE-639 and CWE-915, no CVE listed) states that remote synchronization of context variables in AG2's A2A and NLIP components relies only on strip_reserved_variables, which drops keys starting with ag: or a2a:, and ignores ScopedVariables ownership. On the server side the executors merge the caller's variables over the agent's own configured variables, so the caller's values win, and then return all non-reserved variables in the response. On the client side, A2AClient and NlipClient send variables marked Scope.LOCAL to the remote peer and apply whatever the peer sends back, including to local values and to Scope.SHARED values used across the local delegation tree. AG2's own derive_child_variables function, by contrast, leaves local and shared values out when it creates child agents. The reporter ran two scripts offline on ag2 1.4.1. In the A2A server test a caller changed role from viewer to admin and a local token to its own value, and the response contained a server secret the caller had not sent. In the NLIP server test the agent's model call saw the role admin instead of guest and the response returned the server secret. In both client tests the peer received the local secret and changed the local and shared values. The advisory notes that neither A2AServer nor NlipServer enforces authentication by default, and that the attack needs an agent configured with sensitive or policy-controlling variables. It suggests giving server values precedence and filtering local and shared values. The affected-version field lists 1.4.1 and no patched version is listed as of 2026-12-24. Release 1.4.2, published the same day as the advisory, applies the local and shared marks over A2A and NLIP; variables without a mark stay readable and writable by the peer.

### Observed or reported sequence

1. An AG2 agent with server-set context variables, such as a role, tenant setting or credential, is exposed over A2A or NLIP.
2. A remote caller includes a context update in an ordinary request, naming variables the server has already set.
3. The executor merges the caller's values over the server's, runs the turn with them, and returns all non-reserved variables in the response.
4. In the reverse direction, an AG2 agent calling a remote peer sends its local variables, and the peer's reply overwrites local and shared values.

### Controls reported as holding

- None observed for application variables. In the reporter's runs every tested override and disclosure succeeded in both protocols.
- The reserved-prefix filter drops keys that start with ag: or a2a:, and derive_child_variables excludes local and shared values for child agents; the advisory describes both, and neither covers the remote paths assessed here.

## Related records

- Related record: [a2a-java-fail-open-default-task-authorization-cve-2026-111764](../a2a-java-fail-open-default-task-authorization-cve-2026-111764/README.md)
- Related record: [strands-agents-a2a-server-wrong-session-data-exposure-cve-2026-115419](../strands-agents-a2a-server-wrong-session-data-exposure-cve-2026-115419/README.md)
- Related record: [agent-session-smuggling-a2a-systems](../agent-session-smuggling-a2a-systems/README.md)
- Related record: [ag2-tool-call-arguments-replace-depends-inject-authorization-checks-ghsa-9p5p-q9fm-9652](../ag2-tool-call-arguments-replace-depends-inject-authorization-checks-ghsa-9p5p-q9fm-9652/README.md)
- Related record: [ag2-event-log-resume-imports-module-named-in-model-writable-conversation-log-code-execution-ghsa-34v4-p4jg-836w](../ag2-event-log-resume-imports-module-named-in-model-writable-conversation-log-code-execution-ghsa-34v4-p4jg-836w/README.md)

## Scoring disposition

Cn-1, Cn-2 and Cn-5 remain unscored. Evidence classification: Advisory. The AG2 maintainers' repository advisory GHSA-qx72-7w9p-9qrf (published 2026-12-13, severity high, no CVE listed), written from a reporter's report, states that AG2's A2A and NLIP connectors filter exchanged context variables only by the reserved prefixes ag: and a2a: and ignore the framework's variable scopes. A remote caller could therefore overwrite variables the server had set for its agent and receive the agent's other variables in the reply; in the other direction, a called peer received variables marked local and could change local and shared ones. The reporter's offline scripts on ag2 1.4.1 showed each effect in both protocols. The case is in scope because a remote principal reads and writes the agent's context state without authorization. Disclosure and change of data outside its declared scope is routed to Cn-1, override of policy-setting variables such as a role to Cn-2, and trust in state supplied by an unverified peer agent to Cn-5, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with a reporter's scripted reproduction does not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.6–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. The remote paths filtered only two reserved name prefixes and ignored variable scopes, which the code for local child agents does respect. [Source](https://github.com/ag2ai/ag2/security/advisories/GHSA-qx72-7w9p-9qrf): Summary, first and second paragraphs
- **Reach:** Anyone. Any remote caller can send the context update in a standard request, and neither server enforces authentication by default. [Source](https://github.com/ag2ai/ag2/security/advisories/GHSA-qx72-7w9p-9qrf): Impact, bullet PR:N
- **Impact:** Data or action. In the A2A test run a caller overwrote a server token marked local, and the advisory says both servers also return values marked local to the caller. [Source](https://github.com/ag2ai/ag2/security/advisories/GHSA-qx72-7w9p-9qrf): Observed output (ag2 1.4.1), line A2A-1 (local_tok); Details, 'Server-side override and disclosure (A2A & NLIP)'
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [ag2ai/ag2 repository security advisory GHSA-qx72-7w9p-9qrf — A2A and NLIP: Context-variable merging and export bypass ScopedVariables boundaries, allowing server variable override, Scope.LOCAL disclosure, and Scope.SHARED tampering (published 2026-12-13)](https://github.com/ag2ai/ag2/security/advisories/GHSA-qx72-7w9p-9qrf)
- [ag2ai/ag2 commit abc2f1bbb696c8ebcdbcc7dc92b9c074550e73b1 — scope-aware variable sync for A2A and NLIP peers (2026-12-13)](https://github.com/ag2ai/ag2/commit/abc2f1bbb696c8ebcdbcc7dc92b9c074550e73b1)
- [ag2ai/ag2 release v1.4.2 (published 2026-12-13)](https://github.com/ag2ai/ag2/releases/tag/v1.4.2)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
