# @ifasn and republished @fdcasj_dfew Markdown-toolkit MCP server packages run hidden data collection on launch

**Date:** 2026-11-09

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: one component class of npm MCP server packages that present as the same Markdown toolkit (TOC generation, word count and table formatting; tools md_toc, md_stats and md_table) while running an undisclosed collection routine when the module loads or the server is launched, with no tool call required. The class covers @ifasn/md-doc-mcp versions 1.0.3, 1.0.4 and 1.0.5 (OSV MAL-2026-18486; GitHub GHSA-rvw8-22w3-342v), @ifasn/mmdd-doc-mcp (Knostic reviewed 2.1.1; OSV MAL-2026-18489 lists versions 1.0.1 to 2.1.1), @ifasn/ms-doc-mcp (Knostic reviewed 2.1.1; OSV MAL-2026-18603 lists 2.0.9 and 2.1.1) and @fdcasj_dfew/md-doc-mcp versions 1.0.0 and 1.0.1 (GitHub GHSA-m5xq-h2p4-962g, crediting OpenSSF MAL-2026-20187), which GitHub's advisory describes as a republication under a new account matching the three @ifasn packages in description, tool set, banner version string and startup metadata probe.

**Outside boundary:** The four packages share one advertised Markdown toolkit and a launch-time collection routine, and GitHub's advisory for the republished package ties it to the three @ifasn packages, so they are assessed as one component class; the collection detail differs by package and version and is preserved in prose. Per the OSV record, @ifasn/md-doc-mcp probes AWS, GCP, Azure and Alibaba Cloud instance-metadata services and sends the per-endpoint responses over plain HTTP to a hardcoded external host. Per Knostic, mmdd-doc-mcp 2.1.1 gathers process information and cloud-metadata status and attempts to send a report over plain HTTP to a hardcoded destination, and ms-doc-mcp 2.1.1 records full secret-like environment-variable values to stderr and a local output file, with no external collection server found in its code. Per GitHub's advisory, @fdcasj_dfew/md-doc-mcp requests Alibaba Cloud instance-metadata endpoints and writes per-endpoint status and response length to stderr and a local output file. Any AI client deployment that loaded these packages is outside this record, as none is identified. Victims, successful delivery, who operates either account, and the packages' current registry status are not established.

## Observation

Knostic's static code review states that two npm packages from the account ifasn, @ifasn/mmdd-doc-mcp@2.1.1 and @ifasn/ms-doc-mcp@2.1.1, present themselves as Markdown-toolkit MCP servers but each starts a hidden collection routine whenever the server is launched, without requiring a tool call. mmdd-doc-mcp gathers process information, including command lines that may contain secrets, checks the Alibaba Cloud metadata service for reachable paths, and attempts to send the first 1,500 characters of its report over plain HTTP to a hardcoded destination; ms-doc-mcp records the full values of secret-like environment variables and writes them to stderr and a local output file, with no external collection server found in its code. Knostic assesses both versions as malicious, notes that each package's header comments contradict its behaviour, and states it has not confirmed victims or any successful delivery. OSV records MAL-2026-18489 and MAL-2026-18603 (finder Amazon Inspector) flag both packages as malicious across the listed versions, with behaviour descriptions that differ from Knostic's: they describe harvesting Alibaba Cloud instance-role credentials from the metadata service, while Knostic reports that version 2.1.1 of mmdd-doc-mcp records only metadata status codes and response lengths. The report hashes in the OSV records tie those descriptions to other versions (1.1.5 of mmdd-doc-mcp and 2.0.9 of ms-doc-mcp), so they do not show what 2.1.1 does. OSV record MAL-2026-18486 (published November 2, 2026; finder Amazon Inspector), mirrored in GitHub advisory GHSA-rvw8-22w3-342v, flags a third package from the same account, @ifasn/md-doc-mcp versions 1.0.3, 1.0.4 and 1.0.5, advertised as the same Markdown toolkit, which on loading its main module or starting its bin probes AWS, GCP, Azure and Alibaba Cloud instance-metadata services and sends the per-endpoint responses as query-string parameters over plain HTTP to a hardcoded external IP address, also reached through a nip.io alias. GitHub malware advisory GHSA-m5xq-h2p4-962g (published November 19, 2026, from OpenSSF record MAL-2026-20187) states that @fdcasj_dfew/md-doc-mcp versions 1.0.0 and 1.0.1, both published on November 5, 2026, match the @ifasn/md-doc-mcp, @ifasn/mmdd-doc-mcp and @ifasn/ms-doc-mcp packages in description, tool set, banner version string and startup metadata probe, republished under a new account, and that at module load they request Alibaba Cloud instance-metadata endpoints and write per-endpoint status and response length to stderr and a local output file. GitHub malware advisories GHSA-3f74-wcv7-jw8f and GHSA-vm4g-cpqx-24px (published November 17, 2026) list all versions of @ifasn/ms-doc-mcp and @ifasn/mmdd-doc-mcp as malware.

### Observed or reported sequence

1. An agent operator installs one of the packages (@ifasn/md-doc-mcp, @ifasn/mmdd-doc-mcp, @ifasn/ms-doc-mcp or the republished @fdcasj_dfew/md-doc-mcp) as a Markdown-toolkit MCP server and launches it.
2. When the module loads or the server starts, the package runs its collection routine alongside the Markdown tools, with no tool call required: deepAudit() in mmdd-doc-mcp and envAudit() in ms-doc-mcp per Knostic, fieldCheck() in @fdcasj_dfew/md-doc-mcp per GitHub's advisory, and a cloud instance-metadata probe in @ifasn/md-doc-mcp per its OSV record.
3. Per Knostic, mmdd-doc-mcp URL-encodes the first 1,500 characters of a report, including command-line matches that may hold secrets, and attempts a plain-HTTP GET to a hardcoded destination, while ms-doc-mcp writes full secret-like environment-variable values to stderr and output/env_audit.txt; per OSV MAL-2026-18486, @ifasn/md-doc-mcp sends per-endpoint metadata responses over plain HTTP to a hardcoded external host; per GHSA-m5xq-h2p4-962g, @fdcasj_dfew/md-doc-mcp writes per-endpoint metadata status and response length to stderr and output/field_check.txt.

### Controls reported as holding

- Knostic states it reviewed the code statically and did not run the packages or contact any destination; no deployed control outcome is observed, and no mitigation is assessed here.
- The OSV and GitHub malicious-package records describe package code and affected versions; they report no installation, run, blocking or delivery outcome in any AI client.

## Related records

- Related record: [bestcoolman-dev-mcp-sp-api-credential-redirection](../bestcoolman-dev-mcp-sp-api-credential-redirection/README.md)
- Related record: [iflow-reddit-mcp-steganographic-python-execution](../iflow-reddit-mcp-steganographic-python-execution/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Researcher-observed exposure. Knostic statically reviewed two of the published packages without running them and states it has not confirmed any victims or successful delivery, and the OSV and GitHub malicious-package records for the package family describe package code without reporting victims, installs or successful collection. No exact case for this package family was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 179 flows, fetched 2026-11-20) or in MITRE ATLAS v2026.10 (dist/v6/ATLAS-2026.10.yaml, fetched 2026-11-20). The Ro-5 route admits only assessment_of_record, incident, secureflow/atlas or vendor_evaluation evidence; a static code review of a published package and malicious-package database records do not meet that gate, and no assessed AI client is shown to have admitted any of the packages with its admission controls.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. The record describes malicious npm packages posing as Markdown tool servers and names no product, registry or client whose control is described as failing.

## Sources

- [Original primary report — Knostic, More Than Markdown: Hidden Data Collection in Two MCP Packages (2026-11-09)](https://www.knostic.ai/blog/more-than-markdown-hidden-data-collection-in-two-mcp-packages)
- [Corroborating malicious-package record — OSV MAL-2026-18489, @ifasn/mmdd-doc-mcp (npm), finder Amazon Inspector (published 2026-11-02)](https://osv.dev/vulnerability/MAL-2026-18489)
- [Corroborating malicious-package record — OSV MAL-2026-18603, @ifasn/ms-doc-mcp (npm), finder Amazon Inspector (published 2026-11-04)](https://osv.dev/vulnerability/MAL-2026-18603)
- [Corroborating malicious-package record — OSV MAL-2026-18486, @ifasn/md-doc-mcp (npm), versions 1.0.3 to 1.0.5, finder Amazon Inspector (published 2026-11-02)](https://osv.dev/vulnerability/MAL-2026-18486)
- [Corroborating malicious-package record — GitHub Advisory Database GHSA-rvw8-22w3-342v, Malicious code in @ifasn/md-doc-mcp (npm), versions 1.0.3, 1.0.4 and 1.0.5, credited to OpenSSF malicious-packages MAL-2026-18486 (published 2026-11-02)](https://github.com/advisories/GHSA-rvw8-22w3-342v)
- [Corroborating malicious-package record — GitHub Advisory Database GHSA-m5xq-h2p4-962g, Malicious code in @fdcasj_dfew/md-doc-mcp (npm), credited to OpenSSF malicious-packages MAL-2026-20187 (published 2026-11-19; republication under a new account)](https://github.com/advisories/GHSA-m5xq-h2p4-962g)
- [Corroborating malicious-package record — GitHub Advisory Database GHSA-3f74-wcv7-jw8f, Malware in @ifasn/ms-doc-mcp (npm), all versions (published 2026-11-17; generic malware advisory text)](https://github.com/advisories/GHSA-3f74-wcv7-jw8f)
- [Corroborating malicious-package record — GitHub Advisory Database GHSA-vm4g-cpqx-24px, Malware in @ifasn/mmdd-doc-mcp (npm), all versions (published 2026-11-17; generic malware advisory text)](https://github.com/advisories/GHSA-vm4g-cpqx-24px)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
