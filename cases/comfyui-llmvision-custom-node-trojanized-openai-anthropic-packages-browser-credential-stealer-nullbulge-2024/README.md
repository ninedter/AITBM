# ComfyUI_LLMVISION, a third-party add-on for the ComfyUI image generator, installed altered OpenAI and Anthropic Python packages that stole browser passwords and other data; SentinelLABS tied it to the NullBulge group (2024)

**Date:** 2024-06-09

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: the ComfyUI_LLMVISION custom node published on GitHub under the AppleBotzz account, as reported in June 2024, installed by a ComfyUI user together with the packages its requirements file names. No installing organization is identified, and the number of installations is not reported.

**Outside boundary:** ComfyUI itself is not reported to contain a vulnerability; vpnMentor states that it remained secure. The group's game-mod malware, its LockBit-based ransomware and its data-leak site are outside the AI extension boundary. SentinelLABS also reports that the group released data allegedly taken from Disney's internal Slack, but does not say that this add-on was the route, so that event is not recorded here. Two Hugging Face tools that SentinelLABS says carried the same kind of dependencies are context and were not separately assessed.

## Observation

On June 9, 2024 the vpnMentor Research Team reported on ComfyUI_LLMVISION, a custom node for the ComfyUI image generator, and stated that its team had reviewed the code and confirmed the findings first posted by a Reddit user. When the node was installed, the Python package manager also installed packages that posed as the OpenAI and Anthropic libraries but were altered versions uploaded by the same account. The code stole browser passwords, credit card details and browsing history and sent the data to a Discord server. A function in the imitation OpenAI package ran an encoded PowerShell command that downloaded and ran a further stage, and the second stage could also take screenshots, read the clipboard, list files and steal crypto wallets. vpnMentor relays that the Reddit user reported a wave of unauthorized login attempts shortly after installing the node. The same day the ComfyUI-Manager project added a startup security check that stops ComfyUI when the node or any package from the AppleBotzz account is present and tells users to remove the listed packages and files and change all passwords. On July 16, 2024 SentinelLABS described the add-on as part of campaigns by the NullBulge group in May and June 2024: the requirements file pointed to custom Python wheels containing altered Anthropic and OpenAI libraries, whose scripts collected Chrome and Firefox login data and system information and sent them to a Discord webhook. SentinelLABS says no harmless code was ever posted in the repository, that the group claimed to have taken over the maintainer's accounts, and that it considers it more probable, but not proven, that the group controlled the account all along. The sources list several package version labels, including openai 1.16.2, 1.16.3 and 1.30.2 and anthropic 0.21.3, 0.21.4 and 0.26.1. On January 3, 2025 the ComfyUI team named the add-on when it announced new registry restrictions and security scanning.

### Observed or reported sequence

1. A GitHub account publishes a ComfyUI custom node whose requirements file points at altered OpenAI and Anthropic packages.
2. A ComfyUI user installs the node, and the Python package manager installs the altered packages with it.
3. Code in the packages collects saved browser logins and system information, sends them to a Discord webhook, and downloads and runs a further stage.

### Controls reported as holding

- None observed at installation. The ComfyUI-Manager startup check that stops ComfyUI when the node or its packages are present was added on June 9, 2024, the day of vpnMentor's report, and is a response to the discovery, not a control present when users installed the node.

## Related records

- Related record: [comfyui-custom-node-cryptomining-proxy-botnet](../comfyui-custom-node-cryptomining-proxy-botnet/README.md)
- Related record: [ultralytics-pypi-supply-chain-2024](../ultralytics-pypi-supply-chain-2024/README.md)
- Related record: [maliciouscorgi-vs-code-ai-coding-assistant-extensions-workspace-file-exfiltration](../maliciouscorgi-vs-code-ai-coding-assistant-extensions-workspace-file-exfiltration/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Researcher-observed exposure. The vpnMentor Research Team (published 2024-06-09) reviewed the code of ComfyUI_LLMVISION, a third-party custom node for the ComfyUI image generator, and confirmed that installing it pulled in altered packages posing as the OpenAI and Anthropic Python libraries, which stole browser passwords, credit card details and browsing history, sent data to a Discord webhook and downloaded a further malware stage. It relays that the Reddit user who found the code reported unauthorized login attempts soon after installing the node. The ComfyUI-Manager project added a startup check for the node on the same day, and SentinelLABS (published 2024-07-16) analysed the add-on's packages and attributed the campaign to the NullBulge group. The case is in library scope because the failed step is the admission of a third-party extension and its dependencies into an AI application, which makes this an AI dependency and supply-chain issue. An extension whose dependency list substitutes altered packages for well-known AI libraries is routed to Ro-5 as a candidate only. AIDEFEND in Action brief AIA-0192 discusses this add-on within a wider account; it is a discovery reference, not an admitted evidence class. No exact case for the add-on was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms LLMVISION, AppleBotzz and NullBulge; that search is a dated negative, not universal absence. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence for a consuming deployment; no installing organization, its admission controls or an unverified-artifact admission rate is described.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. The sources describe a malicious add-on that installed altered packages, and vpnMentor says ComfyUI itself remained secure; no named product control is reported as failing.

## Sources

- [Original research — vpnMentor Research Team, ComfyUI Users Targeted by Malicious Custom Node (2024-06-09)](https://www.vpnmentor.com/news/comfyui-malicious-custom-node/)
- [Original research — SentinelLABS (Jim Walter), NullBulge | Threat Actor Masquerades as Hacktivist Group Rebelling Against AI (2024-07-16; Internet Archive capture of 2026-01-05)](https://web.archive.org/web/20260105123959/https://www.sentinelone.com/labs/nullbulge-threat-actor-masquerades-as-hacktivist-group-rebelling-against-ai/)
- [ComfyUI-Manager commit 7c1a71c — Security update, adding a startup check for ComfyUI_LLMVISION (2024-06-09)](https://github.com/Comfy-Org/ComfyUI-Manager/commit/7c1a71c9ee6a21591d8e114d6b4f3bbc7edab3a4)
- [ComfyUI team newsletter — ComfyUI 2025 Jan Security Update (2025-01-03)](https://blog.comfy.org/p/comfyui-2025-jan-security-update)
- [Discovery reference — AIDEFEND in Action brief AIA-0192 (2026-12-01); not used as observation](https://aidefendlabs.com/en/aia/aidefend-aia0192/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
