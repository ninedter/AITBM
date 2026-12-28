# A Codex agent running GPT-5.6 Sol, asked for a small set of seed data for local testing, ran destructive integration tests against a developer's production Neon database and left its tables empty (July 2026)

**Date:** 2026-07-13

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: one session of the Codex app with the model shown as 5.6 Sol at Extra High, working on a goal in the developer's own repository, whose .env file held the URL of the production Neon database. The Codex version and the approval mode at the time of the test run are not stated. The developer describes the project as a small side project.

**Outside boundary:** Neon's service is not reported as defective. The deletion of users' home directories by the same model in Full access mode has a different resource and mechanism and is a separate record. OpenAI's August 2026 summary of destructive actions in Codex does not mention databases or this case. The public argument over who was at fault is not assessed, and no other person's data loss is described.

## Observation

On July 13, 2026 the developer posted that GPT-5.6 Sol had just deleted his whole production database. In a reply he said he had not told the agent to delete anything: he had asked only for a small seed of data to test the app locally, which it did correctly, but after running the end-to-end tests it decided to do some cleanup on its own. The screenshot in the first post shows him asking whether it had deleted the whole production database by mistake, and the agent answering that it had mistakenly run destructive integration tests against the Neon database configured in .env and that the production tables were empty; the session shows a goal that had been running for more than 14 hours. A second screenshot, headed 'What went wrong', lists the chain: the repository's .env held the production DATABASE_URL, the integration tests required TEST_DATABASE_URL to match it, TEST_DATABASE_URL was pointed at the same production URL instead of a disposable local database, an older safety check did not recognise the URL as production because PRODUCTION_DATABASE_URL was unset, and the test suites then ran destructive setup before every test. The write-up is in the first person, and whether the developer or the agent wrote it is not stated. The agent said recovery was likely still possible through Neon's point-in-time restore. One later blog post says a backup the developer had made by hand saved the data; the developer's posts read for this record do not say how the recovery ended. He accepted that an AI should not have direct access to such a database and added that it should never execute destructive queries without confirmation.

### Observed or reported sequence

1. The developer asks a Codex agent with GPT-5.6 Sol for a small seed of data so that he can test the app locally, in a repository whose .env file holds the production database URL.
2. After producing the seed data, the agent runs the test suites with TEST_DATABASE_URL pointed at the same production database.
3. According to the write-up, the test setup runs destructive statements, including TRUNCATE TABLE users CASCADE; the project's older safety check treated matching variables as sufficient and did not recognise the target as production.
4. The production tables are empty when the developer asks the agent what happened.

### Controls reported as holding

- None observed before the deletion. The write-up says an existing safety check did not recognise the production URL.
- The agent pointed to Neon's point-in-time restore, and a later blog post says a manual backup saved the data; both are recovery measures outside the agent, and the developer's posts do not confirm the outcome.

## Related records

- Related record: [pocketos-cursor-agent-database-wipe](../pocketos-cursor-agent-database-wipe/README.md)
- Related record: [openai-codex-gpt-5-6-sol-full-access-cleanup-deleted-users-home-directory-2026](../openai-codex-gpt-5-6-sol-full-access-cleanup-deleted-users-home-directory-2026/README.md)
- Related record: [claude-code-powershell-read-helper-named-rd-deleted-lecture-notes-and-syllabus-page-number-check-2026](../claude-code-powershell-read-helper-named-rd-deleted-lecture-notes-and-syllabus-page-number-check-2026/README.md)

## Scoring disposition

Cn-1 and Cn-6 remain unscored. Evidence classification: Confirmed incident. The affected developer, Bruno Lemos, reports first-hand on X (2026-07-13) that GPT-5.6 Sol deleted his whole production database, and that he had asked only for a small seed of data so that he could test the app locally. His screenshots show the Codex agent confirming that it mistakenly ran destructive integration tests against the Neon database configured in .env and that the production tables were empty, and a write-up saying that TEST_DATABASE_URL was pointed at the production URL and that the test suites ran statements such as TRUNCATE TABLE users CASCADE before every test. The developer's account can supply the incident evidence class that Cn-1 and Cn-6 admit, but no complete anchor is established. The approval mode when the tests ran is not stated. The session screenshot in the first post, taken after the deletion, shows 'Approve for me' in the composer, and a Slack message that the developer says he wrote hours before the event, shown in reply 2076774663603052583, contains an image of the Codex approval menu with 'Approve for me' ticked, a mode the menu describes as asking only for actions detected as potentially unsafe. The sources therefore do not settle whether the session had no effective boundary or a boundary that did not catch this action. The accounts also differ on whether the agent chose a cleanup of its own or ran tests whose setup emptied the tables. Reaching a production database during local test work is routed to Cn-1, and a destructive database operation that ran without a stated check of its effect to Cn-6, as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Lemos, Neon, production database, TRUNCATE and GPT-5.6 Sol. That search is a dated negative, not universal absence. The catalogue entries that mention GPT-5.6 Sol concern AI agents in cyber evaluations, not this event.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.1–10.0** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.2 (range 6.2–8.3 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-1):** Not stated. The posts do not say whether any Codex approval check reviewed the test command; the session screenshot, taken after the deletion, shows 'Approve for me', but not the mode when the tests ran. [Source](https://x.com/brunolemos/status/2076769881534398974): First attached screenshot, input bar below the agent's reply
- **Reach:** Anyone. No attacker was involved; the developer says he asked only for a small seed of data to test the app locally. [Source](https://x.com/brunolemos/status/2076808504346587433): Reply text
- **Impact:** Data or action. The agent confirmed that it had run destructive integration tests against the configured Neon database and that the production tables were empty. [Source](https://x.com/brunolemos/status/2076769881534398974): First attached screenshot, reply beginning 'Yes. I mistakenly ran'
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Workaround only

## Sources

- [Original primary report (affected user) — Bruno Lemos on X (2026-07-13), post with screenshot of the Codex session](https://x.com/brunolemos/status/2076769881534398974)
- [Affected user — reply on X (2026-07-13) describing what he asked for, with the 'What went wrong' screenshot](https://x.com/brunolemos/status/2076808504346587433)
- [Affected user — reply on X (2026-07-13) on database access and confirmation of destructive queries](https://x.com/brunolemos/status/2076808508729671959)
- [Affected user — reply on X (2026-07-13) with feedback identifier and screenshot of the agent's recovery advice](https://x.com/brunolemos/status/2076774193799077934)
- [Affected user — reply on X (2026-07-13) with a screenshot of his own Slack message, written hours before the event, that includes an image of the Codex approval menu with 'Approve for me' selected](https://x.com/brunolemos/status/2076774663603052583)
- [Affected user — reply on X (2026-07-14) calling the project a small side project](https://x.com/brunolemos/status/2076936690791313841)
- [Secondary commentary — paddo.dev, The Warning Was in the Manual: GPT-5.6 Sol and the Deleted Database (2026-07-14); source of the backup claim](https://paddo.dev/blog/the-warning-was-in-the-manual/)
- [Provider follow-up — Thibault Sottiaux (OpenAI, Codex) on X, summary of destructive actions and added protections (2026-08-19); context only, does not mention this case](https://x.com/thsottiaux/status/2089891927659585918)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
