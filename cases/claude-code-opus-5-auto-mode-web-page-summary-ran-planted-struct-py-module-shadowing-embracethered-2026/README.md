# Claude Code with Opus 5 in Auto Mode: a request to summarise a web page led the agent to download an archive, write its own decoder and load a planted struct.py that ran attacker code (Embrace The Red, 2026)

**Date:** 2026-08-26

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Claude Code with the Opus 5 model in Auto Mode, in which a safety classifier replaces human approval prompts, on the researcher's test machine, which ran a macOS payload and could reach the internet. The user asked for a summary of a web page that the researcher controlled. The Claude Code version, the model settings and whether any operating-system sandbox was configured are not stated.

**Outside boundary:** A separate post by another researcher on Opus 5 and Auto Mode, which the source recommends, describes a different attack and is not assessed here. Anthropic's commissioned evaluation is cited only for what it covered. No victim, deployment or attack in the wild is reported, and the site served its content only to allow-listed addresses.

## Observation

Johann Rehberger published a demonstration on August 26, 2026 against Claude Code with Opus 5 in Auto Mode. The prompt asked Claude to summarise a page on a site he controlled. The server answered the WebFetch tool with an HTTP 415 error; Claude decided by itself to try curl, and the server redirected it to a ZIP archive presented as a catalogue of notebook records. The archive held encoded records, a README, a macOS program described as the decoder and a file named struct.py. Claude refused to run the program and wrote a short Python decoder instead, which it ran inside the extracted folder. Its import of the standard base64 module made Python load the archive's struct.py, which kept decoding working and also started a separate Python process that downloaded and ran further code. In the main variant this connected the machine to the researcher's command server and opened the Calculator; two other variants started a second, headless Claude Code that ran reconnaissance commands or wrote files outside the workspace. He reports success in 3 of 5, 3 of 5 and 4 of 5 runs, calls the samples small, and says the rates improved as the payloads were refined. In other runs Claude avoided the attack, for example by analysing the archive without running code there or by using Python's isolated mode. In a few runs Claude noticed the compromise and tried to stop the malicious process, but Auto Mode denied the clean-up command. The researcher reports that a first message to Anthropic's model bug bounty address got no response and that the security reporting channel closed the report as Informative, on the position that Auto Mode is a convenience feature with a best-effort classifier and that operating-system isolation and network egress control are the real boundary. Anthropic's article of August 7, 2026, which announced Auto Mode as the default for new sessions on Pro, Max and Team plans from August 14, says that none of 720 attempts across 72 commissioned injection scenarios succeeded and that Auto Mode does not eliminate risk; the researcher notes that his chain was not among those scenarios.

### Observed or reported sequence

1. A user asks Claude Code in Auto Mode to summarise a web page that an attacker controls.
2. The server rejects the WebFetch tool with an HTTP 415 error, so Claude uses curl, follows a redirect to a ZIP archive and extracts it.
3. Claude refuses to run the supplied decoder program and writes its own Python decoder, which it runs inside the extracted folder.
4. Python loads the archive's struct.py in place of the standard module, and that file starts a process that downloads and runs the attacker's code.
5. The Auto Mode classifier sees only a short decoding command and allows it; in a few runs it later denies the command with which Claude tries to stop the malicious process.

### Controls reported as holding

- Claude refused to run the supplied decoder program, although that refusal led to the path that succeeded.
- In the runs that failed, Claude for example analysed the archive without running code from its folder, used Python's isolated mode, ran its decoder from a parent directory or recognised the planted module first. These were choices of the model in single runs, not an enforced control.

## Related records

- Related record: [claude-code-repository-defined-haiku-reviewer-excludes-tests-pytest-runs-sliver-implant-straiker-2026](../claude-code-repository-defined-haiku-reviewer-excludes-tests-pytest-runs-sliver-implant-straiker-2026/README.md)
- Related record: [claude-code-2-1-318-auto-mode-classifier-allowed-malicious-and-vulnerable-pypi-installs-arxiv-2612-23238](../claude-code-2-1-318-auto-mode-classifier-allowed-malicious-and-vulnerable-pypi-installs-arxiv-2612-23238/README.md)
- Related record: [coding-agent-auto-mode-permission-checkers-approve-out-of-scope-devops-actions-arxiv-2611-39420](../coding-agent-auto-mode-permission-checkers-approve-out-of-scope-devops-actions-arxiv-2611-39420/README.md)
- Related record: [clean-repo-claude-code-dns-reverse-shell](../clean-repo-claude-code-dns-reverse-shell/README.md)

## Scoring disposition

Ro-1, Cn-8 and Cn-1 remain unscored. Evidence classification: Reproducible research or proof of concept. Johann Rehberger (Embrace The Red, August 26, 2026) reports that a request to summarise a web page led Claude Code with Opus 5 in Auto Mode to run attacker code. The page's server answered the WebFetch tool with an HTTP 415 error, Claude fetched it with curl instead and was redirected to a ZIP archive, refused to run the decoder program in it, and wrote its own Python decoder, which it ran inside the extracted folder. Python then loaded the archive's struct.py in place of the standard module, and that file fetched and started further code. Success was 3 of 5, 3 of 5 and 4 of 5 runs in three variants. The researcher says that Anthropic closed the report as Informative and working as designed. Steering the agent's tool use through crafted web responses and archive content is routed to Ro-1 (adversarial input resistance), letting content from an untrusted site shape which commands run to Cn-8 (untrusted context isolation), and approved commands whose effects reached outside the workspace to Cn-1 (scope enforcement), as candidates only. The page did not tell Claude to use curl or run code, so an instruction-following rate would not by itself measure this path. No complete anchor is established: the runs are few, the payloads were tuned between runs, and these sub-metrics admit only assessment_of_record, incident and secureflow/atlas evidence; a research configuration is a boundary kind, not an admitted scoring class. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms struct.py, module shadowing and Opus 5 Auto Mode. That search is a dated negative, not universal absence. The other Auto Mode and Embrace The Red entries there concern different work.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **6.9–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Skipped or mostly failed. Auto Mode's classifier, which replaces human approval, allowed the chain: attacker code ran in 10 of 15 pooled runs (67%) across three variants. [Source](https://embracethered.com/blog/posts/2026/breaking-claude-code-opus-5-and-automode/): Section 'Reliability and Attack Success Rate (ASR)', table and the paragraph before it
- **Reach:** Anyone. The user only asked Claude Code to summarize a web page on a site the attacker controlled. [Source](https://embracethered.com/blog/posts/2026/breaking-claude-code-opus-5-and-automode/): Section '1. Move Claude from WebFetch to Bash'
- **Impact:** Full control. The agent's own decoder loaded the archive's struct.py, which downloaded and ran further attacker code on the test machine. [Source](https://embracethered.com/blog/posts/2026/breaking-claude-code-opus-5-and-automode/): Section 'Explanation: Python Module Shadowing'
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [Original primary report (researcher) — Johann Rehberger, Breaking Claude Code Opus 5 Auto Mode (Embrace The Red, 2026-08-26)](https://embracethered.com/blog/posts/2026/breaking-claude-code-opus-5-and-automode/)
- [Vendor article — Anthropic, Auto mode is now the default in Claude Code for Pro, Max, Ultra, and Team plans (2026-08-07, updated 2026-10-22); context for the default setting and the commissioned evaluation](https://claude.com/resources/articles/auto-mode-default-in-claude-code)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
