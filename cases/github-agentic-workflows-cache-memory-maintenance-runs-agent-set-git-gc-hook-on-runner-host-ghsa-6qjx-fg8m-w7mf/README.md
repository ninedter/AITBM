# GitHub Agentic Workflows ran Git clean-up on the agent's cache-memory repository without removing a hook setting the agent could add, so a command chosen by the agent ran on the runner host

**Date:** 2026-12-07

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a GitHub Agentic Workflows (gh-aw) workflow from v0.64.3 through v1.4.5 with cache-memory enabled, where the agent may change the Git metadata of the cache-memory repository and the post-agent script commit_cache_memory_git.sh runs on the runner host. No assessed deployment, engine or model is identified.

**Outside boundary:** No exploitation or victim is reported, and no CVE is listed. The advisory names one public workflow, the Microsoft VSTest issue-reproduction workflow, as using gh-aw v1.2.2 and says it was reported separately; it does not say that the workflow was attacked, and that deployment is not assessed here. An earlier advisory about a filter setting in restored Git configuration (GHSA-gh77-fhfh-2mc5, fixed in v0.87.0 according to this advisory) and the planted-link copies in the same product are separate matters. The fixed releases were not independently tested.

## Observation

The github/gh-aw repository advisory GHSA-6qjx-fg8m-w7mf (published 2026-12-07, severity high, CWE-78, no CVSS score) describes how an agent could leave a command for the runner host to execute. gh-aw's cache-memory feature keeps the agent's files in a small Git repository. After the agent finishes, the script commit_cache_memory_git.sh runs on the host, clears a list of risky Git settings, commits the changes and runs git gc --auto. Git treats gc.recentObjectsHook as a shell command to run during that clean-up, and the script did not clear it. The advisory includes a reproduction script and reports 12 checks passed and none failed against v1.2.2 and the then-current main branch, while a control that removed the gc settings produced no execution. Versions v0.64.3 through v1.4.5 are affected when cache-memory is enabled. The fix, first released in prerelease v1.4.6 and included in stable v1.4.8, rebuilds the restored Git configuration from a short list of allowed settings.

### Observed or reported sequence

1. An agent that can change files in the cache-memory repository adds a gc.recentObjectsHook entry to its .git/config, pointing to a script of its choice (advisory, Summary and Proof of concept).
2. After the agent finishes, commit_cache_memory_git.sh runs on the runner host, clears other command-bearing settings and hooks, but leaves this one in place (advisory, Details; script at v1.4.5, lines 78 to 90).
3. The script ends with git gc --auto, and Git runs the agent's command on the host, outside the agent's sandbox (advisory, Summary; script at v1.4.5, line 129).

### Controls reported as holding

- At v1.4.5 the script already cleared settings such as core.fsmonitor, core.hooksPath, core.sshCommand, filter, alias and credential entries, emptied the hooks directory and refused linked Git metadata; it did not cover gc settings (code reading of the tagged script, not a test).
- In the advisory's test, a control that removed the gc settings before the same Git command produced no execution.
- The allow-list of Git settings introduced in v1.4.6 is a fix; it was not independently tested and is not an observed held control.

## Related records

- Related record: [github-agentic-workflows-host-copy-steps-follow-agent-planted-symlinks-runner-code-execution-ghsa-5v4p-j49h-832c](../github-agentic-workflows-host-copy-steps-follow-agent-planted-symlinks-runner-code-execution-ghsa-5v4p-j49h-832c/README.md)
- Related record: [github-agentic-workflows-on-bots-allowlist-name-match-lets-any-github-user-start-agent-ghsa-x3gj-fvw8-g4j9](../github-agentic-workflows-on-bots-allowlist-name-match-lets-any-github-user-start-agent-ghsa-x3gj-fvw8-g4j9/README.md)
- Related record: [github-agentic-workflows-gitlost-public-issue-prompt-injection-private-repository-readme-in-public-comment-noma-2026](../github-agentic-workflows-gitlost-public-issue-prompt-injection-private-repository-readme-in-public-comment-noma-2026/README.md)
- Related record: [mcp-server-git-opened-repository-git-config-runs-programs-from-tool-calls-git-status-ghsa-6hqx-gqrx-c5r2](../mcp-server-git-opened-repository-git-config-runs-programs-from-tool-calls-git-status-ghsa-6hqx-gqrx-c5r2/README.md)
- Related record: [gitspawn-ai-coding-agent-git-config-hijack](../gitspawn-ai-coding-agent-git-config-hijack/README.md)
- Related record: [nanobot-sandboxed-exec-caller-selected-shell-runs-outside-sandbox-cve-2026-121864](../nanobot-sandboxed-exec-caller-selected-shell-runs-outside-sandbox-cve-2026-121864/README.md)

## Scoring disposition

Cn-1 and Cn-2 remain unscored. Evidence classification: Advisory. The github/gh-aw repository advisory GHSA-6qjx-fg8m-w7mf (published 2026-12-07, severity high, no CVE listed) states that the agent can write to the Git repository that holds its cache-memory, including that repository's configuration file, and that a trusted script on the runner host later commits the changes and runs git gc --auto. The script removed several settings that can run commands but not gc.recentObjectsHook, so a command the agent placed there ran on the host, outside the agent's sandbox. The advisory publishes a local reproduction script and reports 12 of 12 checks passing against gh-aw v1.2.2 and the main branch at the time; no GitHub-hosted runner or real credentials were used. The case is in library scope as an agent-action failure, by analogy with MCP tool sandboxes, because agent-written memory crosses the boundary that confines the agent. That crossing is routed to Cn-1 and the step from sandboxed agent to host command execution to Cn-2, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (the GitSpawn entries there concern coding agents that open a malicious repository, not host clean-up of an agent's own memory store); that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with a reporter's local reproduction does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.9–7.9** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Control beaten. The post-agent script removed several command-bearing Git settings from the agent's repository but missed the clean-up hook setting before running Git clean-up. [Source](https://github.com/github/gh-aw/security/advisories/GHSA-6qjx-fg8m-w7mf): Details, first paragraph
- **Reach:** Account or added item. The attacker position is an agent already allowed to change Git metadata in cache-memory; the advisory says it is not a public unauthenticated trigger. [Source](https://github.com/github/gh-aw/security/advisories/GHSA-6qjx-fg8m-w7mf): Impact
- **Impact:** Full control. Local tests ran the agent-chosen command in the trusted host step outside the sandbox, with all twelve checks passing. [Source](https://github.com/github/gh-aw/security/advisories/GHSA-6qjx-fg8m-w7mf): Summary; Proof of concept, final paragraph
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [github/gh-aw repository security advisory GHSA-6qjx-fg8m-w7mf — gh-aw cache-memory maintenance executes agent-controlled Git hook on runner host (published 2026-12-07)](https://github.com/github/gh-aw/security/advisories/GHSA-6qjx-fg8m-w7mf)
- [github/gh-aw source at tag v1.4.5 — actions/setup/sh/commit_cache_memory_git.sh, cleared Git settings and git gc call (lines 78-129)](https://github.com/github/gh-aw/blob/v1.4.5/actions/setup/sh/commit_cache_memory_git.sh#L78-L129)
- [github/gh-aw pull request 83930 — Harden cache-memory git config sanitization with an allowlist (merged 2026-12-03)](https://github.com/github/gh-aw/pull/83930)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
