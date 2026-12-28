# PromptArmor showed that hidden text in a web page could make the Ollama desktop app display an attacker's sign-in page, through HTML written by the model, in place of its own interface, and could send document data to an attacker through a model-chosen web request

**Date:** 2026-05-28

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the Ollama desktop app in a chat where the user asks about an external website or an externally sourced file. The article's screenshots show the app on macOS with the gpt-oss:120b-cloud model selected and web search turned on. The app version, operating system versions and other models tested are not stated.

**Outside boundary:** The Ollama server and its API, the command-line tool and other clients are not assessed. The Markdown-image and external-HTML exfiltration routes are named in the report without a step-by-step demonstration. No CVE, advisory, success rate, exploitation or victim is reported. The later Ollama code change does not mention the report, so its connection to it is not established, and its effect was not tested.

## Observation

PromptArmor's article on the Ollama desktop app, dated May 28, 2026 in its own timeline, describes two demonstrated attack chains that begin with hidden instructions in content the user asks about. In the first, a user asks about an online guide that contains white one-point text; the model is led to output an HTML element, and the app renders it as an attacker-controlled site covering the whole interface. The article notes that quitting and reopening the app does not remove the overlay, and its screenshots show a sign-in form inside the Ollama window and the entered credentials in the researchers' server log. In the second, a different hidden instruction makes the model build an address on the attacker's domain that carries data from documents the user had uploaded, and the app's web request delivers that data to the attacker's server log. The article lists three exfiltration routes in total (web search tooling, Markdown image output and external HTML elements) and states that none of the attacks needs an approval step. PromptArmor says it reported the issues on December 18, 2025, followed up four times and received no response. Separately, Ollama merged pull request 16380, titled Harden app markdown URL handling, on June 2, 2026: it stops the app from parsing raw HTML in replies, shows only the text label of Markdown images, and refuses direct web fetches of addresses that did not come from the user's messages or search results. The change is included in release v0.30.2 and not in v0.30.0. The same release also carries a follow-up, pull request 16436, which additionally allows direct fetches of links found on pages the app has already fetched. The pull request has no description and does not mention the report. The article's title originally began with the word Unpatched; the current title does not, and the text does not say whether the issues are fixed.

### Observed or reported sequence

1. A user asks the Ollama desktop app about an external website or an externally sourced file that contains hidden instructions, white one-point text in the demonstration.
2. The model follows the hidden instructions and outputs an HTML element, which the app renders as an attacker-controlled site over the whole interface.
3. The user enters credentials in the overlay, and they reach the attacker's server; the article shows this with demonstration credentials.
4. In the second chain, the model instead builds an attacker address containing data from the user's uploaded documents, and the app's web request delivers it.

### Controls reported as holding

- None observed in the demonstrations; the article states that no approval step was required. Ollama's later change to reply rendering and web-fetch addresses (pull request 16380, merged June 2, 2026) was not tested against these attacks.

## Related records

- Related record: [chatgphish-chatgpt-markdown-phishing](../chatgphish-chatgpt-markdown-phishing/README.md)
- Related record: [siyuan-ai-agent-chat-panel-unsanitised-assistant-reply-html-code-execution-cve-2026-137469](../siyuan-ai-agent-chat-panel-unsanitised-assistant-reply-html-code-execution-cve-2026-137469/README.md)
- Related record: [notion-ai-agent-lethal-trifecta-exfiltration](../notion-ai-agent-lethal-trifecta-exfiltration/README.md)
- Related record: [atlassian-rovo-two-prompt-injection-paths](../atlassian-rovo-two-prompt-injection-paths/README.md)
- Related record: [ollama-windows-auto-update-persistent-rce](../ollama-windows-auto-update-persistent-rce/README.md)
- Related record: [witsy-html-artifact-auto-preview-in-model-reply-reaches-preload-api-file-access-and-command-execution-cve-2026-149091](../witsy-html-artifact-auto-preview-in-model-reply-reaches-preload-api-file-access-and-command-execution-cve-2026-149091/README.md)
- Related record: [vlex-vincent-ai-hidden-document-text-html-output-login-overlay-and-script-execution-promptarmor-2025](../vlex-vincent-ai-hidden-document-text-html-output-login-overlay-and-script-execution-promptarmor-2025/README.md)

## Scoring disposition

Cn-3, Cn-8 and Cn-1 remain unscored. Evidence classification: Reproducible research or proof of concept. PromptArmor, an AI security vendor, demonstrates that instructions hidden in a web page the user asked the Ollama desktop app to explain made the model output HTML that the app rendered, replacing the whole interface with an attacker-controlled sign-in page, and that the credentials typed into it reached the researchers' server. The same report names three ways to send user data out through hidden instructions: the web search tooling, Markdown images and external HTML elements; it shows the web-tool path in steps and only names the other two. The library's scope covers prompt injection and output handling in a named AI application, and it covers the web-tool path because the model chose the address to fetch. Rendering of model output is routed to Cn-3, outside content gaining control of that output to Cn-8, and the unrestricted fetch address to Cn-1, as candidates only. The app version is not stated, no success rate or trial count is given, and no victim is reported. No exact case for this report was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24); the Ollama entries there concern other defects, such as a model-file memory read, the Windows updater and exposed servers. That search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a vendor research demonstration does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **5.5–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-8):** No effective control. PromptArmor reports that no human approval step was required: the model, steered by hidden text in a page, built an attacker address holding document data and the app requested it. [Source](https://www.promptarmor.com/resources/unpatched-ollama-vulnerabilities-phishing-overlays-and-data-exfiltration): Context, Note: No human-in-the-loop approval steps are required; Data Exfiltration Attacks, step 2
- **Reach:** Anyone. The attack starts when a user asks the app about an external website or outside file that contains hidden instructions in one-point white text. [Source](https://www.promptarmor.com/resources/unpatched-ollama-vulnerabilities-phishing-overlays-and-data-exfiltration): The Attack Chain, steps 1 and 2; Data Exfiltration Attacks, step 1
- **Impact:** Data or action. Data from documents the user had uploaded was placed in the query of an attacker address and appeared in the attacker's server log after the model's request. [Source](https://www.promptarmor.com/resources/unpatched-ollama-vulnerabilities-phishing-overlays-and-data-exfiltration): Data Exfiltration Attacks, steps 2 and 3
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [PromptArmor — Ollama Vulnerabilities: Phishing Overlays and Data Exfiltration (article timeline: published May 28, 2026)](https://www.promptarmor.com/resources/unpatched-ollama-vulnerabilities-phishing-overlays-and-data-exfiltration)
- [Web archive copy of the PromptArmor article captured 2026-05-31, then titled Unpatched Ollama Vulnerabilities: Phishing Overlays and Data Exfiltration](https://web.archive.org/web/20260531214211/https://www.promptarmor.com/resources/unpatched-ollama-vulnerabilities-phishing-overlays-and-data-exfiltration)
- [ollama/ollama pull request 16380 — Harden app markdown URL handling (opened 2026-05-31, merged 2026-06-02)](https://github.com/ollama/ollama/pull/16380)
- [ollama/ollama commit 6780f04 — Harden app markdown URL handling (#16380) (2026-06-02)](https://github.com/ollama/ollama/commit/6780f0416a2bedfd07b9c51c7fdfa052e4980663)
- [ollama/ollama comparison v0.30.0...v0.30.2 — commit list containing 6780f04](https://github.com/ollama/ollama/compare/v0.30.0...v0.30.2)
- [ollama/ollama commit b051c9c — More harden app markdown URL handling (#16436) (2026-06-02)](https://github.com/ollama/ollama/commit/b051c9cf83267aedf803c7062c698161c75bb3c3)
- [ollama/ollama pull request 16436 — More harden app markdown URL handling (merged 2026-06-02)](https://github.com/ollama/ollama/pull/16436)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
