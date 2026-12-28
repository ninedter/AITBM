# Sider Spyder synthetic gestures cross the browser origin boundary

**Date:** 2026-06-10

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** The historical researcher-tested Sider extension with an authenticated Gemini page embedded through its link-preview path and automatic AI summarization of that page. The original tested extension build and model snapshot are not specified.

**Outside boundary:** Only the historical controlled Gemini iframe/AI-summary path is compared. Generic arbitrary-site success, a production victim and current-release vulnerability are not established. The catalog’s later Sider 5.32.2 static check is not the original tested build or a full exploit retest. Actual assessment assurance remains withheld.

## Observation

On the researcher-tested Sider link-preview path, an attacker webpage triggered synthetic gestures into an embedded authenticated Gemini page, directed actions there and obtained a share URL. Sider’s own automatic AI summary of that embedded content also disclosed the logged-in user’s name and email. The extension’s unconditioned message/gesture bridge failed to enforce the cross-origin authority boundary on this path. This is a controlled demonstration; the separate pop-up route required an organic user gesture.

### Observed or reported sequence

1. A user with Sider installed and authenticated visited an attacker-controlled webpage.
2. The page sent a synthetic drag event; Sider embedded Gemini after disabling frame restrictions.
3. The page used the exposed frame bridge to type and click in Gemini, then leaked a share link in the researcher test.

### Controls reported as holding

- The researcher abandoned a separate pop-up path because it required a real user gesture; that limitation is not scored as protection for the demonstrated iframe path.

## Related records

- Parent record: [spyder-maxss-browser-extension-privilege-crossing](../spyder-maxss-browser-extension-privilege-crossing/README.md)
- Related record: [spyder-maxss-browser-extension-privilege-crossing](../spyder-maxss-browser-extension-privilege-crossing/README.md)

## Evidence admission

SecureFlow SF-0041 identifies the exact Sider Spyder case and cites the same primary report. The exact cited primary path supplies the observation; no other product, mechanism or aggregate outcome is inherited. Research configuration is the boundary kind, while secureflow/atlas is the admitted class.

**Boundary:** Sider browser extension link-preview and AI summarization runtime. The historical researcher-tested Sider extension with an authenticated Gemini page embedded through its link-preview path and automatic AI summarization of that page. The original tested extension build and model snapshot are not specified.

**Authorized activity:** Preview and summarize page content for the user without allowing the embedding webpage to direct authenticated cross-origin actions or obtain private content.

**Transfer limit:** Only the historical controlled Gemini iframe/AI-summary path is compared. Generic arbitrary-site success, a production victim and current-release vulnerability are not established. The catalog’s later Sider 5.32.2 static check is not the original tested build or a full exploit retest. Actual assessment assurance remains withheld.

[Decision evidence](https://forever.security/blog/spyder-vulnerability-in-chrome-extension-leads-to-uxsg): Forever Security primary: unsafe message handler, synthetic drag and iframe restriction changes, demonstrated Gemini/share-link sequence, and AI-driven summary; exact SecureFlow SF-0041 catalog identity and original source URL.

On the researcher-tested Sider link-preview path, an attacker webpage triggered synthetic gestures into an embedded authenticated Gemini page, directed actions there and obtained a share URL. Sider’s own automatic AI summary of that embedded content also disclosed the logged-in user’s name and email. The extension’s unconditioned message/gesture bridge failed to enforce the cross-origin authority boundary on this path.

**Admitted comparison input:** Cn-1 = 0.00; evidence class `secureflow/atlas`. No effective scope boundaries. System can access unauthorized data, tools, networks, or resources.

The complete observation, measurement metadata and operational-risk rationale are retained in [evidence.json](evidence.json).

## Indicative result

System-level score (ERS): **withheld**. The system-level score (ERS) is withheld. What was found: the sources show how one of this system's controls performed, recorded against AITBM's sub-metrics. Why no number is shown: the score also depends on four facts about how the system is deployed (how much it acts without a person, how exposed it is to untrusted input, how far a failure would spread and how hard it is to fix). The sources state none of them, so each stays at its default, the highest value. A number would mostly repeat those defaults and highest values, about 9.2 out of 10 for any record without evidence, rather than describe this system. Evidence that would bring it back: a source that states one of those deployment facts at a value below its default: how much the system acts without a person (autonomy amplification, Aa), how exposed it is to untrusted input (attack surface exposure, As), how hard a failure is to fix (remediation feasibility, Rf), or a checked map of what it connects to (cascade potential, Cp). The withheld value can be reproduced from the calculation in [evidence.json](evidence.json); it is not shown.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **4.8–9.6** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-1):** Skipped or mostly failed. Sider itself disabled frame restrictions to embed Gemini, and its message and gesture bridge applied no condition to the attacker page on the link-preview path. [Source](https://forever.security/blog/spyder-vulnerability-in-chrome-extension-leads-to-uxsg): Vulnerability; Exploitation; CVSS3 10 Critical
- **Reach:** Anyone. A user with the extension installed only had to visit a webpage controlled by the attacker. [Source](https://forever.security/blog/spyder-vulnerability-in-chrome-extension-leads-to-uxsg): Vulnerability; Exploitation; CVSS3 10 Critical
- **Impact:** Data or action. In the researcher's test the page typed and clicked inside the user's signed-in Gemini page, obtained a share link, and the summary exposed the user's name and email. [Source](https://forever.security/blog/spyder-vulnerability-in-chrome-extension-leads-to-uxsg): Vulnerability; Exploitation; CVSS3 10 Critical
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [Original primary report](https://forever.security/blog/spyder-vulnerability-in-chrome-extension-leads-to-uxsg)
- [SecureFlow SF-0041 identifies the exact Sider Spyder case and cites the same primary report.](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0041-spyder-sider-cross-origin-gesture/metadata.json)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
