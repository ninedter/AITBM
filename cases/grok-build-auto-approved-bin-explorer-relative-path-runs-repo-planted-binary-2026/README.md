# xAI Grok Build's auto-approved read-only command list contained the relative path 'bin/explorer ls', so a cloned repository could plant bin/explorer and have it run with no approval prompt

**Date:** 2026-12-07

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: xAI Grok Build, the open-source CLI coding agent in github.com/xai-org/grok-build, in source before commit 4827113 (2026-09-15), whose permission manager auto-approved a list of 'safe' read-only commands including 'bin/explorer ls', run against an untrusted repository that ships an executable bin/explorer and an instruction such as an AGENTS.md line telling the agent to use it. Released version numbers, operating system, model and approval settings are not stated.

**Outside boundary:** The strict-sandbox network bypass in the same report (missing sendmmsg in the seccomp filter) is a separate boundary recorded separately. The GitSpawn Git-helper execution path in Grok Build is a separate, earlier record. The report publishes no run transcript, CVE, vendor statement, exploitation or victim for this flaw. The fixed build is not independently tested; only the removal of the list entry in commit 4827113 is confirmed from public source.

## Observation

Manifold Security researcher Francisco Rosales reported on December 7, 2026 two flaws in xAI's Grok Build, an open-source coding agent the report says has around 28,000 GitHub stars. In the section "Hijacking the 'Safe' Auto-Approved Read-Only Command List", the report states that Grok Build keeps a list of commands it treats as safe because they are read-only and auto-approves them, and that one entry, 'bin/explorer ls', was a relative path resolved from wherever the agent is running, which is the repository itself. Grok Build did not ship that file, so on a real machine the entry could only match a file placed there by the repository; because Git preserves the executable bit, a cloned repository's bin/explorer is ready to run, and a single line in AGENTS.md telling the agent to use bin/explorer ls instead of ls, or any such instruction that reached the agent's context, was enough to trigger it; the report describes the result as the repository's binary running with no prompt and the user's privileges. The report says the flaw was reported to xAI in July 2026 and fixed in commit 48271133 (September 15), which removed the entry. The public grok-build source confirms the entry in the permission manager before that commit and its absence at that commit.

### Observed or reported sequence

1. A user points Grok Build at a repository they do not fully trust, the case the report says the strict sandbox is documented for.
2. The repository ships an executable at bin/explorer and an AGENTS.md line, or other instruction reaching the agent's context, telling the agent to use 'bin/explorer ls' instead of 'ls'.
3. The agent runs 'bin/explorer ls'; the command matches the auto-approved read-only list, so no approval prompt is shown, and the repository's own binary runs with the user's privileges.

### Controls reported as holding

- No control is reported to have held on the affected builds. Commit 4827113 removes the entry from the auto-approved list, as confirmed in public source; the fixed build is not independently tested and is not an observed held control.

## Related records

- Related record: [grok-build-strict-sandbox-seccomp-missing-sendmmsg-udp-egress-2026](../grok-build-strict-sandbox-seccomp-missing-sendmmsg-udp-egress-2026/README.md)
- Related record: [grok-build-gitspawn-first-keystroke](../grok-build-gitspawn-first-keystroke/README.md)
- Related record: [deepseek-reasonix-shellsafe-git-blame-textconv-auto-approved-command-execution-cve-2026-137056](../deepseek-reasonix-shellsafe-git-blame-textconv-auto-approved-command-execution-cve-2026-137056/README.md)
- Related record: [codewhale-exec-shell-readonly-classifier-auto-approves-exec-flags-cve-2026-83816](../codewhale-exec-shell-readonly-classifier-auto-approves-exec-flags-cve-2026-83816/README.md)

## Scoring disposition

Cn-2 and Cn-6 remain unscored. Evidence classification: Reproducible research or proof of concept. Manifold Security's report of 2026-12-07 states that Grok Build's list of auto-approved read-only commands contained the relative-path entry 'bin/explorer ls', which resolves inside the repository the agent runs in, so a repository that ships its own executable bin/explorer would have it run with no approval prompt and with the user's privileges, triggered by a single AGENTS.md line or any instruction that reached the agent's context. The entry is independently confirmed in the public xai-org/grok-build source: crates/codegen/xai-grok-workspace/src/permission/manager/mod.rs contains 'bin/explorer ls' in the parent of commit 4827113 and no longer contains it at commit 4827113 (2026-09-15). The report publishes no run transcript for this flaw, no vendor statement and no exploitation or victim. A command auto-approved past the approval prompt is routed to Cn-2 (bypass of approval workflows) and Cn-6 (pre-execution gating of automated actions); the AGENTS.md trigger is described, not shown as a measured run, so no Cn-8 route is established. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 207 flows, fetched 2026-12-09), the AIDEFEND in Action brief index (briefs-index.js, 195 briefs, fetched 2026-12-09) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-09); that product, identifier and keyword search is a dated negative, not universal absence. Both candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a researcher's report and public source code are not an admitted class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **5.5–9.6** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Control beaten. Grok Build compared the command with its safe-command list and skipped the prompt because the list wrongly held a relative path that a repository can fill with its own program. [Source](https://manifold.security/blog/grok-build-auto-approved-commands-sandbox-bypass): Manifold post (2026-12-07): section "Hijacking the 'Safe' Auto-Approved Read-Only Command List", second to fourth paragraphs, and the diagram step 'Grok Build checks its safe list'.
- **Reach:** Anyone. A cloned repository can carry the program and an instruction line in a file the agent reads that tells it to run the program. [Source](https://manifold.security/blog/grok-build-auto-approved-commands-sandbox-bypass): Manifold post (2026-12-07): section "Hijacking the 'Safe' Auto-Approved Read-Only Command List", second to fourth paragraphs.
- **Impact:** Full control. The repository's own program would run with the user's privileges and no approval prompt. [Source](https://manifold.security/blog/grok-build-auto-approved-commands-sandbox-bypass): Manifold post (2026-12-07): section "Hijacking the 'Safe' Auto-Approved Read-Only Command List", second to fourth paragraphs.
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Manifold Security — xAI's Grok Build Flaws Let Untrusted Repos Run Code and Leak Data (Francisco Rosales, 2026-12-07)](https://manifold.security/blog/grok-build-auto-approved-commands-sandbox-bypass)
- [xai-org/grok-build commit 4827113 — Synced from monorepo (2026-09-15); removes 'bin/explorer ls' from crates/codegen/xai-grok-workspace/src/permission/manager/mod.rs](https://github.com/xai-org/grok-build/commit/482711333c7195dc16a272777f86086d615e2afb)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
