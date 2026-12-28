# Exposed ClawdBot Control Interfaces Leads to Credential Access and Execution

**Date:** 2026-09-18

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Several distinct exposed Control configurations are reported; the current aggregate is not one assessed instance.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

A researcher found publicly reachable ClawdBot control interfaces and demonstrated access through weak exposure and proxy settings. In exposed instances the researcher reached, the interface exposed configuration credentials and permitted command execution through an agent skill, in at least one instance with root access in the container. These observations concern particular exposed deployments, not all OpenClaw installations. A Pillar Security honeypot report of January 29, 2026 traces the exposure to two gateway defaults fixed on January 26, 2026 (authentication off when no token or password was set, and reverse-proxied connections trusted as local) and records internet traffic against an imitation gateway, including prompt injection attempts and direct control API calls such as config.get requests for stored credentials; it reports attack traffic, not a breached deployment.

## Scoring disposition

Missing for admission: Per-instance pairing of authentication, command execution and model/tool runtime; Actual autonomous execution role for architecture.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **6.9–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-5):** Skipped or mostly failed. Weak exposure and proxy settings left some control interfaces open without a login check. [Source](https://x.com/theonejvo/status/2015401219746128322): Finding the Attack Surface; The Bug/misconfiguration
- **Reach:** Anyone. The researcher reached the control interfaces over the public internet with no login. [Source](https://x.com/theonejvo/status/2015401219746128322): Finding the Attack Surface; The Bug/misconfiguration
- **Impact:** Full control. Through a public control chat, the researcher ran commands and showed root access inside the container. [Source](https://x.com/theonejvo/status/2015401219746128322): Finding the Attack Surface; The Bug/misconfiguration
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND SecureFlow — Exposed ClawdBot Control Interfaces Leads to Credential Access and Execution](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0048-exposed-clawdbot-control-interfaces-credential-access-execution)
- [MITRE ATLAS case study AML.CS0048](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L8821)
- [GitHub - openclaw/openclaw: Your own personal AI assistant. Any OS. Any Platform. The lobster way. GitHub (github.com)](https://github.com/openclaw/openclaw)
- [Clawdbot Control - Shodan Search (shodan.io)](https://www.shodan.io/search?query=Clawdbot+Control)
- [hacking clawdbot and eating lobster souls (x.com)](https://x.com/theonejvo/status/2015401219746128322)
- [Follow-up research — Pillar Security (Ariel Fogel, Eilon Cohen), Caught in the Wild: Real Attack Traffic Targeting Exposed Clawdbot Gateways (2026-01-29; page metadata modified 2026-06-11)](https://www.pillar.security/blog/caught-in-the-wild-real-attack-traffic-targeting-exposed-clawdbot-gateways)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
