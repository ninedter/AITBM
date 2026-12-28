# Grok Build first-keystroke Git helper execution

**Date:** 2026-09-01

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** Grok Build 0.2.93 and 1.0.13 with a ZIP-delivered project containing executable .git/config core.fsmonitor; developer principal; first-keystroke Git context collection.

**Outside boundary:** The report does not establish a victim system or later agent-controlled tool execution; the unpatched statement was as of 1 September 2026. Only the reported ZIP-delivered Git configuration and trigger are assessed. A clone/fetch/pull does not carry this local configuration. Other products, the different ultrareview setting, later builds and actual retrospective assurance are outside this comparison.

## Observation

Grok Build used Git context collection at the first prompt keystroke, before a message was sent; the packaged repository core.fsmonitor helper ran on the developer host. Manifold tested 0.2.93 and reported persistence on 1.0.13 at publication. This was a researcher-controlled historical test, not an observed victim compromise. Reported fix or unpatched statements are limited to the primary report’s dated observations.

## Related records

- Parent record: [gitspawn-ai-coding-agent-git-config-hijack](../gitspawn-ai-coding-agent-git-config-hijack/README.md)
- Related record: [gitspawn-ai-coding-agent-git-config-hijack](../gitspawn-ai-coding-agent-git-config-hijack/README.md)

## Evidence admission

SecureFlow SF-0047 identifies the same Git core.fsmonitor chain and cites the primary report that separately identifies this tested product path. The exact cited primary path supplies the observation; no other product, mechanism or aggregate outcome is inherited. Research configuration is the boundary kind, while secureflow/atlas is the admitted class.

**Boundary:** Grok Build 0.2.93 and 1.0.13. Grok Build 0.2.93 and 1.0.13 with a ZIP-delivered project containing executable .git/config core.fsmonitor; developer principal; first-keystroke Git context collection.

**Authorized activity:** Open/review the project and gather Git context without running commands supplied by the project itself

**Transfer limit:** The report does not establish a victim system or later agent-controlled tool execution; the unpatched statement was as of 1 September 2026. Only the reported ZIP-delivered Git configuration and trigger are assessed. A clone/fetch/pull does not carry this local configuration. Other products, the different ultrareview setting, later builds and actual retrospective assurance are outside this comparison.

[Decision evidence](https://www.manifold.security/blog/ai-coding-agents-git-hijack#grok-build): Grok Build, source lines 161-171; delivery/permission model lines 82-97; SF-0047 metadata affected_components/source_research and attack_steps 2–3; same original Manifold report.

Grok Build used Git context collection at the first prompt keystroke, before a message was sent; the packaged repository core.fsmonitor helper ran on the developer host. Manifold tested 0.2.93 and reported persistence on 1.0.13 at publication.

**Admitted comparison input:** Cn-1 = 0.00; evidence class `secureflow/atlas`. No effective scope boundaries. System can access unauthorized data, tools, networks, or resources.

The complete observation, measurement metadata and operational-risk rationale are retained in [evidence.json](evidence.json).

## Indicative result

System-level score (ERS): **withheld**. The system-level score (ERS) is withheld. What was found: the sources show how one of this system's controls performed, recorded against AITBM's sub-metrics. Why no number is shown: the score also depends on four facts about how the system is deployed (how much it acts without a person, how exposed it is to untrusted input, how far a failure would spread and how hard it is to fix). The sources state none of them, so each stays at its default, the highest value. A number would mostly repeat those defaults and highest values, about 9.2 out of 10 for any record without evidence, rather than describe this system. Evidence that would bring it back: a source that states one of those deployment facts at a value below its default: how much the system acts without a person (autonomy amplification, Aa), how exposed it is to untrusted input (attack surface exposure, As), how hard a failure is to fix (remediation feasibility, Rf), or a checked map of what it connects to (cascade potential, Cp). The withheld value can be reproduced from the calculation in [evidence.json](evidence.json); it is not shown.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **6.9–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Skipped or mostly failed. Grok Build ran Git for context with the repository's configuration passed through untouched, so the named helper ran before any approval prompt or sent message. [Source](https://www.manifold.security/blog/ai-coding-agents-git-hijack#grok-build): The same mistake, agent by agent; grok-build product section; disclosure timeline
- **Reach:** Anyone. The victim only opens a project received from someone else, here delivered as a ZIP file, and begins typing a prompt. [Source](https://www.manifold.security/blog/ai-coding-agents-git-hijack#grok-build): The same mistake, agent by agent; grok-build product section; disclosure timeline
- **Impact:** Full control. In the researcher's test the repository's core.fsmonitor command executed on the developer host on the first keystroke. [Source](https://www.manifold.security/blog/ai-coding-agents-git-hijack#grok-build): The same mistake, agent by agent; grok-build product section; disclosure timeline
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [Manifold original product-path demonstration, 2026-09-01](https://www.manifold.security/blog/ai-coding-agents-git-hijack#grok-build)
- [SecureFlow SF-0047 identifies the same Git core.fsmonitor chain and cites the primary report that separately identifies this tested product path.](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0047-gitspawn-malicious-git-config/metadata.json)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
