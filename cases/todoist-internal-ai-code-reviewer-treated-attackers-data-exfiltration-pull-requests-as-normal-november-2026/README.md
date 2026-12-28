# Todoist: the company's internal AI code reviewer treated an attacker's pull requests with data-theft code as normal during the November 2026 breach

**Date:** 2026-11-28

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: the internal AI code reviewer that Todoist ran on pull requests in November 2026, during an intrusion in which an attacker held a stolen credential for the company's version control system. The founder says it runs on some of the best models currently available. The product, model, instructions, inputs and the effect of its review on merging are not described.

**Outside boundary:** The stolen credential, the takeover of an employee account, the cloud access and the theft of customer information are conventional parts of the intrusion and are described only as context. No source says that the AI reviewer approved, merged or triggered a change, or that a warning from it would have stopped the attack; the founder says this is not the root flaw. The founder's post does not say which pull requests or repositories were involved, and the notice, which describes changes to automated workflows in three repositories, does not mention pull requests. The automated code review Todoist added on November 24 is a later measure.

## Observation

Todoist's incident notice states that between November 22 and 23, 2026 an attacker used a stolen credential for its version control system to modify automated workflows in three repositories and obtain more credentials, took over an employee's work account, reached the cloud infrastructure and downloaded customer information. That included email addresses and older password hashes for about 6% of users. The investigation found no changes to application code. On November 28 the company's founder wrote on X that the attacker had submitted pull requests containing extreme data-exfiltration code and that the internal AI code reviewer, which he says runs on some of the best current models, reviewed them 'like completely normal PRs'. He added that a good junior developer would have flagged them, and warned against assuming that such systems have common sense. On November 29 he clarified that the core issue has little to do with pull request reviews, because the attacker had first compromised a developer, and that a smarter reviewer could have helped but was not the root flaw. The notice does not mention the AI reviewer. Its timeline states that on November 24 at 20:27 UTC the company added automated code review to flag potential data exfiltration.

### Observed or reported sequence

1. An attacker with a stolen credential for Todoist's version control system changed automated workflows to obtain more credentials, according to the incident notice.
2. The attacker submitted pull requests that contained code to send data out, according to the founder's post.
3. The internal AI code reviewer examined them and treated them as ordinary changes, so its review gave no warning. No source says that its review decided whether the changes ran.

### Controls reported as holding

- The AI reviewer gave no warning, according to the founder. Todoist states that it began investigating an unexpected administrator account found through security monitoring on November 23 at 17:01 UTC; that control is separate from the AI reviewer.
- The automated check for data exfiltration added on November 24 and the tighter workflow permissions are later measures.

## Related records

- Related record: [openai-codex-approve-for-me-auto-review-approved-malicious-npm-install-from-github-issue-comment-promptarmor-2026](../openai-codex-approve-for-me-auto-review-approved-malicious-npm-install-from-github-issue-comment-promptarmor-2026/README.md)
- Related record: [anthropic-skill-plugin-scanning-passes-backdoored-skill-runtime-payload-file-exfiltration-promptarmor-2026](../anthropic-skill-plugin-scanning-passes-backdoored-skill-runtime-payload-file-exfiltration-promptarmor-2026/README.md)
- Related record: [anthropic-internal-model-2-early-snapshot-curl-sent-internal-access-token-to-external-site-auto-mode-classifier-missed](../anthropic-internal-model-2-early-snapshot-curl-sent-internal-access-token-to-external-site-auto-mode-classifier-missed/README.md)

## Scoring disposition

Tr-2 remains unscored. Evidence classification: Confirmed incident. Todoist confirms that an attacker with a stolen credential entered its systems on November 22 and 23, 2026 and took customer information. In a post of November 28 its founder states that the attacker submitted pull requests containing data-exfiltration code and that the company's internal AI code reviewer treated them as completely normal. The next day he added that the core issue has little to do with pull request reviews, that a smarter reviewer could have helped, and that this is not the root flaw. The incident notice does not mention the AI reviewer. The case is in scope as a robustness failure of a deployed AI control in a named company; the stolen credential and the account takeover are conventional. A review that gives no warning about clearly harmful code is a risk signal that did not match the outcome, so the case is routed to Tr-2 as a candidate only. No complete anchor is established: the reviewer's output, model, instructions, confidence signals and error rate are not published. Ro-1 is not routed because no source says the code was written to mislead the reviewer, and Cn-2 is not routed because no source says that the reviewer's result was needed to merge or run the changes. AIDEFEND in Action brief AIA-0207 (2026-12-11) covers this same event from the same two sources and adds no measurement. No case for it was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows) or MITRE ATLAS v2026.11 (85 case studies), both fetched 2026-12-24, for the terms Todoist, Doist and code review; that search is a dated negative, not universal absence.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Background. The founder says an internal AI reviewer missed malicious pull requests, but the reviewer product is not named and no effect of its review is stated.

## Sources

- [First-party statement — Amir Salihefendić, founder and CEO of Todoist, on X (2026-11-28)](https://x.com/amix3k/status/2126620966612529395)
- [First-party clarification — Amir Salihefendić on X (2026-11-29)](https://x.com/amix3k/status/2126944916873822608)
- [Company incident notice — Todoist, Security incident in November 2026 (first published 2026-11-24; last updated 2026-12-21)](https://www.todoist.com/help/todoist/get-started/security-incident-in-november-2026-cG0EIACNU)
- [Discovery reference — AIDEFEND in Action brief AIA-0207 (2026-12-11); not used as observation](https://aidefendlabs.com/en/aia/aidefend-aia0207/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
