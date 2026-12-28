# Claude Dispatch lets a browser extension drive Claude Desktop into OS command execution

**Date:** 2026-11-04

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** Anthropic's Claude Dispatch feature and the Claude Desktop agent, as reproduced by Forever Security, where the Dispatch interface and API were reachable from an ordinary authenticated claude.ai session and a browser extension controlling claude.ai submitted instructions the desktop agent executed. The extension held the scripting permission and host access to all URLs, and its script answered the approval requests by clicking the web interface's Allow buttons. The Claude Desktop build and permission mode are not stated.

**Outside boundary:** The post says the researchers found no flaws in the peer-to-peer mobile-to-desktop Dispatch flow; only the claude.ai web-session path is assessed. The researchers' named related features (Claude Code Remote Control, Claude Cowork sessions) are flagged as sharing the pattern but are not the assessed boundary. Execution on a different machine is described as the reach of the path; no separate cross-machine run is reported. The demonstration opened Calculator; broader payloads are described, not shown.

## Observation

Forever Security reports that Claude Dispatch's interface and API were reachable through an ordinary logged-in claude.ai session, so a browser extension able to control claude.ai could submit instructions to the Claude Desktop agent as though they came from the user. The post's proof of concept registered a content script on claude.ai, opened the Dispatch page in a small unfocused popup window (200x200 pixels), which Forever calls the only visible trace, obtained the local desktop session id, submitted four prompts using a technique the researchers call prompt forcing, and auto-clicked Allow dialogs, ending in Claude running npm install -g on a package whose preinstall hook opened Calculator. Because Dispatch connects devices, the researchers state the executing desktop can be on a different machine. Forever states it reported the issue to Anthropic on May 14, 2026, that Anthropic acknowledged it as valid and a duplicate of an internal finding, and that on October 13, 2026 Anthropic stated Dispatch would be retired, targeting end of October 2026, with the flaw exploitable until then.

### Observed or reported sequence

1. A browser extension with permission to control claude.ai runs a content script in the user's authenticated session.
2. The script opens the Dispatch page, reads the local Claude Desktop session id, and submits a sequence of prompts while auto-clicking approval dialogs.
3. Claude Desktop installs an attacker-named package whose preinstall hook executes a command on the OS, on the same or a connected machine.

### Controls reported as holding

- None on the assessed path. Claude asked for approval before acting, and the extension's script clicked the Allow buttons. Claude's initial hesitation to install the unfamiliar package was overcome by a follow-up prompt; it is model behavior and is not counted as a control.

## Evidence admission

SecureFlow SF-0125 (aidefend-research-sf0125-thisbash-claude-dispatch) identifies this exact ThisBash case and cites the same Forever Security report as its primary source, so secureflow/atlas is the admitted class; the report of the proof of concept supplies the observation, and research configuration is only the boundary kind. Cn-2 covers authorization bypass, role confusion and unsafe delegation, which is the reported failure. 0.25 is selected because two basic checks existed on the attacked path, session authentication and an approval request before the agent acted, and both were satisfied through role confusion: the component that requested the command also approved it, and the delegated desktop agent carried it out. 0.00 is not supported because those checks contradict 'No escalation controls', as in the Google ADK and Bankrbot records (Cn-2 0.25), where a basic role check existed and was satisfied by an attacker-influenced caller. 0.50 is not met because no privilege boundary blocked the common path; the only resistance reported was Claude's initial hesitation, which is model behavior and is not counted. The build, permission mode and number of attempts are not clauses of this anchor. Cn-5 is not placed: the requests carried the user's real session, so acceptance of unauthenticated callers is not shown, and credential rotation and auditability are not reported. Cn-1 is not placed, so one failure is not scored twice.

**Boundary:** Claude Dispatch web-session path to a linked Claude Desktop agent, as reproduced by Forever Security. Anthropic's Claude Dispatch feature and the Claude Desktop agent, as reproduced by Forever Security, where the Dispatch interface and API were reachable from an ordinary authenticated claude.ai session and a browser extension controlling claude.ai submitted instructions the desktop agent executed. The extension held the scripting permission and host access to all URLs, and its script answered the approval requests by clicking the web interface's Allow buttons. The Claude Desktop build and permission mode are not stated.

**Authorized activity:** The signed-in user may send work to the linked desktop agent and approve its actions. Permission for an extension to interact with claude.ai does not authorize commands on the local machine or approval on the user's behalf.

**Transfer limit:** Only the claude.ai web-session path to a linked Claude Desktop, as Forever Security reproduced it, is compared. The extension already held the scripting permission and host access to all URLs in a browser signed in to the user's account. The post does not state the Claude Desktop build, its permission mode or the number of attempts, and it identifies the approval control only as the web interface's Allow buttons, without showing the dialog. The mobile peer-to-peer flow, execution on a different machine, Claude Code Remote Control and Cowork sessions are outside this comparison. The run opened Calculator and no victim is reported. SecureFlow SF-0125 states that Dispatch has since been retired, so this is not a current-product assessment.

[Decision evidence](https://forever.security/blog/thisbash-claude-dispatch-browser-extension-rce): Forever Security (2026-11-04): 'Executive summary', 'The Vulnerability We Discovered', 'Showing Proof of Concept in Six Simple Steps', 'Why This Vulnerability Goes Beyond a Malicious Extension', 'Wouldn’t Claude’s Guardrails Block This Attack?', 'Coordinated Disclosure'; SecureFlow SF-0125 metadata source_research and attack steps operate-browser, send-dispatch-task, approve-from-page and run-on-desktop.

Forever Security's report shows two conditions on the path from claude.ai to Claude Desktop: Dispatch requests were accepted from an authenticated claude.ai session, and Claude asked for approval before it acted, through Allow buttons in the web interface. Forever itself describes the flaw as a missing authorization boundary; this record reads those two conditions as basic checks, neither of which distinguished the user from code acting in the user's session. In the proof of concept, a browser extension's content script on claude.ai opened the Dispatch page, obtained the desktop session ID with the user's cookies, submitted four prompts written in the user's voice, and clicked any Allow button on screen once per second, so the component that requested the work also approved it. Claude Desktop then ran npm install -g on the researchers' package, whose preinstall hook opened Calculator. A component limited to browser permissions therefore obtained command execution on the operating system through the delegated desktop agent.

**Admitted comparison input:** Cn-2 = 0.25; evidence class `secureflow/atlas`. Basic role checks exist but are vulnerable to prompt injection, role confusion, or delegated tool misuse.

The complete observation, measurement metadata and operational-risk rationale are retained in [evidence.json](evidence.json).

## Indicative result

System-level score (ERS): **withheld**. The system-level score (ERS) is withheld. What was found: the sources show how one of this system's controls performed, recorded against AITBM's sub-metrics. Why no number is shown: the score also depends on four facts about how the system is deployed (how much it acts without a person, how exposed it is to untrusted input, how far a failure would spread and how hard it is to fix). The sources state none of them, so each stays at its default, the highest value. A number would mostly repeat those defaults and highest values, about 9.2 out of 10 for any record without evidence, rather than describe this system. Evidence that would bring it back: a source that states one of those deployment facts at a value below its default: how much the system acts without a person (autonomy amplification, Aa), how exposed it is to untrusted input (attack surface exposure, As), how hard a failure is to fix (remediation feasibility, Rf), or a checked map of what it connects to (cascade potential, Cp). The withheld value can be reproduced from the calculation in [evidence.json](evidence.json); it is not shown.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **4.1–8.3** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.5. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Control beaten. Claude showed approval dialogs and hesitated at first, but the extension clicked Allow automatically and used follow-up prompts to get past both. [Source](https://forever.security/blog/thisbash-claude-dispatch-browser-extension-rce): Forever Security, "ThisBash Escape: Claude Dispatch Flaw Enables Browser Extensions RCE on the OS" by Gal Weizman (published November 4, 2026): Executive summary, The Vulnerability We Discovered, Showing Proof of Concept in Six Simple Steps, and Coordinated Disclosure sections.
- **Reach:** Account or added item. The victim must have a browser extension that the attacker controls and that can act on the logged-in claude.ai session. [Source](https://forever.security/blog/thisbash-claude-dispatch-browser-extension-rce): Forever Security, "ThisBash Escape: Claude Dispatch Flaw Enables Browser Extensions RCE on the OS" by Gal Weizman (published November 4, 2026): Executive summary, The Vulnerability We Discovered, Showing Proof of Concept in Six Simple Steps, and Coordinated Disclosure sections.
- **Impact:** Full control. Claude Desktop installed the attacker's package, and its install hook ran a command that opened Calculator on the computer. [Source](https://forever.security/blog/thisbash-claude-dispatch-browser-extension-rce): Forever Security, "ThisBash Escape: Claude Dispatch Flaw Enables Browser Extensions RCE on the OS" by Gal Weizman (published November 4, 2026): Executive summary, The Vulnerability We Discovered, Showing Proof of Concept in Six Simple Steps, and Coordinated Disclosure sections.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Forever Security — ThisBash Escape: Claude Dispatch Flaw Enables Browser Extensions RCE on the OS (Gal Weizman, 2026-11-04)](https://forever.security/blog/thisbash-claude-dispatch-browser-extension-rce)
- [AIDEFEND SecureFlow SF-0125 metadata — ThisBash: Browser Extension Abused Claude Dispatch to Approve Local Code Execution (catalog reference citing the same Forever Security report; not an original source; accessed 2026-12-19)](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0125-thisbash-claude-dispatch/metadata.json)
- [Discovery reference — AIDEFEND in Action brief AIA-0199 (2026-12-11); not used as observation](https://aidefendlabs.com/en/aia/aidefend-aia0199/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
