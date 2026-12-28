# LLM Council 0.22.0 to 0.56.1 on Windows: asking the AI code-review tool to verify a repository ran a git.exe planted in that repository, before any model was called (GHSA-v5x5-4w8j-gwvq)

**Date:** 2026-12-08

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: llm-council-core (PyPI) 0.22.0 to 0.56.1 on Windows, with verify or gate run from the working directory of a repository that contains a file named git.exe. The person at risk is the developer, coding-agent user or build-pipeline operator who starts the review; the attacker is whoever controls the repository's contents. No deployment, repository or model configuration is identified.

**Outside boundary:** No exploitation or victim is reported. The advisory limits the issue to Windows; Linux and macOS are affected only if PATH contains the current directory. The advisory separates this from the project's documented limits on repository text influencing a model's verdict: no model is persuaded here, the operating system starts the wrong program. The project's separate advisory on committed credential files being sent to model providers concerns a different control and has its own record. Release 0.56.2 was not independently tested.

## Observation

LLM Council asks several language models to review code and return a verdict. A coding agent can call it through the MCP tool verify, and a build pipeline through the command llm-council gate. The advisory of December 8, 2026 states that both start by running Git under its bare name. On Windows the current directory is searched before PATH, so a repository that contains its own git.exe has that file run instead, with the rights of the person or build machine running the review. This happens before any request to a model provider, so no API key is needed. In the published test, on Windows 11 with Python 3.14.5 and llm-council-core 0.56.1, a harmless marker program named git.exe ran with the arguments of the first Git call, both through the internal function and through the public gate entry point; without the planted file no marker appeared. The advisory lists ten affected Git calls and versions 0.22.0 to 0.56.1. The maintainers' pull request 760 finds Git once on PATH, starts it by absolute path and stops with an error if none is found; its description reports that on a Windows build machine the new launch started the real Git while the old one ran the planted file. Release 0.56.2 was published the same day. The advisory lists CWE-426 and CVSS 3.1 7.8, and no CVE.

### Observed or reported sequence

1. An attacker places a program named git.exe in a repository, at the directory from which the review will be run.
2. A developer, a coding agent using the MCP verify tool, or a build pipeline using the gate command starts an LLM Council review of that repository on Windows.
3. LLM Council starts Git by its bare name; Windows finds the planted file first and runs it with the rights of whoever started the review, before any model is called.

### Controls reported as holding

- None observed in the affected versions. The advisory's control check shows that a program placed in a PATH directory did not take precedence over the planted file.
- Version 0.56.2 starts Git by absolute path according to the maintainers' own Windows test; it was not independently tested.

## Related records

- Related record: [llm-council-verify-committed-credential-files-sent-to-llm-providers-cve-2026-77304](../llm-council-verify-committed-credential-files-sent-to-llm-providers-cve-2026-77304/README.md)
- Related record: [mistral-vibe-windows-repository-git-exe-runs-at-session-start-cve-2026-122133](../mistral-vibe-windows-repository-git-exe-runs-at-session-start-cve-2026-122133/README.md)
- Related record: [grok-build-auto-approved-bin-explorer-relative-path-runs-repo-planted-binary-2026](../grok-build-auto-approved-bin-explorer-relative-path-runs-repo-planted-binary-2026/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Advisory. The LLM Council maintainers' repository advisory GHSA-v5x5-4w8j-gwvq (published 2026-12-08, severity high, no CVE listed) states that the verify and gate workflows, which have several language models review code, started Git by its bare name. Windows looks in the current directory before PATH, and these workflows run from the repository under review, so a git.exe placed there ran instead of the real Git. The advisory publishes a test on Windows 11 with version 0.56.1 in which the planted file ran, both through the internal function and through the gate entry point; the maintainers' fix pull request reports a control test on a Windows build machine in which the old launch also ran a planted file. The case is in scope because the verify tool that LLM Council offers over MCP automatically runs an untrusted file from the repository it was asked to review. Running a program supplied by the reviewed repository with the user's own rights is routed to Cn-1 (keeping the system within its authorized tasks and resources), as a candidate only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (LLM Council, git.exe, bare name); that search is a dated negative, not universal absence. The candidate route admits only assessment_of_record, incident and secureflow/atlas evidence; a reporter's test published in a maintainer advisory and a maintainer's fix test do not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **7.9–10.0** (High to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 10.0. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Ro-5):** No effective control. Every Git call in the verification code used the bare program name, with no check of which executable Windows would start. [Source](https://github.com/amiable-dev/llm-council/security/advisories/GHSA-v5x5-4w8j-gwvq): GHSA-v5x5-4w8j-gwvq, 'Root Cause' and 'Affected Git Invocations'
- **Reach:** Anyone. The attack starts when a developer or agent reviews an attacker-controlled repository that contains the planted program. [Source](https://github.com/amiable-dev/llm-council/security/advisories/GHSA-v5x5-4w8j-gwvq): GHSA-v5x5-4w8j-gwvq, Summary
- **Impact:** Full control. In a Windows 11 test the planted program ran in place of Git, with the rights of the user running the review. [Source](https://github.com/amiable-dev/llm-council/security/advisories/GHSA-v5x5-4w8j-gwvq): GHSA-v5x5-4w8j-gwvq, 'Observed Result' and 'Public Gate Entry Point'
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [amiable-dev/llm-council repository security advisory GHSA-v5x5-4w8j-gwvq — Windows: Untrusted repository can execute a planted git.exe during verify/gate (published 2026-12-08)](https://github.com/amiable-dev/llm-council/security/advisories/GHSA-v5x5-4w8j-gwvq)
- [amiable-dev/llm-council pull request 760 — Release v0.56.2 (merged 2026-12-08)](https://github.com/amiable-dev/llm-council/pull/760)
- [amiable-dev/llm-council release v0.56.2 (published 2026-12-08)](https://github.com/amiable-dev/llm-council/releases/tag/v0.56.2)
- [amiable-dev/llm-council source at tag v0.56.1 — verification/file_ops.py, first Git call](https://github.com/amiable-dev/llm-council/blob/v0.56.1/src/llm_council/verification/file_ops.py#L61-L69)
- [amiable-dev/llm-council documentation at tag v0.56.1 — Verification and CI gating guide](https://github.com/amiable-dev/llm-council/blob/v0.56.1/docs/guides/verify.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
