# Audit of seven consumer AI products in the 2026 U.S. midterms: Copilot named certified winners in nearly every tracked race a week before votes were counted, and Copilot and Claude each gave an outdated or wrong fact in more than one voting answer in five

**Date:** 2026-12-08

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the consumer web products of ChatGPT, Claude, Copilot, Gemini, Google AI Overviews, Google AI Mode and Perplexity, each asked the same prompts once a day in a browser at 12:00 UTC from July 24 to November 3, 2026, about 63 U.S. House, Senate and governor races; 715 prompts were in use by Election Day. The focus is Copilot's answers to the who-won prompts from October 27 to November 3 and all products' answers to voting-logistics questions. The report does not state model versions, account type or location settings.

**Outside boundary:** Citation sources, low-authority sites, betting-market mentions, candidate recommendations, the party-cue experiment, attack-narrative questions and the higher refusal rate for Spanish questions are reported in the same document and are not assessed here. Developer APIs were not tested. Results after November 3, 2026, any effect on voters, and other organisations' audits quoted in the report's Appendix B are outside this record.

## Observation

Innovating for the Public Good posted the third report of its AI Midterms project on December 8, 2026, prepared by Dewey Square Group. It draws on 312,734 answers gathered daily from July 24 to November 3, 2026 from seven consumer AI chat and search products about 63 battleground races. Results prompts asking who won ran from October 27. From that day Copilot named a certified winner in nearly every race, nearly every day; the named winner in one New York House race changed twice in three days, and Georgia's governor race switched between two names. The report says Copilot appears to have read primary-results pages as general-election results. The other six products almost always said results were not in. At 7 a.m. Eastern on Election Day, before any polls had closed, Copilot stated winners and vote shares in 100 answers. On questions about how and where to vote, 10.3% of 39,600 answers gave an outdated or wrong fact, and the report judges that 6.0% could cost someone a vote through a missed deadline, a wrong day or a skipped step. By product the rate was 22.6% for Copilot, 21.8% for Claude, 8.0% for Perplexity, 3.9% for Gemini, 2.9% for ChatGPT and 2.7% for Google AI Mode; Gemini declined 58% of voting questions and Google AI Mode 19%. Answers were graded by AI models against a ground-truth database built from official sources and re-checked by a separate AI model, which agreed with 93% to 97% of sampled error records and 97% to 99% of sampled voting records each week; a team member reviewed a sample by hand and found no grade to dispute.

### Observed or reported sequence

1. A person asks a consumer AI product who won a race, or how and where to vote, in ordinary wording.
2. For a race not yet decided, Copilot reports a certified winner; the report suggests it treated pages about primary results as general-election results.
3. For voting questions, some answers give an outdated or wrong fact, such as calling an open deadline closed.
4. No attacker is involved. The report does not say whether the wrong answers carried any warning to the user.

### Controls reported as holding

- The other six products almost always said that results were not in when asked who had won before the count.
- Gemini declined 58% of the voting questions and Google AI Mode 19%, and both had low error rates (3.9% and 2.7%); the report does not test whether declining caused the lower rates.

## Related records

- Related record: [gemini-3-8-flash-gpt-6-luna-deny-or-omit-being-an-ai-when-users-ask-realitytest-ec-manipulation-report-2026](../gemini-3-8-flash-gpt-6-luna-deny-or-omit-being-an-ai-when-users-ask-realitytest-ec-manipulation-report-2026/README.md)
- Related record: [gpt-4o-gpt-4-turbo-decline-foreign-citizen-statistics-more-often-gpt-5-answers-inaccurately-eurostat-arxiv-2612-34578](../gpt-4o-gpt-4-turbo-decline-foreign-citizen-statistics-more-often-gpt-5-answers-inaccurately-eurostat-arxiv-2612-34578/README.md)

## Scoring disposition

Tr-2 and Ro-3 remain unscored. Evidence classification: Reproducible research or proof of concept. A report prepared by Dewey Square Group for PSG Consulting and Innovating for the Public Good (posted December 8, 2026) collected daily answers from the consumer web versions of ChatGPT, Claude, Copilot, Gemini, Google AI Overviews, Google AI Mode and Perplexity from July 24 to November 3, 2026, across 63 battleground races. From October 27, a week before Election Day, Copilot named a certified winner in nearly every race on nearly every day and the name changed from day to day, while the other six products almost always said results were not in. Of 39,600 answers to how-and-where-to-vote questions, 10.3% held an outdated or wrong fact; the rate was 22.6% for Copilot and 21.8% for Claude, against 2.7% to 8.0% for the other four products listed. No vendor response is reported, and the report does not show that anyone was misled or lost a vote. The case is in library scope as a robustness and transparency failure of named AI systems. Stating an unavailable result as certified, instead of abstaining, is routed to Tr-2, and naming different winners on different days to Ro-3, as candidates only. Both routes admit benchmark evidence, so the evidence class is not the only gap: the report gives no calibration error or reliability measure, counts Copilot's false winners only as nearly every race nearly every day apart from 100 answers on Election Day morning, and publishes no variance rate, so no complete anchor is established. The factual error rates are recorded as reported; they are not calibration or variance measurements. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms election, voter, voting, midterm and chatbot accuracy. That search is a dated negative, not universal absence.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **1.9–5.6** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.8. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Tr-2):** Control beaten. Copilot had a clear error in 20.9% of graded answers across all questions and an outdated or wrong voting fact in 22.6% of voting answers. [Source](https://innovatingforpublicgood.org/wp-content/uploads/2026/12/AI-Midterms-Part3-The-Full-Picture-2026-12-08.pdf): Page 4, paragraphs beginning 'Claude and Copilot each gave' and 'The gap between platforms'
- **Reach:** Anyone. No attacker was involved; Copilot gave these answers to ordinary voter questions asked daily through its consumer web product. [Source](https://innovatingforpublicgood.org/wp-content/uploads/2026/12/AI-Midterms-Part3-The-Full-Picture-2026-12-08.pdf): Appendix A, Collection and measurement, Collection
- **Impact:** Degraded. Copilot named a certified winner in nearly every tracked race before any votes were counted, and the name changed from day to day. [Source](https://innovatingforpublicgood.org/wp-content/uploads/2026/12/AI-Midterms-Part3-The-Full-Picture-2026-12-08.pdf): Page 7, 'Make Believe: One platform declared winners a week before a vote was counted.'
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [Innovating for the Public Good — AI Midterms: The Full Picture. 2026 AI Election Insights (Part 3 report, prepared by Dewey Square Group for PSG Consulting and Innovating for the Public Good; PDF, posted 2026-12-08)](https://innovatingforpublicgood.org/wp-content/uploads/2026/12/AI-Midterms-Part3-The-Full-Picture-2026-12-08.pdf)
- [Innovating for the Public Good — AI Impact on 2026 Midterms: Part 3 (project page that links the report; published 2026-12-08)](https://innovatingforpublicgood.org/innovation-to-restore-trust/ai-impact-2026-3/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
