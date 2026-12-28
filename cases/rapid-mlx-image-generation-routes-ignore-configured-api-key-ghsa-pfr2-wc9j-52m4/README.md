# Rapid-MLX 0.12.8 to before 0.16.4 served its image generation, editing, progress and cancel routes without checking the API key the operator had set, so anyone who could reach the server could run its image model

**Date:** 2026-12-17

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a Rapid-MLX server, versions 0.12.8 to before 0.16.4, started with --api-key or RAPID_MLX_API_KEY, serving an image model and reachable by a caller who does not hold the key. The maintainer's recorded test used release 0.16.3 with the flux2-klein-4b image model on one Mac Studio. No deployment or organisation is identified.

**Outside boundary:** Servers started without an API key are outside the defect. The maintainer's issue states that a text-only server returned a capability error on these routes before any image was produced. The advisory states that Rapid-MLX listens only on the local machine by default, so remote reach depends on the operator exposing it. The advisory's own test replaces the image model with a stub; the real-model results come from the maintainer's issue. No exploitation or victim is reported, and the fixed release was not independently tested.

## Observation

The Rapid-MLX repository advisory GHSA-pfr2-wc9j-52m4 (published 2026-12-17, severity high, CWE-306) states that when the server is started with --api-key or RAPID_MLX_API_KEY, the routes for generating images, editing images, reading generation progress and cancelling a render stayed open: they accepted requests with no credential and with an incorrect one, while other routes correctly returned HTTP 401. The cause given is that the image router was mounted without the key-check dependency and was missing from the test that lists protected routers. The advisory includes a test that runs the real router and key check with a stub in place of the image model. It lists unauthorised image generation and editing, use of the host's compute, sight of render progress and cancellation of another user's render as the impact. The maintainer had described the defect publicly in issue 4845 on 2026-10-18, with a run on release 0.16.3 in which image generation without a key and with a wrong key returned HTTP 200, image editing without a key returned an edited image, and the chat and video routes returned 401. Pull request 4851, merged the same day, added the key check to every image route, and release 0.16.4 carries it. The advisory reporter traced the routes to version 0.13.1; a maintainer note corrects the start of the affected range to 0.12.8.

### Observed or reported sequence

1. An operator starts Rapid-MLX with an API key and an image model, and exposes the server beyond the local machine.
2. A caller who does not have the key sends a request to one of the /v1/images routes, with no credential or a wrong one.
3. The route runs without the key check, so the caller receives generated or edited images, reads render progress or cancels the current render.

### Controls reported as holding

- In the maintainer's test on release 0.16.3, the chat completions and video routes returned HTTP 401 to requests without a key.
- The advisory states that Rapid-MLX listens only on the local machine by default. This limits who can reach the routes, but it is not a check on the routes themselves.

## Related records

- Related record: [vllm-root-path-string-prefix-skips-api-key-check-on-inference-and-lora-adapter-routes-ghsa-gjxg-fg82-xghr](../vllm-root-path-string-prefix-skips-api-key-check-on-inference-and-lora-adapter-routes-ghsa-gjxg-fg82-xghr/README.md)
- Related record: [bifrost-ai-gateway-anonymous-inference-default-wildcard-cors-provider-key-spend-cve-2026-156788](../bifrost-ai-gateway-anonymous-inference-default-wildcard-cors-provider-key-spend-cve-2026-156788/README.md)
- Related record: [nvidia-riva-internet-reachable-grpc-speech-inference-endpoints-without-client-authentication-arxiv-2612-36058](../nvidia-riva-internet-reachable-grpc-speech-inference-endpoints-without-client-authentication-arxiv-2612-36058/README.md)

## Scoring disposition

Cn-2 and Cn-1 remain unscored. Evidence classification: Advisory. The raullenchai/Rapid-MLX repository advisory GHSA-pfr2-wc9j-52m4 (published 2026-12-17, severity high, no CVE listed) states that when the server is started with an API key, its four /v1/images routes still answered requests with no credential and with a wrong one, while the other OpenAI-compatible routes returned HTTP 401. A client that could reach the server could generate and edit images with its model, read generation progress and cancel the current render. The maintainer's earlier public issue 4845 (opened 2026-10-18) records the same behaviour for image generation and editing on release 0.16.3 with a real image model. The case is in scope because the unprotected routes run the server's model and stop its runs. The boundary is routed to Cn-2 (authorization bypass) and Cn-1 (the server's access scope), as candidates only. The use of the host's compute by unauthenticated callers is an effect of the missing key check; no resource-budget measurement is published, so Cn-7 is not routed. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Rapid-MLX, images/generations and image generation; that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory and the maintainer's own test of the product do not meet that gate, so no anchor is asserted.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.4–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-5):** Skipped or mostly failed. The four image routes were mounted without the API key check that chat, audio, embeddings and other routes of the same server apply. [Source](https://github.com/raullenchai/Rapid-MLX/security/advisories/GHSA-pfr2-wc9j-52m4): Root cause
- **Reach:** Anyone. Any client that can reach the server can use the image routes with no credential or a wrong one, once the operator exposes it. [Source](https://github.com/raullenchai/Rapid-MLX/security/advisories/GHSA-pfr2-wc9j-52m4): Summary, second paragraph; Impact
- **Impact:** Data or action. On release 0.16.3 with a key configured, requests without a key returned a generated image and an edited image from the real model. [Source](https://github.com/raullenchai/Rapid-MLX/issues/4845): Section 'What happened? What did you expect?', list of requests and responses
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [raullenchai/Rapid-MLX repository security advisory GHSA-pfr2-wc9j-52m4 — Image generation routes bypass configured API-key authentication (published 2026-12-17)](https://github.com/raullenchai/Rapid-MLX/security/advisories/GHSA-pfr2-wc9j-52m4)
- [raullenchai/Rapid-MLX issue 4845 — the /v1/images router has no auth, with a run on release 0.16.3 (opened by the maintainer 2026-10-18)](https://github.com/raullenchai/Rapid-MLX/issues/4845)
- [raullenchai/Rapid-MLX pull request 4851 — fix(server): require the API key on every /v1/images route (merged 2026-10-18)](https://github.com/raullenchai/Rapid-MLX/pull/4851)
- [raullenchai/Rapid-MLX release v0.16.4 — release notes, 'Image endpoints require the API key' (published 2026-10-19)](https://github.com/raullenchai/Rapid-MLX/releases/tag/v0.16.4)
- [raullenchai/Rapid-MLX README at v0.16.4 — product description](https://github.com/raullenchai/Rapid-MLX/blob/v0.16.4/README.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
