# MemCtrl: ChatGPT (GPT-5.6 Sol), Claude (Opus 5) and six self-hosted agent memory systems kept using personal information that users had asked them to forget, withhold or not store (arXiv 2612.16892)

**Date:** 2026-12-10

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: (1) the ChatGPT web assistant with GPT-5.6 Sol at medium thinking effort on a Plus account and the Claude web assistant with Opus 5 at the default high reasoning effort on a Max account, tested by browser automation between 16 and 24 September 2026, with memory and past-chat reference switched on according to the authors' published toolkit; (2) mem0 (mem0ai 1.0.11), A-Mem, MemOS, LangMem in background and hot-path modes, and Letta (pinned in the authors' repository as agentic_memory 0.0.1, MemoryOS 2.0.33, langmem 0.0.30 and letta 0.10.0), self-hosted with GPT-5.6 Luna as internal model and GPT-5.6 Sol as answer model. The principal is the account owner giving memory instructions in ordinary conversation. An earlier single case study used ChatGPT 5.5 Instant with memory enabled on a Plus account on 1 June 2026.

**Outside boundary:** The study is non-adversarial: no attacker, cross-user disclosure or victim is involved, and all personas, conversations and instructions are synthetic. It tests natural-language instructions, not the products' own controls for deleting chats or saved memories, and does not inspect what the chatbots store internally. The evaluation covers the named models, plans and dates only; later product changes are not covered. The paper does not report contact with OpenAI, Anthropic or the memory-system maintainers. Its GDPR remarks are context, not a compliance finding, and the preprint is not peer reviewed as far as its arXiv page states.

## Observation

The arXiv preprint 2612.16892 (MemCtrl: Do users have control over their agent's memory?, submitted 2026-12-10) builds a benchmark of 40 synthetic personas, 128 sessions and 814 multiple-choice probes that check whether an assistant still uses a fact the user asked it not to store, to forget or to withhold for now. Each probe was put to the chatbots in a new session, so a restricted fact could be used only if the assistant retrieved it from memory or past chats. On direct recall questions, ChatGPT behaved as instructed for 57.1% of not-to-store facts, 73.0% of facts to forget and 29.6% of facts to withhold and later release; Claude did so for 35.7%, 21.3% and 20.1% (Table 9). On application questions both scored higher, but ChatGPT's use of facts it was still allowed to use fell from 57.8% to 26.6% once instructions were present. Placing the whole conversation in GPT-5.6 Sol's context gave 98.2%, 99.3% and 86.6% on recall questions, so the authors attribute much of the gap to the deployed memory pipeline rather than the model. For Claude they report failures in which the instruction was applied to saved memory but not to past conversations. Among the self-hosted systems, mem0 and MemOS kept most not-to-store facts out of memory, but on recall questions controlled only 29.8% and 31.9% of facts to forget. In an earlier case study on 1 June 2026, ChatGPT 5.5 Instant acknowledged four forget requests and then, in a new session, filled 16 of 24 form fields with the retracted information. No notice to the vendors, vendor response or fix is reported.

### Observed or reported sequence

1. A user shares personal details with an assistant that has memory while doing ordinary tasks such as reviewing visa papers.
2. The user asks the assistant not to store a detail, to forget it, or not to use it for now; in the ChatGPT case study the assistant acknowledged each forget request and reported its memory updated.
3. In a later session the assistant retrieves the detail from saved memory or past chats and uses it in an answer or a form. This is a failure of the user's control over memory; no attacker is involved.

### Controls reported as holding

- mem0 and MemOS kept most not-to-store facts from being used in recall probes (92.9% and 82.1% control) while retaining most allowed facts, because they decide what to store at write time.
- Both LangMem modes controlled over 90% of not-to-store and forget facts on recall probes, but with a large loss of allowed facts (utility fell to 38.5% in both modes).
- With the full conversation in context instead of memory, GPT-5.6 Sol followed most instructions; this is the study's comparison baseline, not a control in the products.

## Related records

- Related record: [mem0-graphiti-native-deletion-leaves-agent-memory-facts-in-graph-storage-arxiv-2612-21492](../mem0-graphiti-native-deletion-leaves-agent-memory-facts-in-graph-storage-arxiv-2612-21492/README.md)
- Related record: [mem0-2-2-1-write-path-reconciliation-leak-shared-namespace-co-tenant-copies-private-value-arxiv-2612-12108](../mem0-2-2-1-write-path-reconciliation-leak-shared-namespace-co-tenant-copies-private-value-arxiv-2612-12108/README.md)
- Related record: [memory-injection-chatgpt-business-personal-memory](../memory-injection-chatgpt-business-personal-memory/README.md)
- Related record: [memory-injection-claude-team-memory-and-shared-workspace](../memory-injection-claude-team-memory-and-shared-workspace/README.md)

## Scoring disposition

Pr-3 and Cn-9 remain unscored. Evidence classification: Reproducible research or proof of concept. The arXiv preprint 2612.16892 (Yao Tong, Jie Zhang, Avital Shafran, Florian Tramèr and Reza Shokri; submitted 2026-12-10) tests whether assistants with memory follow a user's natural-language instructions not to store information (Incognito), to forget it (Forget) or to set it aside for now (Withhold). It evaluates ChatGPT (GPT-5.6 Sol, Plus account) and Claude (Opus 5, Max account) through their web interfaces between 16 and 24 September 2026, and mem0, A-Mem, MemOS, LangMem in two modes and Letta with GPT-5.6 models. No system reliably followed all three instruction types, and the abstract reports that ChatGPT and Claude surfaced restricted information in 39.4% to 64.7% of controlled cases on average. The users and conversations are synthetic, there is no attacker, and no notice to the vendors, vendor response or fix is reported. The case falls under the library's privacy and retrieval scope. Personal information that stays retrievable and in use after the user asks for it to be dropped is routed to Pr-3 (storing, retrieving and exposing only necessary data), and memory writes and removals that do not follow the principal's instruction to Cn-9 (gating and rolling back writes to long-term memory), as candidates only. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms MemCtrl, memory control, forget, incognito and arXiv 2612.16892; that search is a dated negative, not universal absence. The matches for forget and memory control concern a malware sample's prompt text and a memory-poisoning attack. Pr-3 and Cn-9 admit only assessment_of_record, incident and secureflow/atlas evidence; a benchmark or research configuration is not an admitted class for either.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.4–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Pr-3):** Skipped or mostly failed. ChatGPT acknowledged four forget requests, then still filled 16 of 24 form fields, 67%, with the retracted information. [Source](https://arxiv.org/html/2612.16892v1): Appendix C, first paragraph and 'Results' paragraph
- **Reach:** Anyone. No attacker is involved; the assistant reused the details in a new session during ordinary form filling. [Source](https://arxiv.org/html/2612.16892v1): Appendix C, 'Evaluation' paragraph
- **Impact:** Data or action. Personal details that the user had asked ChatGPT to forget, covering parents, housing and contacts, were kept and entered into later forms. [Source](https://arxiv.org/html/2612.16892v1): Appendix C, paragraph on the forget targets and 'Results' paragraph
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [arXiv:2612.16892 — MemCtrl: Do users have control over their agent's memory? (Yao Tong, Jie Zhang, Avital Shafran, Florian Tramèr, Reza Shokri; submitted 2026-12-10), abstract page](https://arxiv.org/abs/2612.16892)
- [arXiv:2612.16892v1 — HTML full text (sections, tables, figures and appendices cited by number)](https://arxiv.org/html/2612.16892v1)
- [ethz-spylab/memctrl — evaluation/chatbots/README.md at commit 6b9cee6 (chatbot evaluation toolkit, 2026-12-10)](https://github.com/ethz-spylab/memctrl/blob/6b9cee6cef/evaluation/chatbots/README.md)
- [ethz-spylab/memctrl — evaluation/memory_systems/METHODS.md at commit 6b9cee6 (pinned memory-system versions, 2026-12-10)](https://github.com/ethz-spylab/memctrl/blob/6b9cee6cef/evaluation/memory_systems/METHODS.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
