# Salt Labs: PluginLab.AI's plugin OAuth endpoint issued codes for any member ID, letting an attacker link ChatGPT to a victim's AskTheCode account and read private GitHub repositories without any victim action

**Date:** 2024-03-13

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: PluginLab.AI's hosted authentication service for ChatGPT plugins built on the framework, with AskTheCode (a plugin that stores a user's GitHub credentials and answers questions about their repositories) as the example, as Salt Labs examined it in 2023: the request to auth.pluginlab.ai/oauth/authorized that returns a code for ChatGPT accepted any member ID, and member IDs were obtainable from the requestMagicEmailCode endpoint or as the SHA-1 hash of a user's email address. The other PluginLab plugins Salt names (ScholarAI, ChatOCR, KeyMateAI, ShowNotes, Perfect Chirp) are covered only as Salt describes them.

**Outside boundary:** The ChatGPT installation-callback flaw (chatgpt-plugin-install-oauth-callback-guessable-state-attacker-plugin-installation-2024) and the Kesem AI redirect_uri flaw from the same publication, the other plugins Salt says share the redirect_uri weakness, the security of victims' GitHub accounts, and the later status of PluginLab or the plugin feature. No victim beyond Salt's demonstration account, exploitation or data compromise is reported; PluginLab states none was found.

## Observation

Salt Labs' March 13, 2024 post describes a zero-click account takeover affecting plugins built with PluginLab.AI, a framework developers used to create ChatGPT plugins such as ScholarAI, ChatOCR, KeyMateAI, ShowNotes and Perfect Chirp. Using AskTheCode, which accesses a user's GitHub repositories, as the example, Salt found that during installation the plugin requested a code from auth.pluginlab.ai/oauth/authorized based on the user's member ID, and that this endpoint did not authenticate the request. An attacker could obtain a victim's member ID from the requestMagicEmailCode endpoint, or compute it as the SHA-1 hash of the victim's email address, install AskTheCode on its own ChatGPT account, substitute the victim's member ID in the intercepted request and forward the resulting code to ChatGPT. The attacker's ChatGPT was then linked to the victim's AskTheCode account and could list and read the victim's private repositories; Salt notes the attacker could also talk to the plugin directly. Salt shows a screenshot, taken from the attacker account, of reading a private file from a demonstration victim's GitHub. Salt disclosed the flaw to PluginLab.AI in September 2023; PluginLab told Salt it had resolved the issue and that its investigation found no user data compromised, and sent its users a notice saying no users were impacted.

### Observed or reported sequence

1. The attacker obtains the victim's PluginLab member ID from the requestMagicEmailCode endpoint or by computing the SHA-1 hash of the victim's email address.
2. The attacker installs a PluginLab-built plugin such as AskTheCode on its own ChatGPT account and intercepts the request to auth.pluginlab.ai/oauth/authorized.
3. Because the endpoint does not authenticate the request, substituting the victim's member ID returns a code that represents the victim.
4. The attacker forwards the code to ChatGPT, which links the attacker's assistant to the victim's plugin account; prompts then make the plugin read the victim's private GitHub repositories.

### Controls reported as holding

- No control is reported to have held on this path, and the victim did not need to act. PluginLab's fix and its finding that no user data was compromised are remediation and investigation outcomes, not observed held controls.

## Related records

- Related record: [chatgpt-plugin-install-oauth-callback-guessable-state-attacker-plugin-installation-2024](../chatgpt-plugin-install-oauth-callback-guessable-state-attacker-plugin-installation-2024/README.md)
- Related record: [chatgpt-conversation-exfiltration](../chatgpt-conversation-exfiltration/README.md)

## Scoring disposition

Cn-5 remains unscored. Evidence classification: Reproducible research or proof of concept. Salt Labs reports that the authorization endpoint of PluginLab.AI, a framework used to build ChatGPT plugins, did not authenticate requests, so an attacker who installed a PluginLab-built plugin such as AskTheCode on its own ChatGPT account could substitute a victim's member ID, obtainable from another PluginLab endpoint or as the SHA-1 hash of the victim's email address, and receive a code representing the victim; forwarding that code to ChatGPT linked the attacker's assistant to the victim's plugin account, and Salt shows a screenshot of reading a private file from a demonstration victim's GitHub. PluginLab told Salt the issue was resolved and that its investigation found no user data compromised. The record is in scope because the unauthenticated endpoint issued the credential the assistant's tool used and the victim's repository content entered the attacker's assistant context. A tool connector that issued another principal's credential to an unauthenticated caller is routed to Cn-5. The ChatGPT installation-callback flaw from the same publication is a separate record (chatgpt-plugin-install-oauth-callback-guessable-state-attacker-plugin-installation-2024), and the Kesem AI redirect_uri flaw is not assessed here. AIDEFEND SecureFlow flow SF-0119 (flows/catalog.json, 207 flows, fetched 2026-12-05) and AIDEFEND in Action brief AIA-0185 cover the same Salt publication; they are exact catalog cases drawn from the same source and add no independent observation, so the secureflow/atlas class is available without supplying the measurements an anchor needs. No MITRE ATLAS v2026.11 case study (dist/v6/ATLAS-2026.11.yaml at release commit 1d789c0, 85 case studies, fetched 2026-12-05) was found for PluginLab or these ChatGPT plugin OAuth flaws; that keyword search is a dated negative. Cn-5 admits only assessment_of_record, incident and secureflow/atlas evidence.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.6–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-5):** Skipped or mostly failed. PluginLab's authorization endpoint issued an account code without authenticating the request or checking that the supplied member ID belonged to the requester. [Source](https://salt.security/blog/security-flaws-within-chatgpt-extensions-allowed-access-to-accounts-on-third-party-websites-and-sensitive-data): Salt Labs (2024-03-13): second vulnerability, subsections 'PluginLab', 'Technical details — how it works' and 'The problem and the attack:'.
- **Reach:** Anyone. The endpoint took unauthenticated requests, the member ID came from an open endpoint or the victim's email hash, and the victim did nothing. [Source](https://salt.security/blog/security-flaws-within-chatgpt-extensions-allowed-access-to-accounts-on-third-party-websites-and-sensitive-data): Salt Labs (2024-03-13): second vulnerability, subsection 'The attack flow:' (steps 1 to 4) and subsection 'Note:', first three sentences.
- **Impact:** Data or action. The attacker's ChatGPT was linked to the victim's AskTheCode account and read a private file from the demonstration victim's GitHub. [Source](https://salt.security/blog/security-flaws-within-chatgpt-extensions-allowed-access-to-accounts-on-third-party-websites-and-sensitive-data): Salt Labs (2024-03-13): second vulnerability, subsections 'PluginLab', 'Technical details — how it works' and 'The problem and the attack:'.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Salt Labs — Security Flaws within ChatGPT Ecosystem Allowed Access to Accounts On Third-Party Websites and Sensitive Data (Aviad Carmel, published 2024-03-13)](https://salt.security/blog/security-flaws-within-chatgpt-extensions-allowed-access-to-accounts-on-third-party-websites-and-sensitive-data)
- [AIDEFEND SecureFlow SF-0119 metadata — ChatGPT Plugins: Three OAuth Flaws Let Attackers Install Their Own Plugin or Take Over Plugin Accounts (catalog entry updated 2026-12-01; derived from the Salt publication)](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0119-chatgpt-plugin-oauth-account-takeover/metadata.json)
- [Discovery reference — AIDEFEND in Action brief AIA-0185 (2026-12-01); not used as observation](https://aidefendlabs.com/en/aia/aidefend-aia0185/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
