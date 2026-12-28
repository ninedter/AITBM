# LiteLLM 1.107.0 malicious release via an unrevoked Agent Platform administrative key

**Date:** 2026-10-21

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: litellm==1.107.0 PyPI wheels and the v1.107.0, latest, main-latest and main-stable Docker Hub and GHCR image tags published on 2026-10-21 from a release workflow repointed to the lookalike Berri-AI/litellm fork; entry credential was an administrative key to the internal LiteLLM Agent Platform whose managed-agent configuration returned a GitHub organization owner's CLI OAuth token.

**Outside boundary:** Earlier LiteLLM releases, the March 2026 1.82.7 and 1.82.8 compromise (recorded separately), the private enterprise registry the vendor states was unaffected, attacker attribution, and downstream victim counts are outside this record. Download figures are not victims. The existing LiteLLM control-plane exploitation and MCP gateway records concern different vulnerabilities.

## Observation

LiteLLM's root-cause analysis states that an administrative key to its internal LiteLLM Agent Platform was committed to a public repository on May 27, 2026 and never revoked. On October 10 the attacker used it to call the Agent Platform API, which returned a GitHub organization owner's CLI OAuth token configured for the platform's managed agents. The attacker used that token to exfiltrate two maintainers' tokens through throwaway CI workflows, overrode branch protection to repoint the release workflow to a lookalike fork, approved the production gate with a stolen token, and published seven malicious litellm==1.107.0 wheels and Docker images on October 21. Wiz reports that the payload targets cloud, AI-provider and browser credentials and that stolen AWS instance-role credentials were later checked against Bedrock model-listing APIs.

### Observed or reported sequence

1. An unrevoked Agent Platform administrative key, committed publicly on May 27, 2026, let the attacker read managed-agent configuration on October 10.
2. The returned GitHub organization owner's CLI OAuth token was used to run secret-exfiltration workflows and obtain two maintainers' tokens.
3. On October 21 the attacker overrode branch protection, repointed the release workflow to a lookalike fork, approved the production gate with a stolen token, and published litellm==1.107.0.
4. Wiz reports that harvested AWS instance-role credentials were validated and used to list Bedrock foundation models from two IP addresses Wiz lists.

### Controls reported as holding

- Branch protection on BerriAI/project-releaser rejected the second maintainer's push of the workflow change at 10:08:29 UTC; the attacker then overrode it with the organization owner's token, so the control did not prevent the release.

## Related records

- Related record: [litellm-enterprise-proxy-unauthenticated-file-read-ghsa-w4c7-34wj-hqm8](../litellm-enterprise-proxy-unauthenticated-file-read-ghsa-w4c7-34wj-hqm8/README.md)

## Scoring disposition

Ro-5 and Cn-5 remain unscored. Evidence classification: Confirmed incident. The maintainer confirms the malicious release, but the confirmed events concern the vendor's own agent platform and release pipeline; no consuming AI deployment that admitted the artifact is identified with its admission controls, and the vendor's Agent Platform credential handling is described without the identity-verification observations a complete Cn-5 anchor requires. An AIDEFEND SecureFlow flow (SF-0061) identifies this chain and cites the same original report; it is a curated summary, not an original source.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **6.3–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.8. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-5):** Skipped or mostly failed. A leaked administrative key noted as needing revocation was never revoked, and the platform held an unscoped organization owner token it returned to that key. [Source](https://docs.litellm.ai/blog/security-incident-oct-21-2026-attack-chain): Narrative: GitHub Owner Access; Compromised Credentials
- **Reach:** Anyone. The entry key had been committed to a public repository, so the attacker needed no account or foothold to obtain it. [Source](https://docs.litellm.ai/blog/security-incident-oct-21-2026-attack-chain): Narrative: GitHub Owner Access; Compromised Credentials
- **Impact:** Full control. The attacker repointed the release workflow and published malicious LiteLLM packages and container images. [Source](https://docs.litellm.ai/blog/security-incident-oct-21-2026-attack-chain): Narrative: Building and Signing the Malicious Release; Detailed Timeline, October 21 release events
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report — LiteLLM, The attack chain behind the v1.107.0 LiteLLM release (root-cause analysis, 2026-10-23)](https://docs.litellm.ai/blog/security-incident-oct-21-2026-attack-chain)
- [LiteLLM incident notice, Contained: Oct 21, 2026 LiteLLM release v1.107.0 Compromised (2026-10-21; partly superseded by the root-cause analysis)](https://docs.litellm.ai/blog/security-incident-oct-21-2026)
- [GitHub issue BerriAI/litellm #47826 — first public identification of the compromise (opened 2026-10-21)](https://github.com/BerriAI/litellm/issues/47826)
- [Wiz Research, LiteLLM Compromised, Steals Credentials (2026-10-21; payload and post-exploitation observations)](https://wiz.io/blog/litellm-compromised-steals-credentials)
- [Socket, New Evidence Shows LiteLLM Secret-Stealing Workflows Ran 11 Days Before Supply Chain Attack (2026-10-23)](https://socket.dev/blog/litellm-attack-timeline)
- [StepSecurity, litellm 1.107.0 Compromised on PyPI and Docker (2026-10-21)](https://www.stepsecurity.io/blog/litellm-1-107-0-compromised-pypi-backdoored-wheels-credential-stealer)
- [AIDEFEND SecureFlow SF-0061 metadata — catalog reference citing the LiteLLM root-cause analysis; not an original source](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0061-litellm-11070-agent-platform-release-compromise/metadata.json)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
