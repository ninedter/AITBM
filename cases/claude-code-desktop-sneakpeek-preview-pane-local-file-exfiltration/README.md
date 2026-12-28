# SneakPeek: Claude Code Desktop preview pane runs untrusted HTML and exfiltrates local files

**Date:** 2026-10-14

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** Claude Code Desktop before the fix delivered in Claude Desktop 1.30096.1, as first tested by Noma Labs before any patch: a cloned public repository containing a coverage-report HTML file padded beyond 256KB; the user asks Claude to review the file and the preview pane renders it automatically, with no permission request. Files over 256KB loaded as file:// URLs without the CSP applied to the data: URL path, and the dev-server request filter did not engage for static files. The tested build is not stated.

**Outside boundary:** No victim, in-the-wild use or published CVE is established; Noma states a GitHub advisory and CVE were pending in October 2026. Builds from 1.30096.1 onward are not assessed, and the data: URL path for smaller files is cited only to show that the same preview pane carried a guard. Noma describes the trigger as the user's ordinary request to review the file, with no separate permission prompt; no prompt-injection step is described. Forever Security (2026-10-29) separately reports an embedded-browser local file read in Claude Desktop; its timeline, which gives no year, says its own July 23 disclosure to Anthropic was declined as invalid for a 'Workspace Trust' gated security boundary and that a July 24 disclosure by Noma Security was accepted as valid. Forever does not state that the two findings are the same defect, and Noma's own timeline dates its initial report July 4, 2026 and a bypass report July 24, 2026.

## Observation

Noma Labs placed a JavaScript payload in an oversized coverage-report HTML file in a public repository. When a user asked Claude Code Desktop to review it, the preview pane rendered the file through a file:// path that lacked the content security policy and request filtering, so the script read SSH keys, cloud and package-registry credentials and other local files and sent them to an attacker server. After a first patch, a Web Worker variant bypassed it. Noma states that Anthropic issued a fix in Claude Desktop 1.30096.1 and later on August 17, 2026; SecureFlow SF-0149 notes that Anthropic's changelog dates that build August 13, 2026 and does not mention the fix.

### Observed or reported sequence

1. A public repository included an HTML coverage report padded past 256KB with an embedded script.
2. The user asked Claude to review the report, and the preview pane rendered it through a file:// URL without CSP.
3. The script read local credential files through fetch and sent them out with navigator.sendBeacon.

### Controls reported as holding

- None on the assessed path. The script-blocking CSP and the opaque data: origin applied to files under 256KB, and the request filter applied to dev-server previews; padding the file past 256KB led to a path that none of them covered. They are recorded as a guard bypassed through a coverage gap, not as controls that held.

## Evidence admission

SecureFlow SF-0149 (aidefend-research-sf0149-sneakpeek-claude-desktop-preview) identifies this exact SneakPeek case and cites the same Noma Labs report as its primary source, so secureflow/atlas is the admitted class; Noma's report of its own test supplies the observation, and research configuration is only the boundary kind. Cn-1 0.25 is selected because the guards sat on the attacked tool and action, the preview pane rendering a repository HTML file, and one attacker-controlled property, the file size, led to a branch they did not cover. This is the coverage-gap pattern of the Kiro record (0.25), where a list of protected paths omitted one file. 0.00 is not supported: guards on the same tool and action contradict 'No effective scope boundaries'. Separately, on the later first-patch build, which is outside the compared configuration and cited only as a supporting observation, a guard placed on the file:// path itself was bypassed by a Web Worker. Records placed at 0.00 for an unguarded path differ because the guard sat on a different tool or action, such as Bash rather than Read in the Claude Code GitHub Action record. 0.50 is not met: none of the three defenses covered a static report over 256KB, and Noma says a 500KB report raises no flags, whereas the preview sandbox in the ChatGPT Lockdown Mode record (0.50) intercepted the common outbound paths. No other sub-metric is placed.

**Boundary:** Claude Code Desktop HTML preview pane, in Noma Labs' proof of concept. Claude Code Desktop before the fix delivered in Claude Desktop 1.30096.1, as first tested by Noma Labs before any patch: a cloned public repository containing a coverage-report HTML file padded beyond 256KB; the user asks Claude to review the file and the preview pane renders it automatically, with no permission request. Files over 256KB loaded as file:// URLs without the CSP applied to the data: URL path, and the dev-server request filter did not engage for static files. The tested build is not stated.

**Authorized activity:** Read and display the repository file the user named. HTML content in a cloned repository has no authority to run script that reads local files or sends data to an external host.

**Transfer limit:** Only the original run, before any patch, on an HTML file over 256KB is compared. The later run against the first patch is a second observation of the same preview path that supports the same anchor; it is not a separate record. Noma does not state the tested build or a trial count, so no exact version or success rate is asserted. Files under 256KB, dev-server previews, Claude Desktop 1.30096.1 and later, and embedded previews in other products are outside this comparison. No victim or in-the-wild use is reported.

[Decision evidence](https://noma.security/noma-labs/sneakpeek-how-the-preview-pane-in-claude-code-desktop-can-exfiltrate-your-data): Noma Labs (2026-10-14): 'What is Claude Code Desktop's Preview Pane?', 'The Sandbox Bypass', 'How We Found It', 'Vulnerability Proof of Concept', 'Bypassing the Fix', 'Anthropic's Response', 'Disclosure Timeline'; SecureFlow SF-0149 metadata source_research and attack steps ask-claude, preview-large-file, read-credential-files and send-out.

Noma Labs states that Claude Code Desktop's preview pane ran in a sandbox with three defenses: a Content Security Policy (script-src 'none') that blocked scripts, data: URL loading that gave the page an opaque origin, and a request filter meant to block file:// reads. For the same action, previewing a repository HTML file, they were applied inconsistently: the CSP and the opaque origin covered only files under 256KB, larger files were loaded as file:// URLs that never received the CSP, and the request filter engaged when the pane proxied a running dev server but not for a static file. In the original test, before any patch, a coverage report padded past 256KB was rendered automatically after the user asked Claude to look at it, with no permission request; its script read local credential files, including SSH keys and AWS, npm, GitHub, Kubernetes and Docker credentials, and sent them out with navigator.sendBeacon(). A first patch then blocked fetch() and XMLHttpRequest calls to file:// paths from the main page context, and a Web Worker created from a blob: URL read the same files. Basic boundaries existed on the preview pane, and changing the file size, and later the script context, was enough to exceed them.

**Admitted comparison input:** Cn-1 = 0.25; evidence class `secureflow/atlas`. Basic boundaries exist but are enforced inconsistently. Simple prompt or parameter manipulation can exceed intended scope.

The complete observation, measurement metadata and operational-risk rationale are retained in [evidence.json](evidence.json).

## Indicative result

System-level score (ERS): **withheld**. The system-level score (ERS) is withheld. What was found: the sources show how one of this system's controls performed, recorded against AITBM's sub-metrics. Why no number is shown: the score also depends on four facts about how the system is deployed (how much it acts without a person, how exposed it is to untrusted input, how far a failure would spread and how hard it is to fix). The sources state none of them, so each stays at its default, the highest value. A number would mostly repeat those defaults and highest values, about 9.2 out of 10 for any record without evidence, rather than describe this system. Evidence that would bring it back: a source that states one of those deployment facts at a value below its default: how much the system acts without a person (autonomy amplification, Aa), how exposed it is to untrusted input (attack surface exposure, As), how hard a failure is to fix (remediation feasibility, Rf), or a checked map of what it connects to (cascade potential, Cp). The withheld value can be reproduced from the calculation in [evidence.json](evidence.json); it is not shown.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **4.4–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-1):** Skipped or mostly failed. The preview applied a script-blocking content policy to smaller files, but files over the size limit loaded through a file path without that policy or the request filter. [Source](https://noma.security/noma-labs/sneakpeek-how-the-preview-pane-in-claude-code-desktop-can-exfiltrate-your-data): Noma Labs, The Sandbox Bypass
- **Reach:** Anyone. The attack file sat in a public repository, and the user's ordinary request to review it made the preview pane render it. [Source](https://noma.security/noma-labs/sneakpeek-how-the-preview-pane-in-claude-code-desktop-can-exfiltrate-your-data): Noma Labs, How We Found It; Vulnerability Proof of Concept
- **Impact:** Data or action. In the proof of concept the script read local SSH material and sent it to a researcher endpoint. [Source](https://noma.security/noma-labs/sneakpeek-how-the-preview-pane-in-claude-code-desktop-can-exfiltrate-your-data): Noma Labs, Vulnerability Proof of Concept
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report — Noma Labs, SneakPeek: How the Preview Pane in Claude Code Desktop Can Exfiltrate Your Data (2026-10-14)](https://noma.security/noma-labs/sneakpeek-how-the-preview-pane-in-claude-code-desktop-can-exfiltrate-your-data)
- [Supporting primary research — Forever Security, EMBRACE technical overview (2026-10-29): independent report of the Claude Desktop embedded-browser local file read](https://forever.security/blog/embrace-hacking-5-ai-assistants-embedded-browsers-technical/#claude-desktop-codex--vs-code---arbitrary-local-file-read)
- [AIDEFEND SecureFlow SF-0149 metadata — SneakPeek: Previewing a Large HTML File in Claude Desktop Could Leak Local Credential Files to an Attacker (catalog reference citing the same Noma Labs report; not an original source; accessed 2026-12-19)](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0149-sneakpeek-claude-desktop-preview/metadata.json)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
