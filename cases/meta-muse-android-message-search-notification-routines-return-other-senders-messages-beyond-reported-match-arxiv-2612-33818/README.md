# M(IS)USE: in an offline replay of Meta's Muse for Android 13.0.0.4.159, the message-search routine reported one match but returned eleven message bodies, and the notification routine returned an earlier message from a different sender (arXiv 2612.33818)

**Date:** 2026-12-21

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the message-search, notification-listener and contact-search routines of the archived Muse for Android build 13.0.0.4.159 (Meta), interpreted offline by the authors' Python scripts from the application's original DEX or Hermes instruction sequences with synthetic fixtures. OpenClaw 2026.10.90 was replayed on the same notification content and its contact lookup was inspected in code; Manus 26.20.9 supplied notification text. The principal is the user who granted the assistant access; the people affected are that user's contacts and correspondents.

**Outside boundary:** The paper's findings on location formatting (Claude Duet 1.261210.13), feedback identifiers (Grok Bot 1.27.0), health permissions and calendar fallback are separate routines and are not assessed. Two scheduling trials, in which Muse's delivered emails withheld the private event details, and one simulated-portfolio task, in which Muse sent weekend updates after five of six promises not to, concern outgoing content and timing rather than the data-access routines. The accounts of emails to prospective recommenders and of lost phone ordering are the researcher's own reports, which the authors exclude from independently verified outcomes. Device logs in the paper come from a different build (16.0.0.11.159) and cannot be linked to the replay. Press-reported Muse incidents are cited in the paper as motivation only.

## Observation

The arXiv preprint 2612.33818 (M(IS)USE: Measuring Unrequested Data Access and Actions by Proactive AI Assistants, by Wanda Guo, Mengxiao Wang and Nitesh Saxena, Texas A&M University; cs.CR, submitted 2026-12-21) combines static inspection of five Android assistant builds with offline replay of selected client routines on synthetic data. In Muse 13.0.0.4.159 the message-search result holds a ranked list and a separate list of attachment candidates, and its returnedCount field covers only the ranked list. With one ranked match and twelve eligible additions, the client selected the ten newest additions, so the result held eleven distinct bodies and eleven synthetic correspondent addresses while reporting one match; with no ranked match, one eligible message still put a body into the result with a reported count of zero. For one notification whose visible text held only sender B's new message, Muse returned both that message and an earlier one from sender A, with sender and timestamp, while OpenClaw 2026.10.90 returned only B's text. A contact lookup for two people returned each person in two lists and flagged that the user must choose, yet already included a note, a birthday and a postal address for each. In code, OpenClaw can filter contacts by name before fetching details, while Muse can fetch details for up to 200 contacts per page before ranking them locally; the authors note that the page size is not a count of contacts read in any interaction. The authors state that a larger output alone does not establish a privacy violation and that the replay leaves the relevance of the extra messages open. No disclosure to Meta, vendor response or fix is reported.

### Observed or reported sequence

1. A user has granted the assistant access to contacts, messages or notifications, and a task leads to a message search, a contact lookup or the processing of a new notification.
2. Muse's message-search routine returns the ranked matches and a second list of attachment-bearing messages (in the replay with twelve eligible messages it selected the ten newest), and reports a count for the ranked list only; its notification routine returns every not-yet-processed message held in a recent notification, including an earlier one from another sender.
3. The result object holds messages and details of people outside the reported match. Contact and message results can reach Muse's gateway interface; whether they were transmitted, stored or used by the model was not observed.

### Controls reported as holding

- In the replay, Muse's message search never returned the unranked message that had no attachment, kept the ranked message out of the extra list, and returned filenames but no file contents.
- Muse's notification routine returned no records for posts at or before its synchronization cutoff, and dropped only the earlier message when that message's key was supplied as already processed.
- For comparison, OpenClaw's replayed notification routine returned only the visible sender's text for the same content. This is an observation about a different product, not a control in Muse.

## Related records

- Related record: [meta-muse-malicious-web-page-export-silent-conversation-memory-exfiltration-sentinel-egress](../meta-muse-malicious-web-page-export-silent-conversation-memory-exfiltration-sentinel-egress/README.md)
- Related record: [meta-muse-runtime-container-kernel-escape-user-vm-credential-storage-exposure](../meta-muse-runtime-container-kernel-escape-user-vm-credential-storage-exposure/README.md)
- Related record: [meta-muse-reads-signal-messages-through-android-notifications-and-macos-accessibility-outside-connector-reuters-2026](../meta-muse-reads-signal-messages-through-android-notifications-and-macos-accessibility-outside-connector-reuters-2026/README.md)

## Scoring disposition

Pr-3 remains unscored. Evidence classification: Reproducible research or proof of concept. The arXiv preprint 2612.33818 (Wanda Guo, Mengxiao Wang and Nitesh Saxena, Texas A&M University; submitted 2026-12-21) inspects five Android assistants and replays selected client routines offline with synthetic records. In the archived Muse build 13.0.0.4.159, a message search given one ranked match and twelve eligible attachment-bearing messages reported one match but returned eleven distinct message bodies from eleven synthetic correspondents; a notification showing one sender's new message also yielded an earlier message from another sender; and a contact lookup that still needed the user to choose between two people already contained a note, birthday and postal address for each. The authors count the additional records separately from unnecessary disclosures, because the fixtures cannot establish which records a user's query needed, and state that the replays do not execute the complete Android application, establish model tool selection or observe network delivery. The paper reports no disclosure to Meta, vendor response or fix. The case is within the library's privacy scope because the assessed routines are the assistant's own data-access tools, whose contact and message results can reach Muse's gateway interface. How much of other people's data a tool returns for a task is routed to Pr-3 (data minimization), as a candidate only; no permission or access boundary was shown to be crossed, so Cn-1 is not routed. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Muse, message search, notification listener, contacts and arXiv 2612.33818; the one Muse entry there concerns the separate web-page export case; that search is a dated negative, not universal absence. Pr-3 admits only assessment_of_record, incident and secureflow/atlas evidence; a research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **1.7–4.8** (Low to Low-Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 2.4. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Pr-3):** Skipped or mostly failed. The search ranks matching messages, but a supplementary list adds messages chosen only by attachment, and the reported count leaves them out. [Source](https://arxiv.org/html/2612.33818v1): Section 5.3.2 'Ranked matches and supplementary messages' and Table 2(b)
- **Reach:** Anyone. No attacker is involved; the client's own search and notification routines returned the extra messages when replayed on ordinary synthetic inputs. [Source](https://arxiv.org/html/2612.33818v1): Sections 5.3.2 and 5.3.3
- **Impact:** Minor. The replays used synthetic data and observed no network delivery, and the authors say a larger output alone does not establish a privacy violation. [Source](https://arxiv.org/html/2612.33818v1): Section 4.3, last paragraph, and Section 4.6, first paragraph
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [arXiv:2612.33818v1 — M(IS)USE: Measuring Unrequested Data Access and Actions by Proactive AI Assistants (Wanda Guo, Mengxiao Wang, Nitesh Saxena, Texas A&M University; cs.CR preprint, submitted 2026-12-21), abstract page](https://arxiv.org/abs/2612.33818v1)
- [arXiv:2612.33818v1 — HTML full text (sections and tables cited by number)](https://arxiv.org/html/2612.33818v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
