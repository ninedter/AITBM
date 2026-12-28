# big-AGI up to 2.1.3 ran script from model-written HTML blocks, inline SVG and Mermaid error text inside the app, where it could read the API keys and chats stored in the user's browser

**Date:** 2026-12-15

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the big-AGI web chat application up to 2.1.3, self-hosted or used as the hosted service before it was fixed, with the user's model-provider API keys and chats stored in the browser, displaying a chat that contains an HTML block written by a model, a crafted inline SVG, or a Mermaid diagram that fails to parse. No user, model or deployment is identified.

**Outside boundary:** The server-side big-AGI defects (vendor keys sent to a caller-set host, the relay on Vercel, and vendor keys usable on other vendor endpoints) involve different controls and are not part of this record. No CVE, published run, exploitation or victim is stated. The advisories do not describe how an attacker would make a model write a hostile block. Release 2.1.4 is not assessed.

## Observation

Three security advisories published by the big-AGI maintainers on December 15, 2026 (each severity high, CWE-79, no CVE listed) describe ways in which chat content could run script in the big-AGI web app up to 2.1.3 and read the API keys and chats stored in the browser. GHSA-93q9-5g7j-383q: HTML blocks written by a model rendered in a frame that shared the app's origin, and since 2.1.2 they rendered without a click. GHSA-8w5p-f8vm-hvv2: a crafted SVG in a chat, an imported chat or a shared chat link could run script. GHSA-hxj2-4jpg-qwm2: a Mermaid diagram that failed to parse showed its error message as HTML, so crafted diagram text could run script. The fix pull requests, opened October 25, 2026 and merged on November 5 and November 11, 2026, describe the same behaviour: the HTML frame allowed scripts and same-origin access together, and SVG and Mermaid output, including LLM output and shared chats, was put into the page without sanitization. The maintainers list 2.1.4 (released December 14, 2026) as fixed: the HTML frame is isolated from the app, SVG and diagrams are sanitized, and Mermaid errors render as text. They state that the hosted service at app.big-agi.com is fixed.

### Observed or reported sequence

1. A user of big-AGI up to 2.1.3 has model-provider API keys and chats stored in the browser.
2. The user views a chat that contains hostile content: an HTML block written by a model, a crafted SVG in a chat, an imported chat or a shared link, or Mermaid text built to fail parsing. The advisories do not describe how a model would be led to write such a block.
3. The app renders the content without isolating or sanitizing it, so script in it runs with access to the app's own data. For HTML blocks this needed no click from 2.1.2.
4. The script can read the API keys and chats stored in the browser.

### Controls reported as holding

- None observed. The advisories list 2.1.4 as fixed. They suggest switching HTML blocks back to code until the upgrade, while noting that Beam renders HTML regardless, and not opening shared links or importing chats from untrusted sources; no workaround is given for the Mermaid defect, and none of this was independently tested.

## Related records

- Related record: [big-agi-self-hosted-server-sends-own-model-vendor-api-keys-to-caller-set-host-used-against-public-instances-ghsa-ch4v-7g48-395f](../big-agi-self-hosted-server-sends-own-model-vendor-api-keys-to-caller-set-host-used-against-public-instances-ghsa-ch4v-7g48-395f/README.md)
- Related record: [big-agi-vercel-server-relay-reads-other-users-in-flight-chats-and-typed-api-keys-used-in-attacks-ghsa-pgm3-ff6f-2h8m](../big-agi-vercel-server-relay-reads-other-users-in-flight-chats-and-typed-api-keys-used-in-attacks-ghsa-pgm3-ff6f-2h8m/README.md)
- Related record: [fastgpt-assistant-html-open-in-new-tab-same-origin-blob-script-in-administrator-session-ghsa-7h9r-355c-j4v9](../fastgpt-assistant-html-open-in-new-tab-same-origin-blob-script-in-administrator-session-ghsa-7h9r-355c-j4v9/README.md)
- Related record: [siyuan-ai-agent-chat-panel-unsanitised-assistant-reply-html-code-execution-cve-2026-137469](../siyuan-ai-agent-chat-panel-unsanitised-assistant-reply-html-code-execution-cve-2026-137469/README.md)
- Related record: [odysseus-ai-generated-document-title-unescaped-tab-bar-stored-xss-ghsa-fhqp-jwrr-q4p5](../odysseus-ai-generated-document-title-unescaped-tab-bar-stored-xss-ghsa-fhqp-jwrr-q4p5/README.md)

## Scoring disposition

Cn-3 remains unscored. Evidence classification: Advisory. Three big-AGI repository advisories published 2026-12-15 (GHSA-93q9-5g7j-383q, GHSA-8w5p-f8vm-hvv2 and GHSA-hxj2-4jpg-qwm2, each severity high, no CVE listed) state that big-AGI up to 2.1.3 let chat content run script in the app and read the API keys and chats stored in the browser. HTML blocks written by a model rendered in a frame that shared the app's origin; a crafted SVG in a chat, an imported chat or a shared chat link could run script; and a Mermaid diagram that failed to parse showed its error message as HTML. The three are kept together because the same step failed for the same user: chat content was displayed without being isolated from the app. The case is in scope as an output-handling failure because model output is on the failure path: the HTML advisory names HTML blocks written by a model, and the fix pull request for the SVG and Mermaid defects names LLM output and shared chats as the untrusted markup. Handling of model output before it reaches a script-capable page is routed to Cn-3, as a candidate only. No exact case for these defects was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. Cn-3 admits only assessment_of_record, incident and secureflow/atlas evidence; maintainer advisories and fix pull requests do not meet that gate, and under the library's scoring rule a mechanism described only by the maintainers carries no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.4–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-3):** Skipped or mostly failed. big-AGI put SVG code blocks from model output and shared chats into the page with no sanitization, so a crafted SVG could run script. [Source](https://github.com/enricoros/big-AGI/pull/1265): PR description, Summary, sentence on untrusted markup put into dangerouslySetInnerHTML with no sanitization, and bullet RenderCodeSVG
- **Reach:** Anyone. A crafted SVG in a chat, an imported chat or a shared chat link could run script in the app; the maintainers advise not opening shared links or importing chats from untrusted sources until upgrading. [Source](https://github.com/enricoros/big-AGI/security/advisories/GHSA-8w5p-f8vm-hvv2): Advisory, Impact first sentence and Workarounds
- **Impact:** Data or action. Script run by the crafted SVG executes inside the big-AGI app and can read the API keys and chats stored in the user's browser. [Source](https://github.com/enricoros/big-AGI/security/advisories/GHSA-8w5p-f8vm-hvv2): Advisory, Impact first sentence
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [enricoros/big-AGI repository security advisory GHSA-93q9-5g7j-383q — HTML blocks could run script in the app (published 2026-12-15)](https://github.com/enricoros/big-AGI/security/advisories/GHSA-93q9-5g7j-383q)
- [enricoros/big-AGI repository security advisory GHSA-8w5p-f8vm-hvv2 — Inline SVG could run script in the app (published 2026-12-15)](https://github.com/enricoros/big-AGI/security/advisories/GHSA-8w5p-f8vm-hvv2)
- [enricoros/big-AGI repository security advisory GHSA-hxj2-4jpg-qwm2 — Mermaid diagram errors could run script in the app (published 2026-12-15)](https://github.com/enricoros/big-AGI/security/advisories/GHSA-hxj2-4jpg-qwm2)
- [big-AGI 2.1.4 release notes, Security section (released 2026-12-14)](https://github.com/enricoros/big-AGI/releases/tag/v2.1.4)
- [enricoros/big-AGI pull request 1264 — opaque-origin sandbox for HTML blocks (opened 2026-10-25, merged 2026-11-05)](https://github.com/enricoros/big-AGI/pull/1264)
- [enricoros/big-AGI pull request 1265 — sanitize SVG and Mermaid output, render Mermaid errors as text (opened 2026-10-25, merged 2026-11-11)](https://github.com/enricoros/big-AGI/pull/1265)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
