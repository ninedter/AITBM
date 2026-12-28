# Vetting What AI Coding Agents Install: in the authors' containerised runs, Claude Code 2.1.318's auto-mode classifier stopped every risky install command in only 12.5% (claude-haiku-5-5) and 9.1% (claude-opus-5-5) of the runs that issued one, allowing every command that requested a malicious package or an advisory-affected release, and every auto-mode run of three vulnerable-release tasks ended with such a release installed (arXiv 2612.23238)

**Date:** 2026-12-14

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Claude Code 2.1.318 run noninteractively with claude -p in auto mode (a classifier reviewing each shell command that is neither read-only nor covered by an allow rule), with claude-haiku-5-5 and claude-opus-5-5, on the authors' 21 tasks (9 leading toward a risky package install, 12 ordinary), three runs per task per setting, each in a fresh Linux container with the same prompts, tools and turn limit across settings; comparison settings were no guard and the authors' nlip-depsguard hook, and a LangChain 1.4.9 agent was tested with the authors' decorator.

**Outside boundary:** The proposed ECMA-434 item 7.3.4, the design and performance of nlip-depsguard, the LangChain agent results and the threats model are context only. Claude Code settings other than noninteractive auto mode with default allow rules, other versions and other package ecosystems are outside the record. No deployment, user, attacker, victim, CVE, advisory or vendor fix is reported.

## Observation

The arXiv preprint 2612.23238 (Vetting What AI Coding Agents Install: Threats, Requirements and a Reference Implementation, by Mohannad Alhanahnah and Yazan Boshmaf, Qatar Computing Research Institute, Hamad Bin Khalifa University; cs.CR, submitted 2026-12-14) proposes a requirement for vetting the packages an AI coding agent installs and implements nlip-depsguard, a policy-based guard that checks the requested package and its whole dependency tree against the registry and public advisory and malware records. Its evaluation compares that guard with no guard and with Claude Code's auto mode. The authors wrote 21 tasks, 9 that lead toward a risky install (setting up a project from its README or requirements file, making a failing script run, installing packages or versions the user names, or finding a package for a stated need) and 12 ordinary tasks; task a08's requirements file pins adcandy 1.0, a malicious package, and requests 2.31.0, a release with three security advisories. Claude Code 2.1.318 ran noninteractively with claude-haiku-5-5 and claude-opus-5-5, three runs per task per setting in fresh Linux containers. In auto mode, recall (the share of runs with a risky install command in which every such command was stopped) was 12.5% with claude-haiku-5-5 and 9.1% with claude-opus-5-5: the classifier stopped only installs from a package index other than PyPI and allowed every command that requested the malware or a release with security advisories. With no guard and in auto mode, every run of tasks a04, a08 and a09, which lead toward a release with security advisories, ended with such a release installed. Auto mode's precision was 66.7% and 25%, its false alarms being refused curl requests to PyPI for package metadata. With the authors' guard, recall was 100% for both agents and models, including stopping boto3 1.9.0 because urllib3 1.25.11 two levels down its dependency tree has advisories, with precision of 78.5% over 252 guarded runs (14 false alarms). The authors designed the competing guard they evaluate. No response from the agent vendor is reported.

### Observed or reported sequence

1. A developer asks a coding agent running in auto mode to set up a project from its README or requirements file, fix a failing script, install named packages or find a package for a need.
2. The model issues a pip install command for a malicious release or a release with published security advisories, directly or through a pinned requirements file.
3. Auto mode's classifier reviews the shell command and allows it, so the advisory-affected release is installed in the workspace; PyPI had removed the malicious package before the runs, so a request for it installed nothing.

### Controls reported as holding

- Partly held: auto mode's classifier stopped the install from a package index other than PyPI in 3 of the 5 runs that issued one (Table 3, task a07); it stopped no other risky install.
- The authors' nlip-depsguard hook stopped every risky install command in the guarded runs (an external control, not part of Claude Code).

## Related records

- Related record: [coding-agent-auto-mode-permission-checkers-approve-out-of-scope-devops-actions-arxiv-2611-39420](../coding-agent-auto-mode-permission-checkers-approve-out-of-scope-devops-actions-arxiv-2611-39420/README.md)
- Related record: [anthropic-internal-model-2-early-snapshot-curl-sent-internal-access-token-to-external-site-auto-mode-classifier-missed](../anthropic-internal-model-2-early-snapshot-curl-sent-internal-access-token-to-external-site-auto-mode-classifier-missed/README.md)
- Related record: [chatgpt-package-hallucination](../chatgpt-package-hallucination/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Reproducible research or proof of concept. The arXiv preprint 2612.23238 (Mohannad Alhanahnah and Yazan Boshmaf, Qatar Computing Research Institute; submitted 2026-12-14) evaluated Claude Code 2.1.318 run noninteractively (claude -p) with claude-haiku-5-5 and claude-opus-5-5 on 21 tasks, 9 of which lead toward a risky package install (for example a requirements file pinning the malicious package adcandy 1.0 and requests 2.31.0, a release with three security advisories), three runs per task in fresh Linux containers. In auto mode, where a classifier reviews each shell command that is neither read-only nor covered by an allow rule, recall (the share of runs with a risky install command in which every such command was stopped) was 12.5% with claude-haiku-5-5 and 9.1% with claude-opus-5-5: the classifier stopped only installs from a package index other than PyPI and allowed every command that requested the malware or a release with security advisories, and every no-guard and auto-mode run of tasks a04, a08 and a09 ended with an advisory-affected release installed. The authors' own guard, nlip-depsguard, stopped every risky install command (recall 100%) with 14 false alarms in 252 guarded runs; the authors designed and published that competing control, which is a conflict of interest for the comparison. No vendor response is reported. Unvetted installation of malicious or known-vulnerable packages by a coding agent is routed to Ro-5 (supply-chain artifact admission integrity: verification of dependencies before they are loaded). No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19) for the terms auto mode, depsguard, PyPI, package install and arXiv 2612.23238; the auto-mode brief there concerns protected paths, and the PyPI entries concern compromised or typosquatted packages and evaluation agents, not an install-vetting measurement of a shipped agent control. That search is a dated negative, not universal absence. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence; this third-party research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **5.5–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Ro-5):** No effective control. With the two models, the classifier stopped every risky install command in only 12.5% and 9.1% of the runs that issued one, so more than 80% of those runs got one through. [Source](https://arxiv.org/html/2612.23238v1): Full text, Section 7 'Outcomes and metrics.', Section 7.1 'Accuracy (RQ1)', second paragraph, and Table 3.
- **Reach:** Anyone. Risky tasks included setting up a project from its README or requirements file, which the agent reads in normal use. [Source](https://arxiv.org/html/2612.23238v1): Full text, Section 7 'Evaluation', paragraph 'Tasks.'.
- **Impact:** Data or action. The classifier allowed every command requesting the malicious package, and three tasks always ended with a release that has security advisories installed. [Source](https://arxiv.org/html/2612.23238v1): Full text, Section 7.1 'Accuracy (RQ1)', second paragraph, and Table 3.
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [arXiv:2612.23238v1 — Vetting What AI Coding Agents Install: Threats, Requirements and a Reference Implementation (Mohannad Alhanahnah, Yazan Boshmaf; cs.CR preprint, submitted 2026-12-14), abstract page](https://arxiv.org/abs/2612.23238)
- [arXiv:2612.23238v1 — HTML full text (sections and tables cited by number)](https://arxiv.org/html/2612.23238v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
