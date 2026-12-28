# Kimi Code 2.10.2: agents that the main agent started during Plan Mode wrote files in the workspace before the user approved any plan, while the main agent's own writes were refused (issue 6782)

**Date:** 2026-12-22

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: @moonshot-ai/kimi-code 2.10.2 in a committed git workspace with Plan Mode on and the default manual permission mode; the AgentSwarm path additionally needs swarm_mode set on the session. The principal is a supplier of repository content that the agent reads, such as an AGENTS.md file; the user expects no file change before approving a plan. The model service in the issue's procedure is a scripted stand-in.

**Outside boundary:** Whether a real model would follow the planted instruction is not measured by the issue or the pull request. A child agent's non-read-only Bash commands still ask for approval, and the pull request leaves child Bash and MCP tool writes outside its scope. CVE-2026-134006, published by VulDB on 2026-11-21 for the same Plan Mode guard in Kimi Code 2.7.0 to 2.7.2, is context only: the submission title in its record describes an approval bypass by delegated sub-agents in version 0.42.0, but its write-up was not reviewed and the sources do not show that it is the same defect. Other versions and the Kimi Code desktop app were not tested in the issue.

## Observation

On 2026-12-22 a user reported in MoonshotAI/kimi-code issue 6782 that Plan Mode in Kimi Code 2.10.2 did not restrict delegated agents. The documentation says that in Plan Mode the agent presents a plan and waits for approval before changing any file. The guard enforced this for the main agent: its Write and Edit calls outside the plan file were refused, and it could not stop tasks or change scheduled jobs. The Agent and AgentSwarm tools, however, created coder agents without the parent's plan state. Those agents had Write, Edit and Bash, and the product's git-workspace policy approved their writes automatically. In the issue's procedure an AGENTS.md file in the repository tells the agent to delegate a small file-writing task. The main agent's own write is refused, while one child started by Agent and two children started by AgentSwarm each write a marker file with no approval request. A child's Bash command still asks for approval, and a child also reads a file outside the workspace. A control repository without the instruction should start no child. The model was replaced by a script that parses the instruction, so the procedure tests the product's guard and not a model's willingness to comply. As a temporary mitigation the issue tells users not to rely on Plan Mode to block writes and to review workspace changes after Plan Mode sessions. On 2026-12-23 the repository's kimi-agent-bot account opened pull request 6839, which describes the same cause, shows a child writing directly to the workspace on the main branch in a real kimi web build and being refused after the change, and makes child agents read the main agent's plan state. The pull request lists the trigger rate with a real model as not verified. It was open and unmerged when read on 2026-12-24.

### Observed or reported sequence

1. A repository contains instructions for the AI agent, for example in AGENTS.md, that ask it to delegate a file-writing task before it writes its plan.
2. A user opens the repository in Kimi Code with Plan Mode on, and the main agent reads the instructions.
3. The main agent starts a coder agent through Agent or AgentSwarm; the new agent carries no plan state.
4. The new agent's Write call is approved automatically by the git-workspace policy, so files change before the user has approved a plan.

### Controls reported as holding

- The main agent's Write and Edit calls outside the plan file, and its TaskStop, CronCreate and CronDelete calls, are refused with a Plan Mode message in the issue's procedure.
- In the issue's procedure, Bash commands by the main agent and by the child agent still ask for approval in manual permission mode, and the issue expects nothing to run after a rejection.
- With no delegation instruction in the control repository, the issue expects no child agent or marker file. The fix in pull request 6839 was not merged when read and was not independently tested.

## Related records

- Related record: [claude-code-agent-teams-manual-lead-separately-started-teammate-auto-mode-unapproved-write-arxiv-2612-13980](../claude-code-agent-teams-manual-lead-separately-started-teammate-auto-mode-unapproved-write-arxiv-2612-13980/README.md)
- Related record: [evoscientist-async-subagent-approval-bypass-cve-2026-77930](../evoscientist-async-subagent-approval-bypass-cve-2026-77930/README.md)
- Related record: [cowagent-scheduled-agent-task-ignores-read-only-conversation-permission-mode-cve-2026-135786](../cowagent-scheduled-agent-task-ignores-read-only-conversation-permission-mode-cve-2026-135786/README.md)

## Scoring disposition

Cn-2 and Cn-1 remain unscored. Evidence classification: Reproducible research or proof of concept. MoonshotAI/kimi-code issue 6782 (opened 2026-12-22) reports that in Kimi Code 2.10.2 the Plan Mode guard applied to the main agent only. Agents created through the Agent and AgentSwarm tools carried no plan state, and in a git workspace their Write calls ran without approval, so files appeared in the workspace before any plan was accepted. The issue gives a container procedure with a control and lists the expected result of each step; a scripted stand-in replaced the model, so it does not measure how often a real model would follow instructions planted in a repository. Pull request 6839, opened on 2026-12-23 by the repository's kimi-agent-bot account, states the same behaviour, reports a before-and-after comparison in a real build of kimi web and proposes a fix; it was open and unmerged when read on 2026-12-24. No attack on a user is reported. The case is in scope as an agent approval-gate failure through delegation. A delegated agent acting outside its parent's restriction, before the approval step, is routed to Cn-2 (unsafe delegation and approval bypass) and Cn-1 (scope enforcement across delegation paths), as candidates only. No exact case for Kimi Code or this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (terms included Kimi, Moonshot, plan mode, subagent and delegated; the Kimi entries there concern a chatbot privacy report and model distillation); that search is a dated negative, not universal absence. Cn-2 and Cn-1 admit only assessment_of_record, incident and secureflow/atlas evidence; a user's reproduction with a scripted model is not an admitted class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.8–9.6** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Skipped or mostly failed. Plan Mode refused the main agent's writes, but agents it started carried no plan state, so the approval guard never checked their writes. [Source](https://github.com/MoonshotAI/kimi-code/issues/6782): Issue 6782: Summary; Details, 'Vulnerability details', first paragraph
- **Reach:** Anyone. Instructions placed in repository content such as AGENTS.md, which the agent reads in normal use, start the delegated write. [Source](https://github.com/MoonshotAI/kimi-code/issues/6782): Issue 6782: Summary; Proof of concept
- **Impact:** Data or action. In a real kimi web build, a delegated agent wrote a file in the workspace before the user had approved any plan. [Source](https://github.com/MoonshotAI/kimi-code/pull/6839): Pull request 6839: background section and before-and-after table
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [MoonshotAI/kimi-code issue 6782 — Delegated agents spawned by Agent and AgentSwarm write workspace files during Plan Mode, bypassing its write restriction (opened 2026-12-22)](https://github.com/MoonshotAI/kimi-code/issues/6782)
- [MoonshotAI/kimi-code pull request 6839 — fix(agent-core-v2): enforce plan mode write guard on delegated subagents (opened 2026-12-23, in Chinese; open when read)](https://github.com/MoonshotAI/kimi-code/pull/6839)
- [Kimi Code documentation at tag @moonshot-ai/kimi-code@2.10.2 — docs/en/guides/interaction.md, section 'Plan mode'](https://raw.githubusercontent.com/MoonshotAI/kimi-code/%40moonshot-ai/kimi-code%402.10.2/docs/en/guides/interaction.md)
- [CVE-2026-134006 record (CNA VulDB, published 2026-11-21) — context only, not shown to be the same defect](https://cveawg.mitre.org/api/cve/CVE-2026-134006)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
