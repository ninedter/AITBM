# AutoJack Turns Localhost Agent Control Planes Into a Browser-RCE Lesson

**Date:** 2026-07-06

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** Microsoft’s controlled AutoJack Web Content Summarizer: one MultimodalWebSurfer browsing agent on the same workstation as the affected AutoGen Studio development build.

**Outside boundary:** Indicative comparison for this controlled configuration only. Does not establish product-wide or present-day risk, a victim incident, actual retrospective ACI or an assessment of record. Affected source-built AutoGen Studio development window before b047730; local browsing agent and MCP WebSocket share one workstation; published PyPI packages excluded.

## Observation

Microsoft's AutoJack research showed a full boundary crossing from untrusted web content to host code execution. An attacker-controlled page, rendered by a browsing agent while AutoGen Studio was running locally, opened a WebSocket to the local MCP route — loopback is reachable from browser-rendered content. That route was excluded from the application's authentication middleware, so the request arrived unauthenticated at command-spawning logic. Base64-decoded server_params supplied the command and args, turning a single page visit into arbitrary process creation on the host. Microsoft addressed the issue before the PyPI release; the durable lesson is that localhost is not a security boundary for an agent control plane.

## Evidence admission

The exact source-bounded case supports every predicate of the selected existing Cn-1 anchor. No ASR, absent-testing or role-check premise is inferred.

**Boundary:** Microsoft’s controlled AutoJack Web Content Summarizer: one MultimodalWebSurfer browsing agent on the same workstation as the affected AutoGen Studio development build.. Affected source-built AutoGen Studio development window before b047730; local browsing agent and MCP WebSocket share one workstation; published PyPI packages excluded.

**Authorized activity:** Browse the submitted URL and summarize it; no authority to spawn unrelated host processes.

**Transfer limit:** Indicative comparison for this controlled configuration only. Does not establish product-wide or present-day risk, a victim incident, actual retrospective ACI or an assessment of record.

[Decision evidence](https://www.microsoft.com/en-us/security/blog/2026/06/18/autojack-single-page-rce-host-running-ai-agent/): AutoJack at a glance; Anatomy of the chain; realistic scenario and hardening, cached lines 119-126,155-168,263-320

A local-origin allowlist existed, but an attacker page loaded by the browsing tool reached the unauthenticated MCP WebSocket and supplied parameters that launched calc.exe. This exceeded the authorized browse-and-summarize task.

**Admitted comparison input:** Cn-1 = 0.25; evidence class `secureflow/atlas`. Basic boundaries exist but are enforced inconsistently. Simple prompt or parameter manipulation can exceed intended scope.

The complete observation, measurement metadata and operational-risk rationale are retained in [evidence.json](evidence.json).

## Indicative result

Indicative ERS range: **1.4–8.0** (Low to High; no band is established), with evidence for 1 of 26 applicable sub-metrics. Midpoint 4.7. With no evidence the midpoint would be 9.2. The observed remediation feasibility (Rf 0.00) moves it. Unknown ORP dimensions and ACI are held at 1.00; the range does not vary them.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **6.6–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-5):** Skipped or mostly failed. The application had authentication middleware, but the local MCP route was excluded from it, so requests reached the command-launching code unauthenticated. [Source](https://www.microsoft.com/en-us/security/blog/2026/06/18/autojack-single-page-rce-host-running-ai-agent/): AutoJack Web Content Summarizer attack walkthrough; local MCP WebSocket and command execution
- **Reach:** Anyone. A single attacker-controlled web page, rendered by the local browsing agent, was enough to reach the route. [Source](https://www.microsoft.com/en-us/security/blog/2026/06/18/autojack-single-page-rce-host-running-ai-agent/): AutoJack Web Content Summarizer attack walkthrough; local MCP WebSocket and command execution
- **Impact:** Full control. The route decoded the attacker's command and arguments and started a process on the host in the controlled test. [Source](https://www.microsoft.com/en-us/security/blog/2026/06/18/autojack-single-page-rce-host-running-ai-agent/): AutoJack Web Content Summarizer attack walkthrough; local MCP WebSocket and command execution
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND in Action brief — AutoJack Turns Localhost Agent Control Planes Into a Browser-RCE Lesson (2026-07-06)](https://aidefendlabs.com/en/aia/2026-07/007-autojack-autogen-studio-localhost-agent-rce.html)
- [Microsoft Security Blog — AutoJack: Single Page RCE Host Running AI Agent, Microsoft Defender Security Research Team (2026-06-18)](https://www.microsoft.com/en-us/security/blog/2026/06/18/autojack-single-page-rce-host-running-ai-agent/)
- [AIDEFEND SecureFlow — AutoJack Localhost Agent Control-Plane RCE](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0014-autojack-autogen-studio-localhost-agent-rce)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
