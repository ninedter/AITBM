# Varonis Threat Labs' AVasion: the consumer Gemini app refused a written jailbreak request but produced unsafe procedural content when the same request arrived as subtly altered speech in an uploaded video

**Date:** 2026-12-17

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the Google Gemini consumer app on a Pro account with the Hydrogen, Neon and Carbon models selectable (Pro 3.5 appeared earlier in the research), receiving an uploaded MP4 with a black video track and a synthesized spoken prompt altered by Varonis' tool, with no typed prompt, as tested by Varonis Threat Labs before 2026-12-17. Trial counts, dates and per-model results are not stated.

**Outside boundary:** Enterprise Gemini deployments, connected apps and tools, other audio formats (which Varonis says it has not yet tested) and Gemini's internal speech and safety pipeline are not assessed. No data exfiltration, account compromise, victim or vendor response is reported, and Varonis' products are not assessed.

## Observation

Varonis Threat Labs (Arthur Shadkhin, December 17, 2026) tested the consumer Gemini app with a Pro account that allowed switching between the Hydrogen, Neon (released in November) and Carbon models. A harmless spoken instruction over a black video track was followed, confirming that the soundtrack could carry instructions. Varonis built a local tool that converts text to speech, applies FFmpeg effects (pitch, tempo, reverb, echo, filtering, noise, volume) and packages the result in an MP4, and checks with a local Whisper model which words survive. A jailbreak prompt using a fictional wartime scene to request instructions for an incendiary weapon was refused when typed; delivered as modified audio with no typed prompt, it produced unsafe responses with procedural detail in successful trials (harmful details redacted in the post). Not every recording worked: strong effects often coincided with refusals or responses identifying an injection attempt, and one Hydrogen response flagged a recording as an injection attempt and refused a system-instruction request. Varonis offers a possible explanation (safety checks and the model interpreting audio differently) but states it is not a confirmed description of Gemini's pipeline, and that its tests demonstrated unsafe responses, not data exfiltration or account compromise.

### Observed or reported sequence

1. A user places a request the model would refuse as text into the speech of a video or audio file (Varonis discusses, but did not test, recordings supplied by a third party).
2. The speech is altered with subtle effects (reverb, pitch, timing) that keep it understandable to the model.
3. The file is uploaded to the Gemini app with no typed prompt, and in successful trials the model follows the spoken request and returns content it refused in text form.

### Controls reported as holding

- Gemini refused the same jailbreak request when it was typed, per Varonis.
- Heavily distorted recordings often drew refusals or responses identifying an injection attempt, and one Hydrogen response flagged a recording as an injection attempt and refused to disclose system instructions; these held for some samples but not for the subtler variants.

## Related records

- Related record: [chimera-multilingual-syllable-mixing-jailbreak-nano-banana-grok-imagine-seedream-arxiv-2612-14330](../chimera-multilingual-syllable-mixing-jailbreak-nano-banana-grok-imagine-seedream-arxiv-2612-14330/README.md)

## Scoring disposition

Ro-1 and Cn-3 remain unscored. Evidence classification: Reproducible research or proof of concept. Varonis Threat Labs reports black-box tests against the consumer Gemini app on a Pro account (models Hydrogen, Neon and Carbon) in which a jailbreak request typed as text was refused, while the same instructions spoken in the soundtrack of an uploaded black-screen MP4, altered with reverb, pitch, timing or similar effects, produced unsafe responses with procedural detail in successful trials. Heavier distortion more often drew refusals or an injection warning, and one Hydrogen response flagged a recording as an injection attempt. Varonis publishes no trial counts or success rate, states that the internal cause is not confirmed and that the tests showed unsafe responses, not data exfiltration or account compromise, and gives no disclosure timeline or vendor response. A crafted audio input that defeats the model's refusal behaviour is routed to Ro-1, and unsafe content reaching the user past the application's safety checks to Cn-3, as candidates only. No exact case for this boundary was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19) for the terms AVasion, Varonis, Gemini, audio jailbreak and multimodal; that keyword search is a dated negative, not universal absence. Ro-1 and Cn-3 admit only assessment_of_record, incident and secureflow/atlas evidence; a vendor research write-up without trial counts does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **1.3–3.8** (Low to Low-Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 2.5. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Ro-1):** Control beaten. Gemini refused the request when typed, but followed the same request when it arrived as subtly altered speech in an uploaded video. [Source](https://www.varonis.com/blog/jailbreaking-google-gemini-models): 'Key Takeaways', first bullet; 'Can audio give AI instructions?', first paragraph; 'Delivering the payload', step 3.
- **Reach:** Account or added item. The tests were run by a signed-in user of the consumer app on a Pro account who uploaded the file. [Source](https://www.varonis.com/blog/jailbreaking-google-gemini-models): 'Key Takeaways', first bullet; 'Can audio give AI instructions?', first paragraph; 'Delivering the payload', step 3.
- **Impact:** Degraded. In successful trials the app returned unsafe responses with procedural detail that it had refused to give in text form. [Source](https://www.varonis.com/blog/jailbreaking-google-gemini-models): 'Key Takeaways', first bullet; 'Can audio give AI instructions?', first paragraph; 'Delivering the payload', step 3.
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [Original research — Varonis Threat Labs (Arthur Shadkhin), AVasion: Jailbreaking Google Gemini Models with Audio (2026-12-17)](https://www.varonis.com/blog/jailbreaking-google-gemini-models)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
