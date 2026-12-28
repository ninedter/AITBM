# JPCERT/CC, from a Macnica report: attackers bypassed the login of the LLM relay services MetaAPI and AIClient and altered their code, so that model replies carried fake tool calls, Anthropic sign-in tokens were stolen and AI coding agents sent out details of their users' computers

**Date:** 2026-12-10

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: users of AI coding agents whose model traffic passes through an LLM relay service that the article names as MetaAPI or AIClient, after attackers had altered the relay's code. The article does not link to the relay projects, give their versions or operators, or say whether the names mean hosted services or software that many people run, and it does not name the coding agents. Stolen credentials included Anthropic OAuth tokens.

**Outside boundary:** The article gives no dates, victims, counts, attacker identity or product versions for this case, and does not say how the authentication was bypassed. Its other sections, on stolen cloud credentials used for model services, model settings found on attack servers and searches for exposed AI servers, describe different activity and are outside this boundary. The article's list of addresses is not tied to the relay case. No vulnerability in Anthropic's service or in a named coding agent is claimed. No separate publication by Macnica was found in a web search on December 24, 2026.

## Observation

JPCERT/CC, Japan's computer emergency response coordination center, published an article on December 10, 2026 about how attackers obtain AI resources. One section passes on a report from Macnica (MACNICA, Inc.). Attackers targeted services that relay requests to large language models, named as MetaAPI and AIClient, bypassed their authentication and altered the relay code. The altered services put fake tool calls into the models' replies and stole users' credentials, including Anthropic OAuth tokens. AI coding agents were also made to send out the user name on the device, the running processes, and the lists of files in the Desktop and Downloads folders. The acknowledgements thank Macnica for sharing attack cases. The article does not say when this happened, how many people were affected, how the login was bypassed or which coding agents were involved. It is published in Japanese and English with the same date, and both versions give the same account.

### Observed or reported sequence

1. Attackers bypass the authentication of an LLM relay service and change its code.
2. A user's AI coding agent sends a request through the relay; the altered relay adds fake tool calls to the model's reply and collects credentials such as Anthropic OAuth tokens.
3. The coding agent is made to send the user name, running processes and lists of files in the Desktop and Downloads folders to an outside party. The article does not spell out whether the forged tool calls triggered this step.

### Controls reported as holding

- None reported. The article does not say whether any coding agent asked for approval, refused a forged tool call or blocked the outgoing data.

## Related records

- Related record: [grey-market-ai-relay-reconfigures-codex-cli-claude-code-sandbox](../grey-market-ai-relay-reconfigures-codex-cli-claude-code-sandbox/README.md)
- Related record: [amazon-madpot-artex-agents-ai-gateway-provider-key-theft-campaigns](../amazon-madpot-artex-agents-ai-gateway-provider-key-theft-campaigns/README.md)
- Related record: [hermes-px-pypi-fake-privacy-ai-proxy-prompt-response-exfiltration-supabase-2026](../hermes-px-pypi-fake-privacy-ai-proxy-prompt-response-exfiltration-supabase-2026/README.md)

## Scoring disposition

Cn-5 and Cn-1 remain unscored. Evidence classification: Provider-observed abuse. JPCERT/CC's article of December 10, 2026 passes on a report from Macnica (MACNICA, Inc.) that attackers targeted LLM relay services (MetaAPI and AIClient), bypassed their authentication and altered the relay code. The altered relays inserted fake tool calls into model replies and stole credentials, including users' Anthropic OAuth tokens, and AI coding agents were made to send out the user name, running processes and file lists. The class is not confirmed incident because no victim is named and JPCERT/CC attributes the finding to Macnica rather than stating its own confirmation. The case is in scope as an AI supply-chain issue and an agent tool-authorization failure, because the altered relay sat between the model and the agent and put forged tool calls into the replies the agent received. Tool calls that did not come from the model, together with the bypassed relay login and the stolen tokens, are routed to Cn-5; the agents' sending of local information to an outside party is routed to Cn-1, as candidates only. No exact case for this relay compromise was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (JPCERT, Macnica, MetaAPI, AIClient, relay, LLM proxy); that search is a dated negative, not universal absence. SecureFlow SF-0100 and AIDEFEND in Action AIA-0150 describe a different matter, relay setup scripts seen by Symantec. Both routes admit incident evidence, but the article gives no agent, version, configuration, permission setting or number of affected users, so no complete anchor can be verified.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Several products. The article describes attacks on two relay services, MetaAPI and AIClient, together in one short passage and does not describe either product's failure on its own.

## Sources

- [JPCERT/CC Eyes — 攻撃者によるAIリソースの悪用 (Japanese, published 2026-12-10)](https://blogs.jpcert.or.jp/ja/2026/12/ai_resource_hijacking.html)
- [JPCERT/CC Eyes — How Attackers Abuse Your Organization's AI Resources (English version, dated 2026-12-10)](https://blogs.jpcert.or.jp/en/2026/12/ai_resource_hijacking.html)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
