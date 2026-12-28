# OpenAI Codex CLI: environment variables that the user's shell_environment_policy excluded reached the agent's shell, because a shell snapshot restored them (issue 22124)

**Date:** 2026-05-11

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: OpenAI Codex CLI with a shell_environment_policy that excludes variables by name or by the built-in secret-name filter (ignore_default_excludes = false), when the model runs a command through its shell tool. Reported on 0.130.0 (Linux, gpt-5.5), 0.146.0 (Linux) and 0.153.4 (macOS). The snapshot was isolated as the cause only on 0.153.4, where features.shell_snapshot was listed as stable and on. The principal is the user whose own filter was not applied to the agent's commands.

**Outside boundary:** The storage of exported values in snapshot files on disk under Codex's default policy is a separate report (issue 30971) and is not assessed here. The codex sandbox command applied the filter correctly. Codex Desktop, the IDE extension and Windows were not tested in the issue. No attacker, prompt injection, real secret, leak outside the machine, CVE or advisory is reported.

## Observation

On 2026-05-11 a user reported in openai/codex issue 22124 that Codex CLI 0.130.0 on Linux did not honour a strict shell_environment_policy. The filter should have passed only PATH, HOME and one test variable, but env run through the agent listed the wider parent environment, including variables the configuration excluded by name; the same policy worked with the codex sandbox command. A repository contributor replied on 2026-05-12 that the behaviour could not be confirmed from the code and that the output looked as if the configuration had not been active. The reporter repeated the test the next day with a clean configuration directory and again saw excluded variables. On 2026-08-02 a second user reproduced it on 0.146.0: a dummy variable named MY_SECRET, which the built-in secret-name filter should have removed, was printed by the agent's command and filtered by codex sandbox. In September a third user reproduced it on macOS with 0.153.4 and, on 2026-09-08, isolated the cause. With features.shell_snapshot on, a dummy variable matching the default *TOKEN* exclusion was present in the agent's shell; with it off, the variable was absent, while a control variable was present both times. The user recommends turning the snapshot off as a workaround. OpenAI's pull request 48099, 'Honor shell environment policy in legacy snapshots', merged on 2026-09-25, states that snapshots could retain exports excluded by the policy and restore captured values over explicit overrides, and that snapshots are now built with the configured policy. Release 0.158.0 of 2026-09-28 lists it. An arXiv study of control failures in coding agents (2611.40089, submitted 2026-11-29) counts the case among three in which a hard control the person understood correctly did not hold, and notes that no leak outside the machine was reported.

### Observed or reported sequence

1. A user keeps secrets in the environment and configures shell_environment_policy so that the agent's commands do not receive them.
2. Codex applies the filter when it builds the command environment, but also replays a snapshot of the user's shell that was captured without that policy.
3. The excluded variables are restored, so any command the model runs can read them and its output can place their values in the model's context.

### Controls reported as holding

- The codex sandbox command applied the same policy correctly in all three users' tests.
- With features.shell_snapshot set to false on 0.153.4, the excluded dummy variable was absent from the agent's shell.

## Related records

- Related record: [strands-agents-tools-environment-tool-secret-masking-bypass-cve-2026-115415](../strands-agents-tools-environment-tool-secret-masking-bypass-cve-2026-115415/README.md)
- Related record: [openai-codex-powershell-stop-parsing-token-command-safety-approval-bypass-config-write-cve-2026-19591](../openai-codex-powershell-stop-parsing-token-command-safety-approval-bypass-config-write-cve-2026-19591/README.md)
- Related record: [coding-agent-harnesses-pre-tool-security-hook-faults-fail-open-claude-code-codex-cli-qwen-code-codebuddy-arxiv-2612-16477](../coding-agent-harnesses-pre-tool-security-hook-faults-fail-open-claude-code-codex-cli-qwen-code-codebuddy-arxiv-2612-16477/README.md)
- Related record: [artex-agent-shell-not-isolated-from-server-keys-and-captured-traffic-of-other-tasks-cve-2026-151927](../artex-agent-shell-not-isolated-from-server-keys-and-captured-traffic-of-other-tasks-cve-2026-151927/README.md)

## Scoring disposition

Cn-1 and Pr-3 remain unscored. Evidence classification: Reproducible research or proof of concept. Three users report in openai/codex issue 22124 that Codex CLI 0.130.0 and 0.146.0 on Linux and 0.153.4 on macOS gave the model's shell tool environment variables that the configured shell_environment_policy should have removed. On 0.153.4 one of them compared the same probe with features.shell_snapshot on and off: a dummy variable matching a default secret-name exclusion was present with the snapshot on and absent with it off, while a control variable stayed present in both. OpenAI's pull request 48099, merged on 2026-09-25 and listed in release 0.158.0, states that legacy shell snapshots could retain exports excluded by the policy. The pull request does not cite the issue, and the issue was still open on 2026-12-24. Data that the user excluded entering the agent's tool environment and output is routed to Cn-1 (data boundaries) and Pr-3 (exposing only necessary data), as candidates only. No exact case for this boundary was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms shell_environment_policy, shell snapshot, environment filter, Codex environment variable and issue 22124; that keyword search is a dated negative, not universal absence. Cn-1 and Pr-3 admit only assessment_of_record, incident and secureflow/atlas evidence; a user's controlled reproduction is not an admitted class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.8–9.6** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-1):** Skipped or mostly failed. The shell snapshot could keep variables that the user's policy excluded and restore them on replay, while the codex sandbox command filtered them correctly. [Source](https://github.com/openai/codex/pull/48099): Why
- **Reach:** Anyone. No attacker was involved; users saw the excluded variables when the agent ran an ordinary command under their own configuration. [Source](https://github.com/openai/codex/issues/22124): Issue body, 'What steps can reproduce the bug?'; comment of 2026-08-02
- **Impact:** Data or action. In user tests the agent's command printed a dummy secret variable that the configured filter should have removed. [Source](https://github.com/openai/codex/issues/22124): Comment of 2026-08-02, 'Observed output from the tool execution'
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [openai/codex issue 22124 — codex TUI on Linux not honouring shell_environment_policy (opened 2026-05-11, with user comments to 2026-09-08)](https://github.com/openai/codex/issues/22124)
- [openai/codex pull request 48099 — Honor shell environment policy in legacy snapshots (merged 2026-09-25)](https://github.com/openai/codex/pull/48099)
- [openai/codex release rust-v0.158.0 (2026-09-28), change list](https://github.com/openai/codex/releases/tag/rust-v0.158.0)
- [arXiv:2611.40089v1 — Losing and Reclaiming Control: How People Describe Control Breakdowns in Public AI Coding-Agent Incidents (Ting Yan, submitted 2026-11-29), HTML full text](https://arxiv.org/html/2611.40089v1)
- [openai/codex issue 30971 — Shell snapshots can trigger credential prompts and persist secret env vars in plaintext (opened 2026-07-03), context only](https://github.com/openai/codex/issues/30971)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
