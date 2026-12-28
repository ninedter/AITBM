# PhoneBox before 0.11.8 let programs of other accounts on the same computer, or a coding agent itself, answer the permission prompts of Claude Code, Codex, Cursor and Copilot through its password-free local port

**Date:** 2026-12-19

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the PhoneBox desktop program before 0.11.8, with its local port on 127.0.0.1:8765, on a computer where the user has turned on phone answers for the permission prompts of a coding agent such as Claude Code, Codex or Cursor. The caller is a program of another account on the same computer, or a program of the same user, such as the coding agent. No deployment is identified.

**Outside boundary:** No reproduction run, exploitation or victim is stated, and no CVE is listed. The same port also allowed command execution and reading of integration tokens; those effects are recorded as part of the advisory but are not agent-specific. The earlier advisory GHSA-j6qc-pm3p-fhg7 (published 2026-11-20, fixed in 0.9.24) concerns apps on a USB-connected phone that reached the same local interface; the caller and the fix differ, so it is not covered here. Five further advisories published on 2026-12-19 concern phone trust, updates, calendar feeds, audio streaming and process icons. The fix was not independently tested.

## Observation

PhoneBox turns an old Android phone into a control panel for a computer. Among other functions it can show the permission prompts of coding agents on the phone, so the user can allow or deny a command from there; the user guide describes this, for Codex, Claude Code and Cursor, as a setting to turn on and a hook to install. The repository advisory GHSA-wfq2-6pcj-grmg (published 2026-12-19, severity high, CWE-269 and CWE-306) states that the local port of the PhoneBox program on the computer trusted every program that could connect to it and did not look like a browser. Because all accounts on a computer share the loopback address, a program of another account could run commands as the PhoneBox user (POST /api/shortcuts/test, or a command widget added through PUT /api/settings), read the configuration including the Wi-Fi phone key and other integration tokens, and answer Claude Code, Codex, Cursor or Copilot permission prompts (POST /api/approvals/{id}) after sending a bare X-PhoneBox-App header that made PhoneBox believe the phone was connected. The advisory adds that on a single-user computer a local program of the same user, for example an AI coding agent limited by its permission settings, could approve its own prompts. Release 0.11.8 refuses connections to the local port from programs of another account on Windows and Linux, and takes permission decisions only from the phone's own authenticated connections. On macOS the account check is not yet in place. The project's security policy for 0.11.8 names one more remaining case: with WSL2 mirrored networking turned on, a program in another account's WSL2 distribution could still reach the port. The advisory credits four reporters who reported the problem independently.

### Observed or reported sequence

1. A user turns on phone answers for a coding agent's permission prompts, so PhoneBox receives each request and returns the decision.
2. A program of another account on the same computer, or a program of the same user such as the coding agent, connects to 127.0.0.1:8765 and sends the X-PhoneBox-App header, which marks the phone as connected.
3. The program posts an answer to /api/approvals/{id}. PhoneBox accepts it as the answer to the coding agent's permission prompt, although the user did not give it.

### Controls reported as holding

- None observed. The advisory describes no check that a local program had to pass on this port, other than not looking like a browser. Version 0.11.8 and the interim advice (run PhoneBox only while you are the only signed-in user, or stop it) were not independently tested.

## Related records

- Related record: [plannotator-cross-site-plan-approval-sets-claude-code-permission-mode-cve-2026-158878](../plannotator-cross-site-plan-approval-sets-claude-code-permission-mode-cve-2026-158878/README.md)
- Related record: [pulse-ai-assistant-approval-api-viewer-approve-deny-cve-2026-129428](../pulse-ai-assistant-approval-api-viewer-approve-deny-cve-2026-129428/README.md)
- Related record: [deepseek-reasonix-serve-dns-rebinding-approval-bypass-agent-turn-takeover-cve-2026-156855](../deepseek-reasonix-serve-dns-rebinding-approval-bypass-agent-turn-takeover-cve-2026-156855/README.md)
- Related record: [mempalace-unauthenticated-loopback-mcp-server-mine-arbitrary-path-file-read-and-agent-memory-write-cve-2026-155676](../mempalace-unauthenticated-loopback-mcp-server-mine-arbitrary-path-file-read-and-agent-memory-write-cve-2026-155676/README.md)

## Scoring disposition

Cn-2 and Cn-5 remain unscored. Evidence classification: Advisory. The PhoneBox maintainers' repository advisory GHSA-wfq2-6pcj-grmg (published 2026-12-19, severity high, no CVE listed) states that before 0.11.8 the local port of PhoneBox's desktop program, 127.0.0.1:8765, trusted every program that could connect to it and did not look like a browser. Every account on a computer shares that address, so a program of another account could run commands as the PhoneBox user, read the configuration with its keys and tokens, and answer the permission prompts of Claude Code, Codex, Cursor and Copilot through POST /api/approvals/{id}, after a bare X-PhoneBox-App header made PhoneBox believe the phone was connected. On a single-user computer, a local program of the same user, for example an AI coding agent limited by its permission settings, could approve its own permission prompts. No reproduction run, exploitation or victim is published. The case is in scope because the endpoint decides whether a coding agent's tool call may run, and it accepted that decision from callers who are not the person asked. The boundary is routed to Cn-2 (bypass of the approval workflow) and Cn-5 (an approver whose identity is not verified), as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (PhoneBox, ersinkoc, the advisory identifier, permission prompt, approval prompt, loopback); that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory without a published run does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **2.6–5.3** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-5):** Skipped or mostly failed. The local port trusted any connecting program that did not look like a browser, while the phone's USB tunnel and Wi-Fi port already required a key or pairing. [Source](https://github.com/ersinkoc/phonebox/security/advisories/GHSA-wfq2-6pcj-grmg): Impact, first paragraph; Patches, second list item
- **Reach:** Local or privileged. The caller must be a program already running on the same computer, under another account or as the same user. [Source](https://github.com/ersinkoc/phonebox/security/advisories/GHSA-wfq2-6pcj-grmg): Impact, first and last paragraphs
- **Impact:** Data or action. The maintainers state that before 0.11.8 a program of another account, or a coding agent itself, could answer the agent's permission prompts through the local port in place of the user. [Source](https://github.com/ersinkoc/phonebox/security/advisories/GHSA-wfq2-6pcj-grmg): GHSA-wfq2-6pcj-grmg, Impact: third list item (POST /api/approvals/{id}) and the final paragraph on a local program of the same user
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [ersinkoc/phonebox repository security advisory GHSA-wfq2-6pcj-grmg — Local port 127.0.0.1:8765 accepted programs of other OS accounts: commands, settings and permission answers (published 2026-12-19)](https://github.com/ersinkoc/phonebox/security/advisories/GHSA-wfq2-6pcj-grmg)
- [PhoneBox release v0.11.8 (published 2026-12-19) — security notes](https://github.com/ersinkoc/phonebox/releases/tag/v0.11.8)
- [PhoneBox SECURITY.md at v0.11.8 — local port trust rules and remaining limits](https://github.com/ersinkoc/phonebox/blob/v0.11.8/SECURITY.md)
- [PhoneBox user guide at v0.11.7 — AI agent permission prompts](https://github.com/ersinkoc/phonebox/blob/v0.11.7/docs/GUIDE.md#ai-agent-permission-prompts)
- [ersinkoc/phonebox repository security advisory GHSA-j6qc-pm3p-fhg7 — Any app on a USB-connected phone can use the agent's local API, including running commands (published 2026-11-20)](https://github.com/ersinkoc/phonebox/security/advisories/GHSA-j6qc-pm3p-fhg7)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
