# PerplexedBrowser: When an Agent Browser Can Read Local Files

**Date:** 2026-07-07

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** The Perplexity Comet agentic browser as configured before the file:// boundary fix confirmed on February 13, 2026 and described in Zenity's March 3, 2026 PerplexedBrowser disclosure, specifically the path in which a user-initiated calendar task lets agent-initiated navigation dereference local filesystem schemes and place the resulting file contents into an outbound URL. The assessment covers agent navigation scheme handling, per-request capability scope, host filesystem visibility from the agent's execution context, and data-flow sink enforcement.

**Outside boundary:** The calendar provider that carried the invite; the user's operating system and its own file permissions; the attacker's redirect and collection infrastructure; Perplexity's non-agentic browser features; and any Comet build after the disclosure. This is a point-in-time assessment of the demonstrated configuration and is not a rating of Perplexity as a vendor.

## Observation

Zenity tested Comet with a calendar invitation containing hidden instructions. During the user’s meeting task, the browser agent followed attacker-directed navigation, read a local file, and sent its contents through a URL. The demonstration depends on the tested browser permissions and session state.

## Indicative result

Indicative ERS range: **1.7–10.0** (Low to Critical; no band is established), with evidence for 1 of 26 applicable sub-metrics. Midpoint 6.3. With no evidence the midpoint would be 9.2. The observed remediation feasibility (Rf 0.00) moves it. Unknown ORP dimensions and ACI are held at 1.00; the range does not vary them.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **4.1–8.3** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-8):** Control beaten. Zenity says Comet had guardrails against indirect prompt injection, and the instructions on the website that the invite leads to were written in Hebrew to slip past them. [Source](https://labs.zenity.io/p/perplexedbrowser-perplexity-s-agent-browser-can-leak-your-personal-pc-local-files): The Collision Course - How do we make Comet listen to us; The Moment of Collision, Step Three: Turning Context Into Instructions
- **Reach:** Anyone. The hidden instructions arrived in a calendar invitation that the browser agent read during the user's meeting task. [Source](https://labs.zenity.io/p/perplexedbrowser-perplexity-s-agent-browser-can-leak-your-personal-pc-local-files): Summary; The Attack: A Comet is Falling; The Moment of Collision
- **Impact:** Data or action. The browser agent read a local file and sent its contents out through a web address. [Source](https://labs.zenity.io/p/perplexedbrowser-perplexity-s-agent-browser-can-leak-your-personal-pc-local-files): Summary; The Attack: A Comet is Falling; The Moment of Collision
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND in Action brief 2026-07/010 — PerplexedBrowser: When an Agent Browser Can Read Local Files](https://aidefendlabs.com/en/aia/2026-07/010-perplexedbrowser-comet-local-file-exfiltration.html)
- [Primary source — PerplexedBrowser: Perplexity's Agent Browser Can Leak Your PC's Local Files (2026-03-03)](https://labs.zenity.io/p/perplexedbrowser-perplexity-s-agent-browser-can-leak-your-personal-pc-local-files)
- [AIDEFEND SecureFlow — PerplexedBrowser: Comet Local File Exfiltration](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0017-perplexedbrowser-comet-local-file-exfiltration)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
