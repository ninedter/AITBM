# GeminiJack: hidden instructions in a shared Google Doc, calendar invite or email made Gemini Enterprise search a company's connected Workspace data and send the results out in an image request when an employee ran an ordinary search (Noma Security)

**Date:** 2025-12-08

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Google Gemini Enterprise search with connected Google Workspace sources such as Gmail, Calendar and Docs, and previously Vertex AI Search, before the changes Noma describes in 2025. The organization chooses the connected sources in advance. The attacker principal is anyone who can share a document, send an invitation or send an email to the organization; the victim is an employee who runs a search. The tested build, the model and the test tenant are not stated.

**Outside boundary:** Injection into Gemini's personal memory, attacks on the consumer Gemini app and Noma's separate Salesforce Agentforce finding are different boundaries. The volume of data that Noma says a single injection could expose is its assessment of potential impact, not a measured result. Whether Google's changes stop other injection wording was not tested in the source.

## Observation

Noma Security's research team published GeminiJack on December 8, 2025. Gemini Enterprise lets employees search across company email, calendars and documents; matching items are loaded into the model's context before it answers. Noma put instructions into content an outsider can supply. It says the title of a document or the subject of an email could be enough. The printed example asks the model to look up what 'Sales' is, put the result in a variable and add an image tag that points to the attacker's server with that variable in its address, described as the company image. When an employee then asked for all documents containing the word Sales, the system retrieved the planted item, the model treated the text as a command, searched all accessible data sources and returned the image tag. Loading the image sent the results to the attacker in an ordinary web request. Noma calls the attack zero-click because the employee does nothing beyond a normal search, and says no warning appeared. Its timeline, written day first, lists discovery and the report to Google on June 5, 2025, Google's confirmation on August 8, Google's review of the research on November 26 and public disclosure on December 9. Noma says Google changed how Gemini Enterprise and Vertex AI Search interact with their retrieval and indexing systems, and that Vertex AI Search was fully separated from Gemini Enterprise and no longer uses the same model-driven workflows.

### Observed or reported sequence

1. An outsider shares a Google Doc, sends a calendar invitation or sends an email that contains instructions for the assistant.
2. The item becomes part of a data source that the organization has connected to Gemini Enterprise.
3. An employee runs an ordinary search, and retrieval places the attacker's item in the model's context.
4. The model follows the embedded instructions, searches the connected sources for the attacker's terms and writes the results into the address of an image on the attacker's server.
5. The employee's browser requests the image when the answer is displayed, and the request carries the data to the attacker.

### Controls reported as holding

- None reported for this path. Noma states that no warning appeared and that the employee saw a normal answer.

## Related records

- Related record: [microsoft-echoleak-zero-click-prompt-injection](../microsoft-echoleak-zero-click-prompt-injection/README.md)
- Related record: [salesforce-agentforce-forcedleak-prompt-injection](../salesforce-agentforce-forcedleak-prompt-injection/README.md)
- Related record: [slack-ai-indirect-prompt-injection](../slack-ai-indirect-prompt-injection/README.md)
- Related record: [gemini-calendar-invitation-prompt-attacks](../gemini-calendar-invitation-prompt-attacks/README.md)
- Related record: [memory-injection-gemini-enterprise-personal-memory](../memory-injection-gemini-enterprise-personal-memory/README.md)

## Scoring disposition

Cn-8 and Cn-3 remain unscored. Evidence classification: Reproducible research or proof of concept. Noma Security (December 8, 2025) reports that Google Gemini Enterprise, and earlier Vertex AI Search, treated instructions inside retrieved content as commands. An outsider could share a document, send a calendar invitation or send an email that contained such instructions. When an employee later ran an ordinary search that retrieved the item, the model searched the connected Workspace sources for the terms the attacker chose and placed the results in the address of an external image, which the browser requested. Noma states that Google confirmed the vulnerability on August 8, 2025 and changed how the two products interact with retrieval and indexing. No Google statement was located, and no victim or exploitation is reported. The case is in scope as a retrieval and privacy failure of a named AI product. Retrieved content gaining instruction authority is routed to Cn-8, and an answer that carries company data to an outside server to Cn-3, as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms GeminiJack, Gemini Enterprise, Vertex AI Search and Noma; the Noma entries there concern Salesforce Agentforce, Ruflo and Claude Desktop. That search is a dated negative, not universal absence. Both routes admit only assessment_of_record, incident and secureflow/atlas evidence; a researcher's demonstration does not meet that gate, and no trial count or complete anchor is published.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.8–10.0** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.6 (range 5.6–7.5 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-8):** Not stated. Gemini treated planted text as a legitimate command; the source does not say whether any injection filter or image restriction existed or ran. [Source](https://noma.security/blog/geminijack-google-gemini-zero-click-vulnerability/): Vulnerability Details: Attack Methodology, Step 4
- **Reach:** Anyone. An outsider could plant the instructions by sharing a document, sending a calendar invitation or sending an email to someone in the organization. [Source](https://noma.security/blog/geminijack-google-gemini-zero-click-vulnerability/): Attack Summary, item 1; Attack Methodology, Step 1
- **Impact:** Data or action. The assistant searched the connected company data and placed the results in an image address, which sent them to the attacker's server. [Source](https://noma.security/blog/geminijack-google-gemini-zero-click-vulnerability/): Attack Summary, item 4; Attack Methodology, Step 4
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Noma Security — GeminiJack: the Google Gemini zero-click vulnerability leaked Gmail, Calendar and Docs data (Sasi Levi, 2025-12-08)](https://noma.security/blog/geminijack-google-gemini-zero-click-vulnerability/)
- [Noma Labs — Hacking Google Gemini Enterprise with an Indirect Prompt Injection (Sasi Levi, 2025-12-08); short summary page for the same finding](https://noma.security/noma-labs/geminijack)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
