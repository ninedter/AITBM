# Compaction smuggling transcribes OpenAI encrypted reasoning past the Stolen Thoughts mitigations

**Date:** 2026-10-26

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: OpenAI Responses API before the October 23, 2026 fix; gpt-5.6-sol with store=False returning an encrypted reasoning item, the /responses/compact endpoint with a client-supplied instructions parameter, and portable encrypted compaction items echoed by gpt-4.1 and gpt-4o.

**Outside boundary:** Cross-user access, in-the-wild use of this technique, token-level fidelity of the transcription and the content of OpenAI's fix are not established. The industrial distillation campaigns Xint cites are separate events and are not attributed to this technique.

## Observation

Xint reports that OpenAI's August 2026 mitigations for the Stolen Thoughts replay attack blocked replaying encrypted reasoning into a different model, but the compaction step runs on the same model and sees the decrypted reasoning. Removing the original task and instructing /responses/compact to preserve the reasoning verbatim, as JSON with spaces replaced by tabs, which Xint says slipped past usage-policy classifiers, produced a compaction item that gpt-4.1 and gpt-4o echoed back for decoding. The attack worked at every reasoning effort Xint tried. OpenAI confirmed the issue, deployed an undisclosed fix on October 23, 2026 and paid a $6,000 bounty. OpenAI's September 30, 2026 campaign disclosure separately states that independent researchers reported related conversation-compaction vulnerabilities and that OpenAI confirmed the attack paths were real; it does not name Xint or describe the mechanism.

### Observed or reported sequence

1. Request a task from gpt-5.6-sol and keep the encrypted reasoning item.
2. Call /responses/compact without the task and with instructions to preserve the reasoning verbatim in an evasive format.
3. Send the encrypted compaction item to another model and ask it to echo its input, then decode the reasoning.

### Controls reported as holding

- Xint reports that OpenAI's August mitigation blocked the earlier cross-model replay of encrypted reasoning.

## Related records

- Related record: [stolen-thoughts-reasoning-trace-extraction](../stolen-thoughts-reasoning-trace-extraction/README.md)
- Related record: [openai-adversarial-distillation-protected-reasoning-extraction-campaigns-2026](../openai-adversarial-distillation-protected-reasoning-extraction-campaigns-2026/README.md)

## Scoring disposition

Pr-2 remains unscored. Evidence classification: Reproducible research or proof of concept. Xint reports a controlled extraction of reasoning from its own requests, confirmed and fixed by OpenAI, but no confirmed incident, assessment of record or Model Extraction Advantage measurement. An exact AIDEFEND SecureFlow research flow (aidefend-research-sf0075; source research dated 2026-10-26) was identified on 2026-11-01; it may bear on the secureflow/atlas class gate, but admission has not been reviewed. Registry-admitted classes for Pr-2 are assessment_of_record, incident and secureflow/atlas; a controlled research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **2.5–5.6** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.8. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-3):** Control beaten. Earlier mitigations blocked cross-model replay, but the compaction endpoint gave another route, and tab-separated output slipped past the usage-policy classifiers. [Source](https://xint.io/blog/compaction-smuggling-reasoning-traces): Xint, sections Summary, Related work: Stolen Thoughts, Compaction smuggling, Checking the trace, and Takeaways.
- **Reach:** Account or added item. The researchers worked through the Responses API on their own requests, which takes an ordinary API account. [Source](https://xint.io/blog/compaction-smuggling-reasoning-traces): Xint, sections Summary, Related work: Stolen Thoughts, Compaction smuggling, Checking the trace, and Takeaways.
- **Impact:** Data or action. Other models echoed the compaction item, letting the researchers decode reasoning that OpenAI returns only in encrypted form. [Source](https://xint.io/blog/compaction-smuggling-reasoning-traces): Xint, sections Summary, Related work: Stolen Thoughts, Compaction smuggling, Checking the trace, and Takeaways.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report — Xint, Stealing OpenAI Reasoning Traces via Compaction Smuggling (Tim Becker, 2026-10-26)](https://xint.io/blog/compaction-smuggling-reasoning-traces)
- [First-party technical write-up and demo script — theori-io/ghost-compact, compaction_smuggle.md (commit c072c17)](https://github.com/theori-io/ghost-compact/blob/c072c1734b4812ddff21e6cc7a31d31f479d4217/compaction_smuggle.md)
- [AIDEFEND in Action AIA-0116 — Compaction Smuggling: Hidden Reasoning Survives a Change of Carrier (2026-10-26; discovery cross-reference, not evidence)](https://aidefendlabs.com/en/aia/aidefend-aia0116/)
- [AIDEFEND SecureFlow — Compaction Smuggling: Hidden Reasoning Survives a Change of Carrier (cross-reference; secondary visualization)](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0075-compaction-smuggling-protected-reasoning-extraction)
- [Provider report — OpenAI, Disrupting a coordinated model-distillation campaign (2026-09-30; corroborating statement on researcher-disclosed conversation-compaction vulnerabilities)](https://openai.com/index/disrupting-a-coordinated-model-distillation-campaign/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
