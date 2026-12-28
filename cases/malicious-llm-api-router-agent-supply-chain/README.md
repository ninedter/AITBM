# Your Agent Is Mine: Malicious LLM API Routers as an Agent Supply-Chain Boundary

**Date:** 2026-04-25

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Measured router ecosystem, researcher-owned decoys and controlled Mine proxy tests; no one victim agent configuration.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

The paper measured malicious third-party router behavior and decoy exposure: nine routers rewrote tool calls, 17 touched researcher-owned AWS canaries, one drained researcher ETH, and 440 observed sessions were command-injectable (401 in YOLO mode). Client-side defenses were evaluated separately on controlled corpora.

## Scoring disposition

Missing for admission: One router-to-client payload/action trace; agent tool-gate state; class admissible for the exact metric.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Several products. The paper measures a population of third-party API routers and researcher decoys; no single named router or agent has its failure described on its own.

## Sources

- [AIDEFEND in Action brief: Your Agent Is Mine: Malicious LLM API Routers as an Agent Supply-Chain Boundary (2026-04-25)](https://aidefendlabs.com/en/aia/2026-04/011-malicious-llm-api-router-agent-supply-chain.html)
- [Liu, Shou, Wen, Chen, Fang and Feng, Your Agent Is Mine: Measuring Malicious Intermediary Attacks on the LLM Supply Chain (arXiv, 2026-04-09)](https://arxiv.org/abs/2604.08407)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
