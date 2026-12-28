# A Vision Model's Image Loader Became an Internal Port Scanner 12 Hours After GitHub Listed the Flaw

**Date:** 2026-09-15

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** Sysdig’s LMDeploy honeypot serving the stated InternLM-XComposer2 and InternVL2 vision-language models through its chat-completions image_url loader.

**Outside boundary:** Credential theft, successful destructive admin action, production third-party victims, model-assisted payload generation, and disputed fix metadata are outside the observed honeypot path.

## Observation

Sysdig recorded 10 attacker requests in eight minutes against its LMDeploy VLM-serving honeypot. Requests supplied image_url values through chat completions to probe IMDS and loopback services; unrestricted image loading reached addresses unavailable directly to the external client. Follow-up (recorded 2026-11-10): the maintainers' later advisory GHSA-39wr-7q6h-cf68 (published 2026-09-16; CVE-2026-123818, CVE record published 2026-11-09) states that the _is_safe_url check in the project's image and media loading can be bypassed because urlparse and the requests library disagree on the host of a backslash-containing URL; versions 0.12.3 to before 0.15.0 are affected and 0.15.0 patches it. The advisory does not report exploitation of the bypass, and this record's scored boundary (the pre-fix image loader) is unchanged.

## Indicative result

Indicative ERS range: **1.1–6.3** (Low to Moderate; no band is established), with evidence for 1 of 26 applicable sub-metrics. Midpoint 3.7. With no evidence the midpoint would be 9.2. The observed attack surface exposure (As 0.75) and remediation feasibility (Rf 0.00) move it. Unknown ORP dimensions and ACI are held at 1.00; the range does not vary them.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **5.0–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.5. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-1):** No effective control. The image loader fetched whatever address the image_url value named, with no restriction on internal destinations. [Source](https://www.sysdig.com/blog/cve-2026-33626-how-attackers-exploited-lmdeploy-llm-inference-engines-in-12-hours): Exploitation timeline; The LMDeploy vulnerability; The three phases of LMDeploy exploitation
- **Reach:** Anyone. An external attacker sent the requests through the honeypot's network-facing chat-completions interface; no account or prior foothold is reported. [Source](https://www.sysdig.com/blog/cve-2026-33626-how-attackers-exploited-lmdeploy-llm-inference-engines-in-12-hours): Exploitation timeline; The LMDeploy vulnerability; The three phases of LMDeploy exploitation
- **Impact:** Data or action. The attacker made the server send requests to cloud metadata and loopback services that the external client could not reach directly. [Source](https://www.sysdig.com/blog/cve-2026-33626-how-attackers-exploited-lmdeploy-llm-inference-engines-in-12-hours): Exploitation timeline; The LMDeploy vulnerability; The three phases of LMDeploy exploitation
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Official AIDEFEND in Action brief](https://aidefendlabs.com/en/aia/2026-09/007-lmdeploy-vision-image-loader-ssrf.html)
- [Sysdig original LMDeploy honeypot observation, 2026-04-22](https://www.sysdig.com/blog/cve-2026-33626-how-attackers-exploited-lmdeploy-llm-inference-engines-in-12-hours)
- [LMDeploy maintainer GHSA and CVSS (GitHub Advisory Database entry), 2026-04-21](https://github.com/advisories/GHSA-6w67-hwm5-92mq)
- [Follow-up maintainer advisory — InternLM lmdeploy GHSA-39wr-7q6h-cf68, SSRF bypass in lmdeploy v0.12.3 (published 2026-09-16; CVE-2026-123818 record published 2026-11-09): the _is_safe_url filter present from 0.12.3 can be bypassed by a urlparse/requests host-parsing disagreement; affected \>= 0.12.3, \< 0.15.0; patched 0.15.0. Context only; the later variant is not scored here and its CVSS is not displayed beside this record.](https://github.com/InternLM/lmdeploy/security/advisories/GHSA-39wr-7q6h-cf68)
- [InternLM/lmdeploy repository security advisory GHSA-6w67-hwm5-92mq (published 2026-04-18)](https://github.com/InternLM/lmdeploy/security/advisories/GHSA-6w67-hwm5-92mq)
- [Exploit Pulse — CVE-2026-33626, listed as known exploited by VulnCheck on 2026-04-22](https://exploitpulse.com/cve/CVE-2026-33626)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
