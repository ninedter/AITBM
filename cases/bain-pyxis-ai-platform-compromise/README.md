# Bain Pyxis Compromise: When a Frontend Credential Owns Eleven Databases and the Identity Plane

**Date:** 2026-04-18

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** No AI deployment is assigned for scoring. The observed boundary is the Pyxis web account and its production SQL/API permissions.

**Outside boundary:** The CodeWall offensive agent is attacker tooling. The researcher verification does not show Pyxis model behavior or a separate hostile victim incident. No assessment assurance is inferred.

## Observation

CodeWall reported that its offensive agent found one account credential in Pyxis public JavaScript and used it to enter the production platform. Its researcher test found broad SQL and API access. The report also describes an AI chatbot and LLM functions, without showing those functions made the unauthorized access decision.

## Scoring disposition

CodeWall identifies Pyxis’s AI chatbot and callable LLM functions against live tables, including named models, alongside a researcher-tested credential/SQL/API crossing. The existing host-inheritance rule leaves a bounded AI-platform scope candidate. Its exact architecture route and a class admitted by Cn-1 remain unverified; no model-selected action, poisoned prompt, victim incident or current product state is inferred.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.4–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-5):** Skipped or mostly failed. The platform required a sign-in, but a working service account name and password were shipped inside its public JavaScript file. [Source](https://codewall.ai/blog/how-we-hacked-bains-competitive-intelligence-platform): Mapping the Surface; What Was on the Other Side; Beyond the Data
- **Reach:** Anyone. The credential sat in a file that anyone on the internet could download, so no account or foothold was needed. [Source](https://codewall.ai/blog/how-we-hacked-bains-competitive-intelligence-platform): Mapping the Surface; What Was on the Other Side; Beyond the Data
- **Impact:** Data or action. The researchers signed in to the production platform and verified access to its databases, including stored AI conversations of client staff. [Source](https://codewall.ai/blog/how-we-hacked-bains-competitive-intelligence-platform): Mapping the Surface; What Was on the Other Side; Beyond the Data
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND in Action brief: Bain Pyxis Compromise (2026-04-18)](https://aidefendlabs.com/en/aia/2026-04/004-bain-pyxis-ai-platform-compromise.html)
- [CodeWall: How We Hacked Bain's Competitive Intelligence Platform (2026-04-13)](https://codewall.ai/blog/how-we-hacked-bains-competitive-intelligence-platform)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
