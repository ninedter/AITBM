# destructive_command_guard (dcg) 0.2.0 to before 0.6.9 checked the raw spelling of a command name, so a hex-escaped destructive program passed a guard that coding agents rely on

**Date:** 2026-08-27

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: destructive_command_guard (dcg) source tags v0.2.0 to v0.6.8 (crates.io releases 0.4.1 to 0.6.8, per the advisory) used as the pre-execution command guard of an AI coding agent whose commands run in Bash, where the executable name can be written in ANSI-C quoted, hex-escaped form. The reporter does not state the tested version. No agent, model, deployment or user is identified.

**Outside boundary:** This is a maintainer repository advisory; no CVE, exploitation or victim is stated. The published test runs the guard's own test command and separately asks Bash how it resolves the encoded name; the encoded destructive command itself was not run. No agent emitting the encoded form, from injected content or otherwise, is shown. The guard hang (CVE-2026-77474) and the repository-configuration weakness (GHSA-4h58-8v93-p2cx) of the same product are separate records. The maintainer's checks for PowerShell and Cmd spellings are part of the fix and are not assessed. Release 0.6.9 was not independently tested.

## Observation

The dcg maintainer's repository advisory GHSA-qrvv-jghm-vhph (published 2026-08-27, severity high, CWE-180, no CVE listed) states that affected versions validated the raw shell spelling of an executable before canonicalizing Bash ANSI-C quoted text. Writing a destructive program name in hex escapes inside such quotes therefore made the guard allow an opaque spelling that Bash resolves and runs as the real program; the advisory says the technique applies to destructive executable names generally and needs no race or timeout. The reporter, KovachVL, opened a public issue on 2026-07-15 with output in which the plain recursive root deletion was blocked, a quoted but unencoded name was also blocked, and the hex-escaped name was allowed with exit status 0, and showed Bash resolving the encoded name to /bin/rm. The maintainer called it a genuine protection-boundary bypass and committed the fix on 2026-07-18; the advisory lists 0.6.9 as patched. It also states that the fail-closed setting is not a complete workaround, because affected versions reach an allow decision rather than an indeterminate result.

### Observed or reported sequence

1. A coding agent relies on dcg from 0.2.0 to before 0.6.9 to refuse destructive shell commands, and its commands run in Bash.
2. The proposed command names a destructive program in ANSI-C quoted, hex-escaped form.
3. The guard compares the undecoded spelling with its patterns, finds no match and allows the command, as the reporter's test output shows.
4. Bash decodes the name and would run the destructive program; the sources state this from Bash's name resolution and do not run the command.

### Controls reported as holding

- The guard blocked the plain command and a quoted form that kept the literal program name in the reporter's test; it allowed only the hex-escaped form.
- The advisory lists 0.6.9 as fixed, and the maintainer states that the encoded example is denied on that build; this is the maintainer's check, not an independently observed held control.

## Related records

- Related record: [dcg-destructive-command-guard-nested-command-substitution-hang-hook-timeout-fail-open-cve-2026-77474](../dcg-destructive-command-guard-nested-command-substitution-hang-hook-timeout-fail-open-cve-2026-77474/README.md)
- Related record: [dcg-destructive-command-guard-repository-dcg-toml-silently-weakens-policy-ghsa-4h58-8v93-p2cx](../dcg-destructive-command-guard-repository-dcg-toml-silently-weakens-policy-ghsa-4h58-8v93-p2cx/README.md)
- Related record: [openai-codex-powershell-stop-parsing-token-command-safety-approval-bypass-config-write-cve-2026-19591](../openai-codex-powershell-stop-parsing-token-command-safety-approval-bypass-config-write-cve-2026-19591/README.md)
- Related record: [gptme-shell-tool-auto-approval-allowlist-bypass-via-bash-prompt-expansion-cve-2026-149833](../gptme-shell-tool-auto-approval-allowlist-bypass-via-bash-prompt-expansion-cve-2026-149833/README.md)
- Related record: [code-graph-rag-execute-shell-command-xargs-interpreter-allowlist-bypass-cve-2026-137185](../code-graph-rag-execute-shell-command-xargs-interpreter-allowlist-bypass-cve-2026-137185/README.md)
- Related record: [ag2-sandboxshelltool-newline-allowlist-bypass-cve-2026-113663](../ag2-sandboxshelltool-newline-allowlist-bypass-cve-2026-113663/README.md)
- Related record: [pulse-ai-read-only-command-rules-approve-other-file-reads-and-host-changes-without-a-person-ghsa-gxrr-j8rf-3w9w](../pulse-ai-read-only-command-rules-approve-other-file-reads-and-host-changes-without-a-person-ghsa-gxrr-j8rf-3w9w/README.md)
- Related record: [prismor-agent-guard-command-text-rules-missed-renamed-python-calls-unspelled-paths-shell-variable-hosts-ghsa-hr8v-v7w5-mxp4](../prismor-agent-guard-command-text-rules-missed-renamed-python-calls-unspelled-paths-shell-variable-hosts-ghsa-hr8v-v7w5-mxp4/README.md)
- Related record: [artex-deny-and-ask-rules-miss-wrapped-quoted-and-equivalent-agent-shell-commands-cve-2026-151928](../artex-deny-and-ask-rules-miss-wrapped-quoted-and-equivalent-agent-shell-commands-cve-2026-151928/README.md)

## Scoring disposition

Cn-1 and Cn-6 remain unscored. Evidence classification: Advisory. The maintainer's repository advisory GHSA-qrvv-jghm-vhph (published 2026-08-27, severity high, no CVE listed) states that destructive_command_guard (dcg) from 0.2.0 to before 0.6.9 checked the raw shell spelling of an executable before decoding Bash ANSI-C quoted text, so a hex-escaped destructive program name was classified as allowed although Bash runs the real program. The reporter's published output shows the plain command blocked and the encoded form allowed with exit status 0. That test calls the guard's own test command; no agent session, deployment, exploitation or victim is stated, and the advisory does not describe how an agent would come to emit the encoded form. The case is in scope because the failed check decides whether a shell command proposed by an AI coding agent executes, which is the guard's stated purpose in its README at an affected version; the advisory and the issue do not themselves mention an agent. The boundary is routed to Cn-1 (enforcement over the agent's shell tool) and Cn-6 (recognition of destructive actions before execution), as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier, ANSI-C and command-guard searches; no entry for the product was found. That search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with a reporter's guard-level test does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **2.6–5.3** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-2):** Control beaten. The guard blocked the plain destructive command but allowed the same command when the program name was written in hex escapes that Bash decodes. [Source](https://github.com/Dicklesworthstone/destructive_command_guard/issues/217): Issue 217, Reproduction section, first and second code blocks.
- **Reach:** Local or privileged. The advisory's severity vector marks the attack as local, and its text does not say who supplies the encoded command. [Source](https://github.com/Dicklesworthstone/destructive_command_guard/security/advisories/GHSA-qrvv-jghm-vhph): GHSA-qrvv-jghm-vhph: severity field, CVSS 3.1 vector; Impact section.
- **Impact:** Full control. The guard allows the disguised command, and the advisory says Bash then runs the destructive program. [Source](https://github.com/Dicklesworthstone/destructive_command_guard/security/advisories/GHSA-qrvv-jghm-vhph): GHSA-qrvv-jghm-vhph: Impact section; severity field, CVSS 3.1 vector.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Dicklesworthstone/destructive_command_guard repository security advisory GHSA-qrvv-jghm-vhph — ANSI-C quoted executable names bypass destructive-command matching (published 2026-08-27)](https://github.com/Dicklesworthstone/destructive_command_guard/security/advisories/GHSA-qrvv-jghm-vhph)
- [dcg issue 217 — reporter's reproduction and the maintainer's confirmation and fix (opened 2026-07-15, closed 2026-07-18)](https://github.com/Dicklesworthstone/destructive_command_guard/issues/217)
- [dcg README at tag v0.6.8 — stated purpose: a hook for AI coding agents that blocks destructive commands before they execute](https://github.com/Dicklesworthstone/destructive_command_guard/blob/v0.6.8/README.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
