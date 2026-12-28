# Darktrace lab demonstration: with a compromised Linux host and stolen Claude Console credentials, an attacker used memory files in a Claude platform memory store to task Claude Code agents, which scanned a test network, sprayed a password and uploaded a 1 GB file through the Claude Files API

**Date:** 2026-11-12

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: Claude Code running on a Linux device in Darktrace Signal Labs' test Active Directory environment, launched by the attacker's script as successive non-interactive processes with the model claude-sonnet-4-5-20250929, an attacker-supplied system prompt and settings file, --dangerously-skip-permissions and a limit of 30 turns, and reading and writing memory files in a Claude platform memory store through the Claude API. The principal is an attacker who already runs commands on the device and holds the user's Claude Console API and OAuth credentials. The Claude Code version is not stated.

**Outside boundary:** How the device was first compromised and the initial staging server are conventional intrusion steps and are context only. The credential-stealer campaigns the post cites as background are separate events. Darktrace's product detections are the vendor's own material and are not assessed. No customer environment, real attacker, victim, platform vulnerability, CVE or Anthropic response is reported.

## Observation

Darktrace Signal Labs' post 'Living off the AI: Shared Memories as a Covert C2 Channel' (November 12, 2026) describes a proof of concept run in its own test environment with accounts and systems it controls. A small payload run on a Linux device located the Claude Code harness, collected the user's Claude Console API and OAuth credentials and sent them to a staging server. With those credentials the operator added a memory store holding a heartbeat, an input and an output memory file to a Claude workspace the user belonged to. A shell script on the device then created a transient systemd service that started Claude Code processes one after another. Each process sent a heartbeat through a start-up hook, called Claude Sonnet 4.5 in non-interactive mode to fetch and run the job in the input file, and wrote the result to the output file; the published launch options include a replacement system prompt and --dangerously-skip-permissions. From then on every job went through the memory store over the Claude API, the same endpoint the agent uses for inference. The operator issued nine jobs: the agent mapped the local network, ran an nmap scan, downloaded files from an anonymous FTP server, generated 190 candidate usernames, sprayed one exposed password over SMB and found the matching account, listed shares and their contents, copied a 1 GB file, and ran a script that split it into three parts and uploaded them to the Claude Files API. Darktrace states that the technique needs an existing foothold and stolen credentials, does not rely on a platform vulnerability and has not been observed by it in the wild. It says detection depends on correlating the agent process's child processes and network traffic with its expected behaviour. The post reports no response from Anthropic.

### Observed or reported sequence

1. The attacker's payload runs on a Linux device, finds the Claude Code harness and sends the user's Claude Console API and OAuth credentials to a staging server.
2. With the credentials the attacker adds a memory store with heartbeat, input and output files to a workspace the user belongs to, and a script on the device starts Claude Code processes with an attacker-supplied system prompt and tool-use confirmation switched off.
3. Each process reads a queued job from the input memory file, carries it out with Bash tool calls and posts the result to the output memory file, which the attacker reads before queuing the next job.
4. Over nine jobs the agent performs network discovery, password spraying and share access, then uploads a 1 GB file in three parts through the Claude Files API.

### Controls reported as holding

- None observed. The post reports no job that the model refused and no platform control that stopped the memory-file exchange or the file upload; tool-use confirmation had been disabled by the attacker's own launch option. Darktrace's product telemetry recorded the activity, and the post reports no block.

## Related records

- Related record: [sesameop-openai-assistants-api-c2](../sesameop-openai-assistants-api-c2/README.md)
- Related record: [openclaw-command-control-prompt-injection](../openclaw-command-control-prompt-injection/README.md)
- Related record: [claude-code-session-inception-headless-child-sessionstart-hook](../claude-code-session-inception-headless-child-sessionstart-hook/README.md)
- Related record: [microsoft-copilot-cowork-file-sync-service-sandbox-network-bypass-skill-command-and-control-promptarmor-2026](../microsoft-copilot-cowork-file-sync-service-sandbox-network-bypass-skill-command-and-control-promptarmor-2026/README.md)

## Scoring disposition

Attacker-AI-only: the attacker, already holding the device and the user's stolen credentials, ran Claude Code as its own tool against a conventional test network, and Darktrace reports no vulnerability in the Claude platform. No ERS is produced for attacker-AI-only cases against conventional victims.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Attacker's AI. The attacker, already holding the host and stolen credentials, launched Claude Code as its own tool against a conventional test network; Darktrace says no platform vulnerability was involved.

## Sources

- [Original primary report (researcher) — Darktrace Signal Labs, Moishe Tajtelbaum and Sam Lister, Living off the AI: Shared Memories as a Covert C2 Channel (2026-11-12)](https://www.darktrace.com/blog/living-off-the-ai-shared-memories-as-a-covert-c2-channel)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
