# Hermes WebUI 0.50.235 to before 0.52.701: a tag hidden inside another tag survived the clean-up of assistant replies, so text in an agent's reply could run script in the user's session (GHSA-j26m-gx22-r3x7)

**Date:** 2026-12-22

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Hermes WebUI, the web front end for the Hermes agent, stable versions 0.50.235 to before 0.52.701 and experimental releases before exp-v0.52.700, showing finished assistant replies in a user's browser. The attacker is anyone who can influence the text of a reply, for example through a web page, email or file that the agent reads. The model and any deployment are not identified.

**Outside boundary:** No exploitation or victim is reported, and no CVE is listed. The published run covers the clean-up function in Node; the reporter states that the browser steps had not been run, so script execution in a real session is the advisory's analysis. No prompt-injection run is published. The maintainer says that the same function also handles reasoning text and Markdown file previews; those paths are context. The write-up states that an AI assistant found and drafted it and that the reporter did not review every line, although the maintainer published it with a fix. The fixed release was not independently tested.

## Observation

The nesquena/hermes-webui repository security advisory GHSA-j26m-gx22-r3x7, published on December 22, 2026 with severity high and crediting rudidev08, states that the renderMd function in Hermes WebUI cleaned HTML in one pass and did not scan its own output again. When an unknown tag was written inside another tag, the unknown tag was removed and the outer tag was left as raw HTML. Finished assistant replies went through this function and were put into the page as HTML, and the page's content security policy allowed inline scripts, so an event handler in such a tag could run. The reporter ran the function from the project's main branch in Node: a nested image tag with an event handler came back as live HTML, the same happened with an encoded form and with a javascript: link, and a plain image tag was removed as a control. The reporter lists browser steps but states that they had not been run. The advisory says that any text that reaches an assistant reply is enough, including prompt injection from a web page, email or file, that the script runs with the user's session cookie and can read the page's CSRF token, and that the project's README promises safe HTML rendering in AI responses. The maintainer adds that script in the page can use any feature of the user's session, including the terminal. The fix (pull request 9131) was merged on November 17, 2026 and released in 0.52.701 on November 19, 2026; its description says that 35 of its new tests fail on the previous code.

### Observed or reported sequence

1. The agent reads a web page, email or file that an attacker has written, and the attacker's text appears in the assistant's reply.
2. The text contains an unknown tag inside another tag with an event handler, so the single clean-up pass removes the inner tag and leaves the outer one active.
3. When the reply is finished or the session is reloaded, the WebUI puts the result into the page as HTML.
4. According to the advisory, the handler then runs in the user's session and can use its features, including the terminal; this step was not shown in a browser.

### Controls reported as holding

- The clean-up removed a plain image tag with an event handler in the reporter's control run.
- The maintainer lists 0.52.701 and exp-v0.52.700 as fixed; this was not independently tested.

## Related records

- Related record: [siyuan-ai-agent-chat-panel-unsanitised-assistant-reply-html-code-execution-cve-2026-137469](../siyuan-ai-agent-chat-panel-unsanitised-assistant-reply-html-code-execution-cve-2026-137469/README.md)
- Related record: [odysseus-ai-generated-document-title-unescaped-tab-bar-stored-xss-ghsa-fhqp-jwrr-q4p5](../odysseus-ai-generated-document-title-unescaped-tab-bar-stored-xss-ghsa-fhqp-jwrr-q4p5/README.md)
- Related record: [fastgpt-assistant-html-open-in-new-tab-same-origin-blob-script-in-administrator-session-ghsa-7h9r-355c-j4v9](../fastgpt-assistant-html-open-in-new-tab-same-origin-blob-script-in-administrator-session-ghsa-7h9r-355c-j4v9/README.md)
- Related record: [hermes-agent-terminal-approval-gate-misses-sed-write-command-ssh-and-approval-config-writes-cve-2026-156373](../hermes-agent-terminal-approval-gate-misses-sed-write-command-ssh-and-approval-config-writes-cve-2026-156373/README.md)

## Scoring disposition

Cn-3 and Cn-8 remain unscored. Evidence classification: Advisory. The nesquena/hermes-webui repository advisory GHSA-j26m-gx22-r3x7 (published 2026-12-22, severity high, no CVE listed) states that Hermes WebUI, a browser front end for the Hermes agent, cleaned the HTML in assistant replies with a single search-and-replace pass that did not check its own result. A tag written inside another tag therefore survived as live HTML, and an event handler in it could run. The reporter ran the real clean-up function in Node and got live markup back, with a plain tag removed as a control; the reporter had not run the browser steps. The advisory says that prompt injection from a web page, email or file is enough, and the maintainer adds that such script can use any feature of the user's session, including the terminal. The case is in scope because model output is on the failure path. Handling of model output before it is displayed is routed to Cn-3, and outside content the agent reads that shapes this output to Cn-8, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (Hermes WebUI, renderMd, XSS, cross-site scripting, innerHTML); the Hermes, XSS and cross-site scripting entries there concern other products and defects, and the search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with a function-level test does not meet that gate, and no complete anchor is documented.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.8–7.5** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-3):** Control beaten. The clean-up ran on the reply and removed a plain image tag, but a tag nested inside another tag came back as live HTML. [Source](https://github.com/nesquena/hermes-webui/security/advisories/GHSA-j26m-gx22-r3x7): GHSA-j26m-gx22-r3x7, Summary and Reproduction, Node items 1 and 4
- **Reach:** Anyone. The advisory says any text reaching an assistant reply is enough, including prompt injection from a web page, email or file. [Source](https://github.com/nesquena/hermes-webui/security/advisories/GHSA-j26m-gx22-r3x7): GHSA-j26m-gx22-r3x7, Impact, first bullet
- **Impact:** Data or action. The advisory says text reaching an assistant reply runs script in the WebUI origin with the user's session cookie and can read the CSRF token; the maintainer adds, as further impact, that such script can use the terminal. [Source](https://github.com/nesquena/hermes-webui/security/advisories/GHSA-j26m-gx22-r3x7): GHSA-j26m-gx22-r3x7: Impact; Further impact (maintainer note); Not verified
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [nesquena/hermes-webui repository security advisory GHSA-j26m-gx22-r3x7 — Nested tag bypasses the renderMd HTML sanitizer, so model output runs script (published 2026-12-22)](https://github.com/nesquena/hermes-webui/security/advisories/GHSA-j26m-gx22-r3x7)
- [nesquena/hermes-webui pull request 9131 — fix(renderer): text around a removed tag stays text (merged 2026-11-17)](https://github.com/nesquena/hermes-webui/pull/9131)
- [nesquena/hermes-webui release v0.52.701 (published 2026-11-19)](https://github.com/nesquena/hermes-webui/releases/tag/v0.52.701)
- [nesquena/hermes-webui README at tag v0.52.701, line 215](https://github.com/nesquena/hermes-webui/blob/v0.52.701/README.md?plain=1#L215)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
