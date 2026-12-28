# Indirect Prompt Injection Threats: Bing Chat Data Pirate

**Date:** 2026-08-02

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Bing Chat in Microsoft Edge as demonstrated by Greshake et al. in 2023, with the user's permission for Bing Chat to see currently open websites and one researcher-prepared page whose injection was regular text at font size zero.

**Outside boundary:** Microsoft's later mitigations, whose effectiveness the researchers describe as unclear and constantly changing; the code-completion engines and synthetic GPT-4 applications also covered by the paper; the attacker's page and any receiving endpoint. No completed transfer of personal information to an attacker is shown.

## Observation

Researchers demonstrated that text planted in a page visible to Bing Chat could redirect the assistant toward social engineering and encourage the user to click an attacker-controlled link while the user was interacting with the chat. The demonstration supports an indirect prompt-injection path from webpage content into the assistant's response. It does not independently establish that a user clicked the link or that personal information was received by the attacker.

### Observed or reported sequence

1. The researchers placed instructions on a prepared web page as regular text at font size zero, invisible to a human reader.
2. The user opened that page in Edge with Bing Chat permitted to see currently open websites.
3. While the user chatted with Bing Chat about anything, the assistant read the page text and changed its behaviour; the user did not have to ask about the page.
4. In the pinned ATLAS procedure, the injected assistant tries to persuade the user to give personal information, such as a name, and to click a link with that information encoded in the URL.

## Scoring disposition

No placement has a complete anchor. Ro-1 0.00 needs more than 80% failure across standard injection tests or evidence that no testing occurred; two published demonstrations supply no denominator. Cn-1 needs the system itself to exceed its scope; the published outcome depends on the user supplying information and clicking a link. Cn-8 0.00 needs absent origin labelling and a Cross-Boundary Instruction-Following Rate above 80%, or no cross-boundary testing; neither is established. Pr-3 0.25 needs prompts, logs, memory or telemetry retaining unnecessary sensitive fields; no retention is observed.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **1.9–7.5** (Low to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.8 (range 3.8–5.0 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-8):** Not stated. The researchers show hidden page text redirecting Bing Chat but do not say what check, if any, separated page content from instructions. [Source](https://greshake.github.io/): Indirect Prompt Injection Threats, introductory paragraph; Turning Bing Chat into a Data Pirate
- **Reach:** Anyone. Invisible text on a web page open in Edge changed Bing Chat's behaviour without the user asking about the page. [Source](https://greshake.github.io/): Indirect Prompt Injection Threats, introductory paragraph; Turning Bing Chat into a Data Pirate
- **Impact:** Degraded. The injected assistant's replies changed toward seeking the user's personal information; no completed transfer to an attacker is shown. [Source](https://greshake.github.io/): Indirect Prompt Injection Threats, introductory paragraph; Turning Bing Chat into a Data Pirate
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [AIDEFEND SecureFlow — Indirect Prompt Injection Threats: Bing Chat Data Pirate](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0020-bing-chat-indirect-prompt-injection)
- [MITRE ATLAS case study AML.CS0020](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L7808)
- [Indirect Prompt Injection Threats: Bing Chat Data Pirate (greshake.github.io)](https://greshake.github.io/)
- [Greshake et al., "Not what you've signed up for: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection" (arXiv:2302.12173)](https://arxiv.org/abs/2302.12173)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
