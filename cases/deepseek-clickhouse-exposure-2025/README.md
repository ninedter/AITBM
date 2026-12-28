# DeepSeek unauthenticated ClickHouse log exposure

**Date:** 2025-01-29

**Purpose:** Public evidence and assessment boundary

**Status:** not-scorable

## Scope

**Assessed system:** The exposed logging database is verified, but the related inference boundary and model configuration are not.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

Wiz researchers found an unauthenticated ClickHouse database containing DeepSeek service logs, including sensitive operational information, and notified DeepSeek. The original report documents researcher access and subsequent closure.

### Observed or reported sequence

1. Researcher identified an exposed ClickHouse endpoint associated with the service.
2. Unauthenticated queries returned log records and operational data.
3. DeepSeek closed the exposure after disclosure.

## Scoring disposition

Retained as unscored context for the disclosed path. Missing for admission: Model-to-log-store boundary mapping; Inference deployment architecture and version.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **5.0–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.5. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-5):** No effective control. The DeepSeek log database answered queries with no authentication at all. [Source](https://www.wiz.io/blog/wiz-research-uncovers-exposed-deepseek-database-leak): Exposed database; access and disclosure
- **Reach:** Anyone. The researchers reached the exposed database endpoint and queried it without any account. [Source](https://www.wiz.io/blog/wiz-research-uncovers-exposed-deepseek-database-leak): Exposed database; access and disclosure
- **Impact:** Data or action. The queries returned service logs that contained chat logs and operational secrets. [Source](https://www.wiz.io/blog/wiz-research-uncovers-exposed-deepseek-database-leak): Exposed database; access and disclosure
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report — DeepSeek unauthenticated ClickHouse log exposure (2025-01-29)](https://www.wiz.io/blog/wiz-research-uncovers-exposed-deepseek-database-leak)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
