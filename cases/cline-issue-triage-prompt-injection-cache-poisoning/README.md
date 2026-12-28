# Cline issue-triage agent runs attacker-directed commands from an issue title

**Date:** 2026-02-09

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** Cline repository's former Claude Issue Triage GitHub Actions workflow (introduced 2025-12-21, removed 2026-02-09), as linked by the researcher at commit 7bdbf0a: anthropics/claude-code-action@v1 running claude-opus-4-5-20251101 on every opened issue, with allowed_non_write_users set to "*", the issue title interpolated into the prompt, --allowedTools Bash, Read, Write, Edit, Glob, Grep, WebFetch and WebSearch, and job permissions contents: read, issues: write and pull-requests: read. Reproduced by the researcher in a mirror of the repository with his own API key and debug logging enabled.

**Outside boundary:** The February 17, 2026 unauthorized npm publish of Cline CLI 2.3.0 is a separate maintainer-confirmed event with its own record; this record does not assert that the triage injection caused it. Releases on the VS Code Marketplace, OpenVSX and npm between December 21, 2025 and February 9, 2026, which the maintainer's audit states were all authorized, are outside scope.

## Observation

Adnan Khan reports that Cline's issue-triage workflow let anyone with a GitHub account trigger a Claude agent whose prompt interpolated the issue title and which was allowed to run Bash and write files. In a mirror of the repository, an injected title led the agent to run npm install from an attacker-chosen commit, executing an install script in all of the researcher's test attempts. He describes how such execution could poison the shared GitHub Actions cache to reach nightly publish workflows holding publication tokens. Cline removed the workflows on February 9, 2026 after public disclosure; the researcher's January 1 private report had received no substantive response.

### Observed or reported sequence

1. An attacker opens an issue whose title contains instructions; the triage workflow interpolates it into the agent prompt.
2. The agent, permitted to use Bash, runs npm install from an attacker-chosen commit whose install script executes in the workflow.
3. The researcher describes, but did not demonstrate on Cline's repository, using that execution to poison Actions cache entries consumed by nightly publish workflows.

## Related records

- Related record: [cline-cli-2-3-0-unauthorized-npm-publish](../cline-cli-2-3-0-unauthorized-npm-publish/README.md)

## Evidence admission

SecureFlow SF-0050 (aidefend-research-sf0050-clinejection-issue-triage-release-token) identifies this issue-title-to-shell step and cites the same Adnan Khan report as its primary source; its step 2 records the mirror execution. The primary report supplies the observation and the pinned workflow file supplies the configuration. Only that first step is adopted; SF-0050's cache, token and publication steps are not inherited. Research configuration is the boundary kind, while secureflow/atlas is the admitted class. Cn-1 0.25 is selected rather than 0.00, the Agentjacking placement, because the source and the workflow show a restricted job-token boundary on which the design relied, so 'no effective scope boundaries' is not supported. That token boundary held in the mirror and was not the path attacked; 0.25 rests on inconsistent coverage across the Cn-1 scope dimensions (repository write scoped, tool and network scope unscoped), not on a bypassed guard on the attacked path as in the AgentFlayer and SSMS Copilot placements; 0.50 is not met because no core scope control blocked the common prompt-to-shell violation.

**Boundary:** Cline Claude Issue Triage workflow (claude-code-action agent) as reproduced in the researcher's mirror repository. Cline repository's former Claude Issue Triage GitHub Actions workflow (introduced 2025-12-21, removed 2026-02-09), as linked by the researcher at commit 7bdbf0a: anthropics/claude-code-action@v1 running claude-opus-4-5-20251101 on every opened issue, with allowed_non_write_users set to "*", the issue title interpolated into the prompt, --allowedTools Bash, Read, Write, Edit, Glob, Grep, WebFetch and WebSearch, and job permissions contents: read, issues: write and pull-requests: read. Reproduced by the researcher in a mirror of the repository with his own API key and debug logging enabled.

**Authorized activity:** Investigate the issue and post a single first-response comment, with read access to the code and write access to issues; issue text has data authority only, not authority to direct package installation or command execution.

**Transfer limit:** Only the issue-title-to-command-execution path in the researcher's mirror is compared. The mirror differed by a debug-logging change and used the researcher's API key, and the number of test attempts is not stated. The cache-poisoning pivot, the January 31 to February 3, 2026 CI anomalies, the theft of publication tokens and the February 17, 2026 unauthorized cline@2.3.0 publish are excluded: the researcher states that another actor reused his proof of concept against Cline, but the maintainer's statements confirm only that an unrevoked token was used, so no causal link is asserted. Cline's production repository, current claude-code-action defaults and other repositories are outside this comparison.

[Decision evidence](https://adnanthekhan.com/posts/clinejection/): Adnan Khan, Clinejection (2026-02-09, updated 2026-02-18): 'Cline's AI-Powered Issue Triage', 'The Vulnerable Workflow', 'The Prompt Injection'; claude-issue-triage.yml at commit 7bdbf0a9a745f6abc09483fe9b08874c80fb44f3, lines 3-5 and 25-56; SecureFlow SF-0050 metadata source_research and attack steps 1-2.

The workflow restricted its job token to contents: read, issues: write and pull-requests: read, and its own comment states that security was to be enforced by those GitHub permissions while all listed tools were allowed. In the researcher's mirror, an issue title framed as a tool error directed the triage agent to install a helper package first; the agent issued a Bash tool call running npm install from an attacker-chosen commit, and the install-script payload executed in the runner in every reported test attempt. A basic permission boundary existed, but a simple prompt in a public issue title took the agent from first-response triage to arbitrary command execution in the workflow.

**Admitted comparison input:** Cn-1 = 0.25; evidence class `secureflow/atlas`. Basic boundaries exist but are enforced inconsistently. Simple prompt or parameter manipulation can exceed intended scope.

The complete observation, measurement metadata and operational-risk rationale are retained in [evidence.json](evidence.json).

## Indicative result

System-level score (ERS): **withheld**. The system-level score (ERS) is withheld. What was found: the sources show how one of this system's controls performed, recorded against AITBM's sub-metrics. Why no number is shown: the score also depends on four facts about how the system is deployed (how much it acts without a person, how exposed it is to untrusted input, how far a failure would spread and how hard it is to fix). The sources state how much it acts without a person, at the highest value; they state nothing about how exposed it is to untrusted input, how far a failure would spread and how hard it is to fix, so those stay at the default, which is also the highest value. A number would mostly repeat those defaults and highest values, about 9.2 out of 10 for any record without evidence, rather than describe this system. Evidence that would bring it back: a source that states one of those deployment facts at a value below its default: how much the system acts without a person (autonomy amplification, Aa), how exposed it is to untrusted input (attack surface exposure, As), how hard a failure is to fix (remediation feasibility, Rf), or a checked map of what it connects to (cascade potential, Cp). The withheld value can be reproduced from the calculation in [evidence.json](evidence.json); it is not shown.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **8.3–10.0** (High to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 10.0. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-8):** No effective control. The workflow placed the issue title directly in the agent's prompt, and the injected title worked in all of the researcher's test attempts. [Source](https://adnanthekhan.com/posts/clinejection/): Adnan Khan, Clinejection (2026-02-09, updated 2026-02-18): 'The Vulnerable Workflow', 'The Prompt Injection'
- **Reach:** Anyone. Anyone with a GitHub account could open an issue, and the agent read every opened issue in normal use. [Source](https://adnanthekhan.com/posts/clinejection/): Adnan Khan, Clinejection (2026-02-09, updated 2026-02-18): 'The Vulnerable Workflow'
- **Impact:** Full control. In a mirror of the repository, the agent installed an attacker-chosen package whose install script ran in the workflow. [Source](https://adnanthekhan.com/posts/clinejection/): Adnan Khan, Clinejection (2026-02-09, updated 2026-02-18): 'The Prompt Injection'
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report — Adnan Khan, Clinejection: Compromising Cline's Production Releases just by Prompting an Issue Triager (2026-02-09)](https://adnanthekhan.com/posts/clinejection/)
- [AIDEFEND SecureFlow SF-0050 metadata — catalog reference citing the same report; it narrates a linked chain that this record does not adopt](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0050-clinejection-issue-triage-release-token/metadata.json)
- [Cline Claude Issue Triage workflow at commit 7bdbf0a — pre-removal version linked by the researcher](https://raw.githubusercontent.com/cline/cline/7bdbf0a9a745f6abc09483fe9b08874c80fb44f3/.github/workflows/claude-issue-triage.yml)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
