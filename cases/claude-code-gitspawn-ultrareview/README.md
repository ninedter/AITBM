# Claude Code ultrareview Git-setting helper execution

**Date:** 2026-09-01

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Claude Code ultrareview command on a ZIP-delivered repository with attacker-controlled local Git configuration; developer principal; review startup before workspace trust. No production deployment or assessment of record is established.

**Outside boundary:** The researcher does not disclose the precise Git setting or a complete control inventory. Manifold last confirmed the flaw in version 2.1.252, on 1 September 2026; its report predates version 2.1.309, which made the command require workspace trust first. Wider deployment configuration, whole-system control coverage, and retrospective ACI are unknown.

## Observation

The ultrareview workflow triggered a second Git setting path from packaged .git/config and executed a helper as the developer; the exact setting key was not disclosed. The attack requires a delivered repository directory or ZIP with .git/config files; ordinary clone, fetch, and pull do not transfer this path.

## Related records

- Parent record: [gitspawn-ai-coding-agent-git-config-hijack](../gitspawn-ai-coding-agent-git-config-hijack/README.md)
- Related record: [gitspawn-ai-coding-agent-git-config-hijack](../gitspawn-ai-coding-agent-git-config-hijack/README.md)

## Scoring disposition

Indicative scoring is withheld while the evidence class is unresolved: Manifold directly observed a bounded Cn-1 ultrareview startup scope failure, but official SecureFlow SF-0047 describes core.fsmonitor while this path uses a different undisclosed Git setting, and it does not explicitly name ultrareview. Conservative declared ORP defaults are available if another admitted class is established.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **6.9–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Skipped or mostly failed. The ultrareview command acted on a Git setting packaged with the repository at startup, before the workspace trust step had been applied. [Source](https://www.manifold.security/blog/ai-coding-agents-git-hijack#claude-code---ultrareview): The same mistake, agent by agent; claude-code---ultrareview product section
- **Reach:** Anyone. The victim only has to run the review command in a project folder received from someone else, for example as a ZIP file, that carries the attacker's Git configuration. [Source](https://www.manifold.security/blog/ai-coding-agents-git-hijack#claude-code---ultrareview): The git you didn't run (how the repository arrives); Claude Code - ultrareview (The trigger)
- **Impact:** Full control. Manifold reports that the packaged setting ran a helper program on the machine as the developer. [Source](https://www.manifold.security/blog/ai-coding-agents-git-hijack#claude-code---ultrareview): The same mistake, agent by agent; claude-code---ultrareview product section
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Manifold original product-path demonstration, 2026-09-01](https://www.manifold.security/blog/ai-coding-agents-git-hijack#claude-code---ultrareview)
- [Claude Code changelog — release 2.1.309, workspace trust required for ultrareview](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
