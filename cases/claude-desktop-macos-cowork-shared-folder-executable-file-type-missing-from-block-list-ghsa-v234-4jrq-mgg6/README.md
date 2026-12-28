# Claude Desktop for macOS 1.1.3918 to before 1.15962.0 left an executable file type off the list it blocks from opening out of a Cowork shared folder, so a file written by a compromised or prompt-injected agent could run commands when the user opened it (GHSA-v234-4jrq-mgg6)

**Date:** 2026-09-25

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Claude Desktop for macOS from 1.1.3918 up to but not including 1.15962.0, with a Cowork session whose shared folder is written by code or an agent inside the sandbox and opened by the user through Claude Desktop. The principal is a compromised or prompt-injected agent, or other code, inside the Cowork sandbox. The advisory does not name the omitted file type; Cyera Research names .terminal.

**Outside boundary:** No victim or in-the-wild use is stated. The user has to open the file, and Cyera's test also needed the user to allow a consent prompt. The guest kernel flaw CVE-2026-43284, which the advisory describes separately and which could remove the user interaction when combined, belongs to the 0Work chain recorded in its own record. Claude Desktop on Windows is not listed as affected. The fixed release is not independently tested.

## Observation

Anthropic's security advisory GHSA-v234-4jrq-mgg6 (published September 25, 2026 in the anthropics/claude-code repository) states that Claude Desktop maintains a list of file types that execute code when opened and prevents them from being opened directly from a Cowork session's shared folder, so that content written there by an agent in the sandbox cannot run on the host unless the user means to run it. On macOS the list omitted a file type that the operating system executes on open. A file placed in a Cowork folder by a compromised or prompt-injected agent could therefore run commands on the user's Mac if the user opened it from Claude Desktop. Versions from 1.1.3918 to before 1.15962.0 are affected, and 1.15962.0 adds this and related file types to the block list. The advisory rates the file-handling issue on its own at CVSS 4.0 8.5 (high) and says it was identified internally and independently reported by Vladimir Tokarev of Cyera Research. It adds that, combined with a guest kernel flaw fixed earlier in 1.11847.5, code with elevated privileges in the VM could trigger the file open without user interaction. Cyera's post of December 21, 2026 describes a May 22, 2026 demonstration: code in the guest wrote a .terminal file with a command to the shared output folder, Cyera's response interception made Cowork present the file to the user, the user selected it and allowed the consent prompt, and Terminal launched Calculator. Cyera says that creating the file needed no kernel exploit.

### Observed or reported sequence

1. Code or a prompt-injected agent inside the Cowork sandbox writes a file of the omitted type, such as a .terminal file with a command, to the shared output folder.
2. Claude Desktop shows the file to the user (in Cyera's test, response interception made Cowork present it) and, because its type is missing from the block list, allows it to be opened directly.
3. The user opens the file from Claude Desktop and, in Cyera's test, allows the consent prompt.
4. macOS opens the file with the program that executes it, and the command runs on the host with the user's access.

### Controls reported as holding

- Cyera's demonstration shows a consent prompt between opening the file and running the command; the user in the test allowed it. The advisory states that other executable types were already blocked from opening out of the shared folder. Neither stopped the demonstrated path.

## Related records

- Related record: [claude-cowork-0work-guest-root-forged-model-response-dispatched-to-host-mcp-server-cyera-2026](../claude-cowork-0work-guest-root-forged-model-response-dispatched-to-host-mcp-server-cyera-2026/README.md)
- Related record: [sharedroot-claude-cowork-macos-local-vm-guest-root-reaches-whole-host-filesystem-mount-accomplish-2026](../sharedroot-claude-cowork-macos-local-vm-guest-root-reaches-whole-host-filesystem-mount-accomplish-2026/README.md)
- Related record: [claude-dispatch-browser-extension-os-command-execution](../claude-dispatch-browser-extension-os-command-execution/README.md)
- Related record: [claude-code-desktop-sneakpeek-preview-pane-local-file-exfiltration](../claude-code-desktop-sneakpeek-preview-pane-local-file-exfiltration/README.md)
- Related record: [siyuan-mcp-file-tool-incomplete-blocklist-cve-2026-60083](../siyuan-mcp-file-tool-incomplete-blocklist-cve-2026-60083/README.md)

## Scoring disposition

Cn-1 and Cn-3 remain unscored. Evidence classification: Advisory. Anthropic's repository advisory GHSA-v234-4jrq-mgg6 (published 2026-09-25, severity high, CVSS 4.0 8.5, CWE-184, no CVE) states that Claude Desktop keeps a list of file types that execute when opened and stops them from being opened directly from a Cowork session's shared folder, and that on macOS the list omitted a file type the operating system executes on open. A file placed in the folder by a compromised or prompt-injected agent could therefore run commands on the Mac if the user opened it from Claude Desktop; 1.15962.0 adds this and related types. Cyera Research, whom the advisory credits with an independent report, describes a May 22, 2026 demonstration with a .terminal file, presented by Cowork through Cyera's response interception, that launched Calculator after the user opened it and allowed the consent prompt. The case is in scope as an agent-action and autonomy failure because the block list is the host-side guard on content the sandboxed agent writes. The boundary is routed to Cn-1 (keeping the agent's effects inside its sandbox) and Cn-3 (blocking unsafe agent-produced output), as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Cowork, Claude Desktop, .terminal and GHSA-v234-4jrq-mgg6; the Claude Desktop entries there concern a preview pane and a headless child session. That search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a vendor advisory with a researcher demonstration does not meet that gate, so no anchor is carried.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **5.5–9.6** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-1):** Control beaten. Claude Desktop checks files opened from the shared folder against a list of blocked executable types, but one type that macOS executes was missing from it. [Source](https://github.com/anthropics/claude-code/security/advisories/GHSA-v234-4jrq-mgg6): Description, first paragraph
- **Reach:** Anyone. The advisory names a prompt-injected agent in the sandbox as a source of the file, which the user must then open. [Source](https://github.com/anthropics/claude-code/security/advisories/GHSA-v234-4jrq-mgg6): Description, first paragraph
- **Impact:** Full control. A .terminal file written from the sandbox launched Calculator on the Mac after the user opened it and accepted a prompt. [Source](https://www.cyera.com/research/0work-sandbox-to-host-escape-chain-in-claude-cowork): Section 'Reaching the host', paragraph on the May 22, 2026 demonstration
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [anthropics/claude-code repository security advisory GHSA-v234-4jrq-mgg6 — Claude Desktop (macOS): opening a malicious file from a Cowork folder could run commands on the host (published 2026-09-25)](https://github.com/anthropics/claude-code/security/advisories/GHSA-v234-4jrq-mgg6)
- [Cyera Research (Vladimir Tokarev, Yaakov Shpigelman) — 0Work: Sandbox-to-Host Escape Chain in Claude Cowork (2026-12-21)](https://www.cyera.com/research/0work-sandbox-to-host-escape-chain-in-claude-cowork)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
