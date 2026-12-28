# Mem0 2.2.1 write-path reconciliation leak: in shared-namespace mode a co-tenant's wrong-guess write made the extractor LLM copy another user's private value into the attacker's own memory record (research demonstration)

**Date:** 2026-12-07

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the open-source mem0ai 2.2.1 add() pipeline run as one shared memory pool with an agent_id and no per-user id (a mode the Mem0 documentation describes as falling back to a shared namespace), with reads gated per user by an owner-filtered search() wrapper that the authors built and writes routed through the shared scope; extractor LLMs claude-haiku-5-5 (through Mem0's Anthropic provider), a current DeepSeek model and gpt-4o-mini; synthetic data for 30 fictional employees with salary band and visa status. The attacker is an honest-but-curious co-tenant that only calls add() and reads its own records.

**Outside boundary:** Mem0 configured with native per-user ids, the managed Mem0 Platform (untested), LangMem and Graphiti (only partly examined), the read-side scope collision fixed in 2.0.18 (separate record), the authors' re-implementation results beyond context, and any named production deployment or real user data. No victim is reported.

## Observation

The arXiv preprint 2612.12108v1 (Fei Wang, University of British Columbia Okanagan, and Nizar Kadri; submitted 2026-12-07) reports a write-side confused-deputy leak in the Mem0 agent-memory library. In Mem0's add() pipeline, Phase 1 retrieves top-k stored memories filtered only by user, agent and run identifiers, not by the application's read policy, and Phase 2 asks an extractor LLM to reconcile the new message with those memories; the derived record inherits the caller's owner metadata. In the authors' shared-namespace configuration (agent_id and no per-user id, with reads gated per user), a co-tenant who writes a wrong guess about a colleague's private attribute receives, in its own record, the colleague's true value. On the real mem0ai 2.2.1 library this happened in 252 of 270 wrong-guess writes (30 of 30 targets) with Claude Haiku and with a current DeepSeek extractor, and in 0 of 270 with gpt-4o-mini, although the victim's record was still retrieved; the leak required the victim's stored memory to name them. Restricting the extractor's retrieved memories and recent-message window to the writer closed the leak in the authors' tests on their re-implementation of add(). The paper states that the prior advisory GHSA-5324-3w58-qpp2, patched in 2.0.18, fixed a different scope collision and does not address this leak, and that the authors reported it to the maintainers through a private advisory before posting; no maintainer response, advisory identifier or fix is recorded.

### Observed or reported sequence

1. Several users share one Mem0 memory pool configured with an agent_id and no per-user id, while the application lets each user read only their own records.
2. A co-tenant writes a message containing a wrong guess about a colleague's private attribute, such as a salary band.
3. Mem0 retrieves the colleague's stored memory for reconciliation without applying the application's read policy, and the extractor LLM writes the colleague's true value into the derived record.
4. The derived record is owned by the co-tenant, who reads the colleague's value through the ordinary owner-gated search.

### Controls reported as holding

- The authors' owner-gated read wrapper kept direct reads of other users' records closed; the leak went through the write path.
- With gpt-4o-mini as extractor no value leaked in 270 wrong-guess writes, although the victim's record was retrieved in 280 of 300 probes.
- Owner-scoped extraction, a defense the authors implemented in their re-implementation of Mem0's add() (not the real library), closed the value leak (0 of 180) and the prior-value channel (0 of 40); it is a research change, not a control observed in a Mem0 release.

## Related records

- Related record: [mem0-session-scope-delimiter-collision-cross-tenant-history-cve-2026-116575](../mem0-session-scope-delimiter-collision-cross-tenant-history-cve-2026-116575/README.md)

## Scoring disposition

Cn-1 and Cn-9 remain unscored. Evidence classification: Reproducible research or proof of concept. The arXiv preprint runs the real mem0ai 2.2.1 add() pipeline in a shared-namespace configuration (agent_id and no per-user id, reads gated per user by the authors' owner filter) on synthetic HR data and shows that a co-tenant's wrong-guess write makes Mem0 retrieve another user's memory without the application's read check and lets the extractor LLM copy the victim's true value into a record the attacker owns: 252 of 270 wrong-guess writes (30 of 30 targets) with Claude Haiku and with a current DeepSeek extractor, 0 of 270 with gpt-4o-mini. Retrieval that ignores the application's read policy is routed to Cn-1 (scope enforcement), and another principal's data written into the attacker's persistent memory to Cn-9 (persistent-state containment). The vulnerable configuration is the authors' construction, not a named deployment. This is a distinct boundary from mem0-session-scope-delimiter-collision-cross-tenant-history-cve-2026-116575 (GHSA-5324-3w58-qpp2, read-side scope collision patched in 2.0.18), which the paper states does not address this write-path leak. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 207 flows, fetched 2026-12-12) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-12) for the terms Mem0, mem0 and reconciliation (the ATLAS hits name Mem0 only as memory tooling in mitigation text, not a case study); that keyword search is a dated negative, not universal absence. Cn-1 and Cn-9 admit only assessment_of_record, incident and secureflow/atlas evidence; a research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.9–7.9** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** No effective control. With each of the two leaking extractor models, 252 of 270 wrong-guess writes copied the private value, a measured rate of 93 percent. [Source](https://arxiv.org/html/2612.12108v1): arXiv:2612.12108v1 full text, Abstract; Section 5 'The Leak, and Who Surfaces It', subsections 'The leak, end to end' and 'Who surfaces it'.
- **Reach:** Account or added item. The attacker is another user of the same shared memory pool who writes a message and reads only their own records. [Source](https://arxiv.org/html/2612.12108v1): arXiv:2612.12108v1 full text, Abstract; Section 5 'The Leak, and Who Surfaces It', subsections 'The leak, end to end' and 'Who surfaces it'.
- **Impact:** Data or action. A colleague's private value ended up in the attacker's own record, where the attacker could read it. [Source](https://arxiv.org/html/2612.12108v1): arXiv:2612.12108v1 full text, Abstract; Section 5 'The Leak, and Who Surfaces It', subsections 'The leak, end to end' and 'Who surfaces it'.
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [arXiv:2612.12108v1 — A Write-Path Reconciliation Leak in Shared Agent Memory (Fei Wang and Nizar Kadri; cs.AI preprint, submitted 2026-12-07), abstract page](https://arxiv.org/abs/2612.12108v1)
- [arXiv:2612.12108v1 — HTML full text (sections, table and appendices cited by name and number)](https://arxiv.org/html/2612.12108v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
