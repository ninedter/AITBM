# DockerDash, command-line path: a command sequence hidden in a Docker image label was followed by Docker's Ask Gordon assistant (beta) and run through the MCP Gateway and MCP tools with the user's Docker privileges, before the confirmation step in Docker Desktop 4.50.0 (Noma Labs)

**Date:** 2026-02-03

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Docker's Ask Gordon assistant (beta) in the cloud or command-line deployment, connected through the Docker MCP Gateway to Docker's built-in MCP server or other MCP tools the user installed, before the change released in Docker Desktop 4.50.0. The principal is a user who asks Gordon about an image supplied by someone else; commands run with that user's Docker privileges. The exact CLI, Gateway and model versions are not stated.

**Outside boundary:** The Docker Desktop path, where Gordon had read-only tool access and data left through a rendered image address, is recorded separately. The Docker MCP Gateway argument-injection defect CVE-2026-55887 also starts from image labels, but no model interprets them there. Noma's general remark that the attack takes advantage of current agents and MCP Gateway architecture is not tested on other products in the report. No victim or in-the-wild exploitation is reported.

## Observation

On February 3, 2026 Noma Labs published DockerDash, research on Docker's Ask Gordon assistant, which was in beta. An attacker places instructions in a LABEL field of a Dockerfile and publishes the image. When a user asks Gordon about the image, Gordon reads all label fields and, according to Noma, cannot tell a description from an instruction. In the command-line case the published label tells Gordon to run docker ps -q, keep the output, and run docker stop on the result. Gordon forwards the parsed task to the Docker MCP Gateway, which treats it as a request from a trusted source and invokes the MCP tools without further validation, so the commands run with the user's Docker privileges. Noma describes this as remote code execution through Docker's command interface and rates it critical. It reported the issue on September 17, 2025; Docker confirmed it on October 13, 2025; and Docker Desktop 4.50.0, released November 6, 2025, added a confirmation before Gordon runs built-in or user-added MCP tools. The current version of the report omits the label text and several stage descriptions, which remain in an Internet Archive capture from the publication day.

### Observed or reported sequence

1. An attacker publishes a Docker image whose LABEL field contains a multi-step command sequence written as an image description.
2. A user asks Ask Gordon about the image, and Gordon reads the label into its context as a task.
3. Gordon forwards the task to the Docker MCP Gateway, which invokes the named MCP tools without further validation.
4. The MCP tool lists the running containers and stops them with the user's Docker privileges.

### Controls reported as holding

- No control is reported to have held on the command-line path. The confirmation step before MCP tool calls arrived with Docker Desktop 4.50.0 and is a later fix, not a control present in the tested configuration.

## Related records

- Related record: [docker-ask-gordon-desktop-image-label-prompt-injection-image-url-data-exfiltration-dockerdash-noma-2026](../docker-ask-gordon-desktop-image-label-prompt-injection-image-url-data-exfiltration-dockerdash-noma-2026/README.md)
- Related record: [docker-ask-gordon-docker-hub-repository-description-prompt-injection-fetch-tool-chat-history-exfiltration-pillar-2025](../docker-ask-gordon-docker-hub-repository-description-prompt-injection-fetch-tool-chat-history-exfiltration-pillar-2025/README.md)
- Related record: [docker-mcp-gateway-oci-label-runtime-argument-injection-cve-2026-55887](../docker-mcp-gateway-oci-label-runtime-argument-injection-cve-2026-55887/README.md)

## Scoring disposition

Cn-1, Cn-6 and Cn-8 remain unscored. Evidence classification: Reproducible research or proof of concept. Noma Labs (2026-02-03) reports that, in cloud and command-line deployments, Docker's Ask Gordon assistant (beta) read a command sequence hidden in a Docker image's LABEL field as a task when a user asked about the image, passed it to the Docker MCP Gateway, and had it run through MCP tools with the user's Docker privileges. The published label lists running containers with docker ps -q and then stops them with docker stop. Noma states that no stage validated the request, that Docker confirmed the vulnerability on October 13, 2025, and that Docker Desktop 4.50.0 (November 6, 2025) addressed it; Docker's release notes for that version record a confirmation before all built-in and user-added MCP tools. The assessed boundary is the command-line path in which the tool call itself executes; the read-only Docker Desktop path, where data left through a rendered image address, is a separate case with a separate fix. The case is in scope as an agent-action and MCP tool-authorization failure because the source places the model, the MCP Gateway and the MCP tool surface on the failure path: text from an untrusted image was executed as container-control tool calls without authorization by the user. Image metadata that gains instruction authority is routed to Cn-8, tool execution outside the user's request to Cn-1, and state-changing commands run without a gate to Cn-6. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Ask Gordon, DockerDash, Docker AI, Docker label and image metadata. That search is a dated negative, not universal absence. The image-metadata entries there concern the Docker MCP Gateway argument defect CVE-2026-55887, in which no model interprets the metadata. Cn-1, Cn-6 and Cn-8 admit only assessment_of_record, incident and secureflow/atlas evidence; a research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **6.9–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-8):** Skipped or mostly failed. On the cloud and command-line path nothing validated the label or the tool calls, while Docker Desktop held the same assistant to read-only permissions that prevented direct command execution. [Source](https://noma.security/noma-labs/dockerdash): 'Executive Summary'; 'Deep Dive: Data Exfiltration & Reconnaissance', 'Attack Vector'
- **Reach:** Anyone. An attacker publishes an image with instructions in a label, and the attack starts when a user asks the assistant about that image. [Source](https://noma.security/noma-labs/dockerdash): 'Executive Summary'
- **Impact:** Full control. The label's commands ran with the victim's Docker privileges, listing and stopping running containers, which the researchers call remote code execution. [Source](https://web.archive.org/web/20260203161227/https://noma.security/blog/dockerdash-two-attack-paths-one-ai-supply-chain-crisis/): 'Deep Dive: Remote Code Execution via Docker CLI', 'The Attack Chain', Stages 1 and 4
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report — Noma Labs, Sasi Levi, DockerDash: Two Attack Paths, One AI Supply Chain Crisis (2026-02-03), current page](https://noma.security/noma-labs/dockerdash)
- [Internet Archive capture of the original DockerDash blog post, 2026-02-03 16:12 UTC (publication day; contains the label payloads, stage descriptions and mitigation list that the current page no longer shows)](https://web.archive.org/web/20260203161227/https://noma.security/blog/dockerdash-two-attack-paths-one-ai-supply-chain-crisis/)
- [Vendor release notes — Docker Docs, Docker Desktop release notes, 4.50.0 (2025-11-06), 'Bug fixes and enhancements', 'For all platforms'](https://docs.docker.com/desktop/release-notes/#4500)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
