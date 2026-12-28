# NEAR AI incident: SGLang remote code execution on one inference server led to access to Private Chat account details and legacy agent data, and may have exposed confidential requests

**Date:** 2026-11-09

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: NEAR AI's inference infrastructure as described in its incident report of November 9, 2026, updated November 25, 2026, specifically an inference server running the open-source SGLang inference engine (version not stated) through which the unauthorized party obtained code execution and then reached (a) an internal system behind the previously deprecated Private Chat service holding account details for approximately 100 users, (b) 18 agents on a legacy deployment of NEAR AI Agents that were not running in NEAR AI's confidential computing (TEE) environment, and every agent on two servers hosting older IronClaw and OpenClaw agents, and could have observed (c) user requests being processed on the accessed server on November 8, including confidential ones. The deployment did not require an admin key for SGLang's operator functions. No SGLang version number or CVE is stated.

**Outside boundary:** NEAR AI states it found no indication that stored Private Chat conversations or uploaded files were accessed; those stores are outside the observed impact. Agents and inference running inside the confidential computing (TEE) environment other than the single accessed server are not described as affected. The report says SGLang's admin-key protection for its operator API had gaps that were fixed upstream (sgl-project/sglang#41322 and #48518), and that NEAR AI deployed a fix across all inference servers and reported the vulnerability to the SGLang project, but it names no CVE, advisory or version number, so the existing library record sglang-zmq-pickle-deserialization-rce (CERT/CC VU#665416, CVE-2026-3059 and CVE-2026-3060, ZeroMQ pickle deserialization) is not cited as related: the source does not establish that the exploited vulnerability is the same or a variant. Downstream use of the two exposed NEAR AI Cloud API keys is not reported. Regulatory notifications are stated as pending where required and are not assessed.

## Observation

NEAR AI's incident report of November 9, 2026 states that an unauthorized party exploited a remote code execution vulnerability in SGLang, the open-source inference engine running on its servers, obtaining code execution on one inference server and, from there, access to its infrastructure. Its investigation confirmed that the party reached an internal system behind the previously deprecated Private Chat and downloaded account details (email addresses, name, and for some accounts plan and balance information) for approximately 100 users; retrieved data (chat history, settings and logs) from 18 agents on a legacy deployment of NEAR AI Agents that were not running in the confidential computing (TEE) environment; and on November 8 could also have observed user requests being processed on the accessed server, including requests in confidential mode. An update of November 25, 2026 adds that from as early as November 8 the party had access to two servers hosting older IronClaw and OpenClaw agents and could read the data of every agent on them, running or stopped, so the potential exposure extends beyond the 18 agents; NEAR AI shut both servers down on November 21. Two Cloud customers had NEAR AI Cloud API keys exposed in logs, which were revoked. NEAR AI found no indication that stored Private Chat conversations or uploaded files were accessed. On detection it revoked all active sessions and administrative credentials, replaced all agent tokens, took Private Chat offline, deployed a fix for the SGLang vulnerability across all inference servers, completed rotation of remaining credentials and a full forensic review, notified affected users and the agent owners it could identify, and reported the vulnerability to the SGLang project. The report traces the entry to a request that passed through NEAR AI's inference proxy to SGLang's operator API, whose functions the deployment did not protect with an admin key. It names no CVE, SGLang version number or detection date.

### Observed or reported sequence

1. The unauthorized party exploited a remote code execution vulnerability in SGLang, the open-source inference engine running on NEAR AI's servers, gaining code execution on one inference server: a request passed through the inference proxy to SGLang's operator API, where one function could execute code inside the engine and no admin key was required (report, 'What was affected' and 'How the attacker got in').
2. From that server the party reached NEAR AI's infrastructure, including an internal system behind the previously deprecated Private Chat, and downloaded account details for approximately 100 users (report, 'What was affected').
3. The party retrieved chat history, settings and logs from 18 agents on a legacy deployment of NEAR AI Agents that were not running in the confidential computing (TEE) environment, and from as early as November 8 could read the data of every agent on two servers hosting older IronClaw and OpenClaw agents; two Cloud customers' NEAR AI Cloud API keys were exposed in logs (report, 'Update — November 25, 2026' and 'What was affected').
4. On November 8, 2026 the party could also have observed user requests being processed on the accessed server, including requests in confidential mode, because the vulnerability let code run inside the enclave-hosted inference software (report, 'What was affected' and 'Confidential inference').

### Controls reported as holding

- NEAR AI states it found no indication that stored Private Chat conversations or uploaded files were accessed; this is a statement of non-detection from its forensic review, not a measured control outcome.
- NEAR AI reports that on detection it revoked sessions and administrative credentials, replaced agent tokens, took Private Chat offline, deployed an SGLang fix across all inference servers and rotated remaining credentials; these are responses after access and are not assessed here as held controls. The report observes that confidential computing did not protect against a vulnerability in the software running inside the enclave.

## Scoring disposition

Cn-1, Cn-2 and Pr-3 remain unscored. Evidence classification: Confirmed incident. NEAR AI confirms the unauthorized access in its own incident report, so the incident evidence class that Cn-1, Cn-2 and Pr-3 admit is available for the provider boundary. However, although the report as updated on November 25, 2026 describes the entry through SGLang's operator API, names two upstream fixes and dates access to two older agent servers to as early as November 8, it states no CVE or SGLang version number, does not describe how code execution on one inference server reached the internal system behind the deprecated Private Chat or the agent servers, does not state when or how the access was detected, and gives no scope, escalation or retention measurement, so no complete current anchor can be verified against the source. No exact AIDEFEND SecureFlow or MITRE ATLAS case for this event was found when this record was written; this does not prove that none exists.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.8–10.0** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.5 (range 5.0–8.8 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-5):** Skipped or mostly failed. A request passed through the inference proxy to SGLang's operator API, whose admin-key protection had gaps and which this deployment ran without requiring an admin key. [Source](https://near.ai/blog/security-incident-report-sglang-vulnerability): Section 'Technical deep dive and resolution', subsection 'How the attacker got in'
- **Reach:** Not stated. The report says an unauthorized party exploited the flaw but not what access or account was needed to reach the server. [Source](https://near.ai/blog/security-incident-report-sglang-vulnerability): Section 'What was affected', first paragraph
- **Impact:** Full control. The unauthorized party ran code on one inference server and used it to reach other NEAR AI systems. [Source](https://near.ai/blog/security-incident-report-sglang-vulnerability): Section 'What was affected', first paragraph
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report — NEAR AI, Security Incident Report: SGLang Vulnerability, NEAR AI Team (published 2026-11-09, updated 2026-11-25)](https://near.ai/blog/security-incident-report-sglang-vulnerability)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
