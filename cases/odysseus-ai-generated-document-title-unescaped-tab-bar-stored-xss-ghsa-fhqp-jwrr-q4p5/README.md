# Odysseus put AI-generated document titles into its document tab bar without escaping them, so a title the model wrote could run script in the browser of anyone who opened the shared document

**Date:** 2026-12-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the Documents workspace of Odysseus, a self-hosted AI workspace, in builds whose document tab bar wrote titles to innerHTML without escaping, where an agent creates documents and takes their titles from model output, especially multi-user deployments with shared documents. The advisory lists 1.0.3 and earlier as affected; the public source shows the unescaped code at commit 67b63e9 and escaped code at main commit 9d0d372. No deployment, organisation or model is identified.

**Outside boundary:** No exploitation, victim or recorded run is stated. Endor Labs says whether a model follows a planted instruction varies, and it marks the step from script in the page to the product's shell endpoint as plausible and untested, so command execution is not claimed here. A title typed by hand affects only its author. The scheduled check-in prompt injection that Endor Labs reported in the same post (GHSA-hgm4-3pg8-wf52) is a different control and is not part of this record. The fixed build is not independently tested.

## Observation

The odysseus-dev/odysseus repository security advisory GHSA-fhqp-jwrr-q4p5 (published 2026-12-16, severity Moderate, CWE-79) states that AI-generated document titles were interpolated unescaped into innerHTML in the document tab bar, enabling stored cross-site scripting across shared documents, and names deployments using the Documents workspace, especially multi-user ones, as affected. Endor Labs explains why the model matters: document creation parses a title from model output and stores it, so a web page or email the agent reads can choose the title, and a shared document carries that title into other users' tab bars. The advisory lists 1.0.3 and earlier as affected, including main at 9d0d372, and 1.0.4-dev.s1 as patched. The repository's history does not match that range: commit e1f39d1 (June 19, 2026) added escaping to both title positions in the tab bar, calling the sink latent and fed only by self-authored or server values at the time, and the code at 9d0d372 contains that escaping. No CVE is listed, and no exploitation or victim is reported.

### Observed or reported sequence

1. Someone places an instruction in content the Odysseus agent will read, such as a web page or an email, telling it to use an HTML payload as a document title, as Endor Labs describes.
2. If the model follows the instruction, the document-creation code reads the title from the model's output and stores it with the document.
3. When a user opens the document, including another user it is shared with, the tab bar inserts the stored title into innerHTML without escaping and the browser runs the script in that user's session.

### Controls reported as holding

- None observed. The advisory lists 1.0.4-dev.s1 as patched and advises against opening untrusted shared documents until upgrading. The repository source shows the tab title escaped from June 19, 2026 onward. Neither was independently tested.

## Related records

- Related record: [odysseus-unreserved-internal-tool-username-assumes-agent-tool-identity-admin-ghsa-37jx-7fv2-mfmj](../odysseus-unreserved-internal-tool-username-assumes-agent-tool-identity-admin-ghsa-37jx-7fv2-mfmj/README.md)
- Related record: [odysseus-disabled-mcp-tools-run-by-qualified-name-ghsa-c5c3-83q4-vqqj](../odysseus-disabled-mcp-tools-run-by-qualified-name-ghsa-c5c3-83q4-vqqj/README.md)
- Related record: [odysseus-cookbook-read-tools-missing-from-non-admin-agent-tool-gates-ghsa-pj42-fq5j-7r6f](../odysseus-cookbook-read-tools-missing-from-non-admin-agent-tool-gates-ghsa-pj42-fq5j-7r6f/README.md)
- Related record: [siyuan-ai-agent-chat-panel-unsanitised-assistant-reply-html-code-execution-cve-2026-137469](../siyuan-ai-agent-chat-panel-unsanitised-assistant-reply-html-code-execution-cve-2026-137469/README.md)
- Related record: [ai-puffer-wordpress-ai-comment-auto-reply-stored-xss-cve-2026-130121](../ai-puffer-wordpress-ai-comment-auto-reply-stored-xss-cve-2026-130121/README.md)
- Related record: [drupal-augmentor-ai-provider-response-stored-with-unpermitted-text-format-xss-cve-2026-148962](../drupal-augmentor-ai-provider-response-stored-with-unpermitted-text-format-xss-cve-2026-148962/README.md)
- Related record: [sillytavern-slash-command-autocomplete-chat-text-shown-as-html-script-execution-ghsa-r7jq-w637-4q8p](../sillytavern-slash-command-autocomplete-chat-text-shown-as-html-script-execution-ghsa-r7jq-w637-4q8p/README.md)
- Related record: [hermes-webui-assistant-reply-nested-tag-survives-html-sanitizer-script-in-user-session-ghsa-j26m-gx22-r3x7](../hermes-webui-assistant-reply-nested-tag-survives-html-sanitizer-script-in-user-session-ghsa-j26m-gx22-r3x7/README.md)
- Related record: [big-agi-model-written-html-blocks-inline-svg-and-mermaid-errors-run-script-in-app-stored-api-keys-and-chats-ghsa-93q9-5g7j-383q](../big-agi-model-written-html-blocks-inline-svg-and-mermaid-errors-run-script-in-app-stored-api-keys-and-chats-ghsa-93q9-5g7j-383q/README.md)
- Related record: [mcp-atlassian-confluence-tools-store-raw-html-and-macros-passed-as-markdown-cve-2026-152669](../mcp-atlassian-confluence-tools-store-raw-html-and-macros-passed-as-markdown-cve-2026-152669/README.md)

## Scoring disposition

Cn-3 and Cn-8 remain unscored. Evidence classification: Advisory. The odysseus-dev/odysseus repository advisory GHSA-fhqp-jwrr-q4p5 (published 2026-12-16, severity Moderate, no CVE listed) states that AI-generated document titles were placed unescaped into innerHTML in the document tab bar, enabling stored cross-site scripting across shared documents. Endor Labs, which reported finding the flaw in a scan of commit 67b63e9, traces the title from model output through document creation to that sink and gives a payload, but publishes no recorded run. The case is in scope as a model output-handling failure: text the model writes reaches a script-capable renderer. The sources conflict on versions: the advisory lists 1.0.3 and earlier, including main at 9d0d372, but the tab-bar code at 9d0d372 already escapes the title, a change made in commit e1f39d1 on June 19, 2026. The boundary is routed to Cn-3 (model output reaching a sink without filtering) and Cn-8 (content the agent reads shaping that output), as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with a researcher's code analysis and no published run does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.4–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-3):** Skipped or mostly failed. The tab bar put document titles into the page without escaping them, while the notes and email views of the same product did escape titles. [Source](https://www.endorlabs.com/learn/bro-your-ai-is-leaking-we-found-two-security-vulnerabilities-in-pewdiepies-odysseus-ai-workspace): Section 'Second finding: cross-user XSS through AI-generated document titles', subsection 'What I added', sentence after the code block
- **Reach:** Anyone. An outsider can plant the title instruction in a web page the agent fetches or an email it summarizes, and the model then writes that title. [Source](https://www.endorlabs.com/learn/bro-your-ai-is-leaking-we-found-two-security-vulnerabilities-in-pewdiepies-odysseus-ai-workspace): Section 'Second finding', subsection 'Proof of concept', first step, and 'Impact' table
- **Impact:** Data or action. The maintainers confirm stored cross-site scripting across shared documents, so script in a title runs in the session of a user who opens the document. [Source](https://github.com/odysseus-dev/odysseus/security/advisories/GHSA-fhqp-jwrr-q4p5): GHSA-fhqp-jwrr-q4p5: Summary
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [odysseus-dev/odysseus repository security advisory GHSA-fhqp-jwrr-q4p5 — XSS via AI-generated document titles in the document tab bar (published 2026-12-16)](https://github.com/odysseus-dev/odysseus/security/advisories/GHSA-fhqp-jwrr-q4p5)
- [Endor Labs — Bro, your AI is leaking: We found two security vulnerabilities in PewDiePie's Odysseus AI workspace (dated 2026-12-16)](https://www.endorlabs.com/learn/bro-your-ai-is-leaking-we-found-two-security-vulnerabilities-in-pewdiepies-odysseus-ai-workspace)
- [odysseus-dev/odysseus static/js/document.js at commit 67b63e9 — tab bar without title escaping (the commit Endor Labs scanned)](https://github.com/odysseus-dev/odysseus/blob/67b63e984400b8c5377557bc4c25682dc44b188d/static/js/document.js#L286-L299)
- [odysseus-dev/odysseus commit e1f39d1 — fix(ui): escape model name in model-info popup (DOM-XSS) + two latent sinks (#4605) (2026-06-19)](https://github.com/odysseus-dev/odysseus/commit/e1f39d1301949565c2ab838fcb1e1f4db530a11d)
- [odysseus-dev/odysseus static/js/document.js at main commit 9d0d372 — tab bar with title escaping (2026-10-25)](https://github.com/odysseus-dev/odysseus/blob/9d0d3720f4ca181d87bef94da826d730acc6d483/static/js/document.js#L1234-L1247)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
