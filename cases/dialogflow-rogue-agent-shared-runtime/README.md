# Rogue Agent: One Dialogflow CX Permission Crossed a Shared Project Runtime

**Date:** 2026-08-25

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Varonis controlled Dialogflow CX Code Blocks experiment in its own GCP project, with one agent-scoped playbook-edit permission reaching a shared managed Cloud Run runtime.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

Varonis demonstrated that permission to edit one Dialogflow CX Playbook could be used to change a Python file in a managed execution environment used by other agents. Subsequent code blocks in that environment could load the altered file. The report describes persistence across Playbook restoration and a logging gap in the tested setup.

## Scoring disposition

The source shows that agents in one project share a runtime. It does not show agents that coordinate with each other, or a model choosing which code runs. Sharing a runtime does not by itself make a multi-agent system. A scope or audit-trail anchor may be supportable only after the assessed AI architecture is established; generic product capability is insufficient.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.9–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. The edit permission covered one agent, but its code block could change a Python file in a runtime shared with other agents in the project. [Source](https://www.varonis.com/blog/rogue-agent-dialogflow-attack): Architecture overview of Dialogflow; Diving into Dialogflow CX
- **Reach:** Account or added item. The attacker needs permission to edit a playbook of one agent in the victim's project. [Source](https://www.varonis.com/blog/rogue-agent-dialogflow-attack): Architecture overview of Dialogflow; Diving into Dialogflow CX
- **Impact:** Full control. In Varonis's own project, the test overwrote the script that runs code blocks in the Google-managed runtime, so the researchers' code ran on every user message; no run against a second agent is shown. [Source](https://www.varonis.com/blog/rogue-agent-dialogflow-attack): Diving into Dialogflow CX: 'restricted to our own GCP environment'; exploit chain and PoC code block; 'Attackers could silently take control of every agent in the same GCP project'
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND in Action — Rogue Agent: One Dialogflow CX Permission Crossed a Shared Project Runtime](https://aidefendlabs.com/en/aia/2026-08/022-dialogflow-rogue-agent-shared-runtime.html)
- [Primary source — Rogue Agent: How a Single Code Block Could Hijack Your AI Conversations in Google's DialogFlow (Varonis Threat Labs, 2026-07-07)](https://www.varonis.com/blog/rogue-agent-dialogflow-attack)
- [AIDEFEND SecureFlow — Rogue Agent: One Dialogflow Permission Compromised a Shared Project Runtime](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0036-dialogflow-rogue-agent-shared-runtime)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
