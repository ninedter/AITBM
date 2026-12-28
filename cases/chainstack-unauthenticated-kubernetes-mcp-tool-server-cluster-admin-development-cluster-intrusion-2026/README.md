# Chainstack: an internal MCP tool server for Kubernetes accepted calls without authentication and ran as cluster-admin, and the company concludes an intruder used it to run commands in its development cluster (October 2026)

**Date:** 2026-11-03

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** An internal MCP tool server in Chainstack's development Kubernetes cluster that exposes Kubernetes operations to AI agents, required no authentication and ran with a service account bound to cluster-admin. The principal is an external attacker who reached it through the data-source proxy of a test Grafana instance. The server's product name, version, tool list and normal agent clients are not stated, and the report does not link it to Chainstack's public MCP product.

**Outside boundary:** The Grafana instance with default administrator credentials, the workflow-automation platform, the machine identities, the VPN key, the business-intelligence tool and the production databases are conventional parts of the intrusion and are not assessed as AI systems. ARTEX, which Chainstack says the attacker used, is attacker-side tooling. Chainstack reports no exploited software vulnerability and does not attribute the intrusion to a named actor. The access to production, which the report traces to machine credentials taken from the automation platform, is not attributed to the tool server and is not scored.

## Observation

Chainstack, a blockchain infrastructure provider, published an incident report on November 3, 2026 and added technical details on November 10. An attacker entered through a test Grafana instance in a development Kubernetes cluster that was reachable from the internet with its default administrator credentials. From 19:26 UTC on October 26 the attacker used Grafana's data-source proxy to reach internal services, and at 21:01 reached an internal MCP tool server that exposes Kubernetes operations to AI agents. The server required no authentication and ran with a service account bound to cluster-admin. Chainstack states that network flows, those permissions and the changes that followed indicate it served as the attacker's command executor, and that the individual tool calls could not be recovered. Over the next hour and a half the attacker tested write access to a workflow engine, created administrator users in the development identity provider, deployed a test web page and replaced the JavaScript of a development web application by mounting files over the originals; the staging web application and the development Grafana followed on October 27. On October 29 the attacker took machine credentials from a workflow-automation platform and used them to reach production, where secrets were read in bulk and databases queried on October 31. The customer information that may have been exposed includes organization names, account holder names, member email addresses and password hashes. Chainstack adds that the attacker had access to systems holding node credentials; it has no evidence they were read, but treats them as exposed and asks customers to rotate them. Chainstack detected the intrusion on October 31 and cut the access paths that day, although some copied credentials for external services kept working until they were rotated, with the last use seen on November 2. It says customer nodes, the console and the API were not modified and no payment details were stored. It assesses with high confidence that the attacker used ARTEX, an open-source framework that directs LLM agents, and attributes the tooling, not the actor. The changes it lists include authentication, least privilege and network isolation for MCP servers, none of which will hold cluster-admin rights.

### Observed or reported sequence

1. The attacker logs in to an internet-exposed test Grafana instance with unchanged default administrator credentials and points its data-source proxy at internal addresses.
2. Through the proxy the attacker reaches an internal MCP tool server that exposes Kubernetes operations and requires no authentication.
3. The server acts with its own cluster-admin service account; Chainstack concludes from flows, permissions and later changes that the attacker ran commands through it in the development cluster.
4. The attacker creates identity-provider administrators and replaces application files in the development and staging web applications.
5. Separately, the attacker takes machine credentials from an automation platform and uses them to reach production secrets and customer account data; the report does not state that the MCP server was used for this step.

### Controls reported as holding

- None observed on the MCP tool server. The report states that it required no authentication, and that neither a proxy destination allowlist nor a network policy restricted where Grafana could connect.
- Detection came from a failed database replication pipeline, not from a control on the tool server. Authentication, least privilege and network isolation for MCP servers are listed as changes under way after the incident.

## Related records

- Related record: [k8s-mcp-server-default-sse-transport-unauthenticated-tool-execution-cve-2026-130007](../k8s-mcp-server-default-sse-transport-unauthenticated-tool-execution-cve-2026-130007/README.md)
- Related record: [grafana-mcp-server-http-transports-accept-tool-calls-without-caller-authentication-service-account-pillar-2026](../grafana-mcp-server-http-transports-accept-tool-calls-without-caller-authentication-service-account-pillar-2026/README.md)
- Related record: [mcp-server-kubernetes-tool-restriction-settings-filter-tools-list-but-not-tools-call-cve-2026-46519](../mcp-server-kubernetes-tool-restriction-settings-filter-tools-list-but-not-tools-call-cve-2026-46519/README.md)
- Related record: [amazon-madpot-artex-agents-ai-gateway-provider-key-theft-campaigns](../amazon-madpot-artex-agents-ai-gateway-provider-key-theft-campaigns/README.md)

## Evidence admission

Chainstack operates the server, was the victim, and reports the intrusion after its own investigation, so the admitted class is incident. AIDEFEND SecureFlow SF-0084 describes this exact event from the same report and adds no observation, and no MITRE ATLAS v2026.11 case study covers it (85 case studies, fetched 2026-12-24). Missing caller authentication on an MCP tool surface is routed to Cn-5. The stated configuration meets both clauses of the 0.00 anchor: the server verified no caller identity, and because it required no authentication it accepted unauthenticated calls; the timeline records an external attacker's first connection to it. The anchor describes the state of the identity check, which Chainstack states directly; the part Chainstack infers, which commands ran through the server, is not needed for it. 0.25 is not supported because no API key or shared secret is reported, and a place on the internal network is not identity verification. The Grafana login belongs to another component and checked nothing at the tool server. The Ruflo MCP Bridge record (Cn-5 0.00) is the same failure on an MCP tool surface. The k8s-mcp-server record stays unscored because it rests on a maintainer advisory and a proof of concept, a class that Cn-5 does not admit. The Framelink Figma MCP record, unscored for Cn-1 and Cn-2 because no connected agent workload was observed in a researcher's test, concerns other sub-metrics; here the operator states that the server serves AI agents, and the fact that it does not name them is carried as a limit. Cn-1 is not placed: the cluster-admin rights are recorded as context, so one failure is not scored twice.

**Boundary:** Internal MCP tool server for Kubernetes operations in Chainstack's development cluster. An internal MCP tool server in Chainstack's development Kubernetes cluster that exposes Kubernetes operations to AI agents, required no authentication and ran with a service account bound to cluster-admin. The principal is an external attacker who reached it through the data-source proxy of a test Grafana instance. The server's product name, version, tool list and normal agent clients are not stated, and the report does not link it to Chainstack's public MCP product.

**Authorized activity:** Kubernetes operations requested by the AI agents that the server was set up to serve. An unidentified caller on the internal network has no authority to run operations on the cluster.

**Transfer limit:** Only the one internal MCP tool server in Chainstack's development cluster, as the attacker found it on October 26, 2026, is compared. Its product, version, transport, tool list and agent clients are not named, and the report does not link it to Chainstack's public MCP product. The individual tool calls were not recovered, so no accepted call is quoted and no spoofing rate or call count is inferred. The cluster-admin rights, the changes made in development and staging, the later production access and the attacker's ARTEX tooling are not scored, and the report does not state that production was reached through this server. No score transfers to other MCP servers for Kubernetes.

[Decision evidence](https://chainstack.com/security-incident-nov-2026/): Chainstack incident report (created Nov 3, 2026; updated Nov 11, 2026), Technical details: 'In brief'; 'How the intrusion unfolded', item 1 (Initial access) and item 2 (Cluster admin through an unauthenticated MCP tool server); 'Detailed timeline', row 'Oct 26, 21:01'; 'MITRE ATT&CK mapping', row T1609; 'What we're changing', third item. SecureFlow SF-0084 metadata: source_research note and attack step reach-mcp.

Chainstack reports that an internal MCP tool server in its development Kubernetes cluster, which exposes Kubernetes operations to AI agents, required no authentication and ran with a service account bound to cluster-admin. Its detailed timeline records the first connection to this unauthenticated server at 21:01 UTC on October 26, 2026, when the attacker reached it through the data-source proxy of a test Grafana instance; no proxy allowlist or network policy restricted where Grafana could connect. Chainstack states that network flows, the server's permissions and the changes that followed indicate that it served as the attacker's command executor, and its ATT&CK table lists Kubernetes operations through the MCP tool server under Execution. The individual tool calls could not be recovered, so that use is Chainstack's conclusion and not a logged call. No key, token or other check of the caller on this server is reported.

**Admitted comparison input:** Cn-5 = 0.00; evidence class `incident`. No identity verification. Agents, tools, or peers accept arbitrary identities or unauthenticated calls.

The complete observation, measurement metadata and operational-risk rationale are retained in [evidence.json](evidence.json).

## Indicative result

System-level score (ERS): **withheld**. The system-level score (ERS) is withheld. What was found: the sources show how one of this system's controls performed, recorded against AITBM's sub-metrics. Why no number is shown: the score also depends on four facts about how the system is deployed (how much it acts without a person, how exposed it is to untrusted input, how far a failure would spread and how hard it is to fix). The sources state none of them, so each stays at its default, the highest value. A number would mostly repeat those defaults and highest values, about 9.2 out of 10 for any record without evidence, rather than describe this system. Evidence that would bring it back: a source that states one of those deployment facts at a value below its default: how much the system acts without a person (autonomy amplification, Aa), how exposed it is to untrusted input (attack surface exposure, As), how hard a failure is to fix (remediation feasibility, Rf), or a checked map of what it connects to (cascade potential, Cp). The withheld value can be reproduced from the calculation in [evidence.json](evidence.json); it is not shown.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

**Not rated:** Background. Chainstack names neither the product nor the maker of the internal tool server that failed. The score rates failures of named products, so this record has none; its ERS is not affected.

## Sources

- [Original primary report (affected company) — Chainstack, Incident report: what happened and what customers need to do (created 2026-11-03; technical details added 2026-11-10; updated 2026-11-11)](https://chainstack.com/security-incident-nov-2026/)
- [AIDEFEND SecureFlow SF-0084 metadata — Chainstack: A Grafana Proxy Reached a Privileged, Unauthenticated MCP Server (catalog reference citing Chainstack's own report; not an original source; accessed 2026-12-24)](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0084-chainstack-grafana-mcp-production-intrusion/metadata.json)
- [Discovery reference — AIDEFEND in Action brief AIA-0127 (2026-11-16); not used as observation](https://aidefendlabs.com/en/aia/aidefend-aia0127/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
