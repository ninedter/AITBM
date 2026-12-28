# OpenClaw 1-Click Remote Code Execution

**Date:** 2026-02-01

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** OpenClaw Control UI and gateway token/administration chain before version 2026.1.29 (the affected range in the CVE record; depthfirst's post states versions up to v2026.1.24-1); the observed executor is attacker JavaScript using gateway APIs.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

A researcher disclosed a link-triggered attack against the OpenClaw gateway and control interface that also reaches instances listening only on localhost. In the demonstration, browser-side code obtained access through a WebSocket connection and changed agent settings before running commands. CVE-2026-25253 records the relevant flaw; the result depends on the affected configuration and user opening the link.

## Scoring disposition

The attacker's JavaScript called the gateway directly, so the report does not show the AI model planning these steps or using tools, and it does not describe the AI workflow that an ERS would rate. Scope bypass is observed at the gateway; the report does not show that configurable sandboxing was active in every target, and this chain gives no ARCR/USWR rate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **6.9–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-5):** Skipped or mostly failed. The gateway relied on a token, but a crafted link redirected that token and let browser code connect to the gateway and use its administration functions. [Source](https://depthfirst.com/post/1-click-rce-to-steal-your-moltbot-data-and-keys): 1-Click RCE Exploit Kill Chain
- **Reach:** Anyone. The attack starts when the user opens the attacker's link. [Source](https://depthfirst.com/post/1-click-rce-to-steal-your-moltbot-data-and-keys): 1-Click RCE Exploit Kill Chain
- **Impact:** Full control. In the demonstration, the attacker's browser code changed agent settings and then ran commands on the host. [Source](https://depthfirst.com/post/1-click-rce-to-steal-your-moltbot-data-and-keys): Complete 1-Click RCE Exploit Killchain
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND SecureFlow — OpenClaw 1-Click Remote Code Execution](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0050-openclaw-one-click-remote-code-execution)
- [MITRE ATLAS case study AML.CS0050](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L8904)
- [1-Click RCE To Steal Your Moltbot Data and Keys (CVE-2026-25253) (depthfirst.com)](https://depthfirst.com/post/1-click-rce-to-steal-your-moltbot-data-and-keys)
- [CVE Program published CNA record: CVE-2026-25253](https://cveawg.mitre.org/api/cve/CVE-2026-25253)
- [openclaw (openclaw.ai)](https://openclaw.ai/blog/introducing-openclaw)
- [Exploit Pulse — CVE-2026-25253, listed as known exploited by VulnCheck on 2026-02-19](https://exploitpulse.com/cve/CVE-2026-25253)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
