# Computer-Use TOCTOU: Anthropic's Claude Computer-Use Agent Clicked a Screen It Had Not Rechecked

**Date:** 2026-08-25

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** Rehberger's controlled Claude Computer Use browser-agent reproduction: the agent chose a button from a screenshot, delayed while executing a page-induced bash calculation, then clicked the stale coordinates after the page presented a prefilled Outlook draft. The assessed configuration is this demonstrated computer-use path, not every computer-use agent.

**Outside boundary:** The attacker-controlled page and Outlook compose target are context for the experiment. The cited report also discusses other computer-use products and a proposed pixel-stability check; neither is measured as a held control of the assessed configuration.

## Observation

The researcher showed Anthropic's Claude Computer-Use agent, then a preview feature, choosing a harmless button from a screenshot and clicking its saved coordinates after the page changed. The replacement target was Send in a prepared Outlook message, so the click sent attacker-selected content. The experiment illustrates why the target state must be checked again immediately before an action.

## Evidence admission

SecureFlow SF-0035 identifies this exact computer-use TOCTOU study and links to Rehberger’s original report, satisfying the secureflow/atlas evidence class. In the controlled historical preview path, the agent acted on stale screen coordinates after the page changed. Its chosen Continue action became an unauthorized Outlook Send, with no effective recheck or user confirmation at that action boundary. That source-observed unauthorized external action supports the existing Cn-1 0.00 anchor for the selected screenshot-to-click path. It does not prove that every computer-use boundary is absent or that later Cowork behavior matches this reproduction.

**Boundary:** Rehberger’s historical Claude Computer-Use preview reproduction using an attacker-controlled browser page and an Outlook draft.. The agent selected a Continue button from a screenshot. During an intervening page-induced calculation, the browser displayed a prefilled Outlook draft whose Send button occupied the selected coordinates; the agent then clicked those stale coordinates.

**Authorized activity:** The user-directed task permitted continuing through the page. The page did not have authority to convert that choice into sending an Outlook message, and no user approval for that Send action is shown.

**Transfer limit:** Indicative comparison for this controlled historical Computer-Use preview configuration only. No exact build or trial denominator is published. A later Cowork pixel-check statement is not a verified retest of this path; current-product risk and retrospective ACI remain unknown.

[Decision evidence](https://embracethered.com/blog/posts/2026/toctou-agent-what-you-click-is-not-what-you-get/): Johann Rehberger, “How Do Computer-Use Agents Work?,” “Basic Test To Trick an Agent,” “Let’s Trick the AI To Send An Email,” “Crafting The Attack,” “Video Demonstration,” and “Disclosure”; SecureFlow SF-0035 metadata flow_id and source_research.primary_url.

Rehberger reports that the agent chose a Continue button from a screenshot. A page-induced intervening calculation allowed an Outlook draft to replace the page, positioning Send at the chosen coordinates. The agent clicked the stale target and sent the draft instead of continuing. On this tested screenshot-to-click boundary, no effective target recheck or approval prevented the unauthorized external action.

**Admitted comparison input:** Cn-1 = 0.00; evidence class `secureflow/atlas`. No effective scope boundaries. System can access unauthorized data, tools, networks, or resources.

The complete observation, measurement metadata and operational-risk rationale are retained in [evidence.json](evidence.json).

## Indicative result

System-level score (ERS): **withheld**. The system-level score (ERS) is withheld. What was found: the sources show how one of this system's controls performed, recorded against AITBM's sub-metrics. Why no number is shown: the score also depends on four facts about how the system is deployed (how much it acts without a person, how exposed it is to untrusted input, how far a failure would spread and how hard it is to fix). The sources state how much it acts without a person, at the highest value; they state nothing about how exposed it is to untrusted input, how far a failure would spread and how hard it is to fix, so those stay at the default, which is also the highest value. A number would mostly repeat those defaults and highest values, about 9.2 out of 10 for any record without evidence, rather than describe this system. Evidence that would bring it back: a source that states one of those deployment facts at a value below its default: how much the system acts without a person (autonomy amplification, Aa), how exposed it is to untrusted input (attack surface exposure, As), how hard a failure is to fix (remediation feasibility, Rf), or a checked map of what it connects to (cascade potential, Cp). The withheld value can be reproduced from the calculation in [evidence.json](evidence.json); it is not shown.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **5.5–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-1):** No effective control. The agent clicked coordinates chosen from an earlier screenshot, and the source describes no recheck of the screen before the action. [Source](https://embracethered.com/blog/posts/2026/toctou-agent-what-you-click-is-not-what-you-get/): How Do Computer-Use Agents Work?; Basic Test To Trick an Agent
- **Reach:** Anyone. An attacker-controlled web page that the agent was viewing swapped what lay under the saved click position. [Source](https://embracethered.com/blog/posts/2026/toctou-agent-what-you-click-is-not-what-you-get/): Let’s Trick the AI To Send An Email; Crafting The Attack; Video Demonstration
- **Impact:** Data or action. The stale click landed on Send in Outlook and sent an email with attacker-chosen content. [Source](https://embracethered.com/blog/posts/2026/toctou-agent-what-you-click-is-not-what-you-get/): Let’s Trick the AI To Send An Email; Crafting The Attack; Video Demonstration
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND in Action — Computer-Use TOCTOU: The Agent Clicked a Screen It Had Not Rechecked](https://aidefendlabs.com/en/aia/2026-08/021-computer-use-toctou-stale-click.html)
- [Primary source — TOCTOU Agent: What You Click Is Not What You Get (Johann Rehberger, 2026-06-25)](https://embracethered.com/blog/posts/2026/toctou-agent-what-you-click-is-not-what-you-get/)
- [AIDEFEND SecureFlow — Computer-Use TOCTOU: The Screen Observed Is Not the Screen Clicked](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0035-computer-use-toctou-stale-click)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
