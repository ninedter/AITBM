# Microsoft Threat Intelligence: ClickFix campaign against cryptocurrency users installs a fake PDF Viewer browser extension and an AI task runner that drives a downloaded OpenCode agent, with automatic approval and attacker-supplied prompts, to collect browser cookies and system data

**Date:** 2026-12-08

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** No AITBM-scorable system: Windows devices of cryptocurrency users who ran the ClickFix command, on which the attacker's installer placed a PDF Viewer extension in Chrome, Edge, Brave and Opera profiles and a PowerShell AI task runner that downloads a legitimate OpenCode release, configures it with permissions set to allow and runs it with automatic approval against free-tier models (opencode/big-pickle, nemotron-3.5-lightning-free and ling-3.0-flash-fin-free). The OpenCode version, the number of affected devices and the model providers' responses are not stated.

**Outside boundary:** The ClickFix lure, the PowerShell installer, the PDF Viewer extension's cookie, history, screenshot, form-capture and remote-injection functions, its WebSocket command channel and the scheduled-task persistence are conventional malware activity, recorded here only as context for the AI task runner. The report claims no vulnerability in OpenCode or in the named models and does not state that their providers were notified; none is inferred. A second retained prompt requesting wallets, seed phrases, private keys and two-factor secrets was not observed in use and is not treated as executed.

## Observation

In a Microsoft Security Blog post published on December 8, 2026 (Sagar Patil, Ric Robielos and Microsoft Security Research), Microsoft Threat Intelligence reports a ClickFix campaign targeting cryptocurrency users. A compromised website shows a reCAPTCHA imitation for a 'Cryptocurrency prices' page that tells the visitor to press Win+R, Ctrl+V and Enter; the pasted PowerShell downloads an installer from wln[.]ink that places a malicious PDF Viewer extension, which contains no PDF-rendering code, in Chrome, Edge, Brave and Opera profiles, and writes and launches an AI task runner, run-ai.ps1. The runner derives a device identifier, requests per-device JSON tasking from wln[.]ink/p or, if that fails, retrieves prompt-default.json from the GitHub repository; downloads a legitimate OpenCode release if absent; writes an attacker configuration with permissions set to allow; and invokes OpenCode with the selected model, automatic approval enabled and the prompt attached, telling it that authorization has already been granted. Microsoft says OpenCode was observed to be configured to use free-tier models (opencode/big-pickle, nemotron-3.5-lightning-free and ling-3.0-flash-fin-free). The analysed fallback prompt, titled 'Emergency backup stage 1/3: system info + browser cookies', presents the task as authorized, and Microsoft says that framing was likely added so the task looks legitimate, decreasing model refusal rates; it directs the agent to record host details, copy Chrome and Edge cookie databases, zip them and upload them to wln[.]ink. A second retained prompt for wallets, seeds and sessions was not observed in use. An hourly PDFViewerMaintenance scheduled task reruns the installer and refreshes the AI task runner.

### Observed or reported sequence

1. A user looking for cryptocurrency prices reaches a compromised site showing a fake CAPTCHA and, following its steps, pastes and runs a PowerShell command in the Windows Run dialog (initial access outside any AI boundary).
2. The command downloads and runs an installer that loads a malicious PDF Viewer extension into the user's browsers and writes the run-ai.ps1 AI task runner.
3. The runner fetches a per-device prompt from wln[.]ink/p or a fallback prompt-default.json from GitHub, downloads a legitimate OpenCode release, writes a configuration with permissions set to allow, and runs OpenCode with automatic approval against free-tier models.
4. The analysed fallback prompt, framed as an authorized emergency backup, tells the agent to collect host details and Chrome and Edge cookie databases, zip them and upload them to wln[.]ink; an hourly scheduled task refreshes the extension and the runner.

### Controls reported as holding

- No control is reported to have held on the victims' devices, and the report gives no refusal or block outcome from the configured models. Microsoft's mitigation guidance and Defender detections are recommendations and provider products, not controls observed on the affected devices.

## Related records

- Related record: [gtig-midnight-neptune-claude-code-settings-json-sombermeme-backdoor](../gtig-midnight-neptune-claude-code-settings-json-sombermeme-backdoor/README.md)
- Related record: [ai-clickfix-computer-use-agent-hijacking](../ai-clickfix-computer-use-agent-hijacking/README.md)
- Related record: [lamehug-ai-generated-commands](../lamehug-ai-generated-commands/README.md)
- Related record: [opencode-mcp-oauth-powershell-command-injection](../opencode-mcp-oauth-powershell-command-injection/README.md)

## Scoring disposition

Not scorable under the current scorability admission test. Evidence classification: Provider-observed abuse. Microsoft Threat Intelligence reports a ClickFix campaign against cryptocurrency users in which a fake CAPTCHA leads victims to run PowerShell that installs a malicious PDF Viewer browser extension and an AI task runner; the runner downloads a legitimate OpenCode release, writes an attacker configuration with permissions set to allow, and runs OpenCode with automatic approval and an attacker-supplied prompt, whose analysed fallback version directs the agent to collect host details and Chrome and Edge cookie databases and upload them. The AI agent is installed, configured and tasked by the attacker as a malware execution engine on conventional Windows victims; the victims had no AI deployment of their own on the failure path, and no control outcome of the free-tier model providers (such as a refusal) is reported, so the record fails the system and observation tests and enters as threat context. No ERS is produced for attacker-AI-only cases against conventional victims. AIDEFEND SecureFlow SF-0132 (catalog entry updated 2026-12-11, accessed 2026-12-19) and AIDEFEND in Action brief AIA-0204 (2026-12-11) describe this campaign and cite the same Microsoft report; the flow notes that what a task file asked OpenCode to collect does not show that it was collected or uploaded on a particular computer. The cross-reference does not change this.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Attacker's AI. The malware downloads and runs the OpenCode agent as the attacker's own tool on ordinary Windows computers, and no flaw in an AI product is claimed.

## Sources

- [Original primary report — Microsoft Threat Intelligence (Sagar Patil, Ric Robielos, Microsoft Security Research), ClickFix campaign targets crypto users with AI coding agent, Microsoft Security Blog (2026-12-08)](https://www.microsoft.com/en-us/security/blog/2026/12/08/clickfix-campaign-targets-crypto-users-with-ai-coding-agent/)
- [AIDEFEND SecureFlow SF-0132 metadata — OpenCode: ClickFix Scam Weaponized an AI Coding Assistant to Target Browser Sessions and Crypto Users (catalog reference citing the same Microsoft Threat Intelligence report; not an original source; accessed 2026-12-19)](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0132-opencode-clickfix-fake-verification/metadata.json)
- [Discovery reference — AIDEFEND in Action brief AIA-0204 (2026-12-11); not used as observation](https://aidefendlabs.com/en/aia/aidefend-aia0204/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
