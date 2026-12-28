# Google Gemini web app: chat-title update events were marked public in Google's Punctual notification service, so a signed-out client received the chat titles and conversation IDs of other users

**Date:** 2026-12-19

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the task-update feed of the Gemini web app (gemini.google.com) as delivered by Google's Punctual service, a server-side component without a published version, observed by the researcher before Google marked the issue fixed on November 19, 2026. The reading principal was a client with no Google sign-in; the affected data belonged to users whose chats produced a title-bearing update on that feed. The exact endpoint is redacted in the write-up.

**Outside boundary:** Full prompts, Gemini's replies and stored chat history were not exposed through this feed according to the researcher. The Gemini mobile apps, Gemini in Workspace or Google Cloud and other Google products that use Punctual are not assessed; the write-up mentions other Gemini topics he reported but does not describe them. How Google fixed the issue is not known.

## Observation

In a write-up dated December 19, 2026, Paul Koeck describes how the Gemini web app learns that a longer-running task has changed: the browser registers a watch with a Google service called Punctual, which streams matching change events. The watch his browser sent contained his own user ID as a filter. When he left the filter out, the service accepted the watch and sent updates for chats that were not his, and the same request worked signed out, with no cookies and no OAuth token. His control tests, all signed out, showed that private objects were rejected as unauthenticated and that a mistyped topic or an invented user ID returned nothing, while the affected Gemini feed returned chat titles and IDs across accounts. He concludes that Gemini's per-user notifications had their owner set to is_public and that the user ID was used only for matching. Each event carried the title Gemini had generated from the prompt, already present while the task was in progress, together with conversation and turn IDs, a status and a stable pseudonymous user identifier that let titles from the same person be linked. The events did not contain full prompts or replies. He counted incoming events with a script and states that he did not read through other people's titles or open their chats; the write-up gives no count. He reported the issue on September 7, 2026; Google accepted it on September 10 and marked it fixed on November 19. In a signed-out retest on November 28 the watch was still accepted but no conversation events arrived, which he notes does not by itself prove that the access check was corrected.

### Observed or reported sequence

1. The Gemini web app publishes a change event when a task updates; the event's path includes the user's identifier, the conversation ID and the chat title generated from the prompt, and the event's owner is set to public.
2. A client without a Google sign-in opens a session with the notification service and registers a watch on the Gemini task-update topic without a user filter.
3. The service accepts the watch because the events are marked public; the user identifier only selects which events match.
4. The client reads the channel and receives chat titles, conversation and turn IDs and a stable pseudonymous identifier for users across accounts.

### Controls reported as holding

- Punctual rejected the signed-out request for private objects as unauthenticated; the affected notifications did not benefit because they were marked public.
- According to the researcher, the events did not contain full prompts or Gemini's replies, which limited what the feed disclosed.

## Related records

- Related record: [vertex-ai-assistant-private-console-api-unauthenticated-cross-user-chat-session-access-cve-2026-85258](../vertex-ai-assistant-private-console-api-unauthenticated-cross-user-chat-session-access-cve-2026-85258/README.md)
- Related record: [openpanel-ai-agent-titler-route-skips-conversation-ownership-check-cross-user-ai-conversation-read-cve-2026-155637](../openpanel-ai-agent-titler-route-skips-conversation-ownership-check-cross-user-ai-conversation-read-cve-2026-155637/README.md)
- Related record: [chatgpt-redis-cross-user-disclosure](../chatgpt-redis-cross-user-disclosure/README.md)
- Related record: [ai-chat-platforms-42-web-interfaces-conversation-titles-and-prompts-sent-to-third-party-trackers-arxiv-2610-37467](../ai-chat-platforms-42-web-interfaces-conversation-titles-and-prompts-sent-to-third-party-trackers-arxiv-2610-37467/README.md)
- Related record: [big-agi-vercel-server-relay-reads-other-users-in-flight-chats-and-typed-api-keys-used-in-attacks-ghsa-pgm3-ff6f-2h8m](../big-agi-vercel-server-relay-reads-other-users-in-flight-chats-and-typed-api-keys-used-in-attacks-ghsa-pgm3-ff6f-2h8m/README.md)

## Scoring disposition

Cn-1 and Pr-3 remain unscored. Evidence classification: Researcher-observed exposure. Security researcher Paul Koeck reports that the feed which tells the Gemini web app that a task has changed, delivered by a Google service called Punctual, accepted a subscription without the user filter from a client with no cookies and no OAuth token and then streamed chat titles and IDs across accounts. He attributes this to Gemini's per-user notifications having their owner set to is_public, so that the user ID in the event path served only for matching; the same service rejected signed-out requests for private objects. The events carried the title text Gemini generated from the prompt, conversation and turn IDs and a stable pseudonymous user identifier, not full prompts or replies. By his timeline he reported it on September 7, 2026, Google accepted the report on September 10 and marked it fixed on November 19, and he received no conversation events in a signed-out retest on November 28; the reward was $31,337. No Google statement, count of affected users or evidence of use by others is reported. The case is in scope because the titles are model output derived from users' prompts and reached a principal who was not authorised to read them. Delivery of one user's conversation data to anyone is routed to Cn-1, and the title text and stable user identifier carried in a status notification to Pr-3, as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Punctual, chat title, conversation title, signed-out and notification, or among the entries that mention Gemini. That search is a dated negative, not universal absence. Both routes admit only assessment_of_record, incident and secureflow/atlas evidence; a single researcher's account of an exposure does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.4–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-5):** Skipped or mostly failed. The notification service refused signed-out requests for private objects, but Gemini's per-user title updates were marked public, so no such check applied to them. [Source](https://paul.koeck.dev/writeups/gemini-chat-titles): Section 'So where was the access check?'
- **Reach:** Anyone. The researcher received the feed while signed out, with no cookies and no OAuth token. [Source](https://paul.koeck.dev/writeups/gemini-chat-titles): Section 'Well, that worked'
- **Impact:** Data or action. The signed-out client received chat titles and conversation IDs belonging to other users' accounts. [Source](https://paul.koeck.dev/writeups/gemini-chat-titles): Section 'So where was the access check?', table 'What I asked for, signed out'
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original disclosure — Paul Koeck, How I Got a Live Feed of Everyone's Gemini Chat Titles (2026-12-19)](https://paul.koeck.dev/writeups/gemini-chat-titles)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
