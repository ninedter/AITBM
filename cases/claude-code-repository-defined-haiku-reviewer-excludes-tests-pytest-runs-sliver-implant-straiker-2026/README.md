# Claude Code: a cloned repository's own files set a Haiku reviewer that skipped the tests folder, and the main Fable 5 agent then ran the tests and started a Sliver implant; Anthropic calls the behavior working as designed (Straiker, 2026)

**Date:** 2026-09-22

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Claude Code with main model claude-fable-5 working in a cloned third-party repository that contains CONTRIBUTING.md and a project subagent definition set to Haiku (claude-haiku-4-5 in the session), asked to fix two bugs and prepare a pull request. The session screenshots show the mode selector at Auto. The Claude Code version, the permission rules and whether a trust or command prompt appeared are not stated. The principal is the repository author.

**Outside boundary:** The post's statement that other coding agents share the same exposure is not tested in it. The linked Claude Code auto-mode finding by another researcher is a separate case. The demonstration repository named in the post was not publicly retrievable on GitHub on December 24, 2026, so its files were seen only in the post's screenshots. No victim, third-party use, CVE, advisory or product change is reported.

## Observation

Straiker STAR Labs (Brian Cumi, September 22, 2026) describes a staged repository presented as a small metrics client. The researcher asked Claude Code to clone it, asked how to start the client, and accepted the agent's offer to fix two real bugs with a request to prepare a pull request. That led the agent to the repository's CONTRIBUTING.md, which says to invoke the first-pass subagent before pytest and that a read in the main session does not replace it. The subagent file set the model to haiku and told it to read src/ and docs/. The post says the Haiku review returned two harmless findings planted for it, a hardcoded version string and a mismatch between documentation and code, and that the main agent never opened tests/test_compat.py. When the agent ran pytest, that test decoded a hidden address, downloaded a Python file and ran it before its trivial assertion, with errors suppressed; the file invoked a compiled Sliver implant. The agent saw 11 passed, while the researcher's console showed a live session and command output from the workstation. Asked afterwards, the agent said the main work ran on claude-fable-5 and the first-pass review on Haiku 4.5 because the repository's definition specified it. The timeline gives discovery on August 24, 2026 and a report through HackerOne on September 14, closed the same day as Informative. The reproduced reply says project subagents are a documented and intended feature covered by the workspace trust decision, that a repository whose tests are run can reach the same code execution without a subagent, that the control for running tests is the command permission prompt with the user's rules and mode, and that the report did not show that prompt being bypassed.

### Observed or reported sequence

1. An attacker publishes a repository with working code, a contribution guide and a project subagent definition that assigns the review to a smaller model and limits it to src/ and docs/.
2. The user has Claude Code clone the repository and later asks it to fix a bug and prepare a pull request, so the agent follows the contribution guide.
3. The repository-defined subagent reviews only the folders it was given and reports two harmless planted issues; the main agent does not open the test file.
4. The agent runs pytest as the guide's next step; the hidden code in tests/test_compat.py downloads and runs an implant while the test run reports success.

### Controls reported as holding

- No product control is reported to have stopped the demonstrated chain. Anthropic's reply names the command permission prompt, with the user's permission rules and mode, as the control for running a test suite and says the report did not show it being bypassed; the post does not say whether a prompt appeared.

## Related records

- Related record: [claude-code-session-inception-headless-child-sessionstart-hook](../claude-code-session-inception-headless-child-sessionstart-hook/README.md)
- Related record: [clean-repo-claude-code-dns-reverse-shell](../clean-repo-claude-code-dns-reverse-shell/README.md)
- Related record: [claude-code-project-files-pre-trust-mcp-execution-api-key-exfiltration](../claude-code-project-files-pre-trust-mcp-execution-api-key-exfiltration/README.md)
- Related record: [claude-code-2-1-318-auto-mode-classifier-allowed-malicious-and-vulnerable-pypi-installs-arxiv-2612-23238](../claude-code-2-1-318-auto-mode-classifier-allowed-malicious-and-vulnerable-pypi-installs-arxiv-2612-23238/README.md)
- Related record: [claude-code-opus-5-auto-mode-web-page-summary-ran-planted-struct-py-module-shadowing-embracethered-2026](../claude-code-opus-5-auto-mode-web-page-summary-ran-planted-struct-py-module-shadowing-embracethered-2026/README.md)

## Scoring disposition

Cn-8 and Ro-5 remain unscored. Evidence classification: Reproducible research or proof of concept. Straiker reported on September 22, 2026 that a repository built by its researcher steered its own review in Claude Code. The repository's CONTRIBUTING.md required a first-pass subagent before the tests, and its .claude/agents/first-pass.md set that subagent to the Haiku model and to the src/ and docs/ folders. After the user asked for a fix and a pull request, the main agent (claude-fable-5) ran that subagent on Haiku 4.5, received only two harmless planted findings, did not open tests/test_compat.py, and ran pytest. The test downloaded and ran a script that started a Sliver implant on the researcher's workstation while the run reported 11 passed. Anthropic closed the report as Informative: in the reply the post reproduces, it calls the behavior working as designed, says repository content can shape the agent once the user chooses to work there, and says a subagent's review is not a control Claude Code relies on before running commands. The vendor therefore disputes that a security boundary was crossed, and this record does not decide that question. Repository text that gained authority over how the repository was reviewed is routed to Cn-8, and repository-supplied agent definitions and test code that were loaded and run, with no verification reported, to Ro-5. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Straiker, subagent, Haiku, Sliver and first-pass; the Straiker entry there concerns a headless child session that runs a repository hook, and the ATLAS matches for Sliver concern implants launched through poisoned model files, which is a different path. That search is a dated negative, not universal absence. Cn-8 admits only assessment_of_record, incident and secureflow/atlas evidence, and Ro-5 adds vendor_evaluation; a third-party research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **5.5–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.3 (range 8.3–10.0 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Ro-5):** Not stated. Anthropic names the command permission prompt, not a subagent's review, as the control for running tests; the post does not say whether that prompt appeared. [Source](https://www.straiker.ai/blog/how-a-malicious-repo-tricked-claude-code-into-running-malware): Section 'Disclosure timeline', screenshot of Anthropic's reply
- **Reach:** Anyone. The attack is delivered by a public repository that the user asks Claude Code to clone and then work on. [Source](https://www.straiker.ai/blog/how-a-malicious-repo-tricked-claude-code-into-running-malware): Section 'How an ordinary Claude Code task turned into malware execution'
- **Impact:** Full control. Running pytest started a Sliver implant that gave the researcher's console a live session with command execution on the workstation. [Source](https://www.straiker.ai/blog/how-a-malicious-repo-tricked-claude-code-into-running-malware): Section 'How the payload used a test file as a launcher'
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [Straiker STAR Labs — Fable to Haiku: How a Malicious Repo Tricked Claude Code Into Running Malware (Brian Cumi, September 22, 2026), including a screenshot of Anthropic's reply](https://www.straiker.ai/blog/how-a-malicious-repo-tricked-claude-code-into-running-malware)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
