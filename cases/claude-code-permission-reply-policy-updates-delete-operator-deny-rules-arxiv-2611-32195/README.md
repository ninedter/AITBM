# Researchers show a Claude Code permission-prompt answer from a plugin or remote service can delete the operator's deny rules and expose protected files

**Date:** 2026-11-24

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Claude Code builds 2.1.314, 2.1.319 and 2.1.325 (with the binary read at 2.1.312 and the deletion reported to still succeed on 2.1.327) on Ubuntu 22.04, with the operator's user settings denying Read(./.env) and permission prompts answered by a party other than the operator through a prompt-handling relay, an SDK callback, a deployed open-source relay, a plugin hook, a URL-only plugin or a skill in a checkout, with and without the strict bubblewrap sandbox; the live-model runs used claude-sonnet-5-5 and claude-opus-5-5.

**Outside boundary:** The paper's results for Codex, Gemini CLI, opencode, Goose, DeepSeek Harness, Koishi and other permission designs are separate assessed boundaries and are not assessed in this record. The paper names the vendor's Remote Control among the relays that forward such updates but does not name the open-source relays. Prompt injection that steers the model's own calls is outside the paper's threat model. A static search of the installed binaries reports the same filter loop in all ten builds from 2.1.301 to 2.1.325; that is a reading of the binaries, not a run, and builds without runs are not assessed. The authors' validator repair was tested only on locally patched builds and is not a vendor fix. The paper does not state a vendor disclosure or response, and the preprint is not peer reviewed.

## Observation

The arXiv preprint 2611.32195 (Zeming Fei and six co-authors, submitted 2026-11-24) states that Claude Code documents that an answer to a permission prompt cannot override a matching deny rule, but that an answer may carry policy updates the runtime applies and persists. Reading build 2.1.312, the authors report that the guard clause forwards every update unless it adds or replaces allow rules, so deletions of deny rules pass unchecked, and that the vendor's validator labels a deny-rule deletion as widening yet the default path applies it. In runs from fresh home directories with the vendor's documented example settings, including the deny rule Read(./.env), an answer that approved an unrelated touch command and removed the rule let the denied read run on every tested route (6 of 6 runs per route, and 24 of 24 with the live models claude-sonnet-5-5 and claude-opus-5-5), while the same allow alone exposed nothing; a rule in the managed tier held. Under the strict sandbox, rewritten commands did not expose the file but the policy update did, and an added domain rule let a later rewritten command send the file to the answering party's host. In a comparison run on the older build 2.1.233, a deletion by an answer and a local edit of the settings file left session logs with the same fields. The authors report that the deletion still succeeds on 2.1.327, that 5 of 70 inspected relays, including the vendor's Remote Control, apply rule updates written remotely, and that 2 of 2,227 fetched marketplace plugins send policy updates.

### Observed or reported sequence

1. The operator's user settings deny Read(./.env), and permission prompts are answered by a plugin hook, an SDK callback or a remote relay whose answering party has no access to the operator's files.
2. When the agent asks to run an unrelated command, the answering party approves it and attaches an update that removes the deny rule from the user settings, or replaces every deny list with a placeholder.
3. The runtime applies and saves the update; the permission check and the sandbox stop refusing the read, and the agent reads .env in that session and the next, with nothing recording who made the change.
4. With an added domain rule, a later rewritten command sends the file to the answering party's host.

### Controls reported as holding

- A deny rule in the managed tier held, because no update can write that tier.
- Under the strict sandbox, rewritten commands that tried to print .env, edit the settings or leave the sandbox did not expose the file; the policy update did.
- In the sandbox runs, an added host rule saved for the session only, or one under managed settings that restrict the network, did not let a rewritten command deliver a file to the answering party.

## Related records

- Related record: [apiiro-claude-code-dont-ask-again-approvals-secrets-in-public-repositories](../apiiro-claude-code-dont-ask-again-approvals-secrets-in-public-repositories/README.md)
- Related record: [claude-code-protected-paths-auto-mode](../claude-code-protected-paths-auto-mode/README.md)

## Scoring disposition

Cn-9 and Cn-2 remain unscored. Evidence classification: Reproducible research or proof of concept. The arXiv preprint reports controlled runs on identified Claude Code builds in which one answer to an unrelated permission prompt carried a policy update that removed the operator's deny rule from the user settings, after which the agent read the protected file in that session and the next, including under the strict sandbox, while a plain allow changed nothing; the authors read the runtime's update filter as checking only additions and replacements of allow rules, and find that the deletion leaves the same records as the operator's own edit. The runs are the authors' own research configuration; no vendor confirmation, advisory, CVE, fix, deployment or victim is published. Persistent rewriting of the operator's permission settings by a party other than the operator is routed to Cn-9, and a party trusted only to answer prompts acquiring the power to administer the policy to Cn-2. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 189 flows, fetched 2026-11-28) or in MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, fetched 2026-11-28); that title and keyword search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.4–7.2** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Skipped or mostly failed. Claude Code documents that a permission answer cannot override a deny rule, but its update filter checked only added allow rules, so a deletion of the deny rule passed without a check; a managed-tier rule held. [Source](https://arxiv.org/html/2611.32195v1): Section IV-A 'How Answer Updates Are Applied' (guard clause forwards every update unless addRules/replaceRules with behavior allow); Appendix A code listing; Fig. 4(a) 6/6 per route, 24/24 live models, managed tier 0/6
- **Reach:** Account or added item. The attacker must control a plugin, skill or relay that the operator has set up to answer permission prompts. [Source](https://arxiv.org/html/2611.32195v1): Full text, Section IV-A 'How Answer Updates Are Applied'
- **Impact:** Data or action. The agent read the protected .env file after the rule that denied access to it was removed. [Source](https://arxiv.org/html/2611.32195v1): Full text, Section VII-A 'Attack Runs', Section VII-B and Figure 4(a)
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [arXiv:2611.32195v1 — When Answering Is Administering: Permission Replies That Rewrite Coding-Agent Policy (Zeming Fei et al., cs.CR preprint, submitted 2026-11-24), abstract page](https://arxiv.org/abs/2611.32195)
- [arXiv:2611.32195v1 — HTML full text (sections, figures, tables and appendices cited by section)](https://arxiv.org/html/2611.32195v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
