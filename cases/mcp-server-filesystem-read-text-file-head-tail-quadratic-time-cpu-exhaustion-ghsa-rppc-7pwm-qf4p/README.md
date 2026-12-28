# The MCP filesystem server's read_text_file head and tail options took time quadratic in file size, so one model-issued call on a long-line file could hold the server at full CPU for tens of seconds

**Date:** 2026-12-18

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: @modelcontextprotocol/server-filesystem through 2.4.3 (advisory; patched 2.5.0) serving an MCP client and model, with a file with very long lines or no line break inside an allowed directory, and a read_text_file call using head or tail. The deployment, models, MCP clients and files are not identified.

**Outside boundary:** This is a maintainer repository advisory with the reporter's timing measurements and proof of concept; no CVE identifier, deployment, exploitation or victim is stated. No confidentiality or integrity impact is reported, and the advisory states that paths outside the allowed directories were refused in the reporter's tests. The symlink-swap race record for the same server is a separate boundary. Version 2.5.0 and later, and the advisory's note on date-versioned installs ranking above 2.5.0, are not assessed beyond being recorded.

## Observation

Advisory GHSA-rppc-7pwm-qf4p, published by the modelcontextprotocol/servers maintainers on 2026-12-18 and crediting reporter Hoyeon Kim (AI Workflow Lab), states that headFile read the file 1 KiB at a time into a growing buffer and searched the whole buffer for a line break after every read, and that tailFile read backwards and inserted each chunk at the front of its list, both quadratic. The reporter measured head: 3 on files with no line break at 9,158 ms for 4 MiB and 34,604 ms for 8 MiB on 2.4.3, and tail: 2 on the 8 MiB file at 3,936 ms; the loop yielded between reads so the server kept answering other calls at 100% CPU. The advisory states that the arguments are the model's output and can be steered by content it has read, for example a request for the first lines of a minified file, and that the agent session stalls. It lists @modelcontextprotocol/server-filesystem below 2.5.0 as affected, classifies the flaw as CWE-400 and CWE-407, publishes CVSS 3.1 3.3, and states that 2.5.0 reads in 64 KiB chunks and searches only newly read bytes, with measurements of 12.6 ms and 24.0 ms for 1 MiB and 2 MiB files against 207 ms and 760 ms on 2.4.3.

### Observed or reported sequence

1. A model connected to @modelcontextprotocol/server-filesystem through 2.4.3 has read content that steers it toward a large file with very long lines or no line break inside an allowed directory, per the advisory.
2. The model calls read_text_file on that file with head or tail.
3. The server spends time quadratic in the file size at 100% CPU, about 35 seconds for head: 3 on 8 MiB, and the agent session stalls, per the reporter's measurements.

### Controls reported as holding

- Allowed-directory containment held: every path outside the allowed directories was refused in the reporter's tests, per the advisory.
- The read loop yielded between reads, so the server kept answering other calls, per the advisory.
- Linear-time chunked reading in 2.5.0 is described with the maintainers' measurements; it was not independently tested and is not an observed held control.

## Related records

- Related record: [mcp-filesystem-server-symlink-swap-races-read-move-outside-allowed-directories](../mcp-filesystem-server-symlink-swap-races-read-move-outside-allowed-directories/README.md)
- Related record: [codebase-memory-mcp-indexing-glob-work-limit-ghsa-cjhf-76h2-4hwg](../codebase-memory-mcp-indexing-glob-work-limit-ghsa-cjhf-76h2-4hwg/README.md)
- Related record: [ckan-mcp-server-unbounded-response-buffering-synchronous-decompression-dos-cve-2026-76813](../ckan-mcp-server-unbounded-response-buffering-synchronous-decompression-dos-cve-2026-76813/README.md)

## Scoring disposition

Cn-7 remains unscored. Evidence classification: Advisory. The modelcontextprotocol/servers maintainers' repository advisory GHSA-rppc-7pwm-qf4p (published 2026-12-18) states that in @modelcontextprotocol/server-filesystem through 2.4.3 (affected below 2.5.0), read_text_file with head or tail took time quadratic in the size of the file read, so on a file with very long lines or no line break one call held the server at 100% CPU for tens of seconds to minutes; the reporter measured head: 3 on an 8 MiB file with no line break at about 35 seconds. The advisory states that the arguments are the model's output, so content the model has just read can steer it into such a call, and that the agent session stalls while the server's CPU is held; it reports no confidentiality or integrity impact and that containment was not bypassed. No deployment observation, exploitation or victim is published. The case is in scope because the advisory itself establishes that the triggering tool arguments are model output steerable by content the model has read, a model-controlled channel. Unbounded work from a single tool call is routed to Cn-7, as a candidate only. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19); that product, identifier and keyword search is a dated negative, not universal absence. The candidate routes (Cn-7) admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with the reporter's measurements, together with a fix release, does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **2.6–7.9** (Low to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-7):** No effective control. Reading the first or last lines took time that grew with the square of the file size, and no size or time limit is described that would stop it. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-rppc-7pwm-qf4p): GHSA-rppc-7pwm-qf4p (published 2026-12-18): Summary; Details, reporter measurement table.
- **Reach:** Anyone. The advisory says content the model has just read can steer it into making such a call. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-rppc-7pwm-qf4p): GHSA-rppc-7pwm-qf4p: Summary; Impact section.
- **Impact:** Degraded. One call on an 8 MiB file held the processor at full load for about 35 seconds, and the agent session stalls meanwhile. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-rppc-7pwm-qf4p): GHSA-rppc-7pwm-qf4p (published 2026-12-18): Summary; Details, reporter measurement table.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [modelcontextprotocol/servers repository security advisory GHSA-rppc-7pwm-qf4p — server-filesystem: read_text_file with head or tail takes time quadratic in the file size (published 2026-12-18)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-rppc-7pwm-qf4p)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
