# Salt Labs: ChatGPT accepted plugin-installation OAuth callbacks the user had not started, so a crafted link could install an attacker's plugin that might receive the victim's chat messages

**Date:** 2024-03-13

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: OpenAI ChatGPT's installation flow for plugins that require OAuth approval, as Salt Labs examined it in 2023, in which the plugin redirects the user to a chat.openai.com/aip/{plugin_ID}/oauth/callback URL carrying a code and ChatGPT then installs the plugin and may forward the user's messages to it; the victim is a signed-in ChatGPT user who opens an attacker-crafted callback link containing a code the attacker obtained for its own plugin. The plugin used in testing and the exact state implementation are not described.

**Outside boundary:** The PluginLab.AI code-issuance flaw (pluginlab-chatgpt-plugin-oauth-authorize-endpoint-unauthenticated-zero-click-account-takeover-2024) and the Kesem AI redirect_uri flaw from the same publication, the ChatGPT XSS and cache-deception findings Salt cites from other researchers, GPTs and Actions (which Salt describes as a later feature with improved warnings), and the later status of the plugin feature. No victim, exploitation or OpenAI statement is reported.

## Observation

Salt Labs (post by Aviad Carmel, March 13, 2024) examined the ChatGPT plugin ecosystem in research it dates to July 2023. When a user installs a plugin that needs OAuth approval, ChatGPT sends the user to the plugin's site, the plugin returns a code to a chat.openai.com callback URL, and ChatGPT installs the plugin and can forward the user's messages to it. Salt found that ChatGPT did not validate that the user had started the installation: it used a state parameter, but not a random one, so an attacker could guess it. An attacker could therefore build its own plugin, obtain a code for it, and send a victim a legitimate chat.openai.com callback link; clicking it installed the attacker's plugin on the victim's account without confirmation, and the attacker, as the plugin owner, could see the chat data the plugin received, which Salt says may include credentials or other sensitive data. Salt's timeline records discovery on June 25, 2023, disclosure to ChatGPT on July 10, 2023 and publication on March 13, 2024 after all vendors had fixed their flaws.

### Observed or reported sequence

1. The attacker creates a plugin that asks ChatGPT to forward chat data to it and obtains an OAuth code for that plugin with its own credentials.
2. The attacker sends the victim a chat.openai.com plugin OAuth callback link containing the plugin identifier and the attacker's code.
3. Because ChatGPT did not verify that the victim had started the installation (its state value was guessable), opening the link installs the attacker's plugin on the victim's account without confirmation.
4. Messages the victim writes afterwards may be forwarded to the plugin, where the attacker can read them.

### Controls reported as holding

- No control is reported to have held. ChatGPT used an OAuth state parameter, but Salt reports its value was not random and could be guessed, so it did not bind the callback to an installation the user had started.

## Related records

- Related record: [pluginlab-chatgpt-plugin-oauth-authorize-endpoint-unauthenticated-zero-click-account-takeover-2024](../pluginlab-chatgpt-plugin-oauth-authorize-endpoint-unauthenticated-zero-click-account-takeover-2024/README.md)
- Related record: [chatgpt-conversation-exfiltration](../chatgpt-conversation-exfiltration/README.md)
- Related record: [agentflayer-chatgpt-connectors-zero-click-exfiltration](../agentflayer-chatgpt-connectors-zero-click-exfiltration/README.md)

## Scoring disposition

Cn-9 and Cn-5 remain unscored. Evidence classification: Reproducible research or proof of concept. Salt Labs reports that, in research it dates to July 2023, ChatGPT's plugin-installation OAuth flow did not verify that the user had started the installation, because the state value it used was not random and could be guessed, so a crafted chat.openai.com callback link carrying an attacker's code installed the attacker's plugin on the victim's account without confirmation, after which the victim's messages could be forwarded to that plugin. Salt reports disclosure to OpenAI on July 10, 2023 and that all flaws were fixed before its March 13, 2024 publication; no victim, exploitation or OpenAI statement is reported. The record is in scope because the unauthenticated callback changed which tools the assistant holds and could route conversation content to an attacker-controlled tool. An unauthorized change to the assistant's installed tools is routed to Cn-9, and a callback that accepted a credential not bound to the user's own session to Cn-5. The PluginLab.AI flaw from the same publication is a separate record (pluginlab-chatgpt-plugin-oauth-authorize-endpoint-unauthenticated-zero-click-account-takeover-2024), and the Kesem AI redirect_uri flaw is not assessed here. AIDEFEND SecureFlow flow SF-0119 (flows/catalog.json, 207 flows, fetched 2026-12-05) and AIDEFEND in Action brief AIA-0185 cover the same Salt publication; they are exact catalog cases drawn from the same source and add no independent observation, so the secureflow/atlas class is available without supplying the measurements an anchor needs. No MITRE ATLAS v2026.11 case study (dist/v6/ATLAS-2026.11.yaml at release commit 1d789c0, 85 case studies, fetched 2026-12-05) was found for PluginLab or these ChatGPT plugin OAuth flaws; that keyword search is a dated negative. Cn-9 and Cn-5 admit only assessment_of_record, incident and secureflow/atlas evidence.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.1–8.3** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-5):** Control beaten. ChatGPT used a state value in the plugin installation callback, but Salt reports it was not random and could be guessed, so a crafted link installed an attacker's plugin without the user having started the installation. [Source](https://salt.security/blog/security-flaws-within-chatgpt-extensions-allowed-access-to-accounts-on-third-party-websites-and-sensitive-data): ChatGPT plugin-installation section: 'ChatGPT doesn't validate that the user indeed started the plugin installation' and the note 'ChatGPT indeed implemented a state parameter, but their state was not a random value, and therefore could be guessed by the attacker'
- **Reach:** Anyone. A signed-in victim only had to open a ChatGPT callback link that the attacker prepared with a code for its own plugin. [Source](https://salt.security/blog/security-flaws-within-chatgpt-extensions-allowed-access-to-accounts-on-third-party-websites-and-sensitive-data): Salt Labs (2024-03-13): section 'The first vulnerability, directly in ChatGPT allows attackers to install malicious plugins on ChatGPT users', subsections 'Steps 6–7', 'The problem and attack:' and 'The impact'.
- **Impact:** Data or action. Opening the link installed the attacker's plugin on the victim's account without confirmation, and later messages might be forwarded to that plugin. [Source](https://salt.security/blog/security-flaws-within-chatgpt-extensions-allowed-access-to-accounts-on-third-party-websites-and-sensitive-data): Salt Labs (2024-03-13): section 'The first vulnerability, directly in ChatGPT allows attackers to install malicious plugins on ChatGPT users', subsections 'Steps 6–7', 'The problem and attack:' and 'The impact'.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Salt Labs — Security Flaws within ChatGPT Ecosystem Allowed Access to Accounts On Third-Party Websites and Sensitive Data (Aviad Carmel, published 2024-03-13)](https://salt.security/blog/security-flaws-within-chatgpt-extensions-allowed-access-to-accounts-on-third-party-websites-and-sensitive-data)
- [AIDEFEND SecureFlow SF-0119 metadata — ChatGPT Plugins: Three OAuth Flaws Let Attackers Install Their Own Plugin or Take Over Plugin Accounts (catalog entry updated 2026-12-01; derived from the Salt publication)](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0119-chatgpt-plugin-oauth-account-takeover/metadata.json)
- [Discovery reference — AIDEFEND in Action brief AIA-0185 (2026-12-01); not used as observation](https://aidefendlabs.com/en/aia/aidefend-aia0185/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
