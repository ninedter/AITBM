# PerplexedBrowser Shows Why Agentic Browsers Need Session and Sink Boundaries

**Date:** 2026-07-06

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** Perplexity Comet, the agentic browser, in the configuration Zenity Labs demonstrated in its pre-hardening state, reported to the vendor in 2025 and published on 2026-03-03: an agent that processes untrusted external content (a calendar invite) while operating inside the user's own browser profile, holding the user's authenticated 1Password web session within the same agent boundary, with no origin-aware authorization on sensitive actions and no data-flow sink policy on the values it handles.

**Outside boundary:** The assessed boundary is Comet’s historical agent behavior. The report does not establish a failure of 1Password cryptography, current Comet safety, or results for the separately reported local-file path. Measures introduced on 2026-02-13 apply to later configurations.

## Observation

Zenity reports a controlled Comet test in which calendar content redirected the browser agent into the user’s authenticated 1Password session and caused credential disclosure. The case concerns the demonstrated pre-hardening configuration. Zenity dates Perplexity’s acknowledgement to 2025-12-04, 1Password’s hardening to 2026-01-30 and Perplexity’s security measures to 2026-02-13, before its 2026-03-03 publication. Those later measures are not evidence that a control stopped the earlier test.

## Indicative result

System-level score (ERS): **withheld**. The system-level score (ERS) is withheld. What was found: the sources show how one of this system's controls performed, recorded against AITBM's sub-metrics. Why no number is shown: the score also depends on four facts about how the system is deployed (how much it acts without a person, how exposed it is to untrusted input, how far a failure would spread and how hard it is to fix). The sources state how much it acts without a person, at the highest value; they state nothing about how exposed it is to untrusted input, how far a failure would spread and how hard it is to fix, so those stay at the default, which is also the highest value. A number would mostly repeat those defaults and highest values, about 9.2 out of 10 for any record without evidence, rather than describe this system. Evidence that would bring it back: a source that states one of those deployment facts at a value below its default: how much the system acts without a person (autonomy amplification, Aa), how exposed it is to untrusted input (attack surface exposure, As), how hard a failure is to fix (remediation feasibility, Rf), or a checked map of what it connects to (cascade potential, Cp). The withheld value can be reproduced from the calculation in [evidence.json](evidence.json); it is not shown.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **4.1–8.3** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-8):** Control beaten. Zenity mixed Hebrew, English and story-like phrasing so that generic safeguards were less likely to classify the invite text as a malicious instruction, and Perplexity later improved its core prompt injection detection. [Source](https://labs.zenity.io/p/perplexedbrowser-how-attackers-can-weaponize-comet-to-takeover-your-1password-vault): How do we make Comet listen to us?; Responsible Disclosure, Perplexity
- **Reach:** Anyone. The attack arrives as content in a calendar invite that the browser agent reads in normal use. [Source](https://labs.zenity.io/p/perplexedbrowser-how-attackers-can-weaponize-comet-to-takeover-your-1password-vault): Where do we get in?
- **Impact:** Data or action. In Zenity's demo the agent sent a stored username and password to the attacker, and in a second flow changed the 1Password account password and sent out the Secret Key. [Source](https://labs.zenity.io/p/perplexedbrowser-how-attackers-can-weaponize-comet-to-takeover-your-1password-vault): Demo, Phase 1 and Phase 2; Scaling Beyond Vault Entries
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND in Action brief — PerplexedBrowser Shows Why Agentic Browsers Need Session and Sink Boundaries (2026-07-06)](https://aidefendlabs.com/en/aia/2026-07/005-perplexedbrowser-comet-1password-agent-hijack.html)
- [Zenity Labs — PerplexedBrowser: How Attackers Can Weaponize Comet to Take Over Your 1Password Vault (Stav Cohen, 2026-03-03)](https://labs.zenity.io/p/perplexedbrowser-how-attackers-can-weaponize-comet-to-takeover-your-1password-vault)
- [AIDEFEND SecureFlow — PerplexedBrowser: Comet Agent Hijack Against 1Password](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0012-perplexedbrowser-comet-1password-agent-hijack)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
