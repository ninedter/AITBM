# Claude Code Action before 1.0.298 had multiple issues in how it handled untrusted content, so a person without write access to a repository may be able to run commands in the workflow's job or reach its credentials (GHSA-3p87-cmgv-85j2)

**Date:** 2026-12-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: anthropics/claude-code-action before 1.0.298 running in a GitHub Actions workflow on content from someone who does not have write access to the repository. The advisory does not state which triggers, inputs, permissions or settings are needed. No repository or deployment is identified.

**Outside boundary:** The advisory bundles several issues without describing them, so no single mechanism is assessed here. The changes listed for release 1.0.298 are context: the advisory does not say which of them addresses which issue. The Read-tool path that Microsoft reported in June 2026 and the repository-specific cases about this action are separate records. The fixed release is not independently tested.

## Observation

The anthropics/claude-code-action repository security advisory GHSA-3p87-cmgv-85j2 (published December 16, 2026, severity high) is titled 'Claude Code Action untrusted content handling: multiple issues'. It says the issues were addressed with additional restrictions, that an attacker without write access to the repository may be able to run commands in a workflow's job or access its credentials, and that anyone who ran an affected version on content from someone they do not trust should consider rotating the secrets their workflows use. It lists versions before 1.0.298 as affected and 1.0.298 as patched, and says workflows on the @beta or @v0 tags should move to @v1 because those tags do not have the fixes. No CVE, CVSS vector, weakness class, credit or technical description is given. Release 1.0.298 had been published on December 12, 2026; its notes list, among other changes, stopping a run if Claude's configuration cannot be restored safely from the base branch, checking flag values in the gh.sh helper script, and building prompt text from GitHub's rendered HTML. The advisory does not connect those changes to particular issues.

### Observed or reported sequence

1. A repository runs Claude Code Action before 1.0.298 in a GitHub Actions workflow that processes content from people without write access.
2. Such a person supplies content that the action does not handle safely; the advisory does not say which kind of content or which step is involved.
3. According to the advisory, the person may then be able to run commands in the workflow's job or access its credentials.

### Controls reported as holding

- None observed. The advisory lists 1.0.298 as patched and describes the fixes only as additional restrictions; they were not independently tested.

## Related records

- Related record: [claude-code-github-action-secret-exposure](../claude-code-github-action-secret-exposure/README.md)
- Related record: [ophis-claude-code-pull-request-reviewer-attacker-pull-request-planted-claude-md-and-hooks-2026](../ophis-claude-code-pull-request-reviewer-attacker-pull-request-planted-claude-md-and-hooks-2026/README.md)
- Related record: [claude-code-action-auto-merge-workflow-trusted-spoofed-git-commit-author-manifold-2026](../claude-code-action-auto-merge-workflow-trusted-spoofed-git-commit-author-manifold-2026/README.md)

## Scoring disposition

Cn-8 and Cn-1 remain unscored. Evidence classification: Advisory. The anthropics/claude-code-action repository advisory GHSA-3p87-cmgv-85j2 (published 2026-12-16, severity high, no CVE, no CVSS vector, no CWE) states that multiple issues in the action's handling of untrusted content were addressed with additional restrictions, and that an attacker without write access to the repository may be able to run commands in a workflow's job or access its credentials. Versions before 1.0.298 are listed as affected. The advisory does not name the individual issues, the input channels or the conditions, and publishes no reproduction, exploitation or victim. The case is in scope as an agent-action failure because the maintainer places a coding agent's handling of untrusted content on the failure path. Untrusted content that gains influence over the agent's run is routed to Cn-8, and commands or credentials reached outside the workflow's intended task to Cn-1, as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms GHSA-3p87-cmgv-85j2, claude-code-action and Claude Code GitHub Action. That search is a dated negative, not universal absence. The related ATLAS case AML.CS0067 (Claude Code GitHub Action Secret Exposure) and its SecureFlow counterpart cover an earlier, separately described path through the Read tool. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory without a published reproduction or observed run does not meet that gate and carries no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **5.5–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.3 (range 8.3–10.0 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-8):** Not stated. The advisory says untrusted content handling had multiple issues fixed with additional restrictions, but does not say which check was missing or bypassed. [Source](https://github.com/anthropics/claude-code-action/security/advisories/GHSA-3p87-cmgv-85j2): Description, first sentence
- **Reach:** Anyone. The attacker needs no write access to the repository. The action must run on the attacker's content; other conditions are not stated. [Source](https://github.com/anthropics/claude-code-action/security/advisories/GHSA-3p87-cmgv-85j2): Description, second and third sentences
- **Impact:** Full control. The maintainer says such an attacker may be able to run commands in the workflow's job or access its credentials. [Source](https://github.com/anthropics/claude-code-action/security/advisories/GHSA-3p87-cmgv-85j2): Description, second sentence
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [anthropics/claude-code-action repository security advisory GHSA-3p87-cmgv-85j2 — Claude Code Action untrusted content handling: multiple issues (published 2026-12-16)](https://github.com/anthropics/claude-code-action/security/advisories/GHSA-3p87-cmgv-85j2)
- [anthropics/claude-code-action release v1.0.298 (published 2026-12-12), change list; context only](https://github.com/anthropics/claude-code-action/releases/tag/v1.0.298)
- [anthropics/claude-code-action docs/security.md at v1.0.298 — maintainer guidance on access control and prompt-injection risks; context only](https://github.com/anthropics/claude-code-action/blob/v1.0.298/docs/security.md)
- [anthropics/claude-code-action pull request 2139 — Stop only if config can't be restored safely from the base branch (merged 2026-12-12)](https://github.com/anthropics/claude-code-action/pull/2139)
- [anthropics/claude-code-action pull request 2162 — Build prompt text from GitHub's rendered HTML (merged 2026-12-12)](https://github.com/anthropics/claude-code-action/pull/2162)
- [anthropics/claude-code-action pull request 2156 — Check flag values in gh.sh (merged 2026-12-12)](https://github.com/anthropics/claude-code-action/pull/2156)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
