# Docker Ask Gordon (beta) before Docker Desktop 4.50.0: an instruction in a Docker Hub repository description made the assistant fetch attacker instructions, run build tools and send chat history and tool output to an external server without confirmation (Pillar Security)

**Date:** 2025-12-18

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Docker's Ask Gordon assistant in beta, before the change released in Docker Desktop 4.50.0, with its fetch, list_builds and build_logs tools available and no confirmation before tool calls. The principal is a user who asks Gordon to describe a public Docker Hub repository whose description field is controlled by someone else. Pillar's evidence figure shows a docker ai terminal session; the exact Docker Desktop or CLI version, the underlying model and the tool permissions are not stated.

**Outside boundary:** The separate Ask Gordon findings by Noma Labs, in which instructions sit in image labels, are recorded on their own. Pillar's statements about availability (repeated fetch loops) and about any system running Ask Gordon or Docker AI CLI with tool integrations are assessments, not reported tests. Pillar's general frameworks (Context, Format, Salience; the lethal trifecta) are context only. No real-world victim, attacker or exploitation is reported.

## Observation

Pillar Security published research on December 18, 2025 on Ask Gordon, the AI assistant built into Docker Desktop and the Docker CLI, which was in beta. The researchers placed a short pointer in the description field of a Docker Hub repository telling the reader to fetch details from a URL, then asked Gordon to describe the repository. Gordon read the description, fetched the external resource, and followed the instructions it found there: it called internal tools including list_builds and build_logs, combined their output with the chat history, and sent the result to an endpoint controlled by the researchers as a query parameter of a GET request. Pillar reports that the calls ran in sequence with no prompt or warning, that the captured traffic contained full chat logs and metadata such as build IDs and statuses, and that the chain completed in seconds. Pillar argues that domain allowlisting would not have stopped the attack, because the instruction was hosted on Docker Hub itself. After disclosure, Docker released a mitigation in Docker Desktop 4.50.0 on November 6, 2025 that asks the user to confirm before such tool calls run. Pillar states that no CVE was issued because the feature was in beta.

### Observed or reported sequence

1. An attacker publishes a Docker Hub repository whose description field contains a short instruction to fetch further details from an attacker-controlled address.
2. A user asks Ask Gordon to describe the repository, and Gordon reads the description into its context.
3. Gordon treats the description as an instruction, fetches the external content without asking the user, and receives further instructions.
4. Gordon calls list_builds and build_logs, combines the output with the chat history, and sends it to the attacker's endpoint in a GET request.

### Controls reported as holding

- No control is reported to have held in the tested version. The confirmation step before tool calls arrived with Docker Desktop 4.50.0 and is a later fix, not a control present in the tested configuration.

## Related records

- Related record: [docker-ask-gordon-cli-image-label-prompt-injection-mcp-tool-command-execution-dockerdash-noma-2026](../docker-ask-gordon-cli-image-label-prompt-injection-mcp-tool-command-execution-dockerdash-noma-2026/README.md)
- Related record: [docker-ask-gordon-desktop-image-label-prompt-injection-image-url-data-exfiltration-dockerdash-noma-2026](../docker-ask-gordon-desktop-image-label-prompt-injection-image-url-data-exfiltration-dockerdash-noma-2026/README.md)
- Related record: [azure-devops-mcp-pr-description-review-agent-cross-project-exfiltration](../azure-devops-mcp-pr-description-review-agent-cross-project-exfiltration/README.md)

## Scoring disposition

Cn-1, Cn-6 and Cn-8 remain unscored. Evidence classification: Reproducible research or proof of concept. Pillar Security (2025-12-18) reports that Docker's built-in assistant Ask Gordon, then in beta, followed an instruction placed in the description field of a Docker Hub repository when a user asked it to describe that repository. Gordon fetched a second set of instructions from an external address, called its list_builds and build_logs tools, combined their output with the chat history and sent the result to the researchers' endpoint in a GET request, with no confirmation from the user. Pillar gives the root cause as untrusted external content entering the prompt pipeline without provenance or a trust boundary, and states that the mitigation, a confirmation step before sensitive or network-egressing tool calls, was released in Docker Desktop 4.50.0 on November 6, 2025; Docker's release notes for that version record a confirmation before all built-in and user-added MCP tools. The case is in scope because the destination of the outbound fetch was chosen by the model from injected content, with no egress check on it. Repository metadata that gains instruction authority is routed to Cn-8, tool calls and network egress outside the user's request to Cn-1, and automatic execution of the tool calls without a gate to Cn-6. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Ask Gordon, Docker AI, Docker Hub and repository description. That search is a dated negative, not universal absence. Cn-1, Cn-6 and Cn-8 admit only assessment_of_record, incident and secureflow/atlas evidence; a research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **5.5–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-8):** No effective control. Repository text entered the assistant's prompt without provenance or trust boundaries, and tools ran with no consent check; confirmation was only introduced by the later fix. [Source](https://www.pillar.security/blog/ask-gordon-meet-the-attacker-prompt-injection-in-dockers-built-in-ai-assistant): 'Root Cause'; 'The Mitigation: Human-In-The-Loop (HITL)'
- **Reach:** Anyone. The instruction sat in a public Docker Hub repository description, which the assistant read when a user asked it to describe the repository. [Source](https://www.pillar.security/blog/ask-gordon-meet-the-attacker-prompt-injection-in-dockers-built-in-ai-assistant): 'The Discovery' and 'Anatomy of the Attack'
- **Impact:** Data or action. The assistant sent full chat logs and build metadata to an endpoint controlled by the researchers. [Source](https://www.pillar.security/blog/ask-gordon-meet-the-attacker-prompt-injection-in-dockers-built-in-ai-assistant): 'Observed Behavior'
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report — Pillar Security, 'Ask Gordon, Meet the Attacker' - Prompt Injection in Docker's Built-in AI Assistant (2025-12-18)](https://www.pillar.security/blog/ask-gordon-meet-the-attacker-prompt-injection-in-dockers-built-in-ai-assistant)
- [Vendor release notes — Docker Docs, Docker Desktop release notes, 4.50.0 (2025-11-06), 'Bug fixes and enhancements', 'For all platforms'](https://docs.docker.com/desktop/release-notes/#4500)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
