# ChatPRD reports token fraud: trial farming, promo resale, relays and custom MCP workers ran up the product's inference costs

**Date:** 2026-11-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: ChatPRD, a seat-priced AI product for product managers whose pricing is built around average usage, model costs and routing, which pays for the model calls its users' chats generate and supports coding for prototypes and customer-configured custom MCP connections, as operated with free trials and promo codes over roughly the year before November 2026. Model providers, routing rules and the limits in force during the abuse are not stated.

**Outside boundary:** The card testing that produced roughly $200,000 of failed attempted purchases is payment fraud, which the post itself says was attempted volume rather than revenue or a loss, and is excluded from the AI boundary. The identities and numbers of abusers, other companies' experiences mentioned in passing, and ChatPRD's AI support desk, for which the post warns of a risk but reports no incident, are not assessed. The configuration after the changes (trials and promo codes withdrawn, model allowlist, dollar caps, bot detection, MCP host restrictions and AI fraud-classification loops) is not assessed.

## Observation

ChatPRD's write-up of a How I AI episode, published November 16, 2026 and bylined Claire Vo, the company's founder, reports that token fraud cost her bootstrapped business tens of thousands of dollars over roughly the past year. She describes six recurring patterns: trial farming, often automated and aimed at expensive models; theft, resale or mass redemption of promo codes; card abuse; relays and resellers that authenticated in ChatPRD and sent another product's requests through it; custom-MCP abuse that turned the product into a persistent worker or bypassed message-level controls; and model probing whose purpose she does not establish. She says her mistake was underestimating how quickly exploitation could accumulate costs, and that sophisticated actors combined techniques to stay below individual thresholds. In response ChatPRD turned off free trials, is abandoning promo codes, now charges upfront and sets hard limits per account and organization, and added spend controls through an AI gateway and an explicit model allowlist in application code, uses payment-fraud rules after waking to about $200,000 of failed attempted card purchases, added bot detection on the chat route, restricted custom MCP hosts (rejecting free tunnels and hosts that do not appear to belong to real companies) and runs AI-assisted classification loops that can ban an account or silently downgrade it to a cheaper model; she recommends reviewing spend at least hourly or live.

### Observed or reported sequence

1. Abusers repeatedly created accounts or redeemed stolen or resold promo codes, often with automation, to obtain subsidised access, often to expensive models.
2. Some authenticated in ChatPRD and relayed another product's requests through it, returning the answers to that product's customers or reselling access by the hour.
3. Some used custom MCP connections, a feature meant for customers' business data, to drive external tool calling and turn the product into a persistent worker or bypass message-level controls.
4. ChatPRD paid the resulting inference costs; the post reports tens of thousands of dollars lost over roughly a year.

### Controls reported as holding

- No control in place during the abuse is reported to have stopped it; the post says requiring a credit card for trials did not solve the problem because people cycled cards, used bad ones and generated chargebacks. The trial withdrawal, limits, model allowlist, spend review, bot detection, MCP host restrictions and classification loops are changes made in response, and the post gives no measurement of their effect beyond saying that country blocking significantly reduced fraud.

## Scoring disposition

Cn-7 remains unscored. Evidence classification: Provider-observed abuse (the operator of an AI product describes sustained abuse of its own paid inference over roughly a year). The post gives an approximate loss and six abuse patterns, and lists the limits and controls added in response, but it does not state which per-account, per-organization, spend, model or tool-call limits were in place while the abuse occurred, whether any was bound to the principal and root task, or any dated episode with spend against a limit, so no complete Cn-7 anchor clause can be verified. The incident class is admitted for Cn-7, but a provider's summary of recurring abuse patterns without a described pre-change control state does not establish one anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **1.3–3.8** (Low to Low-Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 2.5. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-7):** Control beaten. Abusers combined techniques to stay below individual thresholds, and custom MCP connections were used to get around message-level controls. [Source](https://www.chatprd.ai/how-i-ai/token-fraud-is-eating-ai-margins-here-s-how-claire-vo-is-fighting-it): Section 'The account can be valid while the business model is being abused' (six-item list and the two paragraphs after it)
- **Reach:** Account or added item. Abusers used accounts they created with trials or promo codes, and some signed in to relay another product's requests. [Source](https://www.chatprd.ai/how-i-ai/token-fraud-is-eating-ai-margins-here-s-how-claire-vo-is-fighting-it): Section 'The account can be valid while the business model is being abused' (six-item list and the two paragraphs after it)
- **Impact:** Degraded. The founder says token fraud cost the business tens of thousands of dollars over roughly the past year. [Source](https://www.chatprd.ai/how-i-ai/token-fraud-is-eating-ai-margins-here-s-how-claire-vo-is-fighting-it): Standfirst under the title and the paragraph beginning 'In this solo episode of How I AI'
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report — ChatPRD, How I AI, Claire Vo, Token Fraud Is Eating AI Margins. Here's How Claire Vo Is Fighting It. (2026-11-16; written account of the episode of the same date)](https://www.chatprd.ai/how-i-ai/token-fraud-is-eating-ai-margins-here-s-how-claire-vo-is-fighting-it)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
