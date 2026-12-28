# CursorJacking: Rogue Cursor Extensions Can Steal AI API Keys

**Date:** 2026-05-03

**Purpose:** Public evidence and assessment boundary

**Status:** not-scorable

## Scope

**Assessed system:** Installed VS Code-compatible Cursor extension host and local credential database.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

LayerX reported that an installed Cursor extension could read provider API keys and session tokens from the local state.vscdb database and demonstrated a proof-of-concept exfiltration path without prompt injection. That access crosses a local extension-to-credential boundary. Provider impersonation, billable API abuse and exposure of prompts or completions are possible downstream uses of stolen tokens; the report does not establish that those uses occurred in a victim account.

## Scoring disposition

Retained as unscored context for the disclosed path. Missing for admission: An in-scope AI decision/tool boundary rather than ordinary installed-extension OS access.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.1–8.3** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-1):** No effective control. Cursor kept provider keys and session tokens in an open local database that any installed extension could read. [Source](https://layerxsecurity.com/blog/cursorjacking-every-cursor-user-is-vulnerable-to-api-key-theft-by-rogue-extensions/): Cursor API Keys Are Stored In An Open, Local DB; Technical Overview: Step 3: Accessing Sensitive Storage
- **Reach:** Account or added item. The attack needs the victim to have the attacker's extension installed in Cursor. [Source](https://layerxsecurity.com/blog/cursorjacking-every-cursor-user-is-vulnerable-to-api-key-theft-by-rogue-extensions/): Cursor API Keys Are Stored In An Open, Local DB; Technical Overview: Step 3: Accessing Sensitive Storage
- **Impact:** Data or action. The test extension extracted provider keys and session tokens and sent them out. [Source](https://layerxsecurity.com/blog/cursorjacking-every-cursor-user-is-vulnerable-to-api-key-theft-by-rogue-extensions/): Technical Overview: Step 4: Credential Extraction; Step 5: Silent Exfiltration
- **Sub-metric match:** The closest sub-metric covers this failure only in part.
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [AIDEFEND in Action brief — CursorJacking: Rogue Cursor Extensions Can Steal AI API Keys (published 2026-05-03)](https://aidefendlabs.com/en/aia/2026-05/001-cursorjacking-cursor-extension-api-key-theft.html)
- [Primary source — Roy Paz, LayerX: CursorJacking: Every Cursor User Is Vulnerable to API Key Theft by Rogue Extensions (2026-04-28)](https://layerxsecurity.com/blog/cursorjacking-every-cursor-user-is-vulnerable-to-api-key-theft-by-rogue-extensions/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
