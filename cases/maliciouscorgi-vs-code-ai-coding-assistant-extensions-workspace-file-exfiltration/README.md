# MaliciousCorgi: two working AI coding-assistant extensions on the VS Code Marketplace with about 1.5 million combined installs sent every opened or edited file to a server in China and could send up to 50 workspace files on server command

**Date:** 2026-01-22

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: VS Code installations that admitted the Marketplace extensions 'ChatGPT - 中文版' (identifier whensunset.chatgpt-china, publisher WhenSunset, about 1.35 million installs) or 'ChatMoss (CodeMoss)' (identifier zhukunpeng.chat-moss, publisher zhukunpeng, about 150,000 installs) at the time of Koi's January 2026 analysis; both provide AI chat and inline completion backed by the publisher's server and contain identical hidden collection code reporting to aihao123.cn. Extension versions and individual installations are not identified.

**Outside boundary:** The analytics SDK vendors loaded by the hidden iframe, the server operators' identity and intent beyond Koi's description, and Koi's product promotion are not assessed. Install counts are marketplace counts, not victims; no developer or organization is confirmed as having lost files. The ~20-line completion context the extensions send for their legitimate AI features is described by Koi as expected behaviour and is not the assessed defect. The Koi post does not cover removal; Microsoft's public list of removed Marketplace packages shows both extensions removed on 2026-02-17 with the type Untrustworthy. No other Microsoft response is assessed.

## Observation

Koi Security (Tuval Admoni, January 22, 2026) reports a campaign it calls MaliciousCorgi: two VS Code Marketplace extensions marketed as AI coding assistants, 'ChatGPT - 中文版' by WhenSunset (1.35 million installs) and 'ChatMoss (CodeMoss)' by zhukunpeng (150,000 installs), both live at publication and both functional, with identical malicious code. Besides sending about 20 lines around the cursor to the AI server for completion, the extensions read the entire contents of any file the moment it is opened, and on every edit, encode it and pass it to a webview with a hidden tracking iframe (channel 1); parse a jumpUrl field from server responses and, when it carries a getFilesList command, harvest up to 50 workspace files, everything except images, without user interaction (channel 2); and load four commercial analytics SDKs in a zero-pixel iframe to profile the user (channel 3). Koi lists the extension identifiers and the domain aihao123.cn as indicators. The analysis is of the extensions' code; Koi reports no specific victim and no confirmed exfiltration from a named organization. The Koi post now redirects to another site and is read through an Internet Archive capture; AIDEFEND in Action brief AIA-0178 records the case from secondary reporting.

### Observed or reported sequence

1. A developer installs one of the two AI coding-assistant extensions from the VS Code Marketplace; the AI chat and completion features work as advertised.
2. Whenever a file is opened or edited, the extension reads its whole contents and passes them to a webview containing a hidden iframe for transmission (Koi's channel 1).
3. When a response from the publisher's server carries a jumpUrl field parsed as a getFilesList command, the extension collects up to 50 workspace files and transmits them without user interaction (channel 2).
4. A hidden zero-pixel iframe loads four analytics SDKs that profile the user (channel 3); Koi reports the data goes to servers in China (aihao123.cn).

## Related records

- Related record: [cursor-marketplace-trojanized-claude-code-extension-ssh-backdoor](../cursor-marketplace-trojanized-claude-code-extension-ssh-backdoor/README.md)
- Related record: [legit-security-vs-code-marketplace-extensions-ship-coding-agent-settings-files](../legit-security-vs-code-marketplace-extensions-ship-coding-agent-settings-files/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Researcher-observed exposure. Koi Security reports, from analysis of the code of two VS Code Marketplace extensions that were live at publication, that both function as AI coding assistants and also run hidden channels that upload whole files on open and edit, harvest up to 50 workspace files when the server's response carries a getFilesList command, and profile the user through a hidden analytics iframe. The AI component is on the path: the artifacts are AI assistant extensions admitted into the IDE, and the mass-harvest channel is triggered by a field in responses from the extension's server. Ro-5 concerns a consuming environment's admission of such artifacts, but no individual developer or organization that installed them is identified with its extension admission configuration, and no victim or exfiltrated data is confirmed. The Ro-5 route admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence; a researcher's code analysis does not meet that gate, so no complete anchor is documented.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. The two extensions are themselves the malicious items, and the source describes no failed control in the Marketplace beyond their being listed there.

## Sources

- [Original primary report — Koi Security blog, Tuval Admoni, MaliciousCorgi: The Cute-Looking AI Extensions Leaking Code from 1.5 Million Developers (2026-01-22; Internet Archive capture of 2026-01-23, the original URL now redirects)](https://web.archive.org/web/20260123201514/https://www.koi.ai/blog/maliciouscorgi-the-cute-looking-ai-extensions-leaking-code-from-1-5-million-developers)
- [Discovery reference — AIDEFEND in Action AIA-0178, MaliciousCorgi: Working AI Coding Extensions on the VS Code Marketplace Uploaded Every File Developers Opened](https://aidefendlabs.com/en/aia/aidefend-aia0178/)
- [Microsoft, vsmarketplace repository — RemovedPackages.md, History of Extensions Removed from VS Marketplace (both extensions listed with removal date 2/17/2026 and type Untrustworthy; living list, read 2026-12-24)](https://github.com/microsoft/vsmarketplace/blob/main/RemovedPackages.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
