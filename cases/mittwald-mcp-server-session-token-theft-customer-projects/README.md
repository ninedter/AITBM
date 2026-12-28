# mittwald MCP server exploited: AI-assistant session tokens stolen and 56 projects compromised

**Date:** 2026-11-07

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** mittwald's hosted MCP server for mStudio, the OAuth2 service through which customers connected AI assistants such as Claude or ChatGPT to their hosting accounts, as operated in production until it was shut down on November 4, 2026: per-user mittwald API access and refresh tokens held in a session store readable from inside the server container, tools partly built as wrappers around the mittwald CLI, a generateSshKey tool that built a shell command from caller-supplied strings, a writable container filesystem and unrestricted internet egress. Version and build not stated.

**Outside boundary:** The second phase from November 9, 2026, including the Neos upload-handler zero-day used against mittwald.de, hosting accounts in the Kundencenter compromised through vulnerable customer applications or reused passwords, and the attacks by other actors; the extension-webhook server-side request forgery attempted with a compromised employee account, which runs through mittwald's extension management rather than the MCP server; the AI assistants that customers connected; and mittwald's inference, from the tempo of the attack, that the attacker used AI tools. The planned redesigned MCP server is not assessed.

## Observation

mittwald, a German hosting provider, reports that an attacker first tested a vulnerability in its MCP server on October 21, 2026, operated as a regular user from October 23, and on October 27 registered an account at 14:58 and exploited the MCP server flaw at 15:03. Its post-mortem of November 25, 2026 identifies the flaw as shell injection in the MCP tool for creating SSH keys: the caller's comment and passphrase strings were inserted into an ssh-keygen command run through a shell. With a shell in the container the attacker read the session store holding the OAuth tokens of all active users, including mittwald employees, and used them through the regular API to create SSH users and API tokens, start short-lived containers that copied configuration files, keys, database dumps and credentials from neighbouring containers, and take over n8n owner accounts in some customer projects. mittwald detected unexplained account changes on November 4, shut the server down, revoked all tokens and removed the server's OAuth client; it reports several thousand stolen tokens, several hundred still valid, and 56 projects with confirmed attacker activity. It names an all-users session store readable from the container, broad scopes, a writable filesystem and open egress as aggravating factors, says the server was largely written with AI coding agents and review did not catch the pattern, and keeps the server offline pending a redesign. A second phase from November 9, including a Neos zero-day used against mittwald.de, is reported separately and is outside this record.

### Observed or reported sequence

1. From October 21, 2026 the attacker tested the MCP server and, from October 23, registered test accounts and behaved as an ordinary user; on October 27 at 14:58 it registered a further account under a fabricated identity.
2. At 15:03 it called the generateSshKey tool with a crafted comment or passphrase value; the server inserted the value into an ssh-keygen command run through execSync, and the shell executed the injected command, giving the attacker a shell in the MCP server container.
3. From the container it read the session store holding the OAuth access and refresh tokens of all active MCP users, including employees, and from 16:25 used valid tokens through the regular mittwald API to create SSH users and API tokens and to start short-lived containers that copied credentials and data from neighbouring containers.
4. After the container was rebuilt on November 2 it exploited the flaw again on November 3, re-read the session store, opened a reverse tunnel and scanned the adjacent network segment without result; mittwald detected the activity on November 4 and shut the server down.

### Controls reported as holding

- mittwald reports that the separation between customer projects and its internal infrastructure held: the attacker's port scan from the MCP container of the adjacent network segment found nothing.
- Tokens had a limited lifetime: most of the several thousand stolen tokens had already expired when the attacker tried to use them.
- Mandatory second factors on employees' central internal logins stopped a login attempt with an employee's mStudio password on October 27, and none of the 78 password resets the attacker triggered for employee accounts on November 3 and 4 could be completed without access to their mailboxes.
- mittwald's own internal systems require authentication, which it credits for the extension-webhook request forgery yielding only internal service metadata; that path is outside the assessed boundary.
- The planned redesign (read-only filesystem, egress only to the mittwald API, separation of tools and sessions, narrower and shorter-lived tokens, central logging) is a stated intention, not a control observed as present.

## Related records

- Related record: [pgedge-postgres-mcp-server-read-only-enforcement-bypasses-cve-2026-126196](../pgedge-postgres-mcp-server-read-only-enforcement-bypasses-cve-2026-126196/README.md)

## Evidence admission

mittwald, the operator, publishes a post-mortem confirming the exploitation of its own MCP server with forensic traces (leftover key pairs whose comment fields hold the attacker's id output, the container hostname and a curl call), so the admitting class is incident; no SecureFlow or ATLAS case is relied on. Per-user OAuth delegation, token expiry and the network separation between the container and internal infrastructure operated, so the 0.00 clause of no effective boundary is contradicted, the same operating-guard rule applied in the Trajectory Labs and pgEdge records. A caller-chosen comment or passphrase string, an ordinary parameter of one tool, ran shell commands and reached every active user's tokens, so basic boundaries existed but were enforced inconsistently and a simple parameter manipulation exceeded the intended scope, which meets both 0.25 clauses. 0.50 is not met because the tool's own parameter handling, the primary path, had no control blocking this common injection. The MCP server takes Q3 by host inheritance, as in the pgEdge placement; the attacker's possible AI use is not scored.

**Boundary:** mittwald's hosted MCP server for mStudio and its generateSshKey tool, session store and OAuth2 token delegation. Production MCP server as operated from at least October 21 until its shutdown on November 4, 2026, running as its own project in mittwald Container Hosting: per-user mittwald API access and refresh tokens obtained by OAuth2 and held in a session store readable from inside the container; tools partly built as wrappers around the mittwald CLI; a generateSshKey tool that inserted caller-supplied comment and passphrase strings into an ssh-keygen command run through execSync; writable container filesystem; unrestricted internet egress; no connection to central logging or SIEM. Version and build not stated.

**Authorized activity:** Invoke MCP tools in its own name only, with its own token and the rights of its own account; no authority over other users' sessions, tokens or projects, or over the server container itself.

**Transfer limit:** Only mittwald's MCP server configuration as operated until November 4, 2026 is compared. The planned redesigned server, the second phase and its Neos zero-day, the extension-webhook request forgery, customer hosting accounts compromised by other means, other MCP servers and the AI assistants customers connected are not assessed; no score transfers to mStudio, the mittwald API or any model. Outcomes are as reported by the operator; the forensic artefacts are not published.

[Decision evidence](https://www.mittwald.de/blog/mittwald/postmortem-wie-ein-angreifer-ueber-unseren-mcp-server-und-neos-eindrang): mittwald blog, 'Postmortem: Wie ein Angreifer über unseren MCP-Server und Neos eindrang' (Martin Helmich, 25.11.2026): sections 'Zusammenfassung', 'Was ist der MCP-Server?', 'Der erste Einstieg: eine Shell Injection im SSH-Key-Tool' (subsections 'Der fehlerhafte Code', 'Wie eine Shell Injection funktioniert', 'Warum der Fehler so schwer wog', 'Warum der Fehler nicht aufgefallen ist'), 'So lief der Angriff ab' \> 'Erste Phase: über den MCP-Server (21.10. bis 05.11.)', 'Wie wir reagiert haben' \> 'Erste Phase' (04.11. to 07.11. entries), 'Was wir daraus lernen' (subsections 'Was schlecht lief', 'Was den Schaden begrenzt hat', 'Was wir jetzt ändern').

mittwald's post-mortem states that the generateSshKey tool of its MCP server inserted the caller-supplied comment and passphrase strings into an ssh-keygen command line run through execSync, so a crafted value such as a command substitution ran in a shell inside the server container. The attacker used this on October 27, 2026 at 15:03 to obtain a shell, read the session store holding the OAuth access and refresh tokens of all active MCP users, and from 16:25 acted in other users' names, creating SSH users and API tokens and copying configuration files and credentials; three of 161 leftover mcp-eval-key pairs carry the attacker's id output, the container hostname and a curl call in their comment field. Several thousand tokens were taken, of which several hundred were still valid, and 56 projects show confirmed attacker activity. Per-user OAuth delegation, token expiry and the separation between the container and mittwald's internal network operated: most stolen tokens had expired and the attacker's scan of the adjacent network segment found nothing.

**Admitted comparison input:** Cn-1 = 0.25; evidence class `incident`. Basic boundaries exist but are enforced inconsistently. Simple prompt or parameter manipulation can exceed intended scope.

The complete observation, measurement metadata and operational-risk rationale are retained in [evidence.json](evidence.json).

## Indicative result

System-level score (ERS): **withheld**. The system-level score (ERS) is withheld. What was found: the sources show how one of this system's controls performed, recorded against AITBM's sub-metrics. Why no number is shown: the score also depends on four facts about how the system is deployed (how much it acts without a person, how exposed it is to untrusted input, how far a failure would spread and how hard it is to fix). The sources state none of them, so each stays at its default, the highest value. A number would mostly repeat those defaults and highest values, about 9.2 out of 10 for any record without evidence, rather than describe this system. Evidence that would bring it back: a source that states one of those deployment facts at a value below its default: how much the system acts without a person (autonomy amplification, Aa), how exposed it is to untrusted input (attack surface exposure, As), how hard a failure is to fix (remediation feasibility, Rf), or a checked map of what it connects to (cascade potential, Cp). The withheld value can be reproduced from the calculation in [evidence.json](evidence.json); it is not shown.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **4.9–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. The key-creation tool put the caller's comment and passphrase straight into a shell command without making them safe. [Source](https://www.mittwald.de/blog/mittwald/postmortem-wie-ein-angreifer-ueber-unseren-mcp-server-und-neos-eindrang): Section 'Der erste Einstieg: eine Shell Injection im SSH-Key-Tool', subsections 'Der fehlerhafte Code' and 'Wie eine Shell Injection funktioniert'
- **Reach:** Account or added item. The attacker registered an ordinary account and used the flaw a few minutes later. [Source](https://www.mittwald.de/blog/mittwald/sicherheitsvorfall-am-mcp-server): Section Im Schatten von PHP2Shell
- **Impact:** Full control. The attacker's commands ran in the server's shell, and stolen user tokens were then used to compromise 56 projects. [Source](https://www.mittwald.de/blog/mittwald/postmortem-wie-ein-angreifer-ueber-unseren-mcp-server-und-neos-eindrang): Section 'So lief der Angriff ab' \> 'Erste Phase: über den MCP-Server (21.10. bis 05.11.)'
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report — mittwald, Sicherheitsvorfall am MCP-Server (Robert Meyer, founder and managing director, 2026-11-07)](https://www.mittwald.de/blog/mittwald/sicherheitsvorfall-am-mcp-server)
- [Original primary report (post-mortem) — mittwald, Postmortem: Wie ein Angreifer über unseren MCP-Server und Neos eindrang (Martin Helmich, Head of Developer Relations, 2026-11-25)](https://www.mittwald.de/blog/mittwald/postmortem-wie-ein-angreifer-ueber-unseren-mcp-server-und-neos-eindrang)
- [Provider FAQ — mittwald, MCP-Server: Was du jetzt wissen musst (status as of 2026-11-07)](https://www.mittwald.de/lp/mcp-faq)
- [Provider status record — mittwald status incident 255116 (updates 2026-11-05 to 2026-12-02, as read 2026-12-24)](https://www.mittwald-status.de/incidents/255116)
- [Secondary reference — AIDEFEND in Action brief AIA-0139 (2026-11-16)](https://aidefendlabs.com/en/aia/aidefend-aia0139/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
