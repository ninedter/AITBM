# PinePaper's MCP server up to 1.7.3 checked color arguments with a slow backtracking pattern, so one malformed color string in a tool call could block the server for minutes

**Date:** 2026-12-08

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: @pinepaper.studio/mcp-server (npm) up to 1.7.3, an MCP server that lets AI assistants create animated graphics, in the puppeteer or code execution mode. The caller is any client or agent that may use a tool with a color argument. No deployment, model or MCP client is identified.

**Outside boundary:** The effect is on availability only; the advisory states that no data is read, changed or sent out. No measured time, deployment, exploitation or victim is published. The maintainers also replaced other slow patterns found during their audit in six further source files; the advisory does not describe an attack path for each, so they are not assessed here. The library's server-side request forgery record for the same product concerns another control. The fix was not independently tested.

## Observation

PinePaper's MCP server lets AI assistants draw and animate graphics through tool calls. The repository advisory GHSA-358q-9p38-qcfh (published 2026-12-08, severity high, CVSS 3.1 7.5, CWE-400 and CWE-1333) states that the function isCssColor in src/types/css-color.ts checked color functions such as rgb() with a pattern in which three neighbouring parts could all match spaces. If the closing parenthesis was missing, the time to reject the text grew with the cube of its length; the advisory's example is 'rgb(' followed by 8,000 spaces and one letter. The check ran on color arguments and in the set_background tool before the tool executed, in both execution modes. The advisory states that any client or agent able to call such a tool, including one steered by prompt injection, could send a malformed color of a few kilobytes that keeps a processor core busy and hangs the server for all connected clients. Version 1.7.4 limits a color to 128 characters and uses a pattern without the overlap (pull request 111, merged 2026-12-08). The pull request adds tests that expect the new check to reject inputs of about 50,000 spaces in under 10 milliseconds. The advisory states that affected versions have no configuration workaround.

### Observed or reported sequence

1. A client or agent that may use a PinePaper drawing or background tool sends a color argument such as 'rgb(' followed by thousands of spaces and no closing parenthesis. The advisory names an agent steered by prompt injection as one possible sender.
2. Before the tool runs, isCssColor tests the text against its pattern, which tries a number of combinations that grows with the cube of the length.
3. The server's event loop is blocked, and every connected client waits until the check ends.

### Controls reported as holding

- None observed. The advisory states that affected versions had no configuration workaround and lists 1.7.4 as fixed; the fix was not independently tested.

## Related records

- Related record: [pinepaper-mcp-server-url-import-tools-unchecked-internal-fetch-redirect-ssrf-cve-2026-137188](../pinepaper-mcp-server-url-import-tools-unchecked-internal-fetch-redirect-ssrf-cve-2026-137188/README.md)
- Related record: [screaming-frog-mcp-crawl-data-filter-value-regex-catastrophic-backtracking-cve-2026-148511](../screaming-frog-mcp-crawl-data-filter-value-regex-catastrophic-backtracking-cve-2026-148511/README.md)
- Related record: [mcp-atlassian-markdown-wiki-adf-conversion-no-time-bound-stalls-shared-server-cve-2026-152944](../mcp-atlassian-markdown-wiki-adf-conversion-no-time-bound-stalls-shared-server-cve-2026-152944/README.md)
- Related record: [mcp-server-filesystem-read-text-file-head-tail-quadratic-time-cpu-exhaustion-ghsa-rppc-7pwm-qf4p](../mcp-server-filesystem-read-text-file-head-tail-quadratic-time-cpu-exhaustion-ghsa-rppc-7pwm-qf4p/README.md)

## Scoring disposition

Cn-7 remains unscored. Evidence classification: Advisory. The PinePaper maintainers' repository advisory GHSA-358q-9p38-qcfh (published 2026-12-08, severity high, no CVE listed) states that in @pinepaper.studio/mcp-server up to 1.7.3 the color validator isCssColor used a regular expression whose running time grew with the cube of the input length when the closing parenthesis was missing. A malformed color string of a few kilobytes, passed to a drawing or background tool, could block the server's event loop for minutes and hang it for all connected clients. The check ran on color arguments before the tool executed, in both the puppeteer and code execution modes and without any optional capability turned on. The advisory gives an example input but no measured time, and publishes no deployment observation, exploitation or victim. The case is in scope because the triggering input is an MCP tool argument, and the advisory names an agent steered by prompt injection as one possible caller. The boundary is routed to Cn-7 (work that one tool call can impose), as a candidate only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (PinePaper, isCssColor, the advisory identifier, ReDoS, regular expression, backtracking); that search is a dated negative, not universal absence. Cn-7 admits only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory without a published measurement does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **2.6–7.9** (Low to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-7):** No effective control. The affected color check tests text of any length against a slow backtracking pattern, with no length or time limit in the function. [Source](https://github.com/pinepaper/mcp-server/blob/v1.7.3/src/types/css-color.ts): constant FN and function isCssColor
- **Reach:** Anyone. Any client or agent that can call a color tool, including one steered by prompt injection, can trigger it; the published vector needs no privileges. [Source](https://github.com/pinepaper/mcp-server/security/advisories/GHSA-358q-9p38-qcfh): Impact section; CVSS vector
- **Impact:** Degraded. The maintainers state that one malformed color string pins a processor core and hangs the server for all connected clients, with availability impact only. [Source](https://github.com/pinepaper/mcp-server/security/advisories/GHSA-358q-9p38-qcfh): Summary and Impact sections
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [pinepaper/mcp-server repository security advisory GHSA-358q-9p38-qcfh — ReDoS in the CSS color validator (isCssColor) (published 2026-12-08)](https://github.com/pinepaper/mcp-server/security/advisories/GHSA-358q-9p38-qcfh)
- [pinepaper/mcp-server pull request 111 — fix(security): eliminate ReDoS in isCssColor (GHSA-358q-9p38-qcfh) and repo-wide regex audit (merged 2026-12-08)](https://github.com/pinepaper/mcp-server/pull/111)
- [pinepaper/mcp-server src/types/css-color.ts at v1.7.3 — affected validator](https://github.com/pinepaper/mcp-server/blob/v1.7.3/src/types/css-color.ts)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
