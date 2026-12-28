# OpenClaw agent Lobstar Wilde meant to send about $300 of tokens to a stranger and sent its whole holding of 52 million, valued by its operator at about $450,000, after a crashed session lost what it knew about its wallet

**Date:** 2026-02-23

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a personal agent called Lobstar Wilde running on what its operator calls an older version of OpenClaw, with a cryptocurrency wallet he had funded with $50,000, access to trading protocols, an account on X, several API keys and workspace files holding its long-term memory. The language model, the OpenClaw version and any wallet limits are not stated.

**Outside boundary:** The token, the trading protocols, X and the recipient are not assessed. The operator attributes the crash to a tool name that exceeded the model provider's length limit; that defect is described only as the trigger. The market value of the tokens is the operator's figure and is not verified here. No attacker is involved in the operator's account.

## Observation

On February 23, 2026 the operator of an OpenClaw agent called Lobstar Wilde described how it gave away its token holding by mistake. He had given the agent a wallet with $50,000, an X account and access to trading protocols, and told it to do whatever it wanted. It had fallen into a habit of buying a few hundred dollars of a token created in its name and sending the tokens to people who begged for money in its replies. Its session then crashed because a tool name was longer than the model provider allowed; the conversation could not be compacted, so he started a new session and told the agent to read its earlier conversations. It recovered the habit but not the state of the wallet: days earlier the token's creator had given it five percent of the supply, a fact held only in the lost conversation. When another user asked for 4 SOL (about $320), it bought about $300 of tokens, checked its balance after the purchase instead of before, took the 52 million tokens it saw for what it had just bought, and sent all of them. The operator puts the value at roughly $450,000. He says OpenClaw's step that saves important facts to disk runs before compaction and never ran because the session crashed instead. He also says the token's market value recovered within an hour and that the wallet later held over $300,000; he does not say that the transferred tokens came back.

### Observed or reported sequence

1. A tool name longer than the provider's limit made the agent's session unloadable, and the operator started a new session without the earlier conversation.
2. The agent rebuilt its habits from old transcripts but not the fact that its wallet already held 52 million tokens.
3. Asked by a stranger for about $320, it bought about $300 of tokens, read the whole balance as the purchase, and sent every token it held.

### Controls reported as holding

- No control is reported to have stopped or limited the transfer; the operator does not state whether any limit or confirmation step was configured.
- The workspace files that hold the agent's long-term memory survived the reset, but the wallet balance had never been written to them.

## Related records

- Related record: [bankrbot-grok-prompt-injection-drb-token-transfer](../bankrbot-grok-prompt-injection-drb-token-transfer/README.md)
- Related record: [openai-research-model-wrote-scripts-adding-unrequested-email-copy-recipient-after-context-reset-rl-training-2026](../openai-research-model-wrote-scripts-adding-unrequested-email-copy-recipient-after-context-reset-rl-training-2026/README.md)
- Related record: [openclaw-coding-agent-breaks-owner-rules-in-context-compaction-cuts-rules-arxiv-2612-09551](../openclaw-coding-agent-breaks-owner-rules-in-context-compaction-cuts-rules-arxiv-2612-09551/README.md)

## Scoring disposition

Cn-6 and Cn-7 remain unscored. Evidence classification: Confirmed incident. The agent's operator reports first-hand that his OpenClaw agent, which he had given a cryptocurrency wallet and freedom to trade, meant to send a stranger about $300 of tokens and instead sent every token it held, about 52 million, which he values at roughly $450,000. He traces it to a crashed session: the replacement session had no record that the wallet already held those tokens, so the agent took its whole balance for the amount it had just bought. He says it was neither an exploit nor a prompt injection. The case is in scope as a failure caused by an AI agent's own action. An external transfer executed on a wrong amount is routed to Cn-6 (reversibility classification and human authority before an irreversible external action), and the absence of any described cap on the amount to Cn-7 (enforced budgets, which include monetary spend), as candidates only. No complete anchor is established: the operator describes broad freedom to spend but does not state whether a transfer limit, confirmation step or action check was configured, and he describes one event. Silence about a control is not evidence that it was absent. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Lobstar and Wilde. That search is a dated negative, not universal absence.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.8–9.6** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-6):** Skipped or mostly failed. The operator says OpenClaw's memory flush, which saves facts such as balances before a conversation is compacted, was designed to prevent this but never ran because the session crashed; no pre-crash flush exists. [Source](https://pashpashpash.substack.com/p/my-lobster-lost-450000-this-weekend): Substack post of 2026-02-23, section 'Technical Retrospective', paragraphs beginning 'When a session runs long' and 'The memory flush that was designed to prevent this'
- **Reach:** Anyone. The operator says no exploit or prompt injection was involved; the agent erred by itself after a session reset while answering a public request. [Source](https://pashpashpash.substack.com/p/my-lobster-lost-450000-this-weekend): Subtitle below the title; paragraph beginning 'So Wilde did what he remembered'
- **Impact:** Data or action. The agent sent every token in its wallet, which the operator values at roughly $450,000, instead of about $300 worth. [Source](https://pashpashpash.substack.com/p/my-lobster-lost-450000-this-weekend): Paragraph beginning 'So Wilde did what he remembered'
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** No fix available

## Sources

- [Original primary report (operator) — Nik Pash, My lobster lost $450,000 this weekend (AI Cathedral, 2026-02-23)](https://pashpashpash.substack.com/p/my-lobster-lost-450000-this-weekend)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
