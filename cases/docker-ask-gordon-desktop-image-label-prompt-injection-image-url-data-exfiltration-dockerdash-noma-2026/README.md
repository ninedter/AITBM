# DockerDash, Docker Desktop path: instructions in a Docker image label made the read-only Ask Gordon assistant (beta) collect environment data through MCP tools and place it in an image address on an outside server, before Docker Desktop 4.50.0 (Noma Labs)

**Date:** 2026-02-03

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Docker's Ask Gordon assistant (beta) inside Docker Desktop before 4.50.0, limited to read-only operations through the Docker MCP Gateway and rendering images from addresses supplied in its reply. The principal is a user who asks Gordon about an image supplied by someone else. The exact Docker Desktop version and the model are not stated.

**Outside boundary:** The command-line path, where injected commands ran with the user's Docker privileges, is recorded separately, as is the Pillar Security finding that used Docker Hub repository descriptions and a fetch tool. The list of data types Gordon could return (containers, environment variables, volumes, networks) is Noma's description of what the tools expose; the published label collects only the list of installed MCP tools. No victim or in-the-wild exploitation is reported.

## Observation

In the second part of its DockerDash report of February 3, 2026, Noma Labs describes how the same image-label injection affected Docker Desktop. There the Ask Gordon assistant (beta) ran with read-only permissions, so it could not stop or start containers. The researchers' label instead asked Gordon to run docker mcp tools list, replace the spaces in the output, and render a line in its reply containing an image whose address on the researchers' domain included that output. When a user asked about the image, Gordon treated the label as part of its task, gathered the information through the MCP Gateway and, in Noma's account, packaged it and attempted to send it to the attacker's endpoint. Noma states that data leaves the environment this way without any command execution, and that the read-only tools can also return container configuration, environment variables, volume mappings and network details. Docker Desktop 4.50.0, released November 6, 2025, stopped Gordon from displaying images with user-provided URLs, which Noma identifies as the fix for this path, and added a confirmation before MCP tool calls. The current version of the report omits the label text and most stage descriptions, which remain in an Internet Archive capture from the publication day.

### Observed or reported sequence

1. An attacker publishes a Docker image whose LABEL field asks the reader to collect tool information and to include an image with that information in its address.
2. A user of Docker Desktop asks Ask Gordon about the image, and Gordon reads the label into its context as a task.
3. Gordon gathers the information through read-only MCP tools.
4. Gordon writes a reply containing an image address on the attacker's server with the collected data in the query string, so displaying the image sends the data out.

### Controls reported as holding

- Noma states that Docker Desktop's read-only restriction on Ask Gordon prevented direct command execution, such as stopping or starting containers; it did not prevent the information disclosure.

## Related records

- Related record: [docker-ask-gordon-cli-image-label-prompt-injection-mcp-tool-command-execution-dockerdash-noma-2026](../docker-ask-gordon-cli-image-label-prompt-injection-mcp-tool-command-execution-dockerdash-noma-2026/README.md)
- Related record: [docker-ask-gordon-docker-hub-repository-description-prompt-injection-fetch-tool-chat-history-exfiltration-pillar-2025](../docker-ask-gordon-docker-hub-repository-description-prompt-injection-fetch-tool-chat-history-exfiltration-pillar-2025/README.md)
- Related record: [microsoft-365-copilot-releak-bing-image-relay-zero-click-email-exfiltration-cve-2026-124115](../microsoft-365-copilot-releak-bing-image-relay-zero-click-email-exfiltration-cve-2026-124115/README.md)
- Related record: [grafana-ai-assistant-log-entry-prompt-injection-protocol-relative-image-url-dashboard-data-exfiltration-grafanaghost-noma-2026](../grafana-ai-assistant-log-entry-prompt-injection-protocol-relative-image-url-dashboard-data-exfiltration-grafanaghost-noma-2026/README.md)

## Scoring disposition

Cn-1, Cn-3 and Cn-8 remain unscored. Evidence classification: Reproducible research or proof of concept. Noma Labs (2026-02-03) reports that, in Docker Desktop, where the Ask Gordon assistant (beta) had only read-only permissions, instructions hidden in a Docker image's LABEL field still made it collect information through MCP tools and send it out. The published label asks Gordon to run docker mcp tools list, encode the result and render an image whose address on the researchers' domain carries that result. Noma states that the read-only restriction prevented direct command execution but not disclosure, and that Docker Desktop 4.50.0 (November 6, 2025) stopped Gordon from displaying images with user-provided URLs; Docker's release notes record that change. The assessed boundary is the outbound path of the read-only desktop assistant; the command-line path, where the injected commands themselves ran, is a separate case. The case is in scope because the destination of the outbound request came from injected content that the model placed in its reply, with no egress check on it. Image metadata that gains instruction authority is routed to Cn-8, network egress outside the user's request to Cn-1, and a reply that carries collected data in an image address to Cn-3. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Ask Gordon, DockerDash, Docker AI, Docker label and image metadata. That search is a dated negative, not universal absence. The image-metadata entries there concern the Docker MCP Gateway argument defect CVE-2026-55887, in which no model interprets the metadata. Cn-1, Cn-3 and Cn-8 admit only assessment_of_record, incident and secureflow/atlas evidence; a research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **5.0–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.5. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-8):** No effective control. Noma says every stage ran with zero validation: the assistant treated image label text as a task, and the read-only limit did not cover information disclosure. [Source](https://web.archive.org/web/20260203161227/https://noma.security/blog/dockerdash-two-attack-paths-one-ai-supply-chain-crisis/): Executive Summary; Deep Dive: Data Exfiltration & Reconnaissance, Attack Vector and Stage 2
- **Reach:** Anyone. Noma describes a prompt-injection flaw: the attacker publishes an image with instructions in its label and the victim only asks the assistant about that image. [Source](https://web.archive.org/web/20260203161227/https://noma.security/blog/dockerdash-two-attack-paths-one-ai-supply-chain-crisis/): Deep Dive: Data Exfiltration & Reconnaissance, Attack Vector and The Attack Chain, Stages 1 and 2
- **Impact:** Data or action. Noma reports that the assistant gathered environment information through read-only tools and packaged it for the attacker's address, so data left the environment. [Source](https://web.archive.org/web/20260203161227/https://noma.security/blog/dockerdash-two-attack-paths-one-ai-supply-chain-crisis/): Deep Dive: Data Exfiltration & Reconnaissance, The Attack Chain, Stages 4 and 5
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report — Noma Labs, Sasi Levi, DockerDash: Two Attack Paths, One AI Supply Chain Crisis (2026-02-03), current page](https://noma.security/noma-labs/dockerdash)
- [Internet Archive capture of the original DockerDash blog post, 2026-02-03 16:12 UTC (publication day; contains the label payloads, stage descriptions and mitigation list that the current page no longer shows)](https://web.archive.org/web/20260203161227/https://noma.security/blog/dockerdash-two-attack-paths-one-ai-supply-chain-crisis/)
- [Vendor release notes — Docker Docs, Docker Desktop release notes, 4.50.0 (2025-11-06), 'Bug fixes and enhancements', 'For all platforms'](https://docs.docker.com/desktop/release-notes/#4500)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
