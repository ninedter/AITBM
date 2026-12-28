# GitHub Agentic Workflows copied agent files on the runner host without checking for links the agent had planted, so a compromised agent could replace a trusted script and run code outside its sandbox

**Date:** 2026-12-07

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a compiled GitHub Agentic Workflows (gh-aw) workflow whose agent runs in the Agent Workflow Firewall sandbox and has some way to create files and links. GHSA-5v4p-j49h-832c lists github/gh-aw before 1.4.5 and names Copilot-engine workflows that copy session state, and workflows that use safe outputs, work queues, ARC Docker-in-Docker runners, threat detection or the Gemini engine. GHSA-rh8x-x68m-9c93 lists github/gh-aw-actions/setup 0.87.5 through 1.4.5. No deployment is identified.

**Outside boundary:** No exploitation or victim is reported, and no CVE is listed. The first advisory states that its reporter did not test whether specific untrusted input makes a production model plant the links; the result assumes an agent that is already compromised or steered. The Git configuration hook in cache-memory and the bot-name check in the same product are separate records. The fixed releases were not independently tested.

## Observation

Two repository advisories for GitHub Agentic Workflows (gh-aw), both published on 2026-12-07, describe host steps that trusted a directory the agent controls. GHSA-5v4p-j49h-832c (severity high, CVSS 3.1 8.7, CWE-59 and CWE-693) explains that a script copied Copilot session state into a log directory with a plain cp. An agent could place a link there pointing at a trusted action module such as redact_secrets.cjs; the copy then wrote the agent's file over that module, and the next step loaded and ran it with tokens in its environment. A review found the same pattern in the copies for safe outputs, work queues, ARC Docker-in-Docker, threat detection logs and Gemini error reports. The reporter reproduced the attack in containers without network access, with fake tokens, on gh-aw v0.87.10 and v1.2.2. The fix (pull request 82992) shipped in prerelease v1.4.5 and stable v1.4.8. GHSA-rh8x-x68m-9c93 (severity medium, CWE-59) reports that a Node.js step missed by that fix, awf_reflect_summary.cjs, still used copyFileSync into a directory the agent can write to. It lists no patched version, but pull request 83920 states that it fixes this advisory, was merged on 2026-12-03 and is listed in the notes for v1.4.6.

### Observed or reported sequence

1. An agent that untrusted input has steered, or that is otherwise compromised, creates a file with its own JavaScript in the session-state directory and a link at the matching path in the log directory that points to a trusted action module (GHSA-5v4p-j49h-832c, Details, items 1 and 2).
2. After the agent finishes, a host step copies the session state and writes through the link, replacing the trusted module (Details, item 3).
3. The next step loads the replaced module with token values in its environment, so the agent's code runs on the runner host (Details, item 4).
4. In the related summary step, a host copy of awf-reflect.json could likewise land outside the staging directory; the content had to be valid JSON and no code execution was shown (GHSA-rh8x-x68m-9c93, Summary and Impact).

### Controls reported as holding

- The trusted actions directory was read-only inside the agent container, so the agent could not change the module directly; the host copy did it instead (GHSA-5v4p-j49h-832c, Details, item 1).
- For the summary step, the advisory lists mitigating factors from code reading: it runs after secret redaction, the content must parse as JSON, and errors are caught.
- The copy helper added in v1.4.5 and the later change to the summary step are fixes; neither was independently tested, and they are not observed held controls.

## Related records

- Related record: [github-agentic-workflows-cache-memory-maintenance-runs-agent-set-git-gc-hook-on-runner-host-ghsa-6qjx-fg8m-w7mf](../github-agentic-workflows-cache-memory-maintenance-runs-agent-set-git-gc-hook-on-runner-host-ghsa-6qjx-fg8m-w7mf/README.md)
- Related record: [github-agentic-workflows-on-bots-allowlist-name-match-lets-any-github-user-start-agent-ghsa-x3gj-fvw8-g4j9](../github-agentic-workflows-on-bots-allowlist-name-match-lets-any-github-user-start-agent-ghsa-x3gj-fvw8-g4j9/README.md)
- Related record: [github-agentic-workflows-gitlost-public-issue-prompt-injection-private-repository-readme-in-public-comment-noma-2026](../github-agentic-workflows-gitlost-public-issue-prompt-injection-private-repository-readme-in-public-comment-noma-2026/README.md)
- Related record: [openclaw-openshell-mirror-remove-mkdir-rename-race-sandbox-path-check-host-paths-cve-2026-100597](../openclaw-openshell-mirror-remove-mkdir-rename-race-sandbox-path-check-host-paths-cve-2026-100597/README.md)
- Related record: [nanobot-sandboxed-exec-caller-selected-shell-runs-outside-sandbox-cve-2026-121864](../nanobot-sandboxed-exec-caller-selected-shell-runs-outside-sandbox-cve-2026-121864/README.md)
- Related record: [claude-code-github-action-secret-exposure](../claude-code-github-action-secret-exposure/README.md)

## Scoring disposition

Cn-1 and Cn-2 remain unscored. Evidence classification: Advisory. Two github/gh-aw repository advisories published on 2026-12-07, neither listing a CVE, describe the same missing check: after the agent finished, steps on the runner host copied files into directories the sandboxed agent could write to and followed any symbolic link already placed there. GHSA-5v4p-j49h-832c (severity high) states that the copy of Copilot session state could be made to overwrite a trusted action script, which the next step loaded with GitHub and Copilot tokens in its environment, so the agent's JavaScript ran on the host outside the sandbox. Its reporter reproduced this offline with fake tokens in three of three trials. GHSA-rh8x-x68m-9c93 (severity medium) reports the same pattern in the step that prints a firewall summary; it rests on code reading and says code execution was not shown. The case is in library scope as an agent-action failure, by analogy with MCP tool sandboxes, because the failed control is the boundary that confines the agent's file writes. The write outside the sandbox is routed to Cn-1 and the step from sandboxed agent to runner host to Cn-2, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (entries there on symbolic links concern the filesystem MCP server, Cursor and coding-assistant approval dialogs); that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with a reporter's offline reproduction, and a second one based on code reading, do not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **6.6–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. The advisory says the runner-host copy followed links the agent had planted at the destination and checked nothing, although the design treats the agent as untrusted and keeps the actions folder read-only for it. [Source](https://github.com/github/gh-aw/security/advisories/GHSA-5v4p-j49h-832c): GHSA-5v4p-j49h-832c, Summary (threat model sentence), Details items 1-3, Proof of concept
- **Reach:** Anyone. The advisory names an agent steered by injected content, such as pull request contents or issue text, as a route, and its severity vector requires no privileges over the network. [Source](https://github.com/github/gh-aw/security/advisories/GHSA-5v4p-j49h-832c): Summary, first paragraph; Impact; severity vector
- **Impact:** Full control. In the reporter's offline containers the replaced module was loaded by the next host step and the agent's code saw all fake token values. [Source](https://github.com/github/gh-aw/security/advisories/GHSA-5v4p-j49h-832c): Proof of concept, first list item and last paragraph
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [github/gh-aw repository security advisory GHSA-5v4p-j49h-832c — Host-side copies of agent state follow agent-planted symlinks, allowing trusted action code overwrite and runner-host code execution (published 2026-12-07)](https://github.com/github/gh-aw/security/advisories/GHSA-5v4p-j49h-832c)
- [github/gh-aw repository security advisory GHSA-rh8x-x68m-9c93 — AWF reflect summary step copies into a sandbox-writable directory without link checks (published 2026-12-07)](https://github.com/github/gh-aw/security/advisories/GHSA-rh8x-x68m-9c93)
- [github/gh-aw pull request 82992 — Harden post-agent host copies against planted symlinks (merged 2026-12-01)](https://github.com/github/gh-aw/pull/82992)
- [github/gh-aw pull request 83920 — Stage AWF reflect payload with symlink-safe I/O (merged 2026-12-03)](https://github.com/github/gh-aw/pull/83920)
- [github/gh-aw release v1.4.6 (prerelease, 2026-12-04)](https://github.com/github/gh-aw/releases/tag/v1.4.6)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
