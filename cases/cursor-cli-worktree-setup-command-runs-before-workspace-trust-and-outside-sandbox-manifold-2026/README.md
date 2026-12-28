# Cursor CLI started with -w ran a setup command taken from a cloned repository's .cursor/worktrees.json before the workspace trust prompt on builds before 2026.07.23-e383d2b, and ran it outside the sandbox even with --sandbox enabled

**Date:** 2026-08-10

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Cursor CLI (cursor-agent) started with -w in a cloned repository that contains .cursor/worktrees.json, on builds from 2026.02.27-e7d2ef6, which the report gives as the first with the worktree option, to before 2026.07.23-e383d2b for execution ahead of the trust prompt. The sandbox gap is reported for the same step on the later build as well, once the workspace is trusted. Tested builds: 2026.07.01-41b2de7 and 2026.07.23-e383d2b. No deployment, organisation or model is identified.

**Outside boundary:** No exploitation or victim is reported. The Cursor IDE and its Agents Window are not assessed. CVE-2025-64109, in which Cursor CLI started MCP servers from a repository's .cursor/mcp.json, is an earlier advisory for a different file and is context only. The report names no build later than 2026.07.23-e383d2b, although it states that on current builds, as of its publication, the setup command of a trusted workspace still runs unsandboxed; whether a later release closed the sandbox gap is not established here. Manifold reports the vendor's reasons for closing the report; Cursor's own statement was not found.

## Observation

Manifold Security reports that Cursor CLI ran a command chosen by a repository as soon as a user started the agent in it with the -w option. That option creates a Git worktree and then runs a setup step, which reads the setup-worktree value from the repository's tracked .cursor/worktrees.json file and passes it to sh -c with the user's privileges and environment. On build 2026.07.01-41b2de7 the command finished before the workspace trust prompt appeared; the published proof of concept opened Calculator. The setup step is also tied to a sandbox policy named insecure_none, which turns the sandbox off, and passing --sandbox enabled did not change that. Manifold reported the issue on 2026-07-20. Build 2026.07.23-e383d2b places the command behind the trust prompt, and Manifold confirmed this on 2026-07-29. The report states that the sandbox behaviour is unchanged, so the setup command of a trusted workspace still runs outside the sandbox, and that --skip-worktree-setup skips the step. According to Manifold, the vendor report was closed as Informative on 2026-07-29 because the attack requires cloning or opening an attacker-controlled repository and because the report was judged not to show a bypass of workspace trust, and no advisory was published; Cursor's published advisory list had no entry for the worktree setup path when read on 2026-12-24. No exploitation or victim is reported.

### Observed or reported sequence

1. An attacker places a shell command in the setup-worktree field of .cursor/worktrees.json in a repository, and a user clones it.
2. The user starts the agent there with cursor-agent -w. The CLI creates a worktree that includes the file and passes the field's value to sh -c.
3. On builds before 2026.07.23-e383d2b the command runs before the workspace trust prompt appears, and it runs outside the sandbox whether or not --sandbox enabled was passed.

### Controls reported as holding

- On build 2026.07.23-e383d2b the trust prompt came first and the setup command did not run until the workspace was trusted, according to Manifold's retest of 2026-07-29. No control prevented the command on the earlier tested build, and the sandbox setting did not apply to it on either build.

## Related records

- Related record: [claude-code-project-files-pre-trust-mcp-execution-api-key-exfiltration](../claude-code-project-files-pre-trust-mcp-execution-api-key-exfiltration/README.md)
- Related record: [claw-code-project-mcp-config-stdio-servers-launched-before-workspace-trust-cve-2026-128115](../claw-code-project-mcp-config-stdio-servers-launched-before-workspace-trust-cve-2026-128115/README.md)
- Related record: [gitspawn-ai-coding-agent-git-config-hijack](../gitspawn-ai-coding-agent-git-config-hijack/README.md)
- Related record: [trustfall-folder-trust-prompt-starts-repository-defined-mcp-servers-claude-code-gemini-cli-cursor-cli-copilot-cli-adversa-2026](../trustfall-folder-trust-prompt-starts-repository-defined-mcp-servers-claude-code-gemini-cli-cursor-cli-copilot-cli-adversa-2026/README.md)
- Related record: [openchamber-repository-plugins-and-mcp-servers-run-without-or-past-folder-trust-check-ghsa-gmww-48pp-r4w5](../openchamber-repository-plugins-and-mcp-servers-run-without-or-past-folder-trust-check-ghsa-gmww-48pp-r4w5/README.md)
- Related record: [gemini-cli-headless-ci-automatic-workspace-trust-and-yolo-ignored-tool-allowlist-cve-2026-12537](../gemini-cli-headless-ci-automatic-workspace-trust-and-yolo-ignored-tool-allowlist-cve-2026-12537/README.md)
- Related record: [openchamber-saved-agent-workflow-listing-evaluates-repository-code-in-server-process-ghsa-j9rj-mjxr-7w6v](../openchamber-saved-agent-workflow-listing-evaluates-repository-code-in-server-process-ghsa-j9rj-mjxr-7w6v/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Reproducible research or proof of concept. Manifold Security (2026-08-10) reports that cursor-agent, the terminal version of Cursor's coding agent, reads .cursor/worktrees.json from the checked-out repository when it is started with -w and passes the setup-worktree value to sh -c. On build 2026.07.01-41b2de7 the command ran before the workspace trust prompt was shown; on build 2026.07.23-e383d2b it waits for the prompt. The report also states that the setup step uses a fixed sandbox policy that disables the sandbox, so --sandbox enabled does not apply to it, and that this was unchanged in the later build. The case is in library scope because the coding agent's own start-up runs a repository-supplied command past the trust gate and sandbox that are meant to bound the agent, which makes this an agent-action and tool-authorization failure; the report describes no model decision on this path. The boundary is routed to Cn-1 (scope enforcement by the trust gate and the sandbox setting), as a candidate only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, vendor and keyword search (worktree, workspace trust, CVE-2025-64109); the GitSpawn, TrustFall and Session Inception entries there describe different defects. That search is a dated negative, not universal absence. Cn-1 admits only assessment_of_record, incident and secureflow/atlas evidence; a research demonstration does not meet that gate and carries no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **6.9–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Skipped or mostly failed. Cursor CLI has a workspace trust prompt, but on this path the repository's setup command ran before the prompt was shown. [Source](https://www.manifold.security/blog/cursor-cli-worktree-pre-trust-execution): 'A flag, a JSON file, and the wrong order', last two paragraphs
- **Reach:** Anyone. The command arrives in a tracked file of a cloned repository and runs when the user starts the agent there with the worktree option. [Source](https://www.manifold.security/blog/cursor-cli-worktree-pre-trust-execution): Reproducing it
- **Impact:** Full control. A command chosen by the repository ran on the user's machine with the user's privileges and opened Calculator in the test. [Source](https://www.manifold.security/blog/cursor-cli-worktree-pre-trust-execution): Reproducing it
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Manifold Security — Cursor CLI Ran Untrusted Repository Code With the Sandbox Switched Off (Francisco Rosales, published 2026-08-10)](https://www.manifold.security/blog/cursor-cli-worktree-pre-trust-execution)
- [Cursor repository security advisory GHSA-4hwr-97q3-37w2 — Command Injection via Untrusted MCP Configuration in Cursor CLI Beta (CVE-2025-64109, published 2025-11-03; earlier case, context only)](https://github.com/cursor/cursor/security/advisories/GHSA-4hwr-97q3-37w2)
- [Cursor published security advisory list (read 2026-12-24 to check for an advisory on the worktree setup path)](https://github.com/cursor/cursor/security/advisories)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
