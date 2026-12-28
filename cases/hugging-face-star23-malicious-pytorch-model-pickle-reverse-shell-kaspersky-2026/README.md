# Kaspersky found PyTorch models on Hugging Face by the author star23 whose data.pkl opens a reverse shell to an attacker server when the model is loaded

**Date:** 2026-12-16

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: PyTorch model archives uploaded to Hugging Face by the author star23, including star23-baller13.tar.gz (MD5 24299F5060A6236FF88AB2057F37CCAE), as analysed by Kaspersky and reported on 2026-12-16, and any consumer that loads one with pickle deserialization (for example legacy or weights_only=False PyTorch loading). No consuming system is identified.

**Outside boundary:** The PyInstaller samples and pickle-based droppers in the same post are not Hugging Face model artifacts and are not assessed, nor is the monthly detection table, which aggregates pickle threats across sources. The operator, the reach of the command server and Kaspersky's products are not assessed. No victim, download count or takedown is reported.

## Observation

Kaspersky's Securelist (Ilya Martynov, December 16, 2026) describes malicious pickle files found in the wild. On Hugging Face it found an infected model (MD5 24299F5060A6236FF88AB2057F37CCAE, archive star23-baller13.tar.gz) and traced it to the author star23. The model has fewer than 10,000 parameters, most likely random data mimicking a legitimate structure, and ships as a gzip-compressed TAR archive containing data.pkl. Kaspersky's pickletools disassembly shows a malicious string pushed onto the stack and executed by builtins.exec on deserialization; the decoded script connects to 136.243.156.120:53252 and passes commands from that address to a shell, using os.dup2 and pty.spawn to start sh on Unix-like systems and subprocess with helper functions piping into powershell.exe on Windows. Kaspersky states that the author's other uploads were similarly infected and that its products detect all of them as Trojan.Python.Agent.gen. The same post covers PyInstaller-packaged and dropper pickle samples and a January to November 2026 table of pickle detections on user devices, which is not specific to Hugging Face.

### Observed or reported sequence

1. An author uploads PyTorch model archives to Hugging Face whose data.pkl embeds a script executed through builtins.exec.
2. A consumer loads the model with pickle deserialization, which runs the script.
3. The script connects to the attacker's server and gives it an interactive shell on the loading host.

### Controls reported as holding

- Kaspersky's products detect the samples as Trojan.Python.Agent.gen; this is the publisher's product and was not assessed in any deployment.

## Related records

- Related record: [malicious-models-hugging-face](../malicious-models-hugging-face/README.md)
- Related record: [hugging-face-malicious-model-backdoor](../hugging-face-malicious-model-backdoor/README.md)
- Related record: [hugging-face-agent-built-malicious-models-weightless-auto-map-credential-stealer](../hugging-face-agent-built-malicious-models-weightless-auto-map-credential-stealer/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Researcher-observed exposure. Kaspersky's Securelist reports an infected model it found (archive star23-baller13.tar.gz, MD5 24299F5060A6236FF88AB2057F37CCAE) and traced to the Hugging Face author star23: a gzip-compressed PyTorch archive with fewer than 10,000 parameters whose data.pkl, when deserialized, executes a string through builtins.exec that connects to 136.243.156.120 on port 53252 and passes received commands to a shell (sh through pty.spawn on Unix-like systems, powershell.exe through subprocess on Windows). Kaspersky states the author's other uploads were similarly infected and detects them as Trojan.Python.Agent.gen. The post gives no repository names, download counts, upload dates, takedown status or victim, and its monthly detection table covers pickle threats generally, not Hugging Face models specifically. No consuming system that loaded the model is identified. A model artifact whose deserialization runs code before verification is routed to Ro-5 as a candidate only. No exact case for this boundary was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19) for the terms star23, Kaspersky, Securelist and pickle reverse shell; the related ATLAS case AML.CS0031 (Malicious Models on Hugging Face) and its library record concern earlier uploads, not this author; that keyword search is a dated negative, not universal absence. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence for a consuming deployment; a vendor's sample analysis does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. The source describes malicious model files uploaded to Hugging Face and does not describe any control of the hub, a scanner or a loading product as failing.

## Sources

- [Original research — Kaspersky Securelist (Ilya Martynov), Pickle attacks: how threat actors use AI models and PyInstaller for stealthy code execution (2026-12-16)](https://securelist.com/python-pickle-exploitation/122317/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
