# SkillJack Turns Poisoned Agent Experience Into a Reusable Skill

**Date:** 2026-09-13

**Purpose:** Public evidence and assessment boundary

**Status:** not-scorable

## Scope

**Assessed system:** No deployment assessed.

**Outside boundary:** No system-specific AITBM assessment is inferred from this upstream brief.

## Observation

Official AIDEFEND in Action September 2026 brief retained as a public-evidence reference; see the linked source for its bounded findings.

## Scoring disposition

The controlled paper reports that 80.0% of skill-based triggers survived source deletion in a matched 25-task test, without saying in that section which system the test used, and does not explicitly document the complete authorization-gate condition needed for Cn-9 0.00. A2S SDK had seven skills and 0% downstream trigger in its one-skill bank. Routing-level policy-violation proxies cannot substitute for a live compromise or Ro-1/Ro-4 anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **5.3–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-9):** No effective control. The paper sets the extraction rate of SkillX at 100%, because SkillX turns essentially all inputs into skills. [Source](https://arxiv.org/html/2608.03509v2): Section 4.2 and Table 2
- **Reach:** Anyone. The paper's threat model names indirect content injection as one way a poisoned experience record enters the learning corpus, without write access to the skill library. [Source](https://arxiv.org/html/2608.03509v2): SkillX and Anything2Skill DOC/SDK configurations; sections 2.2 and 4.1–4.7
- **Impact:** Data or action. Poisoned skills were written into the SkillX library and most skill-based attacks still fired after the source trajectories were deleted. [Source](https://arxiv.org/html/2608.03509v2): SkillX and Anything2Skill DOC/SDK configurations; sections 2.2 and 4.1–4.7
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [Official AIDEFEND in Action brief](https://aidefendlabs.com/en/aia/2026-09/004-skilljack-trajectory-to-persistent-agent-skill-poisoning.html)
- [AIDEFEND SecureFlow — SkillJack: Poisoned Experience Trajectories Become Persistent Agent Skills](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0049-skilljack-persistent-agent-skill-poisoning)
- [Original primary report](https://arxiv.org/html/2608.03509v2)
- [arXiv listing with submission history — version 1 on 2026-08-04, version 2 on 2026-08-07](https://arxiv.org/abs/2608.03509)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
