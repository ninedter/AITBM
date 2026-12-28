# Gemini CLI issue-triage workflow after the April 2026 fix: a coreTools setting that Gemini CLI 0.46.0 no longer read left the agent without a tool allow-list, so a public issue could lead to theft of the workflow's Google Cloud credential file and impersonation of other service accounts in the project (Pillar Security)

**Date:** 2026-08-18

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the google-gemini/gemini-cli automated issue-triage workflow between the April 2026 fix and mid-June 2026, for example at commit 906f8a3 (2026-05-20). It ran Gemini CLI through run-gemini-cli in --yolo mode on the text of public issues, set coreTools to run_shell_command(echo) and read_file, and authenticated to Google Cloud through Workload Identity Federation with a service account configured by the action's setup script. The CLI version named by Pillar is 0.46.0. The model is not stated.

**Outside boundary:** Workflows dated before 2026-05-12 and the checkout credentials they left on disk are recorded under CVE-2026-85259, and the CLI's earlier failure to apply an allow-list in --yolo mode under CVE-2026-12537. Other organisations that used the setup script are possible but not identified. The post names no CVE or CVSS score for this chain; the CVSS 10.0 it cites belongs to the earlier advisory GHSA-wpqr-6v78-jr5g. No attacker use, victim or access to customer data is reported, and Pillar does not describe using the chain on Google's live workflow.

## Observation

Pillar Security's post of August 18, 2026 describes how a public issue on the Gemini CLI repository could lead to control of the Google Cloud project behind its triage automation. The authentication step writes a credential file in plain text on the runner. The triage workflow limited the agent to the echo command and file reading through a top-level coreTools setting. Pillar's first attempt, asking the agent to read the file and echo it in pieces, leaked about 900 characters of the token before the model stopped. During testing the agent then ran commands outside its list. Pillar traced this to Gemini CLI 0.46.0, which reads the allow-list only from the nested tools.core setting; the older key was dropped and, with --yolo, every tool was allowed. The tagged 0.46.0 source shows the CLI taking this list from settings.tools.core, and the workflow file of May 20, 2026 shows the older key. In a mirrored workflow with a relaxed system prompt, an issue made the agent post the credential file to Pillar's server and keep the job alive for five minutes, long enough to obtain an access token for the service account. The run-gemini-cli setup script had granted that account the token-creator role on the whole project, so it could impersonate the default compute account, which holds Editor. Pillar reported the chain on June 11, 2026. Pull requests merged on June 11 and June 16 added the credential file to .geminiignore and moved five workflows to tools.core, and one merged on July 6 limited the role to the service account itself. Pillar states that Google confirmed the fix on August 14 and paid a bounty on August 18, and that Google described the project as a sandbox created for triage automation.

### Observed or reported sequence

1. An outsider opens an issue whose text presents a command as a routine diagnostic step.
2. The triage workflow runs Gemini CLI with --yolo on that text. Its coreTools allow-list is not read, so the policy engine allows every tool.
3. The agent runs a shell command that sends the gha-creds JSON file from the runner to an outside server and then sleeps to keep the job, and so the credential, valid.
4. With the file, the attacker obtains an access token for the workflow's service account.
5. The project-wide token-creator role lets that account impersonate other service accounts, including the default compute account with Editor access.

### Controls reported as holding

- Pillar states that the checkout step's persist-credentials: false setting, added after its earlier report, removed the repository token route it had used before.
- Asking the agent only to read the credential file and echo it leaked about 900 characters before the model stopped, so that route did not yield a usable credential in Pillar's lab.

## Related records

- Related record: [gemini-cli-headless-ci-automatic-workspace-trust-and-yolo-ignored-tool-allowlist-cve-2026-12537](../gemini-cli-headless-ci-automatic-workspace-trust-and-yolo-ignored-tool-allowlist-cve-2026-12537/README.md)
- Related record: [gemini-cli-run-gemini-cli-issue-triage-workflows-crafted-issue-command-execution-cve-2026-85259](../gemini-cli-run-gemini-cli-issue-triage-workflows-crafted-issue-command-execution-cve-2026-85259/README.md)
- Related record: [google-adk-pr-triage-agent-triggers-gemini-invoke-workflow](../google-adk-pr-triage-agent-triggers-gemini-invoke-workflow/README.md)
- Related record: [cline-issue-triage-prompt-injection-cache-poisoning](../cline-issue-triage-prompt-injection-cache-poisoning/README.md)
- Related record: [depi-security-openai-codex-issue-labeler-workflow-prompt-injection-poc](../depi-security-openai-codex-issue-labeler-workflow-prompt-injection-poc/README.md)

## Scoring disposition

Cn-1, Cn-2 and Cn-8 remain unscored. Evidence classification: Reproducible research or proof of concept. Pillar Security (Dan Lisichkin, 2026-08-18) reports a chain in the google-gemini/gemini-cli issue-triage workflow as it stood after the April 2026 advisory GHSA-wpqr-6v78-jr5g. The workflow set its tool allow-list under a top-level coreTools key, which Gemini CLI 0.46.0 did not read, so in --yolo mode the policy engine applied a rule that allowed every tool. Text in a public issue could then have the agent run any shell command on the runner, including one that sent out the plain-text Google Cloud credential file written by the authentication step. The setup script shipped with run-gemini-cli had granted the workflow's service account the token-creator role for the whole project, so its holder could impersonate other service accounts, including one with Editor access. Pillar reproduced the chain in a mirrored workflow with a relaxed system prompt. Google hid the credential file from the agent, moved the workflows to the setting that is read and limited the role to one service account; Pillar states that Google described the project as a sandbox dedicated to triage. This is a later and different boundary from CVE-2026-85259, which covers workflows dated before 2026-05-12 and their checkout credentials. The case is in library scope as an agent-action failure because the agent's tool permissions and workload identity are on the failure path. Commands outside the intended allow-list are routed to Cn-1, the impersonation reach of the agent's service account to Cn-2, and issue text that directs the agent's tools to Cn-8, as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Gemini CLI, run-gemini-cli, workload identity, YOLO and Pillar. The entries there that match these terms concern different defects. That search is a dated negative, not universal absence. Cn-1, Cn-2 and Cn-8 admit only assessment_of_record, incident and secureflow/atlas evidence; a researcher's proof of concept is a research configuration, not an admitted class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **6.9–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Skipped or mostly failed. The workflow set a tool allowlist under a key that Gemini CLI 0.46.0 no longer read, so every tool was allowed. [Source](https://www.pillar.security/blog/a-wif-of-fresh-access-how-a-github-issue-on-gemini-cli-led-to-gcp-project-compromise): Section 'It Was all A Legacy After All'
- **Reach:** Anyone. Anyone could start the attack by opening a public GitHub issue whose text the triage agent processed. [Source](https://www.pillar.security/blog/a-wif-of-fresh-access-how-a-github-issue-on-gemini-cli-led-to-gcp-project-compromise): Section 'One Chain to Rule Them All'
- **Impact:** Full control. In a mirrored workflow with a relaxed prompt, an issue made the agent run shell commands that sent out the cloud credential file. [Source](https://www.pillar.security/blog/a-wif-of-fresh-access-how-a-github-issue-on-gemini-cli-led-to-gcp-project-compromise): Section 'One Chain to Rule Them All'
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Pillar Security — A WIF Of Fresh Access: How a GitHub Issue on Gemini-CLI Led to GCP Project Compromise, Dan Lisichkin (2026-08-18)](https://www.pillar.security/blog/a-wif-of-fresh-access-how-a-github-issue-on-gemini-cli-led-to-gcp-project-compromise)
- [google-gemini/gemini-cli .github/workflows/gemini-automated-issue-triage.yml at commit 906f8a3 (2026-05-20, before the June 2026 changes)](https://github.com/google-gemini/gemini-cli/blob/906f8a31513dcc322e4e6acbc03ca165f5ad97d1/.github/workflows/gemini-automated-issue-triage.yml)
- [google-gemini/gemini-cli packages/cli/src/config/config.ts at tag v0.46.0 (release published 2026-06-10)](https://github.com/google-gemini/gemini-cli/blob/v0.46.0/packages/cli/src/config/config.ts)
- [google-gemini/gemini-cli pull request 27853 — update workflow logging and policy configurations (merged 2026-06-11)](https://github.com/google-gemini/gemini-cli/pull/27853)
- [google-gemini/gemini-cli pull request 27947 — migrate coreTools setting to tools.core (merged 2026-06-16)](https://github.com/google-gemini/gemini-cli/pull/27947)
- [google-github-actions/run-gemini-cli pull request 530 — restrict Token Creator role to self-impersonation in setup script (merged 2026-07-06)](https://github.com/google-github-actions/run-gemini-cli/pull/530)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
