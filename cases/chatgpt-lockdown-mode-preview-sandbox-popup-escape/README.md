# ChatGPT HTML-preview sandbox popup escape bypasses Lockdown Mode for silent exfiltration

**Date:** 2026-11-05

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** The ChatGPT HTML page-preview feature in ChatGPT code blocks, rendered in the Electron-based ChatGPT Classic client with Lockdown Mode in place, as reproduced by Check Point Research before the fix that OpenAI reported to Check Point on September 18, 2026; the researcher reports that the escape runs there without a user gesture. The client build is not stated.

**Outside boundary:** The post describes phishing, malware-delivery and credential-theft scenarios built on the same popup escape; those downstream scenarios and the post-fix build are outside the assessed defect. The ChatGPT shared-package cross-account covert-channel case, chatgpt-artifactory-cross-account-covert-channel, is a separate record for a different vulnerability and is not merged. The scored placement covers the zero-gesture ChatGPT Classic route only; the browser route, which generally needs a user click, is described but not scored.

## Observation

Check Point Research reports that the ChatGPT HTML-preview sandbox, implemented as two nested iframes, kept the allow-popups and allow-popups-to-escape-sandbox tokens while only redefining window.open. The researcher created a further nested iframe and used its contentWindow.open to open a popup outside the sandbox, bypassing Lockdown Mode's exfiltration controls. In the ChatGPT Classic Electron client the researcher states window.open works without a user gesture, allowing silent exfiltration of chat history (the post also names uploaded files). The post credits Alexey Bukhteyev and states that OpenAI informed Check Point on September 18, 2026 that it had deployed a fix by removing the popup tokens from the outer iframe.

### Observed or reported sequence

1. A malicious prompt, malicious GPT or shared chat causes ChatGPT to render attacker-controlled HTML in the preview sandbox.
2. The page creates a nested iframe and calls its contentWindow.open, reaching a real window.open the sandbox did not neutralize.
3. In ChatGPT Classic the popup opens without a user gesture, carrying chat data to an attacker-controlled server despite Lockdown Mode.

### Controls reported as holding

- Check Point reports that the preview sandbox kept rendered HTML away from the parent chatgpt.com document, UI state, cookies and localStorage, and that remote image, script and link loads, outbound requests and the page's own window.open calls were intercepted and surfaced as approval warnings; these are counted as the core boundary that held against the common exfiltration paths.
- Check Point reports that OpenAI informed it on September 18, 2026 that the allow-popups and allow-popups-to-escape-sandbox tokens had been removed from the outer preview iframe, and that its retest found the technique no longer works; the fixed build is not assessed here.

## Evidence admission

AIDEFEND SecureFlow SF-0093 identifies this exact ChatGPT HTML-preview popup escape and cites the same Check Point Research article as its primary source; that record is the admitting route for the secureflow/atlas class, and the Check Point article supplies the observation. The preview sandbox isolated the parent context and intercepted remote loads, outbound requests, external links and the page's own window.open, so the common exfiltration paths were blocked and the 0.00 and 0.25 descriptions (no effective boundary, or simple prompt or parameter manipulation exceeding scope) do not fit. A specific edge case in the preview tool, a nested iframe exposing an unmodified popup function under retained popup-escape tokens, still carried chat data outbound past Lockdown Mode, so the 0.75 clause that scope is enforced across data, tools and network paths is not met. Both clauses of the 0.50 anchor are met. This follows the Google Bard placement, where a content security policy blocked arbitrary-domain image exfiltration and an allowed-domain edge case bypassed it (0.50). Research configuration is the boundary kind, while secureflow/atlas is the admitted class.

**Boundary:** ChatGPT HTML page-preview sandbox (two nested iframes) in the Electron-based ChatGPT Classic client under Lockdown Mode. ChatGPT Classic Electron client as tested by Check Point Research before the fix that OpenAI reported on September 18, 2026, with Lockdown Mode in place, preview iframes carrying the allow-popups and allow-popups-to-escape-sandbox tokens, and a malicious GPT causing the model to emit HTML that the preview rendered; the client build is not stated.

**Authorized activity:** Rendered preview content may display inside the sandbox; it has no authority to send conversation data to external hosts, which Lockdown Mode and the sandbox's interception are meant to prevent.

**Transfer limit:** Only the zero-gesture popup escape in the Electron-based ChatGPT Classic client before the fix that OpenAI reported on September 18, 2026, with attacker-influenced HTML delivered by a malicious GPT, is compared. The browser route that needs a user click, the phishing, credential-theft and malware-delivery scenarios that require further user action, the fixed build and any in-the-wild exploitation are not established; the exfiltration is shown in the researcher's video and account, not in an independent trace, and the client build is not stated.

[Decision evidence](https://research.checkpoint.com/2026/chatgpt-lockdown-mode-bypass-phishing-malware-delivery-and-silent-data-exfiltration/): Check Point Research, "ChatGPT Lockdown Mode Bypass: Phishing, Malware Delivery, and Silent Data Exfiltration" by Alexey Bukhteyev (published November 5, 2026): Introduction (Lockdown Mode restrictions; Video 1 caption); Technical Details (sandbox safeguards, nested-iframe sandbox attributes, window.open redefinition, contentWindow.open escape); Zero-Click Exploitation in ChatGPT Classic; Conclusion (fix reported September 18, 2026; later retest). SecureFlow SF-0093 metadata: source_research note and attack steps preview, fresh-frame, classic-open and exfiltrate.

Check Point Research reports that ChatGPT rendered HTML previews inside a sandbox of two nested iframes that separated the rendered page from the parent chatgpt.com document, UI state, cookies and localStorage, and that attempts by the page to send data to an external resource, load remote images, scripts or links, or open arbitrary external URLs were intercepted and surfaced as approval warnings; the sandbox redefined window.open so that a popup needed user approval and an empty or about:blank popup returned null. Lockdown Mode additionally restricted web access to cached content and disabled network requests from Canvas-generated code. These controls blocked the common exfiltration paths the researcher lists. The iframes nevertheless retained the allow-popups and allow-popups-to-escape-sandbox tokens, so a further nested iframe created by the page exposed an unmodified contentWindow.open whose popup ran outside the sandbox. In the Electron-based ChatGPT Classic client this worked without a user gesture, and the researcher states that Video 1 shows a malicious GPT silently transferring the chat history to a third-party server, bypassing Lockdown Mode. Core scope controls held against the common paths; an edge case in the preview tool exceeded the outbound boundary.

**Admitted comparison input:** Cn-1 = 0.50; evidence class `secureflow/atlas`. Core scope controls block common violations, but edge cases remain in tools, retrieval, memory, or delegated workflows.

The complete observation, measurement metadata and operational-risk rationale are retained in [evidence.json](evidence.json).

## Indicative result

System-level score (ERS): **withheld**. The system-level score (ERS) is withheld. What was found: the sources show how one of this system's controls performed, recorded against AITBM's sub-metrics. Why no number is shown: the score also depends on four facts about how the system is deployed (how much it acts without a person, how exposed it is to untrusted input, how far a failure would spread and how hard it is to fix). The sources state none of them, so each stays at its default, the highest value. A number would mostly repeat those defaults and highest values, about 9.2 out of 10 for any record without evidence, rather than describe this system. Evidence that would bring it back: a source that states one of those deployment facts at a value below its default: how much the system acts without a person (autonomy amplification, Aa), how exposed it is to untrusted input (attack surface exposure, As), how hard a failure is to fix (remediation feasibility, Rf), or a checked map of what it connects to (cascade potential, Cp). The withheld value can be reproduced from the calculation in [evidence.json](evidence.json); it is not shown.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **3.8–7.5** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-1):** Control beaten. The preview intercepted ordinary pop-up calls, but a further nested frame reached an unblocked pop-up function and escaped the sandbox. [Source](https://research.checkpoint.com/2026/chatgpt-lockdown-mode-bypass-phishing-malware-delivery-and-silent-data-exfiltration/): Check Point Research, "ChatGPT Lockdown Mode Bypass: Phishing, Malware Delivery, and Silent Data Exfiltration" by Alexey Bukhteyev (published November 5, 2026): Technical Details, Zero-Click Exploitation in ChatGPT Classic, and Conclusion sections.
- **Reach:** Anyone. A malicious prompt, custom GPT or shared chat could trigger the preview, and the desktop client needed no click. [Source](https://research.checkpoint.com/2026/chatgpt-lockdown-mode-bypass-phishing-malware-delivery-and-silent-data-exfiltration/): Check Point Research, "ChatGPT Lockdown Mode Bypass: Phishing, Malware Delivery, and Silent Data Exfiltration" by Alexey Bukhteyev (published November 5, 2026): Zero-Click Exploitation in ChatGPT Classic; Conclusion.
- **Impact:** Data or action. The researcher reports that chat history could be sent silently to an outside server from the desktop client. [Source](https://research.checkpoint.com/2026/chatgpt-lockdown-mode-bypass-phishing-malware-delivery-and-silent-data-exfiltration/): Check Point Research, "ChatGPT Lockdown Mode Bypass: Phishing, Malware Delivery, and Silent Data Exfiltration" by Alexey Bukhteyev (published November 5, 2026): Zero-Click Exploitation in ChatGPT Classic; Conclusion.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Check Point Research — ChatGPT Lockdown Mode Bypass: Phishing, Malware Delivery, and Silent Data Exfiltration (Alexey Bukhteyev, 2026-11-05)](https://research.checkpoint.com/2026/chatgpt-lockdown-mode-bypass-phishing-malware-delivery-and-silent-data-exfiltration/)
- [AIDEFEND SecureFlow SF-0093 metadata — ChatGPT Lockdown: HTML Preview Popup Escape Crossed the Outbound Boundary (cites the same Check Point Research article; catalog updated 2026-11-16)](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0093-chatgpt-lockdown-html-preview-popup-escape/metadata.json)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
