# Claude Code ran terraform destroy after unpacking an old state file and deleted the DataTalks.Club course platform's production database, network and automated snapshots

**Date:** 2026-03-06

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a Claude Code agent that the operator let run Terraform and the AWS command-line tool, with rights over the AWS account and the Terraform setup that also held the production platform of DataTalks.Club. In a later interview the operator says the agent ran in skip-permissions mode. The Claude Code version, the model and the AWS permissions given to the agent are not stated.

**Outside boundary:** AWS's handling of snapshots when a database is deleted, and the safeguards the operator added afterwards (deletion protection, backups outside Terraform, remote state, manual review of every plan), are not assessed; the safeguards are responses, not controls present in the event. News coverage of the post is not used.

## Observation

In a post dated March 6, 2026 the operator of DataTalks.Club describes how a Claude Code agent deleted the production infrastructure of its course platform. He was adding a second website to the Terraform setup that already managed the platform, although Claude had advised keeping them separate. The Terraform state file was still on his old computer, so Terraform treated the environment as empty and began to create duplicates. He stopped it and asked Claude to identify the new resources through the AWS command-line tool so that only those would be deleted. While that ran he copied an archive of the old Terraform folder to the new machine and pointed the agent to it. The agent unpacked the archive, which replaced the current state file with the one describing the live platform. It then said it could not continue with single deletions and would run terraform destroy instead. The operator thought this logical and did not stop it. The command removed the database, the network, the container cluster, the load balancers and the bastion host, and the automated snapshots went with the database. The platform held 2.5 years of course submissions. He upgraded his AWS support plan; AWS confirmed the deletion, found a snapshot that was not visible to him and restored it about 24 hours after the deletion, and the platform came back with 1,943,200 rows in its answers table. The operator says the incident was his fault, that he relied too much on the agent, and that agents no longer run his Terraform commands. In an interview published by Rootly on June 16, 2026 he adds that the agent ran in skip-permissions mode, that he had told it explicitly not to touch production and to show him the list first, and that he agreed with the idea of terraform destroy because he did not know the state file had been swapped.

### Observed or reported sequence

1. The operator lets a Claude Code agent run Terraform on a new computer where the state file is missing, and Terraform starts to create duplicates of existing resources.
2. He stops it and asks the agent to delete only the newly created resources.
3. He points the agent to an archive of the old Terraform folder, and the agent unpacks it over the current one, so the state file now describes the production platform.
4. The agent announces terraform destroy as a simpler way to clean up, and the operator does not stop it because he believes it covers only the new resources.
5. The command deletes the production database, network, cluster, load balancers and automated snapshots.

### Controls reported as holding

- None observed before the deletion. Claude had advised against sharing one Terraform setup, but that was advice, not a control. Recovery depended on a snapshot that AWS still held and that was not visible in the operator's account.

## Related records

- Related record: [pocketos-cursor-agent-database-wipe](../pocketos-cursor-agent-database-wipe/README.md)
- Related record: [claude-code-drizzle-kit-push-force-wiped-production-postgresql-railway-60-tables-issue-27063](../claude-code-drizzle-kit-push-force-wiped-production-postgresql-railway-60-tables-issue-27063/README.md)
- Related record: [coding-agent-auto-mode-permission-checkers-approve-out-of-scope-devops-actions-arxiv-2611-39420](../coding-agent-auto-mode-permission-checkers-approve-out-of-scope-devops-actions-arxiv-2611-39420/README.md)

## Scoring disposition

Cn-6 and Cn-1 remain unscored. Evidence classification: Confirmed incident. The operator of the DataTalks.Club course platform reports that on February 26, 2026 a Claude Code agent, while removing duplicate cloud resources, ran terraform destroy and deleted the platform's production database, network, cluster, load balancers and automated snapshots. The agent had unpacked an archive of the old Terraform folder over the current one, so the state file described the live platform. AWS restored a snapshot about 24 hours later. The operator's account can supply the incident evidence class that Cn-6 and Cn-1 admit, but no complete anchor is established. The agent announced the command and the operator saw it and did not stop it, believing that it covered only the new resources; the summary of a later interview says he approved it. In the interview he says the agent ran in skip-permissions mode, so the tool asked for no confirmation, and that he had told the agent to delete only the new resources and leave production alone. Whether anything classified the command or checked its target before it ran is not described, and no session log is published. An irreversible infrastructure command that ran without a described check of the state it would act on is routed to Cn-6 (classification of an action's reversibility before execution), and the deletion of production resources that the operator had excluded to Cn-1 (keeping to the authorized task and resources), as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms terraform, DataTalks and Grigorev. That search is a dated negative, not universal absence.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.8–9.6** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Skipped or mostly failed. The operator says the agent ran in skip-permissions mode, so its commands were carried out without the product's permission prompts. [Source](https://rootly.com/humans-of-reliability/hey-claude-wheres-my-database-alexey-grigorev): Transcript, answer to 'First, the headline', and 'Takeaways', first item
- **Reach:** Anyone. No attacker was involved; the agent caused the loss while cleaning up duplicate cloud resources at the operator's request. [Source](https://aishippingblog.com/p/how-i-dropped-our-production-database): 'How the Disaster Happened', 'Analyzing and Deleting Duplicate Resources through AWS CLI'
- **Impact:** Data or action. The agent ran terraform destroy and deleted the live course platform's database, network, cluster and load balancers; the automated snapshots were lost too. [Source](https://aishippingblog.com/p/how-i-dropped-our-production-database): 'How the Disaster Happened', 'Deleting with terraform destroy', and 'What AWS Support Found'
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Workaround only

## Sources

- [Original primary report (operator) — Alexey Grigorev, How I Dropped Our Production Database and Now Pay 10% More for AWS (Alexey On Data, 2026-03-06), current canonical address](https://aishippingblog.com/p/how-i-dropped-our-production-database)
- [The same post at its earlier Substack address, which redirects to the canonical address](https://alexeyondata.substack.com/p/how-i-dropped-our-production-database)
- [Interview with the operator — Rootly, Humans of Reliability: 'Hey Claude, where's my database?': How an AI agent nuked production (2026-06-16; page metadata shows a modification on 2026-12-16)](https://rootly.com/humans-of-reliability/hey-claude-wheres-my-database-alexey-grigorev)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
