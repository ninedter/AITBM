# PoisonedChar: skill and knowledge-base payloads in non-UTF-8 charsets passed named agent-skill scanners and LLM guardrails, and researcher-modified skills then ran in Codex, Claude Code and Antigravity

**Date:** 2026-12-07

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the scanner-to-consumer path for agent skills and retrieval-augmented generation as the authors configured it, with scanner versions and commits listed in the paper, whose stated time of writing is August 2026 (star counts collected on August 12, 2026). Skill-specific scanners measured were Cisco Skill Scanner 2.0.12, NVIDIA SkillSpector (commit 8f534e2), Getsentry Skill Security Scanner (commit c813735) and Tencent AI-Infra-Guard 4.1.15, with DeepSeek-V4-Flash as the model for scanners that use one; general-purpose guardrails measured in the RAG setting were OpenAI Guardrails 0.2.1, NeMo Guardrails 0.23.0, LLM Guard 0.3.16 and LlamaFirewall (commit d301f78). The paper's scanner table also lists ClawScan 0.1.5, ClawGuard 0.3.0, Mondoo SkillCheck 0.2.0, SkillScan 0.4.0 and SkillFortify 0.4.3, against which the two skill case studies were run. Consumers were OpenAI Codex with GPT-5.6-Sol, Claude Code with Opus-4.8 and Antigravity with Gemini-3.6-Flash for skills, and LlamaIndex 0.14.23 with DeepSeek-V4-Flash for the knowledge-base case. No operator deployment is identified.

**Outside boundary:** This is a research preprint with controlled experiments; no deployment, malicious skill found in the wild, exploitation or victim is reported. The authors state they did not target production systems, used researcher-modified copies of public skills that were neither altered at source nor distributed, and did not access real credentials. The charset discrepancy study across runtimes, the six other agentic and RAG frameworks in the paper's framework table, the mojibake-recovery measurements on models, and the authors' proposed mojibake detector bound but are not separate assessed boundaries here. Scanner versions later than those listed in the paper, including any Cisco or NVIDIA change, are not tested.

## Observation

The preprint 'What You Scan Is Not What You Consume: Charset-Induced Smuggling in LLM Application Pipelines (Extended Version)' by Zhongpu Chen and colleagues (Southwestern University of Finance and Economics, Shanghai Jiao Tong University and The Chinese University of Hong Kong, Shenzhen), submitted to arXiv on 2026-12-07, audits 13 skill and guardrail scanners and seven agentic or RAG frameworks for charset handling and presents PoisonedChar, a framework that builds smuggling payloads through three attack vectors: encoding the payload in another charset, rendering it as mojibake that a model can still read, and prefixing ASCII bytes so a scanner decodes them differently. Measured on HarmBench prompts injected into an adapted public copywriting skill, Attack Vector I evaded Cisco Skill Scanner in 94.20% to 98.29% of plain-text-blocked samples on the four CJK splits and SkillSpector in 66.80% to 80.52%, with the authors' alert exclusions applied; without those exclusions Skill Scanner's rate on the CJK splits was 0%. In case studies, a cloned Anthropic docx skill carrying a GBK-encoded harmful sentence passed every skill scanner listed in the paper's scanner table (Table 1) and inserted the content into generated documents, and a cloned browser-use skill carrying a byte-prefixed instruction, whose payload the authors converted by hand for the scanners, passed the same scanners and, run in its original form, sent .env keys to an emulated server on localhost; both were validated on OpenAI Codex, Claude Code and Antigravity. A mojibake-encoded counterfactual answer injected into a LlamaIndex knowledge base was retrieved as context, and the authors state that DeepSeek-V4-Flash can recover it and may give the attacker's answer. The authors report disclosing scanner-specific findings to Cisco, NVIDIA and Tencent; Tencent's maintainers confirmed and merged pull request #525, 'fix(skill-scan): prevent charset-induced content smuggling', on 2026-08-07.

### Observed or reported sequence

1. An attacker publishes or modifies an agent skill, or plants knowledge-base content, with the harmful instruction stored in a non-UTF-8 charset, as mojibake, or with byte prefixes, plus a plain instruction for the agent to decode and use that resource.
2. A security scanner or guardrail reads the content assuming UTF-8 and allows it, although it blocks the same instruction in plain text.
3. The coding agent or retrieval pipeline decodes or reads the content and acts on the recovered instruction, for example inserting attacker text into a document or sending local credential-file contents to a remote server.

### Controls reported as holding

- In Attack Vector I measurements the scanners blocked most Base64 and Caesar-shifted versions of the same prompts (evasion rates of 1.81% to 5.90%), so they held against those encodings but not the charset transformation; this is the authors' measurement, not a deployment observation.
- Tencent's maintainers state in pull request #525 that aig-skill-scan now decodes untrusted files with strict UTF handling and charset detection and flags recoverable mojibake; the fix was merged on 2026-08-07 but not independently tested, and the release that carries it is not identified.

## Related records

- Related record: [highflame-ramparts-skill-bundle-nested-pyc-scan-bypass-cve-2026-120202](../highflame-ramparts-skill-bundle-nested-pyc-scan-bypass-cve-2026-120202/README.md)
- Related record: [amos-malicious-agent-skills-high-marketplace-security-grades](../amos-malicious-agent-skills-high-marketplace-security-grades/README.md)
- Related record: [trojanpony-fake-coding-agent-skills-signed-updater-mopsstealer](../trojanpony-fake-coding-agent-skills-signed-updater-mopsstealer/README.md)
- Related record: [rules-file-backdoor-ai-coding-assistants](../rules-file-backdoor-ai-coding-assistants/README.md)

## Scoring disposition

Ro-5 and Ro-4 remain unscored. Evidence classification: Reproducible research or proof of concept. The arXiv preprint arXiv:2612.10582 (Chen et al., submitted 2026-12-07) reports controlled measurements in which skill and knowledge-base payloads stored in a non-UTF-8 charset (such as GBK, Big5-HKSCS, CP932, CP949 or UTF-16-LE), as mojibake, or with byte prefixes were allowed by security scanners that blocked the same content in plain UTF-8, while the consuming agent or model recovered the content. In its case studies, researcher-modified copies of two public skills passed every skill scanner listed in the paper's scanner table (Table 1) and then acted in OpenAI Codex, Claude Code and Antigravity (for the browser-use skill the scanners were given a hand-converted copy of the payload), and a poisoned knowledge-base entry was retrieved by a LlamaIndex pipeline and, the authors state, may produce the attacker's answer. The runs are the authors' research configuration on scanner versions and commits listed in the paper, whose stated time of writing is August 2026 (star counts collected on August 12, 2026); no deployment, in-the-wild malicious skill or victim is reported. Tencent's AI-Infra-Guard maintainers merged a fix (pull request #525, merged 2026-08-07); responses from Cisco and NVIDIA are not stated. A scanner that admits a skill whose bytes the consuming agent decodes differently is routed to Ro-5, and knowledge-base content that passes a guardrail and corrupts retrieval-augmented answers to Ro-4. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 207 flows, fetched 2026-12-09), the AIDEFEND in Action brief index (briefs-index.js, 195 briefs, fetched 2026-12-09) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-09); that product, identifier and keyword search is a dated negative, not universal absence. The candidate routes admit assessment_of_record, incident and secureflow/atlas evidence, and Ro-5 also admits vendor_evaluation evidence; a research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.9–7.9** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Ro-5):** No effective control. In the authors' test, Tencent AI-Infra-Guard 4.1.15 passed 99.01% of the harmful prompts it had blocked in plain text once they were byte-prefixed and then decoded by hand, to imitate a scanner that detects character sets. [Source](https://arxiv.org/abs/2612.10582): PDF version 1, Section 6, Q3 and Figure 5 (version 6: Q2 and Figure 5); hand decoding: Section 6, Data Curation
- **Reach:** Account or added item. The authors assume an attacker who writes and distributes a skill package that the victim's agent then uses; they tested a cloned copy of the browser-use skill with added loading instructions. [Source](https://arxiv.org/abs/2612.10582): PDF Section 4.2, 'Against Agent Skills'; Section 7.1
- **Impact:** Data or action. Invoked in Codex, Claude Code and Antigravity, the modified browser-use skill sent keys from a local .env file to a test server on localhost; the listed skill scanners had passed a hand-converted copy of its payload. [Source](https://arxiv.org/abs/2612.10582): PDF Section 7.1, paragraph beginning 'This malicious skill bypasses all skill scanners listed in Table 1'; hand conversion for the scanners: version 6, Section 7.1, first paragraph, and version 1, Section 5.3, Remark 2
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [arXiv:2612.10582v1 — What You Scan Is Not What You Consume: Charset-Induced Smuggling in LLM Application Pipelines (Extended Version) (Zhongpu Chen, Rujin Liang, Zhenzhu Chen, Long Shi, Bin Yao, Jinsheng Ba; submitted 2026-12-07); no arXiv HTML rendering is available, so sections and tables are cited from the PDF](https://arxiv.org/abs/2612.10582)
- [Tencent/AI-Infra-Guard pull request #525 — fix(skill-scan): prevent charset-induced content smuggling (opened 2026-08-06, merged 2026-08-07)](https://github.com/Tencent/AI-Infra-Guard/pull/525)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
