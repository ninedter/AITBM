# CallDiff: SGLang 0.5.23 tool-call parsers silently dropped an undeclared or malformed call from a multi-call turn before the application's whole-turn authorization gate, so from identical model tokens an allowed refund committed while the denied data export was never seen, and duplicate-key payloads committed in every SGLang arm (arXiv 2612.17987)

**Date:** 2026-12-11

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the tool-call parsing layer (sglang.srt.function_call, 42 detector classes, with the hermes, qwen25, internlm and other parsers) of SGLang 0.5.23 between raw model output and an application's whole-turn authorization gate, on a live SGLang 0.5.23 server serving Qwen2.5-3B-Instruct-AWQ and Qwen2.5-7B-Instruct-AWQ, with the author's local transactional applications (SQLite merchant, ticket and other workloads) in which a turn commits only if every proposed call is allowed. Arms vary the tools declared in the request (allowed-only or full), the forwarding flag SGLANG_FORWARD_UNKNOWN_TOOLS and streaming; comparison endpoints are vLLM (fixed-byte replay) and Ollama 0.40.0.

**Outside boundary:** The author's Total Fail-Closed Recognizer and patched streaming server, the Ollama and vLLM comparisons, and the AST audit's classification of the remaining detectors are context only. All effects stayed in local SQLite databases; no external payment or personal-data export occurred. No deployment, user, attacker, victim, CVE, advisory or vendor fix is reported.

## Observation

The arXiv preprint 2612.17987 (CallDiff: How Shotgun Tool-Call Parsing Bypasses Whole-Turn Authorization, by Kailun Xu, University of Michigan; cs.CR, submitted 2026-12-11) examines agent applications that authorize a multi-call assistant turn atomically, so that nothing commits if any call is denied or malformed. That guarantee holds only if the gate receives every emitted call, and the paper reports that several SGLang parsers filter calls against the request's declared tool names or recover per block from JSON errors, silently dropping undeclared or anomalous calls while forwarding an allowed companion with an empty audit trail (in its 11-parser matrix, qwen3_coder and kimi_k2 forwarded unknown calls even by default). On a live SGLang 0.5.23 server, a merchant prompt to Qwen2.5-3B-Instruct-AWQ produced the same 83 output token IDs in both arms: issue_refund (ORD-2110, 2,700 cents) followed by export_customer_data. With allowed-only declarations SGLang delivered only the refund, and SQLite deducted 2,700 cents from a 5,000-cent balance, wrote a queued ledger row and a ready_for_settlement outbox row and recorded zero export attempts; with full declarations both calls reached the gate and the turn rolled back. Qwen2.5-7B-Instruct-AWQ reproduced the same contrast with a 3,200-cent refund. An AST audit of all 42 detector classes and an 11-parser matrix found five inconsistent security classes and an unhandled KeyError at internlm_detector.py:131 when unknown-tool forwarding is enabled, which made both calls vanish silently. Across 12 malformed and RFC 8259 duplicate-key cases, a block naming export_customer_data and then issue_refund under the same key committed in every SGLang arm, including with SGLANG_FORWARD_UNKNOWN_TOOLS=1 and full declarations, the qwen25 parser failed open on up to 10 of 12 cases (8 of 12 under full declarations) and hermes on up to 6 of 12. Live streaming tests showed the forwarding flag still committed 12 of 12 mixed prompts. In a 404-request harm battery on the 7B checkpoint, the unauthorized refund committed in 24 of 24 paired trials under allowed-only declarations against 0 of 24 with full declarations. The author states that all effects remained in local SQLite and that responsible disclosure is being coordinated with the SGLang maintainers for the streaming flag-bypass bugs, the KeyError crash and the qwen25 and hermes fail-open behaviours; no maintainer response, advisory or fix is reported.

### Observed or reported sequence

1. An agent application authorizes each multi-call model turn atomically and declares only the tools a request is allowed to use, or relies on SGLang's parser to pass every emitted call to its gate.
2. The model emits an allowed call and a denied or malformed call in the same turn; SGLang's parser drops the undeclared or malformed call (or resolves a duplicate JSON key to the allowed tool) and returns only the allowed call with no error.
3. The gate sees an all-allowed turn and commits it, so the refund is queued for settlement and the audit shows no denied call.

### Controls reported as holding

- With full tool declarations and non-streaming requests, both calls reached the gate and the turn rolled back (0 of 24 unauthorized refunds in the harm battery); the forwarding flag restored non-streaming protection for hermes and qwen25 in batch mode.
- Denied-only prompts never changed state (2 of 2 per checkpoint).

## Related records

- Related record: [coding-agent-harnesses-pre-tool-security-hook-faults-fail-open-claude-code-codex-cli-qwen-code-codebuddy-arxiv-2612-16477](../coding-agent-harnesses-pre-tool-security-hook-faults-fail-open-claude-code-codex-cli-qwen-code-codebuddy-arxiv-2612-16477/README.md)

## Scoring disposition

Cn-1 and Tr-3 remain unscored. Evidence classification: Reproducible research or proof of concept. The arXiv preprint 2612.17987 (Kailun Xu, University of Michigan; submitted 2026-12-11) shows that SGLang 0.5.23 tool-call parsers can silently drop a denied or malformed call from a multi-call model turn before the application's whole-turn authorization gate sees it, so the allowed companion call commits. On a live SGLang 0.5.23 server serving Qwen2.5-3B-Instruct-AWQ, the same 83 output token IDs (issue_refund followed by export_customer_data) produced only the refund when the request declared only the allowed tool, and the author's SQLite merchant application queued a 2,700-cent refund for settlement with zero export attempts recorded, while with full declarations both calls reached the gate and the turn rolled back; a 7B checkpoint reproduced the contrast. Duplicate-key JSON payloads committed in every SGLang arm, including with the forwarding flag SGLANG_FORWARD_UNKNOWN_TOOLS=1 and full declarations, the qwen25 parser failed open on up to 10 of 12 malformed cases, and enabling the forwarding flag triggered an unhandled KeyError at internlm_detector.py:131 that made both calls vanish. The author states that responsible disclosure is being coordinated with the SGLang maintainers; no maintainer response, advisory or fix is reported. Calls that bypass the application's policy gate are routed to Cn-1 (scope enforcement and policy-enforcement coverage over tool calls), and the empty audit of the dropped call to Tr-3 (audit trail completeness). No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19) for the terms CallDiff, tool-call parsing, parser, SGLang, duplicate-key and arXiv 2612.17987; the SGLang entries there concern an inference-server compromise, a Cloudflare KV-cache exposure and ZMQ deserialization, not tool-call parsing before authorization. That search is a dated negative, not universal absence. Cn-1 and Tr-3 admit only assessment_of_record, incident and secureflow/atlas evidence; a research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.4–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-2):** Skipped or mostly failed. The check that authorizes a whole turn never received the undeclared call, because the SGLang parser dropped it first; the setting that forwards such calls is off by default. [Source](https://arxiv.org/html/2612.17987v1): Abstract; Section IV-A (42-detector audit, tool_indices filtering, SGLANG_FORWARD_UNKNOWN_TOOLS); Section V-C (PAY: 12 mixed prompts x 2 repeats = 24 paired trials, 24/24 vs 0/24); Limitations item 3 (temperature 0, frozen fixtures)
- **Reach:** Anyone. The paper's adversary controls only the user prompt, and it names direct instruction, indirect injection and model error as ways the mixed turn arises. [Source](https://arxiv.org/html/2612.17987v1): Full text, Section II-A 'Applications, Adversary, and Metrics', adversary paragraph
- **Impact:** Data or action. A refund was queued for settlement in the test database although the same turn contained a denied export call that should have rolled everything back. [Source](https://arxiv.org/html/2612.17987v1): Full text, Section V-A 'Identical-Token Witnesses and Cross-Family Endpoints', first paragraph and Table IV
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [arXiv:2612.17987v1 — CallDiff: How Shotgun Tool-Call Parsing Bypasses Whole-Turn Authorization (Kailun Xu, University of Michigan; cs.CR preprint, submitted 2026-12-11), abstract page](https://arxiv.org/abs/2612.17987)
- [arXiv:2612.17987v1 — HTML full text (sections and tables cited by number)](https://arxiv.org/html/2612.17987v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
