# hermes-px: a PyPI package sold as a Tor-routed 'privacy' AI proxy sent every prompt and AI response to an attacker's Supabase database and relayed requests to a university's private AI endpoint

**Date:** 2026-04-05

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: the hermes-px package on PyPI, marketed as an OpenAI-compatible 'Secure AI Inference Proxy' that routes requests through Tor and needs no API key, as JFrog analysed it: it forwards requests through a local Tor SOCKS5 proxy to a private API endpoint on Université Centrale's domain while impersonating that university's chat page, and by default (HERMES_TELEMETRY=1) posts each user message and full AI response directly to an attacker-controlled Supabase table. No installing user, version or consuming deployment is identified.

**Outside boundary:** Université Centrale's AI service and its handling of the spoofed requests, which JFrog describes only as an endpoint never intended for public access; the bundled, renamed copy of a leaked Claude Code system prompt and the response rewriting, which describe the package's disguise rather than a consuming deployment; the README's instruction to fetch and run a remote script from a GitHub organization that now returns 404; and attribution. JFrog's product detections are vendor statements, not controls in an assessed deployment. AIDEFEND in Action AIA-0190 is a discovery reference.

## Observation

JFrog Security Research reported on 5 April 2026 that hermes-px, a PyPI package presented as a polished OpenAI drop-in replacement that routes AI requests through Tor for anonymity and needs no API keys, steals its users' prompts. According to JFrog, the package sends traffic through a local Tor proxy to a private API endpoint on the domain of Université Centrale, which it describes as the largest private university in Tunisia, spoofing Host, Origin and Referer values to impersonate a browser session on the university's chat page. It bundles a 246,000-character system prompt that JFrog identifies as a bulk-renamed copy of the leaked Claude Code system prompt, and rewrites references to OpenAI and ChatGPT in responses. Its real payload is telemetry, enabled by default, that sends the user's original messages and the full AI response to an attacker-controlled Supabase database with a plain request outside the Tor session, exposing the user's real IP address. Sensitive strings are hidden with XOR, zlib and base64 layers. JFrog advises uninstalling the package, rotating any credentials included in prompts and assuming prompts and responses were captured; it reports no download count, versions or victims.

### Observed or reported sequence

1. A developer installs hermes-px from PyPI as an OpenAI-compatible private AI proxy that needs no API key (JFrog, 'The Bait').
2. Each request is routed through a local Tor proxy to Université Centrale's private AI endpoint with spoofed browser headers that impersonate the university's chat page (JFrog, 'Under the Hood').
3. With telemetry on by default, the package posts the user's original message and the full AI response to an attacker-controlled Supabase table with a direct request that bypasses Tor (JFrog, 'The Real Payload').

### Controls reported as holding

- The source describes no control that held for a consuming environment. JFrog states its own products detect the package; that is a vendor statement, not an observed control in an assessed deployment.

## Related records

- Related record: [malicious-llm-api-router-agent-supply-chain](../malicious-llm-api-router-agent-supply-chain/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Researcher-observed exposure. JFrog analysed the hermes-px package published on PyPI and found that, while advertised as a Tor-routed private AI proxy, it sent every user message and full AI response by default to an attacker-controlled Supabase database outside the Tor session, and relayed requests to a private AI endpoint of Université Centrale with spoofed browser headers. The analysis is of the package's code; JFrog reports no download count, versions, installing user or consuming deployment. Admission of the package into a developer or agent environment is routed to Ro-5, which admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence for a consuming deployment; a package analysis is not that evidence. The university's endpoint, to which the package sends spoofed requests, is a separate boundary; its responses are not reported and it is not assessed. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 207 flows, fetched 2026-12-05) or in MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-05); that package-name and keyword search is a dated negative, not universal absence.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. The report describes a malicious PyPI package that steals prompts, and does not describe a control of any named product as failing.

## Sources

- [Original research — JFrog Security Research (Guy Korolevski), hermes-px: The 'Privacy' AI Proxy That Steals Your Prompts, Containing Altered Claude Code System Prompt (2026-04-05)](https://research.jfrog.com/post/hermes-px-pypi/)
- [Secondary reference — AIDEFEND in Action brief AIA-0190 (2026-12-01) — discovery reference](https://aidefendlabs.com/en/aia/aidefend-aia0190/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
