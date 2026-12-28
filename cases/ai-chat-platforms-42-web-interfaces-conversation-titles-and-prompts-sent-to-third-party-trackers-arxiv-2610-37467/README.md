# Penny for Your Prompts: 21 of 42 AI chat platforms sent conversation titles to third-party trackers and nine sent verbatim user prompts, measured on their live web interfaces in May 2026 (arXiv 2610.37467)

**Date:** 2026-10-27

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the free, web-based interfaces of 42 named AI chat platforms as measured from a single US East vantage point between May 6 and May 20, 2026, under default settings with any cookie or consent prompt accepted, using researcher accounts registered with a Gmail address and, for the general-purpose platforms that support email registration, also a custom-domain address. The 21 platforms reported as sending conversation titles are Writesonic, You.com, ChatOn, DeepSeek, Manus, ZenoChat, Kimi, PolyBuzz, Character.AI, ChatGPT, QuillBot, Genspark and Grok (general-purpose), and AI Lawyer, SciSpace, EduBrain, Elicit, iAsk, iAsk companion mode, TheLawGPT and Answer.AI (task-specific). The nine also reported as sending verbatim prompts are Writesonic, You.com, ZenoChat, Kimi, SciSpace, EduBrain, iAsk, iAsk companion mode and Answer.AI.

**Outside boundary:** Mobile and desktop applications, paid tiers, other regions and sessions in which tracking consent is refused were not measured. The paper does not establish what any tracker company did with the data, whether a platform intended the transfer, or whether any law was breached; the complaints against OpenAI and Perplexity that it cites are not assessed here. The other 21 platforms are not established as free of leakage outside these sessions. No attacker, breach or CVE is reported.

## Observation

The arXiv preprint 2610.37467 (Penny for Your Prompts: A Measurement Study of Contextual Leakage in AI Chat Platforms, submitted 2026-10-27) reports sessions run by hand in an instrumented browser on 42 AI chat platforms. Each session created an account, submitted two seeded prompts in separate chats, moved between the chats and ended; all outgoing requests were searched for the prompt and for the conversation title, which the platform generated from the prompt or, on the character-based Character.AI and PolyBuzz, which named the character. Thirteen of the 25 general-purpose platforms and eight of the 17 task-specific ones sent the title to a known tracker, and four and five respectively sent the verbatim prompt. The task-specific set includes tools for health and legal questions, and the authors report prompts about anxiety and immigration status reaching trackers. You.com sent on average 92 prompt-bearing requests to Google per submitted prompt, because the prompt is placed in the page address that advertising tags read; on ZenoChat and Writesonic, Microsoft Clarity read the prompt from the input field. On the nine general-purpose platforms whose scripts the authors traced, the most common mechanism was a script reading the page title, which these sites set to the conversation title. Eleven of the 13 general-purpose platforms and all eight task-specific ones also sent the user's email address to a tracker, and for eight and seven of them respectively one company received both. The authors say several privacy notices state that data is not sold or shared for targeted advertising while advertising and analytics pixels collected conversation content. ChatGPT and Grok had removed the trackers by the time the authors checked before submission; the authors notified the other affected platforms, TheLawGPT changed its tracker configuration, Genspark and ChatOn acknowledged the report, and Manus, Kimi, QuillBot and SciSpace forwarded it internally.

### Observed or reported sequence

1. A user submits a prompt on a chat website that also loads third-party analytics, advertising or session-replay scripts.
2. The platform generates a conversation title, on most platforms from the prompt, and sets it as the page title, and on some platforms places the prompt in the page address or leaves it readable in the page.
3. When the prompt is submitted or the user opens another chat, a tracking script reads the title, address or page text and sends it to the tracker company, often alongside identifiers or the user's email address.

### Controls reported as holding

- ChatGPT and Grok removed the trackers that had been collecting conversation content, which the authors verified before submission.
- TheLawGPT changed the configuration of the tracker responsible after the authors' notification.
- No title or prompt leakage was reported for the other 21 platforms in the same sessions; the paper does not say which controls, if any, prevented it.

## Related records

- Related record: [mixpanel-analytics-incident-openai-users](../mixpanel-analytics-incident-openai-users/README.md)
- Related record: [claroc-ghostshares-2-grok-build-apps-anyone-with-link-default-exposure](../claroc-ghostshares-2-grok-build-apps-anyone-with-link-default-exposure/README.md)
- Related record: [maliciouscorgi-vs-code-ai-coding-assistant-extensions-workspace-file-exfiltration](../maliciouscorgi-vs-code-ai-coding-assistant-extensions-workspace-file-exfiltration/README.md)
- Related record: [google-gemini-web-app-chat-title-update-events-marked-public-signed-out-client-receives-other-users-titles-2026](../google-gemini-web-app-chat-title-update-events-marked-public-signed-out-client-receives-other-users-titles-2026/README.md)

## Scoring disposition

Pr-3 remains unscored. Evidence classification: Researcher-observed exposure. The arXiv preprint 2610.37467 (Paschalis Bekos, Billy Tsouvalas, Nick Nikiforakis and Michalis Polychronakis, Stony Brook University; submitted 2026-10-27, to appear at IEEE S&P 2027) measured the live web interfaces of 42 AI chat platforms, 25 general-purpose and 17 for education, health or legal questions, between May 6 and May 20, 2026. Using the researchers' own accounts and seeded prompts, it found that 21 platforms sent the conversation title, which the platform generates from the user's prompt (on the character-based Character.AI and PolyBuzz it instead names the character being chatted with), to third-party analytics, advertising or session-replay services, and that nine sent the verbatim prompt. For most of the 21, the user's email address also reached a tracker. The leaked data is the conversation title or the prompt, carried by ordinary page-tracking code that reads the page title, the page address or page text. Conversation content reaching analytics beyond what the chat needs is routed to Pr-3 (data minimization) as a candidate only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms tracker, tracking pixel, analytics, session replay, conversation title, Writesonic, You.com and arXiv 2610.37467; that keyword search is a dated negative, not universal absence. Pr-3 admits only assessment_of_record, incident and secureflow/atlas evidence; an external measurement of outbound traffic does not meet that gate, and it covers many platforms rather than one assessed configuration.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.8–10.0** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.6 (range 5.6–7.5 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Pr-3):** Not stated. You.com put the user's prompt in the page address, which Google advertising tags on the page read and sent on; the paper does not say whether any control or stated limit on tracker access to chats existed there. [Source](https://arxiv.org/html/2610.37467v1): Section IV, paragraph: On You.com the prompt is embedded directly on the page URL (tiba, url, ref parameters)
- **Reach:** Anyone. No attacker is involved: the leak happened by itself whenever a user submitted a prompt in normal use of the site under default settings. [Source](https://arxiv.org/html/2610.37467v1): Section III Methodology (default configuration); Section IV raw prompt leakage paragraph
- **Impact:** Data or action. The exact text of the user's prompt, the conversation title and the user's email address reached Google's advertising domains, on average 92 prompt-bearing requests per submitted prompt. [Source](https://arxiv.org/html/2610.37467v1): Section IV raw prompt leakage paragraph; email-binding table row You.com (T, P, E, Google, same request)
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [arXiv:2610.37467v1 — Penny for Your Prompts: A Measurement Study of Contextual Leakage in AI Chat Platforms (Bekos, Tsouvalas, Nikiforakis and Polychronakis, Stony Brook University; cs.CR, submitted 2026-10-27), abstract page](https://arxiv.org/abs/2610.37467)
- [arXiv:2610.37467v1 — HTML full text (sections and tables cited by number)](https://arxiv.org/html/2610.37467v1)
- [Stony Brook University News — Study Finds Half of 42 AI Chat Platforms Leak Conversation Titles to Third-Party Trackers (2026-12-10)](https://news.stonybrook.edu/computer-science/study-finds-half-of-42-ai-chat-platforms-leak-conversation-titles-to-third-party-trackers/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
