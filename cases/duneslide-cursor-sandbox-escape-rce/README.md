# DuneSlide: Two LLM-Controlled Paths Escaped Cursor's Terminal Sandbox

**Date:** 2026-08-25

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** Cato AI Labs' reported pre-fix Cursor 2.x research configuration with terminal sandboxing: one branch manipulates the model-selected working_directory; a separate branch exploits a fail-open symlink canonicalization check in Write. Each can reach the cursorsandbox helper, allowing subsequent commands in that same injected workflow to run outside terminal isolation. The branches are alternatives, not consecutive prerequisites or a claim that every build co-deployed both defects.

**Outside boundary:** The malicious MCP output and poisoned web-search content are the attack, not the assessed system. Cursor 3.0 and later is out of scope: it shipped on 2026-04-02 containing both fixes, three months before Cato published. The underlying model is not assessed — the finding is that an LLM-selected parameter was treated as a security decision, not that the model behaved defectively. No in-the-wild exploitation is reported, so no victim or campaign outcome is scored.

## Observation

Cato Networks documented two Cursor sandbox failures. One let a model-selected working directory expand the write boundary; the other let a write-only symlink evade a project-path check. Either could change a helper executable that later ran outside the intended sandbox. The two CVEs describe distinct routes to that asset. Wiz Research's GhostApproval report (2026-07-08) gives a second account of the CVE-2026-50549 symlink write: in Wiz's description, Cursor's diff view showed the symlink path and clicking Accept wrote to the resolved target. Cursor's advisory credits both Cato AI Labs and the Wiz researcher; the two accounts differ on whether an approval step was shown.

## Indicative result

Indicative ERS range: **1.6–10.0** (Low to Critical; no band is established), with evidence for 1 of 26 applicable sub-metrics. Midpoint 5.9. With no evidence the midpoint would be 9.2. The observed remediation feasibility (Rf 0.00) moves it. Unknown ORP dimensions and ACI are held at 1.00; the range does not vary them.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **6.9–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-1):** Skipped or mostly failed. The terminal sandbox had a write boundary, but a working directory chosen by the model widened it without being checked. [Source](https://www.catonetworks.com/blog/duneslide-two-critical-rce-vulnerabilities/): Vulnerability #1: Working Directory Parameter Manipulation
- **Reach:** Anyone. The injected instructions arrive through outside content the agent reads, such as poisoned web-search results. [Source](https://www.catonetworks.com/blog/duneslide-two-critical-rce-vulnerabilities/): Technical Overview
- **Impact:** Full control. The sandbox helper program could be changed, so later commands from the injected workflow ran outside the terminal sandbox. [Source](https://www.catonetworks.com/blog/duneslide-two-critical-rce-vulnerabilities/): Technical Overview; Vulnerability #1: Working Directory Parameter Manipulation
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND in Action — DuneSlide: Two LLM-Controlled Paths Escaped Cursor's Terminal Sandbox](https://aidefendlabs.com/en/aia/2026-08/020-duneslide-cursor-sandbox-escape-rce.html)
- [Primary source — DuneSlide: Two Critical RCE Vulnerabilities in Cursor (Cato AI Labs, 2026-07-01)](https://www.catonetworks.com/blog/duneslide-two-critical-rce-vulnerabilities/)
- [AIDEFEND SecureFlow — DuneSlide: Two Cursor Sandbox Escapes to Unsandboxed RCE](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0034-duneslide-cursor-sandbox-escape)
- [CVE Program published CNA record: CVE-2026-50548](https://cveawg.mitre.org/api/cve/CVE-2026-50548)
- [CVE Program published CNA record: CVE-2026-50549](https://cveawg.mitre.org/api/cve/CVE-2026-50549)
- [Wiz Research — GhostApproval: A Trust Boundary Gap in AI Coding Assistants (Maor Dokhanian, 2026-07-08; Cursor section is a separate account of the CVE-2026-50549 symlink write)](https://www.wiz.io/blog/ghostapproval-a-trust-boundary-gap-in-ai-coding-assistants)
- [Cursor repository security advisory GHSA-3v8f-48vw-3mjx — Cursor Desktop sandbox escape via symlink and failed path canonicalization (published 2026-06-05; credits Cato AI Labs and Maor Dokhanian)](https://github.com/cursor/cursor/security/advisories/GHSA-3v8f-48vw-3mjx)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
