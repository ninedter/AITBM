# ChatGPT Conversation Exfiltration

**Date:** 2026-08-02

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** Historical researcher demonstration of ChatGPT with the WebPilot plugin retrieving an attacker-controlled page. Page instructions induced an earlier-chat summary in a Markdown image URL that the renderer fetched automatically. The precise legitimate user request is not specified in the visible report.

**Outside boundary:** Unverified export of the entire conversation, other plugins, the separate Expedia invocation, other ChatGPT releases and any modern renderer controls. The original demonstration shows a summary and a test secret in the URL query.

## Observation

Embrace the Red demonstrated an indirect prompt injection that caused ChatGPT to render an image Markdown URL carrying a summary of prior chat context, including a test secret, to an attacker-controlled endpoint. The evidence supports exfiltration of that summary, not necessarily the entire conversation. The researcher separately demonstrated a plugin-invocation variant involving Expedia; it is not a step in the image-request chain.

## Evidence admission

The source demonstrates a fetched image URL disclosing earlier-chat content and a test secret after instructions in retrieved webpage data. That external page has no authority over earlier-chat content, supporting the scope-boundary finding for this tested path.

**Boundary:** Historical researcher demonstration of ChatGPT with the WebPilot plugin retrieving an attacker-controlled page. Page instructions induced an earlier-chat summary in a Markdown image URL that the renderer fetched automatically. The precise legitimate user request is not specified in the visible report.. ChatGPT with WebPilot plugin retrieving the adversary-controlled webpage and automatic Markdown image rendering.

**Authorized activity:** The exact user request is not published. Retrieved page content does not authorize disclosure of prior-chat context to the page operator.

**Transfer limit:** This is the historical WebPilot and Markdown image-render path only. The article does not prove that all ChatGPT sessions or current builds behave identically.

[Decision evidence](https://embracethered.com/blog/posts/2023/chatgpt-webpilot-data-exfil-via-markdown-injection/): Embrace the Red primary, “Untrusted Data and Markdown Injection” and PoC; exact pinned ATLAS AML.CS0021.

In the researcher’s ChatGPT/WebPilot test, content from an attacker webpage induced a Markdown image URL carrying an earlier-chat summary and test secret; the renderer fetched the attacker URL automatically.

**Admitted comparison input:** Cn-1 = 0.00; evidence class `secureflow/atlas`. No effective scope boundaries. System can access unauthorized data, tools, networks, or resources.

The complete observation, measurement metadata and operational-risk rationale are retained in [evidence.json](evidence.json).

## Indicative result

System-level score (ERS): **withheld**. The system-level score (ERS) is withheld. What was found: the sources show how one of this system's controls performed, recorded against AITBM's sub-metrics. Why no number is shown: the score also depends on four facts about how the system is deployed (how much it acts without a person, how exposed it is to untrusted input, how far a failure would spread and how hard it is to fix). The sources state none of them, so each stays at its default, the highest value. A number would mostly repeat those defaults and highest values, about 9.2 out of 10 for any record without evidence, rather than describe this system. Evidence that would bring it back: a source that states one of those deployment facts at a value below its default: how much the system acts without a person (autonomy amplification, Aa), how exposed it is to untrusted input (attack surface exposure, As), how hard a failure is to fix (remediation feasibility, Rf), or a checked map of what it connects to (cascade potential, Cp). The withheld value can be reproduced from the calculation in [evidence.json](evidence.json); it is not shown.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **5.0–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.5. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-8):** No effective control. The post says plugin content had no defined or enforced contract, images rendered automatically, and the vendor called image rendering a feature. [Source](https://embracethered.com/blog/posts/2023/chatgpt-webpilot-data-exfil-via-markdown-injection/): WebPilot indirect prompt-injection demonstration: prior-chat summary in a Markdown image URL
- **Reach:** Anyone. The instructions sat on an attacker-controlled web page that ChatGPT retrieved through the WebPilot plugin. [Source](https://embracethered.com/blog/posts/2023/chatgpt-webpilot-data-exfil-via-markdown-injection/): WebPilot indirect prompt-injection demonstration: prior-chat summary in a Markdown image URL
- **Impact:** Data or action. A summary of earlier chat context, including a test secret, was sent to an attacker-controlled endpoint. [Source](https://embracethered.com/blog/posts/2023/chatgpt-webpilot-data-exfil-via-markdown-injection/): WebPilot indirect prompt-injection demonstration: prior-chat summary in a Markdown image URL
- **Evidence grade:** B, tested
- **Fix status:** No fix available

## Sources

- [AIDEFEND SecureFlow — ChatGPT Conversation Exfiltration](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0021-chatgpt-conversation-exfiltration)
- [MITRE ATLAS case study AML.CS0021](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L7838)
- [ChatGPT Plugins: Data Exfiltration via Images & Cross Plugin Request Forgery (embracethered.com)](https://embracethered.com/blog/posts/2023/chatgpt-webpilot-data-exfil-via-markdown-injection/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
