# Potato up to 2.16.3: code run by its Docker coding agent could leave a symbolic link in the shared workspace, and the server then wrote the next step's code over a file on the host

**Date:** 2026-12-19

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: potato-annotation up to 2.16.3, a web platform for collecting human annotations, running a study with agent_proxy type docker_coding and a local Docker daemon, in which a language model plans Python or shell steps that run in a container. The principal is a signed-in annotator who chats with the agent, or untrusted code that the model produces. No deployment or model is identified.

**Outside boundary:** No run output, exploitation or victim is published. The subprocess_coding agent is documented as not being a security boundary and is outside this record. The advisory also notes that container code could leave a named pipe in place of the file and block the server's next write; that availability effect is not assessed separately. The live coding agent's workspace copy (GHSA-5hhj-jc99-47w9) is a separate record. The fix was not independently tested.

## Observation

Potato is a web platform on which people label data and evaluate AI agents. With the docker_coding agent, an annotator chats with a coding agent whose steps run in a Docker container; the documentation says to use it 'for anything you do not trust'. The repository advisory GHSA-g7cr-2f6r-mxg9 (published 2026-12-19, severity high, CVSS 3.1 8.5, CWE-59 and CWE-653) states that the server created one workspace for each chat session, mounted it writable in the container, and wrote each step's code from the host to _action.py or _action.sh in that workspace. The read-only option covered only the container's own file system, and the default image ran as root. Code in one step could therefore delete _action.py and put a symbolic link in its place. In the next step the server opened the file on the host, followed the link and overwrote its target with that step's code, as the user that runs Potato. Nothing checked whether the target was a regular file. The advisory's scenario uses two chat messages: the first asks the agent to run code that plants the link, and the second supplies the content to be written, for example into Potato's own Python package, which runs at the next import or restart. It names Potato's Python files, the study folder and the account's shell start-up file as possible targets. The source of 2.16.3 shows the same write without a link check. Version 2.16.4 writes each step's code to a fresh directory outside the workspace and mounts it read-only, and runs steps as the user that runs Potato instead of root.

### Observed or reported sequence

1. A study in potato-annotation up to 2.16.3 uses the docker_coding agent, and an annotator asks the agent to run Python code that replaces /work/_action.py with a symbolic link to a file on the host. The model returns the code as a step, and it runs in the container.
2. The annotator sends a second message with the content to be written.
3. The server writes the second step's code through the link and overwrites the target file on the host as the Potato account. If the target is a file that Potato or a shell later runs, the code executes outside the container.

### Controls reported as holding

- None observed. The advisory states that the container's read-only option did not cover the mounted workspace. Version 2.16.4 is listed as fixed and was not independently tested.

## Related records

- Related record: [potato-annotation-live-coding-agent-workspace-copy-exposes-admin-key-and-other-annotators-answers-ghsa-5hhj-jc99-47w9](../potato-annotation-live-coding-agent-workspace-copy-exposes-admin-key-and-other-annotators-answers-ghsa-5hhj-jc99-47w9/README.md)
- Related record: [openclaw-openshell-mirror-remove-mkdir-rename-race-sandbox-path-check-host-paths-cve-2026-100597](../openclaw-openshell-mirror-remove-mkdir-rename-race-sandbox-path-check-host-paths-cve-2026-100597/README.md)
- Related record: [open-multi-agent-symlinked-agent-workspace-root-file-tool-sandbox-escape-cve-2026-145356](../open-multi-agent-symlinked-agent-workspace-root-file-tool-sandbox-escape-cve-2026-145356/README.md)
- Related record: [claude-code-edit-tool-toctou-symlink-write-outside-workspace-ghsa-5xjx-9qx6-jcrv](../claude-code-edit-tool-toctou-symlink-write-outside-workspace-ghsa-5xjx-9qx6-jcrv/README.md)
- Related record: [cubesandbox-host-mount-metadata-arbitrary-host-path-bind-mount-cve-2026-120699](../cubesandbox-host-mount-metadata-arbitrary-host-path-bind-mount-cve-2026-120699/README.md)

## Scoring disposition

Cn-1 and Cn-2 remain unscored. Evidence classification: Advisory. The Potato maintainers' repository advisory GHSA-g7cr-2f6r-mxg9 (published 2026-12-19, severity high, no CVE listed) states that in potato-annotation up to 2.16.3 the docker_coding agent, documented as the choice for code that is not trusted, shared one writable workspace between the container and the server process on the host. The server wrote each step's code to a file in that workspace. Code from one step could replace the file with a symbolic link, and the server then followed the link on the host and overwrote its target with the next step's code. An annotator who chats with the coding agent could in this way write chosen content to any file the Potato account can write, which the advisory says leads to code execution on the host. The advisory gives a scenario, not the output of a run, and publishes no deployment observation, exploitation or victim. The case is in scope as an agent-action failure, by analogy with MCP tool sandboxes, because the failed control is the container that confines the coding agent's own code. The boundary is routed to Cn-1 (file scope of the agent's code) and Cn-2 (from container code to the server account), as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (Potato, docker_coding, davidjurgens, the advisory identifier, symlink); the symlink entries found there concern other products; that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with an untested scenario does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.4–7.2** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-1):** Skipped or mostly failed. The Docker agent is documented as the isolation boundary for untrusted code, yet the host-side write follows links because nothing checks that the target is a regular file. [Source](https://github.com/davidjurgens/potato/security/advisories/GHSA-g7cr-2f6r-mxg9): Summary; Details, fourth item
- **Reach:** Account or added item. The advisory names an authenticated annotator who chats with the coding agent as the attacker. [Source](https://github.com/davidjurgens/potato/security/advisories/GHSA-g7cr-2f6r-mxg9): Impact
- **Impact:** Data or action. The advisory says host files writable by the Potato account can be overwritten with chosen content; attacker code runs on the host only when an overwritten file is next imported or run, and no run is published. [Source](https://github.com/davidjurgens/potato/security/advisories/GHSA-g7cr-2f6r-mxg9): Impact
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [davidjurgens/potato repository security advisory GHSA-g7cr-2f6r-mxg9 — docker_coding agent sandbox escape: host writes each step's code through a symlink planted by container code (arbitrary host file write) (published 2026-12-19)](https://github.com/davidjurgens/potato/security/advisories/GHSA-g7cr-2f6r-mxg9)
- [davidjurgens/potato potato/agent_proxy/coding_proxy.py at v2.16.3 — affected host-side write](https://github.com/davidjurgens/potato/blob/v2.16.3/potato/agent_proxy/coding_proxy.py)
- [davidjurgens/potato potato/agent_proxy/coding_proxy.py at v2.16.4 — corrected write and mount](https://github.com/davidjurgens/potato/blob/v2.16.4/potato/agent_proxy/coding_proxy.py)
- [Potato CHANGELOG at v2.16.4 — docker_coding changes](https://github.com/davidjurgens/potato/blob/v2.16.4/CHANGELOG.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
