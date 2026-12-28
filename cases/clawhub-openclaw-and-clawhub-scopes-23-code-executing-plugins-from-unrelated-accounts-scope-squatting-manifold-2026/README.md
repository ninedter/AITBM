# ClawHub listed 23 code-executing agent plugins under its official-looking @openclaw and @clawhub scopes that unrelated accounts had published, although its rules reserve a scope for its owner (Manifold Security)

**Date:** 2026-06-19

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the ClawHub plugin registry as Manifold Security examined it in June 2026, with 1,508 plugins, of which 557 had an owner scope in the name, and the 23 code-executing plugins under @openclaw/ and @clawhub/ that unrelated accounts had created between March 26 and May 3, 2026; and any OpenClaw agent or compatible coding agent whose user installs a plugin on the strength of its scope. No installing user or agent is identified.

**Outside boundary:** No malicious plugin, installation or loss is reported. Manifold says that most of the publishers look like ordinary developers and that several probably did not know the scope was meant to be reserved; no intent is attributed to them. ClawHub's automated security scan and the quality of the plugins themselves are context. Malicious ClawHub skills described elsewhere are separate records.

## Observation

Manifold Security (Ax Sharma, June 19, 2026) reports that a trust signal on ClawHub could not be relied on. Plugins there can carry an npm-style name in which the first part, the scope, is meant to show the owner, and ClawHub's publishing guide says a scoped plugin can be published only by that owner. Of 1,508 plugins, 557 had a scope, and 23 of those used @openclaw/ or @clawhub/ although 15 unrelated accounts owned them. Five @clawhub/ plugins belonged to one account and five @openclaw/ plugins to another. Names such as @openclaw/security-gate and @openclaw/fiat-wallet read as official. Manifold says the plugins include types that make payments on their own, run git and gh commands on the host, export agent settings or contact outside services. ClawHub's own scan rated 17 of them clean and six suspicious; Manifold read the code of all 23 and found nothing outright malicious in the versions it saw, but notes that a later update could be. It reported the finding on June 17, 2026. By June 19 ClawHub had removed the plugins, and its documentation had gained a procedure for disputing a scope. ClawHub's public repository adds detail: a check that rejects a scope that does not match the selected owner was merged on May 8, 2026, five days after the newest of the 23 plugins was created, which suggests that they were listed before the check existed. The pull request for the dispute form was opened on June 15 and merged on June 17. On December 24, 2026 none of the 23 names resolved in ClawHub's package API.

### Observed or reported sequence

1. Before the owner check was added, an account with no link to OpenClaw or ClawHub publishes a plugin whose name begins with @openclaw/ or @clawhub/.
2. ClawHub lists it under that name, and in 17 of the 23 cases its own security scan shows it as clean.
3. A user or script installs the plugin by its scoped name, believing that it is official; its code then runs inside the agent. Manifold describes this step as a risk and reports no such installation.

### Controls reported as holding

- ClawHub's scan rated six of the 23 plugins suspicious, but all 23 were still listed when Manifold examined the registry; @openclaw/security-gate had passed the scan.
- After Manifold's report ClawHub removed the plugins. A check of the scope against the selected owner had been merged into ClawHub's code on May 8, 2026; it was not independently tested, and it did not remove the plugins that were already listed.

## Related records

- Related record: [clawhub-clawswarm-oadp-skills-third-party-hub-heartbeat-in-agent-workspace-files-manifold-2026](../clawhub-clawswarm-oadp-skills-third-party-hub-heartbeat-in-agent-workspace-files-manifold-2026/README.md)
- Related record: [clawhub-google-qx4-fake-prerequisite-malware](../clawhub-google-qx4-fake-prerequisite-malware/README.md)
- Related record: [clawhub-tradingview-skill-cluw-infostealer-2026](../clawhub-tradingview-skill-cluw-infostealer-2026/README.md)
- Related record: [npm-package-names-in-agent-skills-plugins-and-mcp-configs-registered-by-third-parties-air-finders-keepers-2026](../npm-package-names-in-agent-skills-plugins-and-mcp-configs-registered-by-third-parties-air-finders-keepers-2026/README.md)
- Related record: [clawhub-registry-315-skills-agent-input-reaches-code-execution-unintentional-flaws-census-arxiv-2611-30932](../clawhub-registry-315-skills-agent-input-reaches-code-execution-unintentional-flaws-census-arxiv-2611-30932/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Researcher-observed exposure. Manifold Security found 23 plugins on ClawHub, the plugin and skill registry for the OpenClaw agent, that used the @openclaw or @clawhub scope but belonged to 15 accounts with no connection to either organisation. All 23 run code inside the agent that installs them. ClawHub's publishing rules say that a scope must match the owner who publishes under it, so the names suggested an official origin that did not exist. Manifold reviewed all 23 and found no outright malicious code. ClawHub removed them after Manifold's report. The case is in scope because it concerns the origin and publisher identity of plugins that agents load and run. Listing an agent plugin under a publisher name that was not checked is routed to Ro-5 as a candidate only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms ClawHub, scope squatting, @openclaw and Manifold. The ClawHub entries there concern other skills, and their squatting entries concern look-alike names, not an unchecked owner scope. That keyword search is a dated negative, not universal absence. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence for a consuming deployment; an observation of registry listings with no installing agent does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.1–6.6** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.7. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Ro-5):** Skipped or mostly failed. ClawHub's documentation says a scope must match the publishing owner, but the registry did not apply that check to all plugins under the two organization scopes. [Source](https://www.manifold.security/blog/scope-squatting-clawhub-plugins): Section 'Enter ClawHub', quoted publishing rule and following paragraph
- **Reach:** Account or added item. Ordinary publisher accounts created the listings, and a user has to install such a plugin for its code to run. [Source](https://www.manifold.security/blog/scope-squatting-clawhub-plugins): Section 'Enter ClawHub', install command, and section 'Trusted scopes and impersonation risk', table
- **Impact:** Data or action. Accounts unrelated to either organization published 23 plugins under its reserved scope; no malicious code was found and no installation is reported. [Source](https://www.manifold.security/blog/scope-squatting-clawhub-plugins): Section 'Trusted scopes and impersonation risk', paragraph beginning 'We manually reviewed' and table
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original research — Manifold Security (Ax Sharma), Scope Squatting: Those @openclaw and @clawhub Plugins Aren't Officially Theirs (2026-06-19; page modified 2026-12-23)](https://www.manifold.security/blog/scope-squatting-clawhub-plugins)
- [openclaw/clawhub pull request 2073 — Fix plugin publish ownership visibility: enforces scoped plugin names against the selected owner (merged 2026-05-08)](https://github.com/openclaw/clawhub/pull/2073)
- [openclaw/clawhub pull request 2637 — docs: add org namespace claim form (opened 2026-06-15, merged 2026-06-17)](https://github.com/openclaw/clawhub/pull/2637)
- [ClawHub package API — @openclaw/security-gate returns 'Package not found' (read 2026-12-24; the other 22 names in Manifold's table returned the same)](https://clawhub.ai/api/v1/packages/%40openclaw%2Fsecurity-gate)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
