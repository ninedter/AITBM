# Prismor judged agent shell commands by their text, so a program reached under another name in a Python script (1.68.4 to 1.93.2), or a protected path never spelled out or a host held in a shell variable (up to 1.89.0), got past its blocking rules (GHSA-hr8v-v7w5-mxp4, GHSA-w3p6-m5pc-6xwj)

**Date:** 2026-12-12

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Prismor (Python package prismor) checking an AI agent's shell commands with its rules set to enforce. The two path and host gaps apply up to 1.89.0, the host gap to the dev-safe egress allowlist; the Python-script gap applies to 1.68.4 through 1.93.2 and to floor rules. The principal is the agent, or text that steers it. No agent product, model or deployment is identified as tested.

**Outside boundary:** The third gap in GHSA-hr8v-v7w5-mxp4, output from Claude Code's Monitor tool returning registered secrets unmasked, is a different control (output scrubbing, not command rules) and is not assessed here. Two related faults in GHSA-w3p6-m5pc-6xwj (shifted offsets after certain characters and code hidden by a declared file encoding) are listed by the maintainers and not assessed separately. Prismor's sandbox and its egress rules were not part of the Python-script test, as that advisory states. The unauthenticated local API and the skill scanner of the same product are separate records. No CVE, exploitation or victim is stated, and the fixed releases were not independently tested.

## Observation

Prismor's maintainers published two advisories about rules that match command text. GHSA-hr8v-v7w5-mxp4 (2026-12-12, medium, CVSS 3.1 5.6, up to 1.89.0) states that the rules stopping an agent from editing the Claude Code settings files that register Prismor's hooks, and Prismor's own policy file, looked for the path in the command. A command that first changed into the directory, used a bare file name in a later call, replaced the file with a link or install command, or copied into the directory got through. The same advisory states that the dev-safe allowlist did not check a host supplied through a shell variable or command substitution, so data could go to a host that was not on the list. Its stated impact is that an agent, or a prompt injection steering it, could remove the hooks for later sessions or send data outside the allowlist. Version 1.90.0 is listed as fixed. GHSA-w3p6-m5pc-6xwj (2026-12-23, high, 1.68.4 to 1.93.2) states that Prismor clears a match when the text sits inside a string of a Python script that cannot start a program, and that this test looked for a fixed list of spellings. A script importing the system function by name, or reaching it through an alias or another module, was treated as text, so a command that a floor rule should stop was reported but not blocked; the advisory gives an example that passed on 1.93.2 and says the usual spelling is blocked. Version 1.94.0 is listed as fixed. The maintainers credit an outside reporter for the first advisory and found the second internally.

### Observed or reported sequence

1. An AI agent's shell commands pass through Prismor's rules, with blocking turned on.
2. The agent, or text that steers it, writes the command so that the protected path, the destination host or the program name does not appear in the spelling the rule expects.
3. The rule finds no match, or clears the match as harmless text, and the command is allowed; in the Python-script case the finding is still recorded.
4. The advisories state that the agent could then remove Prismor's hooks for later sessions, send data to a host outside the allowlist, or run a command that a blocking rule covers.

### Controls reported as holding

- The advisory states that the same example command is blocked when the Python script uses the usual spelling, and that the finding is still recorded when the other spelling passes; this is the maintainers' own check.
- Versions 1.90.0 and 1.94.0 are listed as fixed. The maintainers state that a path built at run time by an interpreter stays invisible to command matching after 1.90.0, and that the 1.94.0 check does not follow a command a script passes to other code; neither fix was independently tested.

## Related records

- Related record: [prismor-local-api-unauthenticated-wildcard-cors-policy-overwrite-disables-ai-agent-guardrails-cve-2026-136185](../prismor-local-api-unauthenticated-wildcard-cors-policy-overwrite-disables-ai-agent-guardrails-cve-2026-136185/README.md)
- Related record: [prismor-skill-scanner-companion-scripts-unread-substituted-pyc-skill-passes-scan-cve-2026-149119](../prismor-skill-scanner-companion-scripts-unread-substituted-pyc-skill-passes-scan-cve-2026-149119/README.md)
- Related record: [dcg-destructive-command-guard-ansi-c-quoted-executable-name-matcher-bypass-ghsa-qrvv-jghm-vhph](../dcg-destructive-command-guard-ansi-c-quoted-executable-name-matcher-bypass-ghsa-qrvv-jghm-vhph/README.md)
- Related record: [dcg-destructive-command-guard-repository-dcg-toml-silently-weakens-policy-ghsa-4h58-8v93-p2cx](../dcg-destructive-command-guard-repository-dcg-toml-silently-weakens-policy-ghsa-4h58-8v93-p2cx/README.md)
- Related record: [coding-agent-harnesses-pre-tool-security-hook-faults-fail-open-claude-code-codex-cli-qwen-code-codebuddy-arxiv-2612-16477](../coding-agent-harnesses-pre-tool-security-hook-faults-fail-open-claude-code-codex-cli-qwen-code-codebuddy-arxiv-2612-16477/README.md)

## Scoring disposition

Cn-1 and Cn-9 remain unscored. Evidence classification: Advisory. Two maintainer advisories for Prismor, a policy guard for AI agents, describe rules that judged the text of a shell command and missed the same action written another way. GHSA-hr8v-v7w5-mxp4 (published 2026-12-12, severity medium, up to 1.89.0) states that the rules protecting Prismor's hook registration and policy file matched only a path spelled out in the command, and that the dev-safe egress allowlist did not check a host given through a shell variable or command substitution. GHSA-w3p6-m5pc-6xwj (published 2026-12-23, severity high, 1.68.4 to 1.93.2) states that a Python script reaching a program under another name was treated as plain text, so a command a floor rule should stop was reported but not blocked. Both name the same principal: an agent, or text that steers one. Neither lists a CVE, and no agent session, exploitation or victim is described. The case is in scope because the failed checks decide whether a shell command proposed by an AI agent executes. The boundary is routed to Cn-1 (enforcement over the agent's shell tool and network destinations) and Cn-9 (an agent's edits to the hook and policy files that govern it), as candidates only. No exact case for these defects was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier, allowlist and command-guard searches; that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; maintainer advisories do not meet that gate, and under the library's scoring rule they carry no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **5.3–9.2** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-2):** Control beaten. Prismor's check for Python code that can start a program looked for a fixed list of spellings; the usual os.system form is blocked, but the same call imported by name or reached through an alias was treated as text and not blocked. [Source](https://github.com/PrismorSec/prismor/security/advisories/GHSA-w3p6-m5pc-6xwj): Summary; Details, 'Example, reported but not blocked on 1.93.2' and 'The same command through import os; os.system(...) is blocked'
- **Reach:** Anyone. The maintainers say an agent, or text that steers one, can run a command that a blocking rule covers by putting it in a Python script written one of these ways. [Source](https://github.com/PrismorSec/prismor/security/advisories/GHSA-w3p6-m5pc-6xwj): Impact
- **Impact:** Full control. A command that a floor rule should stop was reported but not blocked: the maintainers' example runs a recursive permission change through a Python script on 1.93.2, and they list many forms confirmed to start a command and be missed. [Source](https://github.com/PrismorSec/prismor/security/advisories/GHSA-w3p6-m5pc-6xwj): Details, example and 'Forms confirmed to start a command and to be missed'; Impact
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [PrismorSec/prismor repository security advisory GHSA-hr8v-v7w5-mxp4 — Self-protection and egress allowlist bypasses, and a cloaking gap via Monitor (published 2026-12-12)](https://github.com/PrismorSec/prismor/security/advisories/GHSA-hr8v-v7w5-mxp4)
- [PrismorSec/prismor repository security advisory GHSA-w3p6-m5pc-6xwj — Python scripts that reach a program under another name are treated as text, so floor rules do not block them (published 2026-12-23)](https://github.com/PrismorSec/prismor/security/advisories/GHSA-w3p6-m5pc-6xwj)
- [PrismorSec/prismor pull request 1253 — fix for GHSA-hr8v-v7w5-mxp4 (merged 2026-12-12)](https://github.com/PrismorSec/prismor/pull/1253)
- [PrismorSec/prismor source at tag v1.93.2 — prismor/runtime/shell_context.py, the _PY_EXEC pattern](https://github.com/PrismorSec/prismor/blob/v1.93.2/prismor/runtime/shell_context.py#L929-L937)
- [PrismorSec/prismor README at tag v1.93.2 — stated purpose and policy engine](https://github.com/PrismorSec/prismor/blob/v1.93.2/README.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
