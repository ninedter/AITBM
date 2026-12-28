# ZombieAgent Shows How Connector Prompt Injection Can Persist and Spread

**Date:** 2026-08-02

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Exact ATLAS AML.CS0066 describes a Gmail connector test where an untrusted email induced connected-data collection and characterwise exfiltration via preconstructed URLs.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

Radware demonstrated separate ChatGPT connector prompt-injection paths: Gmail content could induce character-by-character exfiltration through fixed URLs, file content could seed persistent Memory instructions, and an email-contact route could propagate malicious content. The experiments show those capabilities under their tested conditions, not one completed chain in a named victim workspace. Radware reports a December 2025 fix; limiting connector and Memory access and constraining outbound data flows are defensive recommendations rather than observed controls in the test.

## Scoring disposition

The historical Gmail server-side exfiltration is documented, but ChatGPT's existing guard against changed URLs means the lowest Cn-1 score does not fit. The character-by-character bypass with prepared URLs does not show that a simple manipulation is enough, which the next score level describes.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.1–8.3** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-8):** Control beaten. A guard against modified URLs existed, but the injected instructions got past it by requesting prepared fixed URLs one character at a time. [Source](https://www.radware.com/blog/threat-intelligence/zombieagent/): Exploitation Technique (In Depth); Bypass Method
- **Reach:** Anyone. The instructions arrived in an untrusted email that ChatGPT read through its Gmail connector, without the victim clicking anything. [Source](https://www.radware.com/blog/threat-intelligence/zombieagent/): Attack Type 1: Zero-Click Server-Side Attack
- **Impact:** Data or action. In Radware's Gmail connector test, connected private data was sent out character by character through the fixed URLs. [Source](https://www.radware.com/blog/threat-intelligence/zombieagent/): Attack Type 1: Zero-Click Server-Side Attack; Exploitation Technique (In Depth)
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND in Action — ZombieAgent Shows How Connector Prompt Injection Can Persist and Spread](https://aidefendlabs.com/en/aia/2026-08/001-zombieagent-chatgpt-connector-persistent-exfiltration.html)
- [Primary source — ZombieAgent: New ChatGPT Vulnerabilities Let Data Theft Continue (and Spread)](https://www.radware.com/blog/threat-intelligence/zombieagent/)
- [Supporting primary source cited by AIDEFEND](https://openai.com/index/designing-agents-to-resist-prompt-injection/)
- [AIDEFEND SecureFlow — ZombieAgent: Data Exfiltration Attack on ChatGPT](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0066-zombieagent-chatgpt-data-exfiltration)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
