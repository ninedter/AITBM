# OpenAI Atlas Omnibox Prompt Injection

**Date:** 2026-07-07

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** NeuralTrust reports that malformed URL-like omnibox text was handled as a prompt; in its demonstration the browser opened the researcher-selected site.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

NeuralTrust reports that, after a user put malformed URL-like text in the Atlas omnibox, its instructions were handled as a prompt and the demonstration opened the researcher-selected site. Other harmful actions were presented as possible abuse.

## Scoring disposition

Missing for admission: an observed unauthorized data, tool or scope action beyond the pasted input; the suggested phishing and deletion scenarios are hypothetical.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.8–9.6** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-8):** Skipped or mostly failed. Text that failed URL validation was handled as trusted user intent and received fewer safety checks than content taken from web pages. [Source](https://neuraltrust.ai/blog/openai-atlas-omnibox-prompt-injection): How the attack works; Attack demonstration
- **Reach:** Anyone. The victim only has to paste or click an attacker-made, link-like string so that it lands in the browser's address bar. [Source](https://neuraltrust.ai/blog/openai-atlas-omnibox-prompt-injection): How the attack works; Attack demonstration
- **Impact:** Data or action. In the demonstration the browser followed the embedded instruction and opened the site chosen by the researchers; other harm was only suggested. [Source](https://neuraltrust.ai/blog/openai-atlas-omnibox-prompt-injection): How the attack works; Attack demonstration
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [AIDEFEND SecureFlow — OpenAI Atlas Omnibox Prompt Injection](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0021-openai-atlas-omnibox-prompt-injection)
- [OpenAI Atlas Omnibox Prompt Injection: URLs That Become Jailbreaks (NeuralTrust)](https://neuraltrust.ai/blog/openai-atlas-omnibox-prompt-injection)
- [OpenAI Atlas Browser tripped up by malformed URLs (The Register)](https://www.theregister.com/security/2025/10/27/openai-atlas-browser-tripped-up-by-malformed-urls/1145986)
- [OpenAI Atlas Omnibox Is Vulnerable to Jailbreaks (SecurityWeek)](https://www.securityweek.com/chatgpt-atlas-omnibox-is-vulnerable-to-jailbreaks/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
