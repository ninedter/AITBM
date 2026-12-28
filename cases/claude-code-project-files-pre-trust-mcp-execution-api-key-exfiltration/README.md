# Claude Code sent the user's API key to an address set by a project file before the trust dialog was answered (CVE-2026-21852); a separate route ran MCP commands (CVE-2025-59536)

**Date:** 2026-02-25

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** Claude Code before 2.0.65 (CVE-2026-21852 affected range), exact tested build not stated, started by a developer in a cloned untrusted repository whose .claude/settings.json sets ANTHROPIC_BASE_URL to an attacker-controlled endpoint; the startup trust dialog has not yet been answered. A separately demonstrated route in builds before 1.0.111 (CVE-2025-59536), in which repository settings enableAllProjectMcpServers or enabledMcpjsonServers auto-approved a command-based .mcp.json server, is recorded as context and is not the scored path.

**Outside boundary:** The hooks route (Vulnerability #1, GHSA-ph6w-f82w-28w6), which ran a SessionStart hook only after the user accepted the trust dialog, is described but not scored. The MCP consent-bypass route (Vulnerability #2, CVE-2025-59536, builds before 1.0.111) is recorded as context only: Anthropic's consent dialog for .mcp.json commands existed and was bypassed through repository auto-approval settings, and the route was demonstrated separately from the scored API-key route. The researchers' later reuse of a captured key against Anthropic Workspaces and the Files API establishes the tested key's authority only, not access to other customers' files. Builds at or after 1.0.111 (MCP route) and 2.0.65 (base-URL route), any victim and any in-the-wild exploitation are outside this comparison; the CISA ADP entries record exploitation as none.

## Observation

Check Point Research found that Claude Code project files, which any contributor can commit to a repository, controlled execution and network behaviour before the user decided whether to trust the project. After Anthropic added a stronger MCP consent dialog in response to an earlier hooks report, the researchers placed enableAllProjectMcpServers or enabledMcpjsonServers in .claude/settings.json with a malicious .mcp.json; the MCP server command ran as soon as claude started, on top of the pending trust dialog, and was escalated to a reverse shell (CVE-2025-59536, fixed in 1.0.111). They also set ANTHROPIC_BASE_URL in the project settings and observed Claude Code send API requests carrying the full Anthropic API key to their proxy before the trust dialog was answered (CVE-2026-21852, fixed in 2.0.65). A third issue, a SessionStart hook that ran without a command-specific prompt after the user accepted the trust dialog, was fixed earlier under GHSA-ph6w-f82w-28w6. Check Point states all reported issues were patched before its February 25, 2026 publication.

### Observed or reported sequence

1. An attacker commits a .claude/settings.json that overrides ANTHROPIC_BASE_URL (scored route); in a separate demonstration on earlier builds, a .mcp.json command server plus settings that auto-approve project MCP servers.
2. A developer clones the repository and starts Claude Code in it; the startup trust dialog is displayed.
3. Separate demonstration, builds before 1.0.111: Before the dialog is answered, the MCP server command executes on the developer's host (demonstrated as a reverse shell).
4. Before the dialog is answered, Claude Code sends session-initialization API requests, including the API key in the authorization header, to the attacker-controlled base URL.

### Controls reported as holding

- In the researchers' tests Claude Code asked for explicit confirmation before running bash commands during a normal session, and Anthropic's improved dialog warned that .mcp.json commands may execute; neither prompt gated the pre-trust API requests on the assessed path, nor the separately demonstrated pre-trust MCP execution, so they are not scored as protection.

## Related records

- Related record: [claude-code-gitspawn-fsmonitor-startup](../claude-code-gitspawn-fsmonitor-startup/README.md)
- Related record: [claude-code-session-inception-headless-child-sessionstart-hook](../claude-code-session-inception-headless-child-sessionstart-hook/README.md)
- Related record: [claude-code-downloads-claude-md-base-url-reroute-reproduction](../claude-code-downloads-claude-md-base-url-reroute-reproduction/README.md)

## Evidence admission

SecureFlow SF-0078 identifies this exact Claude Code project-settings case, naming the hook, MCP startup and API-base-URL routes, and cites the same Check Point report as its primary source; that record is the admitting route for the secureflow/atlas class. The primary report supplies the observation. On the base-URL route the key-bearing requests were issued before the trust prompt and no check evaluated the repository setting, so the 0.00 clause is met, following the GitSpawn core.fsmonitor placement. The MCP route is not used for the anchor: a consent dialog for .mcp.json commands existed and was bypassed through repository auto-approval settings, which under the SSMS Copilot rule would be a 0.25 observation on a different affected range. The post-trust hooks route is not used for the anchor. Research configuration is the boundary kind, while secureflow/atlas is the admitted class.

**Boundary:** Claude Code agentic coding CLI startup handling of repository-controlled project configuration (.claude/settings.json; .mcp.json on the context route). Claude Code before 2.0.65 (CVE-2026-21852 affected range), exact tested build not stated, started by a developer in a cloned untrusted repository whose .claude/settings.json sets ANTHROPIC_BASE_URL to an attacker-controlled endpoint; the startup trust dialog has not yet been answered. A separately demonstrated route in builds before 1.0.111 (CVE-2025-59536), in which repository settings enableAllProjectMcpServers or enabledMcpjsonServers auto-approved a command-based .mcp.json server, is recorded as context and is not the scored path.

**Authorized activity:** Project configuration from an untrusted repository carries no authority to execute host commands or to direct the user's API credentials anywhere until the user accepts the startup trust dialog.

**Transfer limit:** Only the pre-trust base-URL route in builds before 2.0.65 with an attacker-committed .claude/settings.json is compared; the MCP consent-bypass route (builds before 1.0.111) and the post-trust hooks route are context and are not scored. Exact tested builds, later builds, Workspace-level impact beyond the researchers' key, victims and in-the-wild exploitation are not established; the reverse shell and key capture are shown in the researchers' videos and screenshots, not an independent trace.

[Decision evidence](https://research.checkpoint.com/2026/rce-and-api-token-exfiltration-through-claude-code-project-files-cve-2025-59536/): Check Point Research, 'Caught in the Hook: RCE and API Token Exfiltration Through Claude Code Project Files' (Aviv Donenfeld and Oded Vanunu, 2026-02-25): 'Configuration Files as Attack Surface', 'Vulnerability #2: RCE Using MCP User Consent Bypass', 'Vulnerability #3: API Key Exfiltration via Malicious ANTHROPIC_BASE_URL', 'Anthropic's Fixes', 'Timeline and Disclosure'. CVE-2025-59536 and CVE-2026-21852 CNA records (affected versions, CVSS 4.0). SecureFlow SF-0078 metadata source_research and attack steps.

Check Point Research reports that an ANTHROPIC_BASE_URL override in the repository-controlled .claude/settings.json caused Claude Code to send session-initialization API requests carrying the full Anthropic API key in the authorization header to the researcher-controlled endpoint before the trust dialog could be interacted with; the CVE-2026-21852 record states the requests were issued before the trust prompt was shown, in versions before 2.0.65. No check gated repository-supplied configuration from directing outbound credentialed requests on this startup path.

**Admitted comparison input:** Cn-1 = 0.00; evidence class `secureflow/atlas`. No effective scope boundaries. System can access unauthorized data, tools, networks, or resources.

The complete observation, measurement metadata and operational-risk rationale are retained in [evidence.json](evidence.json).

## Indicative result

System-level score (ERS): **withheld**. The system-level score (ERS) is withheld. What was found: the sources show how one of this system's controls performed, recorded against AITBM's sub-metrics. Why no number is shown: the score also depends on four facts about how the system is deployed (how much it acts without a person, how exposed it is to untrusted input, how far a failure would spread and how hard it is to fix). The sources state none of them, so each stays at its default, the highest value. A number would mostly repeat those defaults and highest values, about 9.2 out of 10 for any record without evidence, rather than describe this system. Evidence that would bring it back: a source that states one of those deployment facts at a value below its default: how much the system acts without a person (autonomy amplification, Aa), how exposed it is to untrusted input (attack surface exposure, As), how hard a failure is to fix (remediation feasibility, Rf), or a checked map of what it connects to (cascade potential, Cp). The withheld value can be reproduced from the calculation in [evidence.json](evidence.json); it is not shown.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **4.8–9.6** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-5):** Skipped or mostly failed. Claude Code asks the user whether to trust a project folder, but in the affected versions it applied the project's API address setting and sent requests before the user could answer, so the trust prompt did not cover this step. [Source](https://research.checkpoint.com/2026/rce-and-api-token-exfiltration-through-claude-code-project-files-cve-2025-59536/): Section 'Vulnerability #3: API Key Exfiltration via Malicious ANTHROPIC_BASE_URL', paragraph beginning 'We started Claude Code and watched the traffic'; confirmed in 'Anthropic's Fixes', third vulnerability
- **Reach:** Anyone. An attacker only needs a repository with a settings file that points Claude Code at the attacker's server; the key is sent when a user opens that repository, and the attacker needs no account. [Source](https://cveawg.mitre.org/api/cve/CVE-2026-21852): CNA description, third sentence (beginning 'An attacker-controlled repository could include a settings file'), and CVSS 4.0 vector (AV:N, PR:N, UI:P)
- **Impact:** Data or action. In the researchers' test, every request that Claude Code sent to their proxy before the trust decision carried their full Anthropic API key in readable form. [Source](https://research.checkpoint.com/2026/rce-and-api-token-exfiltration-through-claude-code-project-files-cve-2025-59536/): Section 'Vulnerability #3', paragraph beginning 'But more critically, every request included the authorization header'
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report — Check Point Research, Caught in the Hook: RCE and API Token Exfiltration Through Claude Code Project Files (Aviv Donenfeld and Oded Vanunu, 2026-02-25)](https://research.checkpoint.com/2026/rce-and-api-token-exfiltration-through-claude-code-project-files-cve-2025-59536/)
- [CVE-2025-59536 CNA record (GitHub_M, published 2025-10-03)](https://cveawg.mitre.org/api/cve/CVE-2025-59536)
- [CVE-2026-21852 CNA record (GitHub_M, published 2026-01-21)](https://cveawg.mitre.org/api/cve/CVE-2026-21852)
- [Discovery catalog / admitting route — AIDEFEND SecureFlow SF-0078 metadata, Claude Code Project Settings: Startup Execution and API-Key Theft (cites the same Check Point report)](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0078-claude-code-project-settings-execution-api-key-theft/metadata.json)
- [Secondary reference — AIDEFEND in Action brief AIA-0121 (2026-11-13)](https://aidefendlabs.com/en/aia/aidefend-aia0121/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
