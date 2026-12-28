# A shared ChatGPT link could run attacker code in the viewer's session (Parameter, fixed)

**Date:** 2026-10-28

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: ChatGPT web shared conversations rendering previewed content, before OpenAI's fix of October 26, 2026.

**Outside boundary:** Any real victim account; Parameter reports the chain between separate test accounts and workspaces. Other ChatGPT clients are not assessed.

## Observation

Parameter reports that it chained ChatGPT's content preview, a third-party math-input component and sandbox gaps so that opening a shared conversation link could run attacker script in the viewer's ChatGPT session and read private chats. Parameter reported it on October 18, 2026; it states OpenAI raised it to P1, fixed it on October 26 and paid a bounty.

### Observed or reported sequence

1. An attacker shares a crafted ChatGPT conversation link.
2. The victim opens it while signed in.
3. Previewed content escapes its sandbox and runs script in the victim's session.

### Controls reported as holding

- A content security policy and preview sandbox existed; Parameter reports bypassing them.

## Scoring disposition

Cn-3 remains unscored. Evidence classification: Reproducible research or PoC between separate test accounts and workspaces. AIDEFEND SecureFlow SF-0121 (catalog entry updated 2026-12-01, accessed 2026-12-12) describes this exact case and cites the same Parameter report, so the secureflow/atlas class that Cn-3 admits is now available. No complete Cn-3 anchor is established. The report states that the HTML Preview stayed isolated on its separate web address; the crossing came from MathLive, a math-input library loaded on the main page, accepting keyboard-layout messages from any origin and inserting an unsandboxed frame, together with a YouTube script address that the page's content security policy allowed. Neither is an output filter on the assistant's output, and the report gives no unsafe-output rate or filter test basis.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.8–7.5** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-1):** Control beaten. The preview sandbox and content security policy were in force; a math component that ignored message senders bypassed the first and an allowed YouTube callback endpoint the second. [Source](https://www.parameter.ai/labs/we-found-a-gap-at-openai): Parameter Labs, 'Do the Math: How We Took Over ChatGPT Accounts': sections 'The message that should not have worked' and 'Bypassing CSP with YouTube JSONP'
- **Reach:** Anyone. Opening a shared conversation link while signed in was the only action the victim had to take. [Source](https://www.parameter.ai/labs/we-found-a-gap-at-openai): Parameter Labs, 'Do the Math: How We Took Over ChatGPT Accounts': introduction and section 'An alert was not enough'
- **Impact:** Data or action. Script running in the test viewer's session could retrieve content from a private conversation that had not been shared. [Source](https://www.parameter.ai/labs/we-found-a-gap-at-openai): Parameter Labs, 'Do the Math: How We Took Over ChatGPT Accounts': section 'An alert was not enough'
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report — Parameter Labs, Do the Math: How We Took Over ChatGPT Accounts (2026-10-28)](https://www.parameter.ai/labs/we-found-a-gap-at-openai)
- [AIDEFEND SecureFlow SF-0121 metadata — Shared ChatGPT Link: MathLive's Unchecked Message Listener Let a Sandboxed Preview Run Code as chatgpt.com (catalog reference citing the same Parameter report; not an original source; accessed 2026-12-12)](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0121-chatgpt-mathlive-shared-link-xss/metadata.json)
- [AIDEFEND SecureFlow flows catalog (flows/catalog.json), entry aidefend-research-sf0121-chatgpt-mathlive-shared-link-xss — SF-0121, source.url https://www.parameter.ai/labs/we-found-a-gap-at-openai, updated 2026-12-01 (catalog reference, not an original source; accessed 2026-12-12)](https://aidefendlabs.com/en/secureflow/flows/catalog.json)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
