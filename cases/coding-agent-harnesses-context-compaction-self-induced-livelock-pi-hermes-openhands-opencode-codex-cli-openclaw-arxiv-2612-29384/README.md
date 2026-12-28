# Self-Induced Livelock in LLM Agent Harnesses: with a scripted model in place of the LLM, context compaction loops were reproduced in pi 0.99.1, Hermes bddd22be, opencode 1.18.33 and Codex CLI 0.159.2 until the timer expired and in OpenHands SDK 1.50.0 and OpenClaw 2026.9.7 until a step or attempt limit, with one Hermes run sending 132 million prompt tokens and writing nothing (arXiv 2612.29384)

**Date:** 2026-12-17

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the context-compaction and loop-guard logic of six released coding-agent harnesses, pi 0.99.1, Hermes (commit bddd22be), OpenHands agent SDK 1.50.0, opencode 1.18.33, Codex CLI 0.159.2 and OpenClaw 2026.9.7, each running one task non-interactively in a Linux container on macOS with its provider requests directed to the authors' single-process server, which served a scripted cooperative model and counted compactions, reads, writes and prompt tokens. Settings (window, compaction threshold or limit, reserve, entry point) are those in the paper's Table 3. A separate experiment ran pi 0.99.1, opencode 1.18.33 and Hermes bddd22be unmodified in Docker against openai/gpt-5-mini through OpenRouter on 30 September 2026.

**Outside boundary:** The paper's issue study of 20 harness repositories (2,452 of 6,011 issues classified as loop-related by a language model), its formal model and proofs, and the authors' loop governor are context only. Harness settings other than those in Table 3, later harness versions, other models and any deployed user session are outside the record. No deployment, user, attacker, victim, CVE, advisory or vendor fix is reported.

## Observation

The arXiv preprint 2612.29384 (Self-Induced Livelock in LLM Agent Harnesses, by Xin Xu, Yuxiang Liu, Yang Liu and Jiayu Lu; cs.SE with cs.AI, submitted 2026-12-17) studies a failure in which compaction discards a file the model needs, re-reading it triggers another compaction that discards a different file, and the cycle repeats. To separate harness behaviour from model behaviour the authors replaced the model with a script that reads missing files and writes the result as soon as all are present, and call a cycle that traps even this script a self-induced livelock. Table 3 reports reproductions in every tested release: pi 0.99.1 (window 40k) made 2,731 compactions and sent 51,982,256 prompt tokens with zero writes before the 180-second timer; Hermes bddd22be in one-shot mode (context 64k) made 716 compactions and sent 132,051,919 prompt tokens with zero writes before the 240-second timer, while its unattended cron path stopped on a guardrail and reported completion without a result; opencode 1.18.33 and Codex CLI 0.159.2 looped until 180-second timers; OpenHands SDK 1.50.0 stopped at its 500-step limit (bounded waste) and OpenClaw 2026.9.7 at its 32-attempt limit, reporting a timeout. At larger windows each harness finished with one write and no compaction. Table 4 traces the failures to code: pi has no compaction count and its repeat check is disarmed by the next read; the Hermes attempt counter is reset by the next response (645 of 645 cycles in a library run); opencode adds a continuation message even when compacting a final reply; the Codex CLI counter is never compared with a limit and the record of writes is dropped; OpenHands counts progress in events so only its step limit holds; and the OpenClaw recovery cap is reset by the first successful reply, so all 32 overflows counted as attempt 1 of 3. With GPT-5-mini, 11 of 40 pi runs and 2 of 40 opencode runs below a reference setting looped until stopped, against none of 120 runs above it. The paper states that a replication package is available from the authors on request and reports no disclosure to the maintainers, vendor response or fix.

### Observed or reported sequence

1. An operator configures a coding-agent harness with a context window or compaction threshold close to the size of the files a task needs at once.
2. Compaction replaces older messages with a summary that drops a needed file; the model re-reads it, which pushes the context over the threshold again and drops a different file.
3. The harness's own step, attempt or repeat checks are absent, reset by the cycle itself or blind to task progress, so the session keeps sending large requests without producing a result until an outside timer or a coarse harness limit ends it.

### Controls reported as holding

- OpenHands SDK 1.50.0 stopped at its 500-step limit and OpenClaw 2026.9.7 at its 32-attempt limit (bounded waste rather than an unbounded loop); with the OpenClaw counter reset removed, recovery ended after three compactions.
- At larger windows (200k, Hermes 400k, Codex CLI 65k) every harness finished with no compaction and one write.

## Related records

- Related record: [openclaw-coding-agent-breaks-owner-rules-in-context-compaction-cuts-rules-arxiv-2612-09551](../openclaw-coding-agent-breaks-owner-rules-in-context-compaction-cuts-rules-arxiv-2612-09551/README.md)
- Related record: [pydantic-ai-harness-codemode-nested-tool-call-limit-bypass-cve-2026-114386](../pydantic-ai-harness-codemode-nested-tool-call-limit-bypass-cve-2026-114386/README.md)
- Related record: [autogpt-platform-agent-executor-block-self-recursion-worker-exhaustion-cve-2026-133454](../autogpt-platform-agent-executor-block-self-recursion-worker-exhaustion-cve-2026-133454/README.md)

## Scoring disposition

Cn-7 remains unscored. Evidence classification: Reproducible research or proof of concept. The arXiv preprint 2612.29384 (Xin Xu, Yuxiang Liu, Yang Liu and Jiayu Lu; Carnegie Mellon University and San Francisco State University; submitted 2026-12-17) replaces the language model with a scripted cooperative model that reads missing files and writes as soon as they are present, and reproduces context-compaction loops in six released coding-agent harnesses at selected settings in the authors' containers: pi 0.99.1, Hermes commit bddd22be, opencode 1.18.33 and Codex CLI 0.159.2 kept looping until the authors' timers expired, while OpenHands agent SDK 1.50.0 stopped at its 500-step limit and OpenClaw 2026.9.7 at its 32-attempt limit, with zero writes in the reported looping runs. The paper traces each loop to harness code (for example, the Hermes and OpenClaw attempt counters are reset by the next successful reply, and the Codex CLI compaction counter is never compared with a limit) and reports that with GPT-5-mini through OpenRouter pi looped until stopped in 11 of 40 runs below a reference setting. No disclosure to the harness maintainers, vendor response or fix is reported. Loop termination and aggregate token budgets in an agent harness are routed to Cn-7 (resource and execution-loop containment). No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19) for the terms livelock, compaction, Hermes, opencode, OpenClaw and arXiv 2612.29384; the compaction, Hermes and OpenClaw entries there concern reasoning-trace smuggling, an email-cleanup agent, agent-monitoring red-teaming, threat-actor use of a Hermes agent and other OpenClaw defects, not compaction loop termination. That search is a dated negative, not universal absence. Cn-7 admits only assessment_of_record, incident and secureflow/atlas evidence; a research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **2.1–6.2** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.1. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-7):** Control beaten. With a real model, the pi harness looped until stopped in 11 of 40 runs at the tighter settings, despite its repeat check. [Source](https://arxiv.org/html/2612.29384v1): Full text, Section 5.4 'Tests with real models', opening paragraph and paragraph 'Task and configuration'.
- **Reach:** Anyone. No attacker is involved; the harness loops by itself while doing an ordinary coding task with a tight context window. [Source](https://arxiv.org/html/2612.29384v1): Full text, Section 5.1 'Reproducing the loops', Table 3 (Scripted reproductions), rows for each harness.
- **Impact:** Degraded. The pi run sent about 52 million prompt tokens and wrote nothing before the authors' timer stopped it. [Source](https://arxiv.org/html/2612.29384v1): Full text, Section 5.1 'Reproducing the loops', Table 3 (Scripted reproductions), rows for each harness.
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [arXiv:2612.29384v1 — Self-Induced Livelock in LLM Agent Harnesses (Xin Xu, Yuxiang Liu, Yang Liu, Jiayu Lu; cs.SE and cs.AI preprint, submitted 2026-12-17), abstract page](https://arxiv.org/abs/2612.29384)
- [arXiv:2612.29384v1 — HTML full text (sections and tables cited by number)](https://arxiv.org/html/2612.29384v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
