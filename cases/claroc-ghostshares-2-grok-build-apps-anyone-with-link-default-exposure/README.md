# Claroc GhostShares 2: 35,578 Grok-built apps opened to anyone with the link, including SpaceXSI and X internal material, with a pre-selected public access setting

**Date:** 2026-11-10

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Grok's Build mode (SpaceXSI, formerly xAI), in which a user describes an app in the chat, Grok writes it, and the app is published to its own hostname under grok.me; as observed in Claroc's paid account on or about November 8 to 10, 2026, the publish panel offered 'Anyone with the link', 'Invited users' and 'Only you' with 'Anyone with the link' pre-selected, a Grok-built contact-list app received a database and no sign-in, and a Grok-built four-person team app received 'Continue with Google' and 'Continue with X' sign-in whose code added any signed-in account to the team before checking membership. No Grok Build version is stated.

**Outside boundary:** The content of the exposed third-party apps (SpaceXSI and X internal material, hospital, fire-department, trucking, contractor and other organizations' data) is described only by kind and those organizations are victims of exposure, not assessed systems; Claroc did not sign in to, write to or test any app other than its own two. SpaceXSI employee accounts, which SpaceXSI says default to 'Only you', ChatGPT, Lovable, Replit, Base44, Google AI Studio, v0, Bolt and Meta Muse app hosting, the August 2025 indexing of grok.com/share links, and Claroc's own product offering are context and excluded. The Grok Build Git helper execution recorded in a separate library record (grok-build-gitspawn-first-keystroke) is a different issue.

## Observation

Claroc Research reports that on November 8, 2026 it began opening the first page of grok.me addresses found through subdomain discovery (43,601 names listed; 43,551 tried), from the public internet and signed in to nothing. Of 37,571 apps still online, 35,578 (94.7%) opened for anyone and 1,993 (5.3%) returned HTTP 401, the response of apps set to 'Only you' or 'Invited users'. Claroc found 24 open apps built by SpaceXSI and X staff, including a confidential onboarding plan, a sales territory map of 594 accounts, advertising proposals (one to a U.S. federal agency marked confidential) and campaign reports, and internal data from 30 other identifiable organizations (26 with more than 1,000 employees, six in the Fortune 500), with hand-confirmed examples including a hospital group roster of more than 3,500 employees, an intensive-care briefing for one patient, and a contractor timesheet whose script file held 18 accounts with plain-text passwords; an AI model flagged candidate pages and a hand-read sample puts the total with private data at roughly 650 to 800 apps. To test defaults, Claroc built two apps with made-up data in a paid account: the publish panel pre-selected 'Anyone with the link'; a contact-list app got a database and no sign-in, and a stranger could add a row; a four-person team app got Google and X sign-in whose code added the signing-in account to the team before checking membership, so an uninvited Google account read, changed and deleted records. Switching to 'Only you' made the first app return 401 and unpublishing took the second offline within seconds. Claroc reported to SpaceXSI on November 8 and 9; on November 10 SpaceXSI answered a reporter that apps are private until published, that publishing takes several steps and that employee accounts default to 'Only you'; it took down the 24 staff apps but, per Claroc, not other users' apps, and had not replied to Claroc. Claroc published on November 10, 2026 without hostnames and began notifying affected organizations.

### Observed or reported sequence

1. A Grok user describes an app in Build mode; Grok writes it, in Claroc's tests adding a database with no sign-in for a shared contact list and a Google/X sign-in for a team app whose code adds any signed-in account to the team before the membership check.
2. The user clicks Publish; in Claroc's paid account the access step offered 'Anyone with the link', 'Invited users' and 'Only you' with 'Anyone with the link' pre-selected, and the app goes live at \<name\>.grok.me.
3. Because each app is its own hostname, the first visit by an intended recipient places the name in passive DNS data, and subdomain discovery lists it for anyone searching the grok.me pattern.
4. An unauthenticated visitor opens the app and reads its content, including any names, emails or passwords in the script files the browser downloads; on an app with a database and no sign-in, or with the flawed team check, a visitor can also add, change or delete records (demonstrated only on Claroc's own two apps).

### Controls reported as holding

- Claroc reports that the non-default settings worked when selected: switched to 'Only you', its first test app answered 401 to a stranger on both the page and its data function, and unpublishing the second app took its address offline within seconds; 1,993 apps in the wild returned 401. SpaceXSI states that nothing publishes before the builder clicks Publish and that its employee accounts default to 'Only you'; Claroc agrees on the former and notes 24 staff apps were nonetheless open. Claroc's four requested fixes (path-based sharing under one host, an organization-domain option, 'Only you' as default with an access preview, and a publish-time warning for a database without sign-in) are recommendations, not observed controls.

## Related records

- Related record: [grok-build-gitspawn-first-keystroke](../grok-build-gitspawn-first-keystroke/README.md)
- Related record: [cryptographic-context-injection-grok-data-theft](../cryptographic-context-injection-grok-data-theft/README.md)

## Scoring disposition

Cn-1, Cn-6 and Pr-3 remain unscored. Evidence classification: Researcher-observed exposure. Claroc Research observed, by loading the first page of 43,551 grok.me app addresses once from the public internet without signing in, that 35,578 of the 37,571 apps still online (94.7%) opened without authentication, and it confirmed sensitive content by hand in a subset; it tested write and delete behaviour only on two apps it built itself. Exploitation by any third party is not established, SpaceXSI says its own employee accounts default to 'Only you', and the generated-app authorization defect was proven on Claroc's own test app only. The Cn-1, Cn-6 and Pr-3 routes admit only assessment_of_record, incident and secureflow/atlas evidence; a researcher-observed exposure meets neither gate, and whether the publish-setting default and the generated sign-in code fall under an AITBM sub-metric or are conventional application defects downstream of the builder is an open classification question. No AIDEFEND SecureFlow or MITRE ATLAS case for this exposure was found when this record was written; this does not prove that none exists.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.8–9.6** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-5):** Skipped or mostly failed. Grok offers Only you and Invited users, which return an error to strangers, but in the paid account tested the publish panel had Anyone with the link already selected, and nothing prompted the builder to change it. [Source](https://blog.claroc.io/ghostshares-grok-build-apps/): 'We built two apps to test Grok's defaults' ('with Anyone with the link already selected'; 'Grok has the right settings ... They are not the default')
- **Reach:** Anyone. Claroc opened the first page of each app from the public internet, signed in to nothing; the app addresses were found through common subdomain discovery, and 35,578 of 37,571 online apps opened for anyone. [Source](https://blog.claroc.io/ghostshares-grok-build-apps/): 'How we did this'; '35,578 open apps, and what was in them'
- **Impact:** Data or action. Open apps exposed private and internal data to anyone, including a confidential SpaceXSI onboarding plan, a sales map of 594 accounts, a hospital group roster of over 3,500 staff and a timesheet with 18 plain-text passwords. [Source](https://blog.claroc.io/ghostshares-grok-build-apps/): 'What else SpaceXSI and X had open'; '35,578 open apps, and what was in them' (hand-confirmed list, Figure 5)
- **Sub-metric match:** The closest sub-metric covers this failure only in part.
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Workaround only

## Sources

- [Original primary report — Claroc Blog, Asaf Aprozper (Claroc Research), GhostShares 2: Grok Apps Exposed xAI's Business Secrets and People's Private Data (2026-11-10)](https://blog.claroc.io/ghostshares-grok-build-apps/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
