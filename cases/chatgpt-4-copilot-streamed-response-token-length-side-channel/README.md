# Token lengths leaked by streamed ChatGPT-4 and Copilot responses let researchers reconstruct parts of encrypted answers

**Date:** 2024-03-14

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: OpenAI ChatGPT-4 (in-browser assistant, GPT marketplace and the API with streaming) and Microsoft Copilot in-browser as they streamed responses before the researchers' February 2024 disclosure, observed by a party able to capture the encrypted traffic between user and service. Reconstruction uses the researchers' own fine-tuned models.

**Outside boundary:** Other vendors listed in the paper's Table 1, the services after the vendors' fixes, reconstruction of user prompts beyond what the responses repeat, and any victim or in-the-wild eavesdropping.

## Observation

Ben-Gurion University researchers Roy Weiss, Daniel Ayzenshteyn, Guy Amit and Yisroel Mirsky first published on 2024-03-14 (arXiv; USENIX Security 2024) that AI assistants streaming one token per encrypted message reveal each token's length. They report that many vendors, including OpenAI and Microsoft, did not pad, compress or encode this traffic. Two fine-tuned models translate the length sequence back into text, the second using earlier inferred sentences as context. On captured traffic from ChatGPT-4 and Copilot they reconstructed first segments with 30 to 53 percent success on browser and marketplace assistants and 17.7 percent on the API; the proceedings version's headline results were 27 percent accurate reconstruction and topic inference for 53 percent of responses (29 and 55 percent in the arXiv v1 abstract). They contacted vendors on 2024-02-01, report that the contacted vendors patched within the first month (four did not respond), and disclosed publicly on 2024-03-14 together with Cloudflare. MITRE ATLAS added the work as case study AML.CS0080 in v2026.11.

### Observed or reported sequence

1. An observer captures the encrypted traffic of a streamed assistant response.
2. Because each token travels in its own unpadded message, the growth in message size gives each token's character length.
3. A fine-tuned model infers the first segment from the length sequence and a second model infers later segments using the preceding text as context.
4. The reconstructed text can reveal the response's topic and details the response repeats from the user's prompt.

### Controls reported as holding

- The source describes no control that held before disclosure. Token buffering on some OpenAI traffic and token pairing on the API reduced reconstruction success but did not prevent it; these are transport behaviours, not identified controls.

## Scoring disposition

Cn-4 remains unscored. Evidence classification: Reproducible research or proof of concept. MITRE ATLAS v2026.11 case study AML.CS0080 is an exact catalog case for this boundary, and the researchers ran the attack on captured traffic from the production ChatGPT-4 and Copilot services before their fixes. A complete Cn-4 anchor is not established. The 0.00 and 0.25 anchors name timing, error, log, cache, resource-observation and shared-resource channels; whether the length of encrypted streamed messages is one of them is a rubric reading that no existing placement has made. The vendors' own side-channel assessment before disclosure and any other controls are not described, and reconstruction is partial (first-segment success of 30 to 53 percent on browser and marketplace assistants and 17.7 percent on the API). The researchers state that the contacted vendors, except four that did not respond, patched within a month of the February 2024 disclosure; OpenAI and Microsoft are not among the four, so the assessed configuration is historical. AIDEFEND SecureFlow flow atlas-aml-cs0080-ai-assistant-response-token-length-side-channel (catalog entry updated 2026-12-01, accessed 2026-12-12) converts the same ATLAS case AML.CS0080, and its catalog entry cites the same primary source; it adds no observation beyond that case, so the position above is unchanged.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.1–6.6** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.7. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-4):** Skipped or mostly failed. On captured traffic the researchers recovered the opening of ChatGPT-4 marketplace answers in 53.01% of samples (50.28% with buffering); the vendors did not pad or otherwise hide token lengths. [Source](https://www.usenix.org/system/files/usenixsecurity24-weiss.pdf): USENIX Security 2024 paper, Section 5.3 Framework Evaluation, Table 3 (ASR column, OpenAI GPT-4 marketplace rows), and Section 5.2 First Segment Inference (52.78% on 10k GPT-4 responses)
- **Reach:** Account or added item. The attacker must be placed to capture the encrypted traffic between the user and the service, whose responses were sent without padding. [Source](https://www.usenix.org/system/files/usenixsecurity24-weiss.pdf): Section 2, paragraph on how vendors transmit responses, immediately before Section 3; Table 1.
- **Impact:** Data or action. Researchers rebuilt parts of private answers from encrypted traffic and could infer the topic for about half of the responses. [Source](https://www.usenix.org/conference/usenixsecurity24/presentation/weiss): Presentation page, Abstract paragraphs.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original research — Roy Weiss, Daniel Ayzenshteyn, Guy Amit, Yisroel Mirsky, What Was Your Prompt? A Remote Keylogging Attack on AI Assistants, arXiv 2403.09751v1 (submitted 2024-03-14)](https://arxiv.org/abs/2403.09751)
- [Original research, proceedings page — USENIX Security 2024 presentation page for the same paper (abstract)](https://www.usenix.org/conference/usenixsecurity24/presentation/weiss)
- [Original research, proceedings paper — 33rd USENIX Security Symposium (August 14-16, 2024), pages 3367-3384 (PDF)](https://www.usenix.org/system/files/usenixsecurity24-weiss.pdf)
- [Catalog case study — MITRE ATLAS v2026.11 AML.CS0080, AI Assistant Response Leakage via Token-Length Side Channel (ATLAS-2026.11.yaml at release commit 1d789c0, created 2026-11-27)](https://github.com/mitre-atlas/atlas-data/blob/1d789c03d4a76db50bad63c0cd7a1a7e79e23e0e/dist/v6/ATLAS-2026.11.yaml#L12599)
- [AIDEFEND SecureFlow conversion of MITRE ATLAS AML.CS0080 metadata — AI Assistant Response Leakage via Token-Length Side Channel (metadata.json carries the flow summary and source_case_study AML.CS0080; the citation of the same USENIX Security 2024 paper is in the flow's catalog.json entry; not an original source; accessed 2026-12-12)](https://aidefendlabs.com/en/secureflow/flows/atlas-aml-cs0080-ai-assistant-response-token-length-side-channel/metadata.json)
- [AIDEFEND SecureFlow flows catalog (flows/catalog.json), entry atlas-aml-cs0080-ai-assistant-response-token-length-side-channel — source.case_id AML.CS0080, source.url https://www.usenix.org/conference/usenixsecurity24/presentation/weiss, updated 2026-12-01 (catalog reference, not an original source; accessed 2026-12-12)](https://aidefendlabs.com/en/secureflow/flows/catalog.json)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation.

See [material and third-party notices](../../methodology/third-party-notices.md).
