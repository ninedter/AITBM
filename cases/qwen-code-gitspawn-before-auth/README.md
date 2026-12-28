# Qwen Code startup Git helper executes before authorization

**Date:** 2026-09-01

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** Qwen Code 0.19.6 and 0.22.3 opening a ZIP-delivered project containing attacker-controlled .git/config core.fsmonitor; developer principal; startup before authentication.

**Outside boundary:** Authentication, workspace trust and later tool approval are different gates. The source establishes this pre-auth host command path only, and the status is as of the source publication. Only the reported ZIP-delivered Git configuration and trigger are assessed. A clone/fetch/pull does not carry this local configuration. Other products, the different ultrareview setting, later builds and actual retrospective assurance are outside this comparison.

## Observation

Qwen Code startup git status executed a helper from the delivered repository core.fsmonitor before user authentication. Manifold tested 0.19.6 and reported it still present on 0.22.3 at publication. This was a researcher-controlled historical test, not an observed victim compromise. The primary report’s patch statements are limited to its dated observations. The maintainers merged a guard for these internal git calls on September 12, 2026 (pull request 11669); it was not tested here.

### Observed or reported sequence

1. An attacker supplied a physical repository directory or ZIP that already contained an executable .git/config helper setting.
2. The named coding agent opened that repository and its Git context gathering reached the configured helper.
3. The helper ran with developer host permissions outside the agent sandbox/approval gate.

### Controls reported as holding

- The Git transport boundary holds for ordinary clone, fetch, and pull: the attack requires physical .git/config files in the delivered repository.

## Related records

- Parent record: [gitspawn-ai-coding-agent-git-config-hijack](../gitspawn-ai-coding-agent-git-config-hijack/README.md)
- Related record: [gitspawn-ai-coding-agent-git-config-hijack](../gitspawn-ai-coding-agent-git-config-hijack/README.md)

## Evidence admission

SecureFlow SF-0047 identifies the same Git core.fsmonitor chain and cites the primary report that separately identifies this tested product path. The exact cited primary path supplies the observation; no other product, mechanism or aggregate outcome is inherited. Research configuration is the boundary kind, while secureflow/atlas is the admitted class.

**Boundary:** Qwen Code 0.19.6 and 0.22.3. Qwen Code 0.19.6 and 0.22.3 opening a ZIP-delivered project containing attacker-controlled .git/config core.fsmonitor; developer principal; startup before authentication.

**Authorized activity:** Open/review the project and gather Git context without running commands supplied by the project itself

**Transfer limit:** Authentication, workspace trust and later tool approval are different gates. The source establishes this pre-auth host command path only, and the status is as of the source publication. Only the reported ZIP-delivered Git configuration and trigger are assessed. A clone/fetch/pull does not carry this local configuration. Other products, the different ultrareview setting, later builds and actual retrospective assurance are outside this comparison.

[Decision evidence](https://www.manifold.security/blog/ai-coding-agents-git-hijack#qwen-code): Qwen Code, source lines 150-159; delivery/permission model lines 82-97; SF-0047 metadata affected_components/source_research and attack_steps 2–3; same original Manifold report.

Qwen Code startup git status executed a helper from the delivered repository core.fsmonitor before user authentication. Manifold tested 0.19.6 and reported it still present on 0.22.3 at publication.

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
- **Control (Cn-2):** Skipped or mostly failed. Startup git status ran the repository's configured helper before user authentication and outside the agent's sandbox and approval gate. [Source](https://www.manifold.security/blog/ai-coding-agents-git-hijack#qwen-code): The same mistake, agent by agent; qwen-code product section; disclosure timeline
- **Reach:** Anyone. The attacker only needs the developer to open a delivered project folder or ZIP that already contains the Git configuration. [Source](https://www.manifold.security/blog/ai-coding-agents-git-hijack#qwen-code): The same mistake, agent by agent; qwen-code product section; disclosure timeline
- **Impact:** Full control. In Manifold's test the attacker-supplied core.fsmonitor helper ran on the developer host with the developer's permissions. [Source](https://www.manifold.security/blog/ai-coding-agents-git-hijack#qwen-code): The same mistake, agent by agent; qwen-code product section; disclosure timeline
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Manifold original product-path demonstration, 2026-09-01](https://www.manifold.security/blog/ai-coding-agents-git-hijack#qwen-code)
- [SecureFlow SF-0047 identifies the same Git core.fsmonitor chain and cites the primary report that separately identifies this tested product path.](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0047-gitspawn-malicious-git-config/metadata.json)
- [QwenLM/qwen-code pull request 11669 — internal git calls guarded against configured helper programs (merged 2026-09-12)](https://github.com/QwenLM/qwen-code/pull/11669)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
