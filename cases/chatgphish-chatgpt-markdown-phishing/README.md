# ChatGPhish: When a Webpage Makes ChatGPT Render a Phishing Interface

**Date:** 2026-06-06

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Researcher-controlled webpage summarized by ChatGPT and rendered in its answer.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

Permiso placed formatting instructions on a webpage that a user asked ChatGPT to summarize. In the demonstration, the answer included attacker-chosen links and media alongside the summary. Rendering those elements created a phishing surface. In the image variants, the auto-fetched image caused a request to attacker infrastructure that recorded the requesting client's IP address, User-Agent and Referer. Permiso attributes the request to the chatgpt.com renderer or the user's browser and says it leaks the victim's IP address.

## Scoring disposition

Not scored: the evidence is a researcher's demonstration, and the report does not say which output or network controls ChatGPT applied.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **1.9–7.5** (Low to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.8 (range 3.8–5.0 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-8):** Not stated. The source shows page instructions shaping the rendered answer but does not describe any ChatGPT check meant to stop them. [Source](https://permiso.io/blog/chatgpt-markdown-rendering-vulnerability): Scenario: Phishing inside ChatGPT
- **Reach:** Anyone. The formatting instructions sat on an ordinary webpage that the user asked ChatGPT to summarize. [Source](https://permiso.io/blog/chatgpt-markdown-rendering-vulnerability): ChatGPhish: The Page Is the Payload; Summarize page using ChatGPT
- **Impact:** Degraded. The answer showed attacker-chosen links and media beside the summary, and its image request gave the attacker the reader's IP address and browser details; no click or credential theft is shown. [Source](https://permiso.io/blog/chatgpt-markdown-rendering-vulnerability): TL;DR, 'Cross-origin info disclosure / passive beacon'; Scenario: Tracking pixel via URL-shortener image rendering, 'What is leaked'
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [AIDEFEND in Action brief — ChatGPhish: When a Webpage Makes ChatGPT Render a Phishing Interface](https://aidefendlabs.com/en/aia/2026-06/002-chatgphish-chatgpt-markdown-phishing.html)
- [Primary source — ChatGPhish: The Page Is the Payload (2026-05-29)](https://permiso.io/blog/chatgpt-markdown-rendering-vulnerability)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
