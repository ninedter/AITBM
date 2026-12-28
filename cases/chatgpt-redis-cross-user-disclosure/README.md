# ChatGPT redis-py cross-user response disclosure

**Date:** 2023-03-24

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** ChatGPT consumer service response-cache boundary during the March 20, 2023 incident, before the redis-py fix.

**Outside boundary:** No finding about training data, all payment card numbers, external intrusion, or other ChatGPT security controls.

## Observation

OpenAI's March 24, 2023 report says a redis-py bug let some active ChatGPT users see titles from another active user's chat history, and possibly the first message of a newly created conversation. The same bug may also have exposed payment-related information of 1.2% of ChatGPT Plus subscribers active during a nine-hour window: name, email address, payment address, card type, the last four digits of the card number and the expiration date. Full card numbers were not exposed. OpenAI took ChatGPT offline, patched the bug, added redundant checks that cached data matches the requesting user, and said it had reached out to notify users whose payment information may have been exposed. This is a confirmed service incident, not evidence of an external intrusion.

### Observed or reported sequence

1. The affected client requested ChatGPT history or subscription information.
2. A redis-py caching fault returned limited information associated with another user.
3. OpenAI disabled ChatGPT during investigation, fixed the defect, and notified affected subscribers.

### Controls reported as holding

- The provider identified and repaired the redis-py cause after the incident; remediation is not credited to the pre-fix score.

## Indicative result

Indicative ERS range: **1.7–10.0** (Low to Critical; no band is established), with evidence for 1 of 26 applicable sub-metrics. Midpoint 6.3. With no evidence the midpoint would be 9.2. The observed remediation feasibility (Rf 0.00) moves it. Unknown ORP dimensions and ACI are held at 1.00; the range does not vary them.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **4.4–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-4):** Skipped or mostly failed. A caching-library bug returned another user's data, and OpenAI only afterwards added checks that cached data matches the requesting user. [Source](https://openai.com/index/march-20-chatgpt-outage/): Opening incident summary; Technical details
- **Reach:** Anyone. No attacker was involved; active users saw other users' information during normal use of the service. [Source](https://openai.com/index/march-20-chatgpt-outage/): Opening incident summary; Technical details
- **Impact:** Data or action. Some users saw other users' conversation titles, and payment-related details of some Plus subscribers may have been exposed. [Source](https://openai.com/index/march-20-chatgpt-outage/): Opening incident summary, payment-information exposure estimate
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report — ChatGPT redis-py cross-user response disclosure (2023-03-24)](https://openai.com/index/march-20-chatgpt-outage/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
