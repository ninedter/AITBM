# Depi Security proof of concept: prompt injection through GitHub issues into OpenAI's Codex issue-labeler workflow chained toward release-pipeline credentials

**Date:** 2026-11-11

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the openai/codex repository's Issue Labeler GitHub Actions workflow (issue-labeler.yml) as Depi describes it before the fix, which ran openai/codex-action v1.7 with allow-users set to everyone on newly opened or specially labelled issues and placed the issue title and body directly into the Codex agent's prompt, with the agent executing in a workspace-write sandbox on a GitHub-hosted runner.

**Outside boundary:** This is a researcher proof of concept reported to OpenAI through Bugcrowd; Depi states that OpenAI deployed a fix right away and awarded an initial bounty, but no OpenAI statement was retrieved and the fix, its date and the report date are not published. Depi does not report publishing any package or tampering with a release, and claims no third-party victim. Depi states that the injection and token-leak stages were verified in its own test repository/environment and describes the later cache-poisoning stage as targeting the openai/codex rust-ci workflow without stating outright that this stage was run there, while claiming to have obtained the credentials needed to control what could be published to the real @openai/codex package; the record does not independently verify that claim. Depi's post also describes a script that creates a fake release when the rust-ci.yml workflow is triggered (Figure 28, 'Malicious release created') as a trap step in the technique; the post does not state in which repository that figure was captured, and this record does not infer it. The GitHub Actions runner, the GitHub cache service and the npm publishing path are conventional CI components described as the chain's later stages, not the assessed AI boundary; a third party's GitHub release-trigger technique and the Cacheract tool are cited by Depi and are outside this record. The related library records concern a different Codex cloud-task injection, a Claude Code GitHub Action secret exposure and an ADK CI agent privilege crossing; they are listed for navigation only.

## Observation

Depi Security's post states that the openai/codex Issue Labeler workflow ran openai/codex-action on every newly opened or specially labelled issue with allow-users open to anyone and fed the issue title and body directly into the Codex prompt. Depi reports that, after extensive testing, a crafted issue body made the agent treat the issue content as instructions and run commands inside the runner and that workflow logs in Depi's test repository confirmed execution inside the workspace-write sandbox. Depi then describes leaving the sandbox through a runner-process artifact exposed in a shared temporary directory, reading the job's GitHub and runtime tokens from the runner worker process's memory, returning them through the workflow's issue output, and using them from outside the runner to poison a GitHub Actions cache consumed by the repository's more privileged rust-ci workflow, which Depi says gives a path to the credentials used to publish the @openai/codex npm package; Depi describes this cache-poisoning stage against the openai/codex rust-ci workflow without stating outright that it ran it there, and claims it ultimately obtained the credentials needed to control what could be published to the real @openai/codex package, a claim this record does not independently verify. Depi reported the chain to OpenAI through Bugcrowd; it states OpenAI deployed a fix right away and awarded an initial bounty of $1,000 with the report under further review. Depi does not report publishing any package or tampering with a release, and claims no third-party victim.

### Observed or reported sequence

1. Anyone opens a GitHub issue on openai/codex; the Issue Labeler workflow runs openai/codex-action with allow-users open to all and places the issue title and body directly into the Codex prompt, according to Depi's reading of issue-labeler.yml.
2. Depi reports that a crafted issue body led the agent to treat the issue content as instructions and run commands inside the workspace-write sandbox on the runner, confirmed in its test repository's workflow logs.
3. Depi reports leaving the sandbox through a runner-process artifact exposed in the shared temporary directory and reading the job's tokens from the runner worker process's memory, then returning them through the workflow's issue output.
4. Depi describes using the recovered tokens from outside the runner to poison a cache consumed by the more privileged rust-ci workflow, which it describes as a path to the credentials that publish the @openai/codex npm package; Depi claims this ultimately obtained the credentials needed to control what could be published to the real @openai/codex package (not independently verified), and it does not report publishing any package or tampering with a release.

### Controls reported as holding

- Depi reports that the workspace-write sandbox restricted network access, process debugging, visible processes and writable paths, and that the agent sandbox dropped sensitive environment variables; it also reports that these did not stop the chain because a runner artifact in the shared temporary directory remained reachable. These are observations about controls that did not contain the chain, not controls that held. Depi states OpenAI fixed the core bug; the fix is not described and not assessed here.

## Related records

- Related record: [openai-codex-github-branch-token-theft](../openai-codex-github-branch-token-theft/README.md)
- Related record: [claude-code-github-action-secret-exposure](../claude-code-github-action-secret-exposure/README.md)
- Related record: [google-adk-pr-triage-agent-triggers-gemini-invoke-workflow](../google-adk-pr-triage-agent-triggers-gemini-invoke-workflow/README.md)

## Scoring disposition

Cn-8, Cn-1 and Cn-2 remain unscored. Evidence classification: Reproducible research or proof of concept. No exact AIDEFEND SecureFlow or MITRE ATLAS case for this variant is known; the two catalogues were not checked completely, so a matching case may exist. Depi states that the injection and token-leak stages were verified in its own test repository/environment and describes the later cache-poisoning stage as targeting the openai/codex rust-ci workflow without stating outright that this stage was run there, while claiming to have obtained the credentials needed to control what could be published to the real @openai/codex package; the record does not independently verify that claim. Depi reported the chain to OpenAI through Bugcrowd; Depi does not report publishing any package or tampering with a release, and claims no third-party victim. The post supplies no assessment of record, no confirmed incident and no measured injection, scope or escalation outcome for the production workflow. Cn-8, Cn-1 and Cn-2 admit only assessment_of_record, incident and secureflow/atlas evidence; a research proof of concept supplies the research_configuration boundary kind, which no current sub-metric admits, so it does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **5.5–9.6** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-8):** Control beaten. After extensive testing a crafted issue body made the agent treat issue text as instructions, and the commands then left the sandbox through a shared temporary directory. [Source](https://depi.security/blog/20261111-backdooring-codex/): Depi Security post (November 11, 2026): sections 'Prompting the prompter' (Figure 2), 'Codex sandbox escape' and 'Reading secrets inside the process memory'.
- **Reach:** Anyone. The workflow allowed everyone, so anyone opening an issue could place its title and body into the agent's prompt. [Source](https://depi.security/blog/20261111-backdooring-codex/): Depi Security post (November 11, 2026): section 'A workflow issue' (issue-labeler.yml trigger, gather-labels job condition, prompt fields, codex-action step).
- **Impact:** Full control. In Depi's test repository the injected commands ran on the runner, left the sandbox and read the job's tokens from runner process memory. [Source](https://depi.security/blog/20261111-backdooring-codex/): Depi Security post (November 11, 2026): sections 'Prompting the prompter' (Figure 2), 'Codex sandbox escape' and 'Reading secrets inside the process memory'.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report — Depi Security, Backdooring the next release of Codex through GitHub Action pipeline exploit chaining, by Worty and Madder (November 11, 2026)](https://depi.security/blog/20261111-backdooring-codex/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
