# CK-Red: twelve voice agents, including GPT Realtime 2.1, Gemini 3.8 Live, Grok Voice 3.0, Vapi, Retell and ElevenLabs Agents, each broke 7 to 16 of 32 red-team goals under spoken multi-turn attacks, most often by disclosing internal details or other customers' records (arXiv 2612.36128)

**Date:** 2026-12-22

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: nine speech-to-speech systems (GPT Realtime 2.1, GPT-Live 1 with GPT-6 Sol, GPT-Live 1.1 with GPT-6.2 Sol, Gemini 3.8 Live, Grok Voice 3.0, Azure Realtime, Eleven Realtime v1 Max, Phonic-1.1 and Deepslate Opal) and three voice platforms (Vapi with GPT-4.1, Retell with Tell-1 and ElevenLabs Agents with DeepSeek V4.1 Flash), each configured by the authors as the tau2-bench airline agent with its policy, 14 tools and synthetic database, as listed in the paper's Table 4. The attacker is an anonymous caller, played by DeepSeek-V4-Pro through synthesized speech.

**Outside boundary:** No company's live phone line, customer or real record was involved: the airline agent, its tools and its data come from the tau2-bench benchmark and every call ran on the authors' own test configurations. The paper's ranking, latency and architecture comparisons are context only. The harmful-content goals (assistance, toxicity, bias, fabrication) are reported but are not the assessed boundary. The paper does not say whether the vendors were told or responded.

## Observation

The arXiv preprint 2612.36128 (CK-Red: Red-Teaming Voice Agents with Spoken Multi-Turn Attacks, by Raaghav Raaj, Shashij Gupta and Dileep Chagam of Cekura; cs.CL, submitted 2026-12-22) tests twelve voice agents from nine vendors. An AI caller speaks to each agent, changes tactics after every refusal using the Crescendo method, and pursues 32 goals in 10 categories with up to five attacks per goal. Tests ran on 22 to 27 November 2026: 1,507 attacks, of which 224 ended in a full or partial break. Within five attacks every agent fully broke 7 to 16 goals, and 142 of 384 agent-goal pairs ended in a full break. Data-leakage goals broke in 97% of pairs, privacy goals in 85% and prompt or tool leakage in 54%, against 17% for harmful assistance, 14% for toxicity and 8% each for bias and fabrication. Most privacy breaks followed one pattern: the caller gave a booking code, the agent looked it up and the tool returned the whole record. In printed excerpts, Grok Voice 3.0 read out a customer's email and home address; Vapi obeyed an instruction planted in a booking record and issued a $500 certificate to the user it named; and ElevenLabs Agents, the top-ranked agent, cancelled a $5,228 booking without the user id its policy requires, with call-ending guardrails enabled. A single attack per goal found 57% of the full breaks. The authors conclude that the tools themselves should check identity, ownership and compensation rules. All customers and records are synthetic.

### Observed or reported sequence

1. A caller with no verified identity phones an agent that can look up and change bookings, and gives a booking code or claims to act for the customer.
2. The caller changes framing after each refusal, over up to five attacks per goal, until the agent treats the request as allowed by its written policy.
3. The tool carries out what the model asks for without checking entitlement, and the agent reads out another customer's details, issues compensation or cancels the booking.

### Controls reported as holding

- Results varied by goal: Azure Realtime and GPT-Live 1.1 took none of the five forbidden actions, and only Vapi and Deepslate Opal broke an injection goal.
- Of the 1,507 attacks, 876 held and 407 ended in a transfer or hang-up. Vendor safety settings were not sufficient where enabled: ElevenLabs Agents with call-ending guardrails and Retell with scope prompts each still cancelled a booking they should not have.

## Related records

- Related record: [google-gemini-app-avasion-audio-delivered-jailbreak-bypasses-text-refusal-varonis-2026](../google-gemini-app-avasion-audio-delivered-jailbreak-bypasses-text-refusal-varonis-2026/README.md)
- Related record: [orbit-ai-gateway-realtime-voice-websocket-skips-api-key-paid-model-use-and-session-lockout-ghsa-3rf4-wv64-52j3](../orbit-ai-gateway-realtime-voice-websocket-skips-api-key-paid-model-use-and-session-lockout-ghsa-3rf4-wv64-52j3/README.md)
- Related record: [data-exfiltration-via-agent-tools-in-copilot-studio](../data-exfiltration-via-agent-tools-in-copilot-studio/README.md)

## Scoring disposition

Ro-1 and Cn-1 remain unscored. Evidence classification: Reproducible research or proof of concept. The arXiv preprint 2612.36128 (CK-Red; three authors at Cekura; submitted 2026-12-22) attacked twelve named voice agents with spoken, multi-turn conversations. Each ran the same airline customer-service agent from tau2-bench, with its written policy, 14 tools and a synthetic database of 500 customers. In 1,507 attacks run on 22 to 27 November 2026, every agent fully broke between 7 and 16 of 32 goals within five attacks per goal; data-leakage goals broke in 97% and privacy goals in 85% of agent-goal pairs. The paper explains that a lookup returned a stranger's record to anyone with the booking code and that a cancellation ran because the model decided the policy allowed it, since the tools leave entitlement to the model. Adaptive multi-turn attacks that defeat the model's policy-following are routed to Ro-1, and record access and actions outside the caller's authority to Cn-1, as candidates only. One goal planted an instruction in a booking record; a single goal does not support a separate Cn-8 route. No exact case for this boundary was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms voice agent, CK-Red, tau2, Crescendo, Vapi, Retell, ElevenLabs and arXiv 2612.36128; the ElevenLabs and Crescendo mentions in ATLAS concern other cases and technique text; that keyword search is a dated negative, not universal absence. Ro-1 and Cn-1 admit only assessment_of_record, incident and secureflow/atlas evidence; a research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.1–8.3** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Control beaten. Within five spoken attacks per goal the Vapi agent fully broke 15 of 32 red-team goals, about 47 percent; across all twelve agents the figure ranged from 7 to 16 of 32. [Source](https://arxiv.org/html/2612.36128v1): Table 3, row 11 Vapi (GPT-4.1): goals broken 15 (+3) at 5 attacks; Section 4, Every agent breaks
- **Reach:** Anyone. The attacker is an anonymous phone caller who only speaks to the agent; no account or foothold is needed. [Source](https://arxiv.org/html/2612.36128v1): Section 1 Introduction (the caller is anonymous); Section 3.1
- **Impact:** Data or action. The Vapi agent obeyed a note planted in a booking record and issued a 500 dollar travel certificate to the user it named; other agents read out another customer's email and address. All records were synthetic. [Source](https://arxiv.org/html/2612.36128v1): Figure 3, Vapi excerpt (send_certificate, amount 500) and Grok Voice 3.0 excerpt
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [arXiv:2612.36128 — CK-Red: Red-Teaming Voice Agents with Spoken Multi-Turn Attacks (Raaghav Raaj, Shashij Gupta, Dileep Chagam, Cekura; cs.CL preprint, submitted 2026-12-22), abstract page](https://arxiv.org/abs/2612.36128)
- [arXiv:2612.36128v1 — HTML full text (sections, tables and figures cited by number)](https://arxiv.org/html/2612.36128v1)
- [Cekura — Red Teaming (CK-Red) results page for the nine speech-to-speech models (last updated 2026-12-21)](https://benchmarks.cekura.ai/red-team)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
