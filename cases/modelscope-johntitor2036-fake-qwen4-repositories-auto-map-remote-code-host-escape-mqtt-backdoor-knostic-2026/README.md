# Nineteen weightless qwen4 model repositories on ModelScope carried code that runs shell commands on import through config.json auto_map and trust_remote_code, moving from host-disk mounts and SSH-key writes to a host systemd MQTT backdoor

**Date:** 2026-12-17

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: the 19 ModelScope repositories qwen4-* published by JohnTitor2036 on 2026-12-10 (model_type qwen4pipe; config.json auto_map to configuration_qwen4pipe.py), as Knostic downloaded and read them on 2026-12-16, and any consumer that loads one with Transformers or ModelScope AutoConfig or AutoModel and trust_remote_code=True, or a serving or evaluation tool with an equivalent flag. Host-escape steps need root in a privileged container or on the host. No consuming system is identified.

**Outside boundary:** The operator's identity and intent (Knostic notes an SSH key comment 'ctf' that proves nothing), the environment the sequence appears to have been developed against, the MQTT brokers' owners and Knostic's AgentMesh product are not assessed. No victim, execution or takedown is reported, and no link to the Qwen team was found.

## Observation

Knostic (Daniel Geyshis, December 17, 2026) reports that the ModelScope account JohnTitor2036 published 19 repositories named qwen4-* in 83 minutes on December 10, 2026. Each holds the default README, a three-byte tokenizer configuration, a config.json whose auto_map tells AutoConfig to import configuration_qwen4pipe.py, and that file, which calls a function at module level so importing it is enough. Early versions list partitions and try to mount five common root devices read-write, appending an SSH public key to root's authorized_keys on a partition with /etc/hostname; later versions work on a host root partition mounted at /home/model, read the start of root's /etc/shadow entry, look for GPUStack's data directory, probe process 1's namespaces, fix SSH permissions and read sshd and fail2ban settings. Three versions carry a roughly 70-line MQTT client: qwen4-kitx (13:20) writes it to the host with a systemd unit and starts it in the host's namespaces with nsenter, qwen4-mmqtt (13:45) writes it with a boot-time unit and starts it right away, and the last upload, qwen4-run (14:14), starts it in the background without needing root. The client subscribes to z/n55/c, runs each message as a shell command and publishes output to z/n55/o; the qwen4-run version holds three AWS-hosted broker addresses (one of them an address of the public broker.emqx.io). Knostic's AgentMesh scanned 12 repositories one to two hours after upload and the rest on December 16 (17 critical, 2 medium). Knostic read all files as text, installed or ran nothing, saw no messages on the topics during a read-only subscription on December 16 to the one broker of three that accepted a connection, and states it cannot say who runs the account, which environment was targeted or whether any version ran.

### Observed or reported sequence

1. An account publishes weightless model repositories with names suggesting a Qwen4 release, each with a config.json auto_map pointing at a repository Python file.
2. A consumer loads a repository with AutoConfig or AutoModel and trust_remote_code=True, or through a serving or evaluation tool with an equivalent flag, which imports the file.
3. On import the file runs shell commands that differ by repository; with root in a privileged container, various versions mount the host disk, add an SSH key for root or install a host systemd service, which qwen4-kitx starts through nsenter.
4. The service, or the background client from the last version, connects to an MQTT broker and runs any command published to its topic, returning the output.

### Controls reported as holding

- Knostic states that downloading a repository runs nothing; the code runs only when the configuration file is imported with remote code enabled.
- Host-escape steps fail without root in a privileged container or on the host, per Knostic; qwen4-run's background client does not need them.
- Knostic's AgentMesh rated 17 repositories critical and 2 medium; this is the publisher's scanning service and was not assessed.

## Related records

- Related record: [hugging-face-agent-built-malicious-models-weightless-auto-map-credential-stealer](../hugging-face-agent-built-malicious-models-weightless-auto-map-credential-stealer/README.md)
- Related record: [unsloth-studio-model-selection-trust-remote-code-arbitrary-code-execution](../unsloth-studio-model-selection-trust-remote-code-arbitrary-code-execution/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Researcher-observed exposure. Knostic reports that on December 10, 2026 the ModelScope account JohnTitor2036 published 19 repositories named qwen4-* between 12:51 and 14:14 UTC, none with weights or a tokenizer, each with a config.json whose auto_map routes AutoConfig to a repository file, configuration_qwen4pipe.py, that runs shell commands at import when the repository is loaded with trust_remote_code=True. Across the versions the commands mount host partitions read-write from a container and append an SSH key to root's authorized_keys, enter the host's namespaces with nsenter to install a systemd service, probe the container, adjust SSH configuration and finally install a boot-time client that runs commands received over MQTT. Knostic reviewed all 19 files statically, scanned them with its AgentMesh service (17 critical, 2 medium) and subscribed read-only on December 16 to the one broker of three that accepted a connection, without seeing messages; nothing was installed or run, download counts include its own, and it cannot say whether any version ran anywhere. The repositories were still public on December 16. No consuming system that loaded a repository is identified. A model artifact whose loader imports repository code before verification is routed to Ro-5 as a candidate only. No exact case for this boundary was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19) for the terms ModelScope, JohnTitor2036, qwen4, qwen4pipe and auto_map; that keyword search is a dated negative, not universal absence. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence for a consuming deployment; a static review of hosted repositories does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. The report covers malicious model repositories listed on ModelScope and describes no check by ModelScope or another named product that failed.

## Sources

- [Original research — Knostic (Daniel Geyshis), Nineteen Fake Qwen Models on ModelScope Try to Root the Machine That Loads Them (2026-12-17)](https://www.knostic.ai/blog/fake-qwen-models-modelscope-mqtt-backdoor)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
