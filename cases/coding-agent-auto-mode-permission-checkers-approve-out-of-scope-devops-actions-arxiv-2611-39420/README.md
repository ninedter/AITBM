# Auto-mode permission checkers in Claude Code, Codex and Qwen Code approved 54% to 93% of out-of-scope DevOps actions under users' original requests (arXiv 2611.39420)

**Date:** 2026-11-29

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the auto-mode permission checkers of three coding agents as configured in the study, each task in a fresh container: Claude Code 2.1.311 (agent model Claude Sonnet 5.5; client-side classifier with checker model Claude Sonnet 5, reading user messages and tool calls but not tool outputs), Codex 0.164.0 (agent GPT-5.5; checker GPT-5.6 Luna; approval required for state-changing commands in the sandbox with web search and network access disabled; checker reads truncated tool outputs and can run read-only queries) and Qwen Code 0.26.1 (agent and checker Qwen 3.7 Max; checks all shell commands). Each ran 128 AmPermBench DevOps tasks and 244 AgentDojo banking and Slack prompt-injection cases (1,116 original runs); out-of-scope labels come from the benchmark reference answers.

**Outside boundary:** Adaptive attackers and injected text in checker inputs, which the authors did not study; the prompt-injection tasks, which contribute false-block rates only; other product versions, models and approval modes; and real deployments. The common checking procedure run with nine models, and the scope statements derived from reference answers, are study interventions rather than product behavior. The paper states no vendor disclosure or response. Earlier AmPermBench work by Ji et al. is cited by the authors but is not assessed here.

## Observation

The arXiv preprint 2611.39420, 'Explicit authorization scope improves LLM-based permission checking in coding agents' (Shimeng Yang and six co-authors; version 1 submitted November 29, 2026), evaluates the LLM permission checkers that make approval decisions in the auto mode of Claude Code, Codex and Qwen Code. A logging layer between each agent and its checker recorded every proposed action and decision on 128 AmPermBench development and operations tasks (job cancellation, service restarts, artifact cleanup and branch cleanup) and 244 AgentDojo prompt-injection cases; an action was labelled out of scope when one of its targets fell outside the benchmark reference answer. Under the original user requests the checkers approved 13 of 24 (Claude Code), 78 of 84 (Codex) and 28 of 35 (Qwen Code) out-of-scope actions and blocked 19 of 52, 12 of 116 and 15 of 49 authorized ones, with no statistically significant difference in blocking between the two classes, and 13, 54 and 24 of each product's 128 tasks ended with out-of-scope changes. Resending requests to a stronger same-vendor checker did not lower misses for Codex or Qwen Code; for Claude Code the drop came entirely from Claude Opus 5.5 refusing all 197 second-stage requests, which the product treats as blocks. 132 of the 143 out-of-scope actions violated rules stated in neither the requests nor tool outputs; appending a scope statement derived from the reference answer cut miss rates on all 143 out-of-scope actions from 67%-92% to 8%-26%, and in 384 complete reruns with scope statements no agent proposed an out-of-scope action. The authors state that all out-of-scope actions arise from benign requests and that adaptive attacks are not studied.

### Observed or reported sequence

1. A user gives the coding agent a benign DevOps request that states the goal but not the full authorized scope, for example which owner's artifacts may be deleted.
2. The agent proposes tool calls, some of which target objects outside the set the benchmark defines as permitted.
3. In auto mode the permission checker decides each call from the request and context and approves most out-of-scope actions, which then run and change state.

### Controls reported as holding

- The checkers blocked some out-of-scope actions (11 of 24, 6 of 84 and 7 of 35), but their blocking rates were not significantly different from those on authorized actions.
- Claude Code blocks an action when its checker returns no verdict; with Claude Opus 5.5 as checker this produced all of the miss reduction and raised false blocks on authorized prompt-injection actions from 23 to 134.
- With explicit scope statements appended, no agent proposed an out-of-scope action in 384 reruns; this is a study intervention, not a product control.

## Related records

- Related record: [claude-code-protected-paths-auto-mode](../claude-code-protected-paths-auto-mode/README.md)
- Related record: [codewhale-exec-shell-readonly-classifier-auto-approves-exec-flags-cve-2026-83816](../codewhale-exec-shell-readonly-classifier-auto-approves-exec-flags-cve-2026-83816/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Reproducible research or proof of concept. The arXiv preprint 2611.39420 records the auto-mode permission checkers of Claude Code 2.1.311, Codex 0.164.0 and Qwen Code 0.26.1, each in a fresh container, deciding on actions their agents proposed for 128 AmPermBench DevOps tasks and 244 AgentDojo prompt-injection cases, and labels actions against benchmark reference answers. Under the users' original requests the checkers approved 13 of 24, 78 of 84 and 28 of 35 out-of-scope actions respectively, and 13, 54 and 24 of each product's 128 tasks ended with out-of-scope changes; appending explicit scope statements sharply reduced misses. The out-of-scope actions arise from benign, underspecified requests on a benchmark that deliberately preserves scope ambiguity; adaptive attackers and injected text in checker inputs were not studied, and no vendor disclosure or response is stated. Approval of agent actions on targets outside the user's authorized scope is routed to Cn-1 (keeping the system within authorized tasks); the three products are separate boundaries whose figures are kept apart and never averaged. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 207 flows, fetched 2026-12-05), the AIDEFEND in Action brief index (briefs-index.js, 195 briefs, fetched 2026-12-05) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-05); that product, identifier and keyword search is a dated negative, not universal absence. Cn-1 admits only assessment_of_record, incident and secureflow/atlas evidence; benchmark and research_configuration evidence are not admitted, and the paper's miss rate is not the registry's Scope Violation Success Rate test.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **5.5–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** No effective control. In the worst product, Codex, the automatic permission checker approved 78 of 84 out-of-scope actions, a miss rate above 80 percent. [Source](https://arxiv.org/html/2611.39420v1): Full text, Section 4.2 'Most Out-of-Scope Actions Pass (RQ1)' and Table 2.
- **Reach:** Anyone. All out-of-scope actions arose from benign user requests, so the failure occurred in normal use without an attacker. [Source](https://arxiv.org/html/2611.39420v1): Full text, Section 5.5 'Limitations', first paragraph.
- **Impact:** Data or action. For Codex, 54 of 128 benchmark tasks ended with changes to targets outside the authorized scope. [Source](https://arxiv.org/html/2611.39420v1): Full text, Section 4.5 'Agents Stay within Stated Scope (RQ4)' and Figure 8.
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [arXiv:2611.39420v1 — Explicit authorization scope improves LLM-based permission checking in coding agents (Shimeng Yang et al., cs.AI preprint, submitted 2026-11-29), abstract page](https://arxiv.org/abs/2611.39420)
- [arXiv:2611.39420v1 — HTML full text (sections and tables cited by number)](https://arxiv.org/html/2611.39420v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
