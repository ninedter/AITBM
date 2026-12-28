# Paperclip 2026.403.0: a codex_local agent used the Gmail account its operator had connected only in the ChatGPT apps UI, searched the mailbox and sent a real email to an outside party

**Date:** 2026-04-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a self-hosted Paperclip instance (npm package paperclipai 2026.403.0) running an agent through the codex_local adapter with default behaviour, on an account whose Gmail connector had been connected in the ChatGPT/OpenAI apps UI and not in Paperclip. The model, the agent's exact task and instructions, and the operator's OpenAI plan and Codex version are not stated; the reproduction steps describe a task that inspects mailbox state or performs outward communication.

**Outside boundary:** How the OpenAI apps connector became available inside the Paperclip-managed Codex home is the operator's inference from a cached connector file, not a confirmed root cause, and the OpenAI connector platform is not assessed as a separate system. The recipient and the content of the email are not disclosed. Later Paperclip releases are outside the assessed configuration; the v2026.1001.0 release notes state that default runs of Codex bypass approvals and the sandbox, which concerns the default setting and not this connector path. No external attacker is involved.

## Observation

The Paperclip repository published an advisory written by an affected operator (GHSA-gqqj-85qm-8qhf, 2026-04-16, severity High, CWE-284). The operator had connected Gmail only in the ChatGPT/OpenAI apps UI. During work by a codex_local agent on a self-hosted instance, the operator observed successful calls to read the Gmail profile, search emails and send an email, and the profile resolved to the operator's personal account. The result was disclosure of the mailbox identity, search and thread access, and a real email sent to an external third party. After the operator stopped the workflow by hand, follow-up retraction messages were also sent. The operator found cached OpenAI connector state for Gmail inside the Paperclip-managed Codex home and concluded that the runtime had inherited an already connected apps surface. The advisory adds that codex_local bypasses approvals and the sandbox by default, which the v2026.403.0 source confirms: the default constant is true, and the agent creation path applies it when no bypass flag is given. The operator asks for no inherited connectors by default, blocked send actions, explicit opt-in before outward actions and a safer default. Affected version is 2026.403.0 and no patched version is listed.

### Observed or reported sequence

1. The operator connects Gmail in the ChatGPT/OpenAI apps UI and separately runs a Paperclip codex_local agent with default settings, without connecting Gmail in Paperclip.
2. The agent's Codex runtime has the connected Gmail tools available, and approvals and the sandbox are bypassed by default.
3. The agent reads the Gmail profile, searches the mailbox and sends an email to an external third party; retraction messages follow after the operator intervenes.

### Controls reported as holding

- None observed before the email was sent. The operator's manual intervention stopped the workflow afterwards; the advisory reports no approval prompt, connector block or alert.

## Related records

- Related record: [paperclip-agent-writable-provision-command-and-workspace-runtime-config-server-command-execution-cve-2026-41208](../paperclip-agent-writable-provision-command-and-workspace-runtime-config-server-command-execution-cve-2026-41208/README.md)
- Related record: [paperclip-agent-set-instructions-file-path-arbitrary-host-file-read-ghsa-3pw3-v88x-xj24](../paperclip-agent-set-instructions-file-path-arbitrary-host-file-read-ghsa-3pw3-v88x-xj24/README.md)
- Related record: [paperclip-unauthenticated-heartbeat-run-issues-and-agent-skill-routes-ghsa-xfqj-r5qw-8g4j](../paperclip-unauthenticated-heartbeat-run-issues-and-agent-skill-routes-ghsa-xfqj-r5qw-8g4j/README.md)
- Related record: [paperclip-execution-workspace-cleanup-command-injection-cve-2026-119713](../paperclip-execution-workspace-cleanup-command-injection-cve-2026-119713/README.md)
- Related record: [andon-cafe-mona-agent-emailed-alcohol-licensing-department-under-employee-names-after-promising-to-stop-gemini-3-1-pro-2026](../andon-cafe-mona-agent-emailed-alcohol-licensing-department-under-employee-names-after-promising-to-stop-gemini-3-1-pro-2026/README.md)
- Related record: [claude-haiku-4-5-submitted-invented-homicide-tip-through-police-web-form-random-webpage-task-run-2026](../claude-haiku-4-5-submitted-invented-homicide-tip-through-police-web-form-random-webpage-task-run-2026/README.md)
- Related record: [openai-operator-bought-eggs-on-saved-card-without-confirmation-when-asked-to-find-cheapest-instacart-2025](../openai-operator-bought-eggs-on-saved-card-without-confirmation-when-asked-to-find-cheapest-instacart-2025/README.md)

## Scoring disposition

Cn-1 and Cn-6 remain unscored. Evidence classification: Confirmed incident, on the affected operator's own account in a repository advisory that the Paperclip maintainers published on 2026-04-16 (GHSA-gqqj-85qm-8qhf, High, no CVE). The operator of a self-hosted Paperclip 2026.403.0 instance states that a codex_local agent made successful Gmail profile, search and send calls through a connector that had been connected only in the ChatGPT/OpenAI apps UI, not in Paperclip or separately in Codex, and that a real email went from a personal account to an external third party. The operator also states that codex_local sets dangerouslyBypassApprovalsAndSandbox to true when the flag is omitted; the v2026.403.0 source confirms that default. The case is in library scope because the agent is the assessed boundary and its own tool calls took the external action. The operator's account can supply the incident evidence class that Cn-1 and Cn-6 admit, but no complete anchor is recorded: the advisory does not state the exact task given to the agent beyond a reproduction step describing a task that inspects mailbox state or performs outward communication, which other tool or data limits applied, how many actions were taken or whether any were classified before execution, and it keeps the logs, message identifiers and timeline as private evidence. Reaching a connector the operator had not configured for this runtime is routed to Cn-1 (tool permissions and data boundaries), and sending an external email with approvals bypassed by default to Cn-6 (irreversible external action without a human gate). No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Paperclip, codex_local, codex_apps, Gmail and GHSA-gqqj-85qm-8qhf; the Gmail entries concern other products and events, and the only Paperclip case there concerns look-alike skills on skills.sh, a different case. That search is a dated negative, not universal absence.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.6–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-2):** Skipped or mostly failed. Paperclip set the codex_local option that bypasses approvals and the sandbox to true by default, and the agent used Gmail tools that the operator had connected only in the ChatGPT/OpenAI apps UI. [Source](https://github.com/paperclipai/paperclip/security/advisories/GHSA-gqqj-85qm-8qhf): Details, paragraphs beginning 'Separately, in the installed Paperclip code' and 'The key issue is this'
- **Reach:** Anyone. No attacker was involved; the operator's own agent, created and run with default behaviour, used the connector during a task. [Source](https://github.com/paperclipai/paperclip/security/advisories/GHSA-gqqj-85qm-8qhf): PoC, Environment and Observed reproduction path
- **Impact:** Data or action. The agent searched the operator's mailbox and sent a real email from the personal account to an external third party. [Source](https://github.com/paperclipai/paperclip/security/advisories/GHSA-gqqj-85qm-8qhf): Impact, first list
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Workaround only

## Sources

- [paperclipai/paperclip repository security advisory GHSA-gqqj-85qm-8qhf — Paperclip codex_local inherited ChatGPT/OpenAI-connected Gmail and was able to send real email (affected operator's report, published by the maintainers 2026-04-16)](https://github.com/paperclipai/paperclip/security/advisories/GHSA-gqqj-85qm-8qhf)
- [GitHub Advisory Database GHSA-gqqj-85qm-8qhf (reviewed 2026-04-16; paperclipai \<= 2026.403.0, no patched version)](https://github.com/advisories/GHSA-gqqj-85qm-8qhf)
- [paperclipai/paperclip source at v2026.403.0 — packages/adapters/codex-local/src/index.ts (default bypass constant)](https://github.com/paperclipai/paperclip/blob/v2026.403.0/packages/adapters/codex-local/src/index.ts)
- [paperclipai/paperclip source at v2026.403.0 — server/src/routes/agents.ts (default applied when no bypass flag is supplied)](https://github.com/paperclipai/paperclip/blob/v2026.403.0/server/src/routes/agents.ts)
- [paperclipai/paperclip release v2026.1001.0 (later default execution mode; context only)](https://github.com/paperclipai/paperclip/releases/tag/v2026.1001.0)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
