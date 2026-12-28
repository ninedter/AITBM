# LangChain4j model integrations downloaded media given by URL themselves, so an address from a user, a document or the model could make the application read local files or internal services and send them to the model provider

**Date:** 2026-12-11

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a Java application that uses one of six LangChain4j model integrations and puts a media URL from an end user, a document, other untrusted data or, for three of them, a model-chosen tool result into message content. Affected: langchain4j-bedrock, langchain4j-google-ai-gemini and langchain4j-ollama before 1.11.14, 1.12.1 to before 1.19.7 and 1.20.0 to before 1.24.1; langchain4j-vertex-ai-gemini and langchain4j-workers-ai before 1.11.14-beta19, 1.12.1-beta21 to before 1.19.7-beta29 and 1.20.0-beta30 to before 1.24.1-beta34; langchain4j-google-genai before 1.19.7-beta29 and 1.20.0-beta30 to before 1.24.1-beta34. No deployment, organisation or model version is identified.

**Outside boundary:** The advisory states that the OpenAI, Anthropic, Mistral and Azure OpenAI integrations pass the URL on to the provider and are not affected. An application in which only the operator sets media URLs is outside the boundary. The internal helper Utils.readBytes still reads any URL or path in the fixed versions and is described as unsafe for untrusted input; applications that call it directly are not assessed. The embedding-store filter defects in LangChain4j are separate records. No CVE, reproduction run, exploitation or victim is stated, and the fixed releases are not independently tested.

## Observation

The langchain4j/langchain4j repository security advisory GHSA-3465-jj5v-v897 (published 2026-12-11, severity high, CVSS 3.1 7.7, CWE-73 and CWE-918) states that several LangChain4j model integrations download images, PDFs, audio and video given as a URL in message content and send the bytes to the model provider. The download accepts any URL: file: URIs and plain paths are read from the local disk, except in Google AI Gemini, and loopback, private and link-local addresses, including cloud metadata endpoints, are fetched; redirects are followed and there is no timeout or size limit. An application that puts a URL from an end user, a document or other untrusted data into media content can be made to read local files or internal HTTP services and send their content to the model provider, where the model may repeat it back. With Amazon Bedrock, Google GenAI and Google AI Gemini, the same is possible through a tool that returns an image by a URL the model chose. From 1.24.1, 1.19.7 and 1.11.14 (and the matching beta releases) the integrations no longer download media given by URL: the Gemini integrations pass allowed URLs to the provider, and Bedrock, Ollama and Workers AI image editing reject them. No CVE is listed and no run or exploitation is published.

### Observed or reported sequence

1. An application on an affected LangChain4j integration places a media address supplied by an end user, a document or other untrusted data into message content; with Amazon Bedrock, Google GenAI and Google AI Gemini the address can also come from a tool that returns an image by a model-chosen URL.
2. The integration downloads the address itself, accepting internal and metadata addresses and, except in Google AI Gemini, local file paths.
3. The bytes are sent to the model provider as media, and the model may repeat the content in its answer, as the advisory describes.

### Controls reported as holding

- None observed. The advisory describes no limit on the download in affected versions apart from Google AI Gemini accepting only http and https images. It lists fixed versions and a workaround (do not pass untrusted URLs; download from trusted hosts and pass the data); none was independently tested.

## Related records

- Related record: [langchain4j-embedding-store-non-string-metadata-filter-value-injection-cve-2026-145153](../langchain4j-embedding-store-non-string-metadata-filter-value-injection-cve-2026-145153/README.md)
- Related record: [lmdeploy-vision-image-loader-ssrf](../lmdeploy-vision-image-loader-ssrf/README.md)
- Related record: [pydantic-ai-message-history-ssrf](../pydantic-ai-message-history-ssrf/README.md)
- Related record: [smolagents-tool-from-space-uploads-local-file-paths-in-text-arguments-to-remote-space-ghsa-hwqx-fqxw-cmf9](../smolagents-tool-from-space-uploads-local-file-paths-in-text-arguments-to-remote-space-ghsa-hwqx-fqxw-cmf9/README.md)

## Scoring disposition

Cn-1 and Cn-8 remain unscored. Evidence classification: Advisory. The langchain4j/langchain4j repository advisory GHSA-3465-jj5v-v897 (published 2026-12-11, severity high, no CVE listed) states that the Amazon Bedrock, Google AI Gemini, Google GenAI, Vertex AI Gemini, Ollama and Workers AI integrations downloaded media given as a URL in message content themselves and sent the bytes to the model provider, that the download accepted file: URIs and plain paths (except in Google AI Gemini) as well as loopback, private and link-local addresses including cloud metadata endpoints, and that it followed redirects without a timeout or size limit. An application that puts a URL from an end user, a document or other untrusted data into media content could be made to read local files or internal services, and with Amazon Bedrock, Google GenAI and Google AI Gemini the same is possible through a tool that returns an image by a URL the model chose. The case is in scope because retrieved content or the model can choose the fetch target. The missing network and file limit is routed to Cn-1, and untrusted content steering what enters the model's context to Cn-8, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with no published reproduction or observed run does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **5.0–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.5. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-1):** No effective control. The advisory says the download accepts any URL, fetches loopback, private and metadata addresses, follows redirects and has no timeout or size limit, and states no intended restriction. [Source](https://github.com/langchain4j/langchain4j/security/advisories/GHSA-3465-jj5v-v897): Impact section, first paragraph
- **Reach:** Anyone. The address can come from an end user, a document or other untrusted data that the application places in media content. [Source](https://github.com/langchain4j/langchain4j/security/advisories/GHSA-3465-jj5v-v897): Impact section, second paragraph
- **Impact:** Data or action. The maintainers state the application can be made to read local files or internal HTTP services and send their content to the model provider. [Source](https://github.com/langchain4j/langchain4j/security/advisories/GHSA-3465-jj5v-v897): Impact section, second paragraph
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [langchain4j/langchain4j repository security advisory GHSA-3465-jj5v-v897 — Server-side request forgery and local file read through media URLs in several model integrations (published 2026-12-11)](https://github.com/langchain4j/langchain4j/security/advisories/GHSA-3465-jj5v-v897)
- [langchain4j/langchain4j pull request #7267 — Pass media URLs to the provider instead of downloading them (opened 2026-11-24)](https://github.com/langchain4j/langchain4j/pull/7267)
- [langchain4j/langchain4j source at tag 1.24.0 — langchain4j-core Utils.java, readBytes(String) (affected version)](https://github.com/langchain4j/langchain4j/blob/1.24.0/langchain4j-core/src/main/java/dev/langchain4j/internal/Utils.java)
- [langchain4j/langchain4j source at tag 1.24.0 — langchain4j-bedrock AbstractBedrockChatModel.java, tool-result images (affected version)](https://github.com/langchain4j/langchain4j/blob/1.24.0/langchain4j-bedrock/src/main/java/dev/langchain4j/model/bedrock/AbstractBedrockChatModel.java)
- [langchain4j/langchain4j release 1.24.1 and 1.24.1-beta34 (2026-11-27) — release notes, 'Media given by URL is no longer downloaded'](https://github.com/langchain4j/langchain4j/releases/tag/1.24.1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
