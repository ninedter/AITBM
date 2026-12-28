# Ollama Windows Auto-Update Persistent RCE

**Date:** 2026-07-07

**Purpose:** Public evidence and assessment boundary

**Status:** not-scorable

## Scope

**Assessed system:** Striga and CERT describe a Windows updater path traversal and missing update signature verification under attacker-influenced update responses.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

Striga and CERT Polska describe Windows updater flaws that allow a malicious update response to place an executable outside staging and bypass signature verification; a Startup-folder placement can persist across logins under the reported conditions. Striga reported no fix at publication, when 0.22.0 was the current release. Ollama later changed the Windows update flow in commit 3d5a011 (pull request 16100), listed in the notes for v0.23.3 of May 12, 2026: the commit names the staging folder after a hash of the ETag header, rejects unsafe file names and checks the installer's signature. The commit and release notes do not name the CVEs.

## Scoring disposition

Retained as unscored context for the disclosed path. Missing for admission: an AI model/tool decision mediating the update path, or a separately assessed AI-specific artifact admission boundary.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.7–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Ro-5):** Skipped or mostly failed. The Windows updater has a staging folder and a verification step, but a response header can escape the folder and the update signature is not verified. [Source](https://www.striga.ai/research/ollama-windows-auto-update-rce): Path Traversal Through the ETag Header; The Verification That Verifies Nothing; Proof
- **Reach:** Account or added item. The CNA vector is adjacent network with no privileges. Striga says a forged update response needs TLS interception, DNS hijacking with a forged certificate, an edited hosts file or a local foothold. [Source](https://cveawg.mitre.org/api/cve/CVE-2026-42249): CVE-2026-42249 containers.cna.metrics CVSS 4.0 vector (AV:A, PR:N); Striga write-up, proof section on how an update response reaches the victim
- **Impact:** Full control. Striga reproduced a malicious update response placing an executable outside staging, and a Startup-folder placement runs again at each login. [Source](https://www.striga.ai/research/ollama-windows-auto-update-rce): Path Traversal Through the ETag Header; The Verification That Verifies Nothing; Proof
- **Sub-metric match:** The closest sub-metric covers this failure only in part.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND SecureFlow — Ollama Windows Auto-Update Persistent RCE](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0023-ollama-windows-auto-update-persistent-rce)
- [Ollama Updates Itself Into Persistent RCE on Windows (Striga)](https://www.striga.ai/research/ollama-windows-auto-update-rce)
- [Vulnerabilities in Ollama software (CERT Polska)](https://cert.pl/en/posts/2026/04/CVE-2026-42248/)
- [CVE Program published CNA record: CVE-2026-42248](https://cveawg.mitre.org/api/cve/CVE-2026-42248)
- [CVE Program published CNA record: CVE-2026-42249](https://cveawg.mitre.org/api/cve/CVE-2026-42249)
- [app: harden update flows (#16100) (Ollama)](https://github.com/ollama/ollama/commit/3d5a011a2e79aced5f0adea79bd06159eb04f587)
- [Ollama v0.23.3 release notes, listing 'app: harden update flows' as a change from v0.23.2 (github.com)](https://github.com/ollama/ollama/releases/tag/v0.23.3)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
