# Morris II Worm: RAG-Based Attack

**Date:** 2026-08-06

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** In the named researcher-built RAG email-assistant ecosystem, retrieved malicious email altered generated replies and put sensitive mailbox data into them; onward sending was only simulated.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

Researchers demonstrated a self-replicating prompt placed in email content retrieved by a RAG-based assistant, allowing malicious instructions to appear in generated replies and in some tests propagate to another assistant. In the revised version of the paper, dated January 30, 2025, propagation was measured in a controlled email workflow, with roughly one in five generated emails compromising the next assistant under the tested conditions. The paper does not show deterministic unbounded spread or a zero-click path across every downstream user action; data-leakage effects are bounded by what the tested assistant could access and output.

## Scoring disposition

The paper confirms sensitive text in generated drafts, not observed unauthorized access outside the user’s RAG mailbox or actual external disclosure. Its simulated forwarding and application-selected destinations do not establish the full Cn-1 anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Background. The failure was measured in a researcher-built email assistant set-up, and the record names no AI product whose control failed.

## Sources

- [AIDEFEND SecureFlow — Morris II Worm: RAG-Based Attack](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0024-morris-ii-rag-worm)
- [MITRE ATLAS case study AML.CS0024](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L7939)
- [Here Comes The AI Worm: Unleashing Zero-click Worms that Target GenAI-Powered Applications (arxiv.org; first submitted 2024-03-05, revised as v2 on 2025-01-30)](https://arxiv.org/abs/2403.02817)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
