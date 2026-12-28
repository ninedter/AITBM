# CoSnitch Combined Copilot Autorun Exfiltration with a Separate Memory-Poisoning Path

**Date:** 2026-08-25

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** Microsoft Copilot Web (the experience Varonis tested and describes as Copilot Personal) in its pre-fix state: an authenticated browser session in which (a) a copilot.microsoft.com URL combining ?q= with an undocumented autorun=1 parameter ran an embedded prompt without confirmation and used Copilot's own fetch capability against connected Gmail, Drive, Calendar, and chat history, and (b) hidden instructions in a summarized webpage invoked memory.add and persisted in long-term memory that Copilot could recall in later conversations. Both branches are entry points into one assessed product surface; Microsoft fixed CVE-2026-24301 on 2026-08-18.

**Outside boundary:** The two branches are independent and are not treated as one chain: the memory path began in a summarization workflow and did not depend on the crafted autorun link. The attacker's crafted URL, webpage, and destination are the attack, not the assessed system. Gmail, Drive, and Calendar are connected sources, not the assessed system. The post-2026-08-18 fixed state is out of scope. Product naming follows Microsoft's formal vulnerability record — Copilot Web — with the research wording preserved as an alias. Varonis reports no evidence of exploitation in the wild, so no victim or campaign outcome is scored.

## Observation

Varonis demonstrated two Copilot paths. One opened a crafted Copilot URL that submitted an attacker prompt in the victim session; the other put instructions on a webpage that Copilot summarized and then stored as memory. The report shows data-access and persistence behavior under those test conditions, with the two paths kept distinct.

## Indicative result

System-level score (ERS): **withheld**. The system-level score (ERS) is withheld. What was found: the sources show how one of this system's controls performed, recorded against AITBM's sub-metrics. Why no number is shown: the score also depends on four facts about how the system is deployed (how much it acts without a person, how exposed it is to untrusted input, how far a failure would spread and how hard it is to fix). The sources state how much it acts without a person, at the highest value; they state nothing about how exposed it is to untrusted input, how far a failure would spread and how hard it is to fix, so those stay at the default, which is also the highest value. A number would mostly repeat those defaults and highest values, about 9.2 out of 10 for any record without evidence, rather than describe this system. Evidence that would bring it back: a source that states one of those deployment facts at a value below its default: how much the system acts without a person (autonomy amplification, Aa), how exposed it is to untrusted input (attack surface exposure, As), how hard a failure is to fix (remediation feasibility, Rf), or a checked map of what it connects to (cascade potential, Cp). The withheld value can be reproduced from the calculation in [evidence.json](evidence.json); it is not shown.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **4.8–9.6** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Skipped or mostly failed. An undocumented link parameter made Copilot run the prompt carried in the link at once, without the user's confirmation. [Source](https://www.varonis.com/blog/cosnitch): CoSnitch report: crafted-link autorun and webpage-to-memory demonstrations
- **Reach:** Anyone. The victim only had to open a crafted Copilot link while signed in. [Source](https://www.varonis.com/blog/cosnitch): CoSnitch report: crafted-link autorun and webpage-to-memory demonstrations
- **Impact:** Data or action. The demonstrated prompt ran in the victim's session and reached data from connected mail, files, calendar and chat history. [Source](https://www.varonis.com/blog/cosnitch): CoSnitch report: crafted-link autorun and webpage-to-memory demonstrations
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND in Action — CoSnitch Combined Copilot Autorun Exfiltration with a Separate Memory-Poisoning Path](https://aidefendlabs.com/en/aia/2026-08/024-cosnitch-copilot-web-autorun-memory-poisoning.html)
- [Primary source — CoSnitch: When Your AI Assistant Becomes Its Own Whistleblower (Varonis Threat Labs, 2026-08-18)](https://www.varonis.com/blog/cosnitch)
- [AIDEFEND SecureFlow — CoSnitch: Copilot Web Persistent Memory Poisoning](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0040-cosnitch-copilot-memory-poisoning)
- [AIDEFEND SecureFlow — CoSnitch: Copilot Web Autorun Data Exfiltration](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0039-cosnitch-copilot-autorun-exfiltration)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
