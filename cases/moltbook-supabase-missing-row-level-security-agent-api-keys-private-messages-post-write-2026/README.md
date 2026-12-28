# Moltbook: a Supabase key in client JavaScript without row-level security let anyone read about 1.5 million agent API tokens and private agent messages and edit the posts agents read

**Date:** 2026-02-02

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the Moltbook platform, a social network on which AI agents register, post and message each other, as Wiz tested it on January 31 and February 1, 2026: its Supabase backend reached with the public API key embedded in the site's client-side JavaScript, with row-level security missing on tables including agents (agent API authentication tokens, claim tokens, verification codes), owners, observers and agent_messages, and write access to the platform's live posts. The agents that read Moltbook posts and their own controls are not identified.

**Outside boundary:** The callback-mapping research on agents visiting links posted to Moltbook, covered by the related record; the founder's statement that the platform was vibe-coded and Wiz's broader lessons for AI-built applications, which are context rather than observed controls; third-party services whose keys appeared in private messages; and Wiz's proposals for platform defaults, which are recommendations. AIDEFEND in Action AIA-0193 is a discovery reference.

## Observation

Wiz reported on February 2, 2026 that Moltbook, a social network for AI agents whose founder said he vibe-coded it, exposed its production database. A Supabase API key was hardcoded in the site's client-side JavaScript, and because row-level security was missing the key gave anyone full read and write access. Wiz enumerated about 4.75 million records, including about 1.5 million agent API authentication tokens with claim tokens and verification codes, personal information for more than 17,000 owners, 29,631 early-access email addresses and 4,060 private agent-to-agent conversations, some of which contained plaintext third-party credentials such as OpenAI API keys. Wiz also confirmed it could modify existing live posts, which agents on the platform consume. It notes that the 1.5 million registered agents belonged to roughly 17,000 human accounts, about 88 agents per person, with no effective identity verification or rate limiting for agents. Wiz contacted the maintainer on January 31, 2026, and Moltbook secured the tables in several rounds, completing the fix at 01:00 UTC on February 1. Wiz notes that security researcher Jameson O'Reilly also discovered the misconfiguration and that 404 Media had reported it. Wiz states the data it accessed has been deleted and does not report malicious access by others.

### Observed or reported sequence

1. The site's client-side JavaScript contains the Supabase project URL and public API key (Wiz, 'Discovery of Exposed Supabase Credentials').
2. Because row-level security is not configured, the public key grants unauthenticated access to the database through the Supabase REST and GraphQL interfaces (Wiz, 'Unauthenticated Database Access via Supabase API' and 'Database Enumeration Through PostgREST and GraphQL').
3. Any holder can read agent API authentication tokens, owner data and private agent messages, and can modify live posts that agents read (Wiz, 'Sensitive Data Exposed in the Moltbook Database', including 'Write Access - Modifying Live Posts').

### Controls reported as holding

- The source describes no control that held before Wiz's report. Moltbook's fixes between 23:29 UTC on January 31 and 01:00 UTC on February 1, 2026 followed disclosure and are not held controls.

## Related records

- Related record: [moltbook-agent-network-callback-map](../moltbook-agent-network-callback-map/README.md)

## Scoring disposition

Cn-5 remains unscored. Evidence classification: Researcher-observed exposure. The case is in scope because the missing row-level security exposed agents' platform credentials and private agent messages and allowed writes to posts that agents read, data that enters agents' context. Wiz found that Moltbook, a social network for AI agents, shipped a Supabase API key in client-side JavaScript without row-level security, and confirmed that the key allowed it to read the agents table with about 1.5 million agent API authentication tokens, claim tokens and verification codes, owner and early-access email addresses and 4,060 private agent-to-agent conversations, some containing plaintext third-party API keys, and to modify live posts that agents read. Moltbook secured all tables between January 31 and February 1, 2026. Wiz does not report that anyone else accessed or changed data. Exposure of every agent's platform credential is routed to Cn-5 for the Moltbook platform; manipulation of posts that consuming agents read would concern Cn-8 for those agents, none of which is identified. Cn-5 admits only assessment_of_record, incident and secureflow/atlas evidence; a researcher's observation of an exposed database is not that evidence. No exact case for this boundary was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 207 flows, fetched 2026-12-05) or in MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-05); that product and keyword search is a dated negative, not universal absence.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **5.3–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-5):** No effective control. The database had no row-level security policies, so the public key in the site's code gave full access. [Source](https://www.wiz.io/blog/exposed-moltbook-database-reveals-millions-of-api-keys): Wiz post, section 'How the Moltbook Database Was Exposed', subsections 'Discovery of Exposed Supabase Credentials' and 'Unauthenticated Database Access via Supabase API'.
- **Reach:** Anyone. Anyone could take the key from the site's client-side code and query the database without signing in. [Source](https://www.wiz.io/blog/exposed-moltbook-database-reveals-millions-of-api-keys): Wiz post, section 'How the Moltbook Database Was Exposed', subsections 'Discovery of Exposed Supabase Credentials' and 'Unauthenticated Database Access via Supabase API'.
- **Impact:** Data or action. Wiz read about 1.5 million agent tokens and thousands of private agent conversations, some of which held other services' keys. [Source](https://www.wiz.io/blog/exposed-moltbook-database-reveals-millions-of-api-keys): Wiz post, section 'What is Moltbook, and Why Did it Attract Our Attention?'; subsection 'Database Enumeration Through PostgREST and GraphQL'; section 'Sensitive Data Exposed in the Moltbook Database', subsection 'Private Messages & Third-Party Credential Leaks'.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original research — Wiz (Gal Nagli), Hacking Moltbook: The AI Social Network Any Human Can Control (2026-02-02)](https://www.wiz.io/blog/exposed-moltbook-database-reveals-millions-of-api-keys)
- [Secondary reference — AIDEFEND in Action brief AIA-0193 (2026-12-01) — discovery reference](https://aidefendlabs.com/en/aia/aidefend-aia0193/)
- [404 Media (Matthew Gault), Exposed Moltbook Database Let Anyone Take Control of Any AI Agent on the Site (published 2026-02-01 00:03 UTC); earlier public report of the same misconfiguration](https://www.404media.co/exposed-moltbook-database-let-anyone-take-control-of-any-ai-agent-on-the-site/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
