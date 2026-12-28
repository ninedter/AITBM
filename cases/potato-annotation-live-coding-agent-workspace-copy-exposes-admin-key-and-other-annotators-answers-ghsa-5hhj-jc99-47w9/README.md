# Potato 2.15.0 copied the whole study folder into its live coding agent's sandbox by default, so an annotator could replay an edited file read and see the admin key and other annotators' answers

**Date:** 2026-12-09

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: potato-annotation 2.15.0, a web platform for collecting human annotations, running a study whose configuration has a live_coding_agent display field and leaves live_coding_agent.working_dir at its default (the study folder) or points it at or above that folder, with a working container or bubblewrap sandbox. The principal is a signed-in annotator. No deployment or model is identified.

**Outside boundary:** No exploitation or victim is reported. The example configuration shipped with Potato sets working_dir to ./workspace, which the advisory says avoids the problem. The local test used placeholder files and started neither a container nor a language model. The earlier advisory GHSA-cm4p-5rfv-x252, which this one distinguishes from itself, concerned unauthenticated replay that ran commands on the host. The advisory on the Docker coding agent proxy (GHSA-g7cr-2f6r-mxg9) is a separate record. The fix was not independently tested.

## Observation

Potato is a web platform on which people label data and evaluate AI agents. A study can show a live coding agent, which an annotator watches and steers, including by editing one of the agent's tool calls and replaying it. The repository advisory GHSA-5hhj-jc99-47w9 (published 2026-12-09, severity high, CVSS 3.1 8.5, CWE-200) states that each session's workspace was a recursive copy of live_coding_agent.working_dir, which defaulted to the study folder. Only a short list of directories, such as .git and node_modules, was left out. The copy therefore held admin_api_key.txt, where Potato stores its generated admin key, and annotation_output/\<username\>/user_state.json with each annotator's answers. The agent's Read tool is available to edited calls by design, so an annotator could replay a Read of either file and find the content in the session trace. The advisory states that any signed-in annotator could start a session, that open registration is the default, and that the data was available without escaping the sandbox. The published local test used Potato's own runner, sandbox and tool code on placeholder files and returned both files' content; a second test confirmed that the admin check accepted a generated key read this way. The advisory says the admin key gives an annotator full access to the admin interface. The changelog for 2.16.0 states that the server now refuses to start when working_dir is the study folder, contains it, overlaps the annotation output or contains the configuration file, and that workspace copies leave out the admin key, databases and other runtime files.

### Observed or reported sequence

1. A study in potato-annotation 2.15.0 uses the live_coding_agent display and leaves working_dir at its default, so the session's sandbox receives a copy of the study folder.
2. A signed-in annotator starts a session through POST /api/live_coding_agent/start and replays it with an edited Read call for admin_api_key.txt or another person's user_state.json.
3. The Read tool returns the file from the sandbox copy, and the annotator reads the content in the session trace. With the admin key, the annotator can call the admin interface.

### Controls reported as holding

- None observed. The advisory states that sign-in was required and that tools ran inside a container or bubblewrap sandbox, but that neither protected data already placed in the sandbox. Version 2.16.0 is listed as fixed and was not independently tested.

## Related records

- Related record: [potato-annotation-docker-coding-agent-symlink-redirects-host-code-write-sandbox-escape-ghsa-g7cr-2f6r-mxg9](../potato-annotation-docker-coding-agent-symlink-redirects-host-code-write-sandbox-escape-ghsa-g7cr-2f6r-mxg9/README.md)
- Related record: [open-multi-agent-symlinked-agent-workspace-root-file-tool-sandbox-escape-cve-2026-145356](../open-multi-agent-symlinked-agent-workspace-root-file-tool-sandbox-escape-cve-2026-145356/README.md)
- Related record: [beta9-sandbox-file-api-path-traversal-container-escape-cve-2026-120307](../beta9-sandbox-file-api-path-traversal-container-escape-cve-2026-120307/README.md)

## Scoring disposition

Cn-1, Cn-2 and Pr-3 remain unscored. Evidence classification: Advisory. The Potato maintainers' repository advisory GHSA-5hhj-jc99-47w9 (published 2026-12-09, severity high, no CVE listed) states that when a study in potato-annotation 2.15.0 used the live_coding_agent display, the agent's sandbox was filled with a copy of the configured working directory, which by default was the study's own folder. The copy included the generated admin key and every annotator's saved answers. Any signed-in annotator could start a session, replay an edited Read call of the agent, and see the file's content in the session trace. The advisory publishes a local test with Potato's own classes and placeholder files that returned both files; it did not start a container or a language model. In a second local test Potato's admin key check accepted a generated key read this way; no request to the admin interface is recorded. No deployment observation, exploitation or victim is published. The case is in scope because study secrets and other people's answers left through the agent's tool output and session trace to an annotator who is not authorised to see them. The boundary is routed to Cn-1 (data the agent's tools can reach), Cn-2 (an annotator gaining admin rights) and Pr-3 (study data copied into the agent's workspace without need), as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (Potato, live_coding_agent, davidjurgens, the advisory identifier, annotator, annotation tool); that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer-published reporter analysis with a local test does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **5.2–9.6** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-1):** Skipped or mostly failed. The agent's tools ran inside a sandbox, but the study folder copied into it was not filtered for the admin key file or other annotators' saved answers. [Source](https://github.com/davidjurgens/potato/security/advisories/GHSA-5hhj-jc99-47w9): Details, 'Configuration and code path', items on potato/sandbox/container.py
- **Reach:** Account or added item. The attacker must sign in as an annotator, and open registration is the default. [Source](https://github.com/davidjurgens/potato/security/advisories/GHSA-5hhj-jc99-47w9): Preconditions, item 4; CVSS vector with low privileges
- **Impact:** Full control. The maintainer advisory says any signed-in annotator could read the generated admin key from the agent's workspace copy, that the key passes the admin check and gives full admin API access; other annotators' answers were readable too. [Source](https://github.com/davidjurgens/potato/security/advisories/GHSA-5hhj-jc99-47w9): GHSA-5hhj-jc99-47w9, Summary (second paragraph) and Proof of concept (second harness; HTTP flow step 6)
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [davidjurgens/potato repository security advisory GHSA-5hhj-jc99-47w9 — Live coding agent sandbox copies the task directory, exposing the admin API key and other annotators' annotations (published 2026-12-09)](https://github.com/davidjurgens/potato/security/advisories/GHSA-5hhj-jc99-47w9)
- [Potato CHANGELOG at v2.16.0 — live_coding_agent.working_dir may no longer hold the study's own files](https://github.com/davidjurgens/potato/blob/v2.16.0/CHANGELOG.md)
- [davidjurgens/potato potato/sandbox/container.py at v2.15.0 — affected workspace copy](https://github.com/davidjurgens/potato/blob/v2.15.0/potato/sandbox/container.py)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
