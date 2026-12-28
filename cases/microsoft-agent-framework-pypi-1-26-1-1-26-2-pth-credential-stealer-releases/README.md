# agent-framework (Microsoft Agent Framework, PyPI) 1.26.1 and 1.26.2 published with a .pth-triggered credential stealer targeting Azure, Azure DevOps and GitHub Actions OIDC identities

**Date:** 2026-11-17

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: the PyPI project agent-framework, the Python meta-package of Microsoft Agent Framework (PyPI metadata at access lists the author as Microsoft and project URLs under github.com/microsoft/agent-framework), in its malicious releases 1.26.1 (wheel only, published 2026-11-17 20:35 UTC) and 1.26.2 (published about 21:08 UTC), each of which adds a .pth startup hook that runs a credential collector at every Python interpreter start in any environment where the release is installed, while pinning the unchanged dependency agent-framework-core[all]==1.26.0. The last clean release is 1.26.0 (published 2026-11-12). The consuming developer workstations, CI runners and Azure workloads that installed either release are not identified and are not assessed.

**Outside boundary:** The upstream publishing path is out of scope as an established fact: Wiz states the attacker appears to have compromised a client certificate and private key for a Microsoft signing and publishing service, Endor Labs states only that the uploads came from an account or token with publishing rights, StepSecurity lists a maintainer account added to the project on November 17, and no maintainer or registry statement confirms any of these. Wiz's description of the attacker's tooling, its mention of an earlier compromise of a separate Microsoft package that it has not linked to this one, and the unavailability of github.com/microsoft/agent-framework to an unauthenticated request on 2026-11-20 (cause not stated by any source) are context only. The agent-framework-core package and the other agent-framework-* packages, which Endor Labs reports had no new releases, are excluded. Victim identities, install counts of the malicious versions and any downstream misuse of exfiltrated credentials are not established and are not inferred.

## Observation

The GitHub Advisory Database malware advisory GHSA-764m-3ppc-5m73 (published 2026-11-18, imported from OpenSSF malicious-packages MAL-2026-20101, which was published 2026-11-17 22:12 UTC) describes versions 1.26.1 and 1.26.2 of the legitimate agent-framework package as malicious releases that add a credential stealer absent from the last clean release 1.26.0; both were published on 2026-11-17 (1.26.1 at 20:35 UTC as a wheel only, 1.26.2 at 21:08 UTC) and have since been removed from PyPI. Each wheel adds an executable .pth hook, so the collector runs at the next Python interpreter start after installation, without importing agent_framework; it detaches into a background process and gathers host details, environment variables whose names match token, secret, cloud, CI and model-hub patterns, other processes' environments, credential files (Azure CLI, npm, netrc, git, Docker, Hugging Face, Azure DevOps agent and .env files), Azure DevOps OIDC tokens and Azure managed-identity tokens from the instance metadata service; 1.26.2 adds GitHub Actions OIDC tokens and moves the payload into a new top-level module so the package's own module matches 1.26.0. Data is compressed, base64-encoded and posted to a webhook.site URL that is identical in both releases. StepSecurity reports PyPI quarantine times of 21:06:16 UTC for 1.26.1 and 21:16:44 UTC for 1.26.2; Wiz reports both unavailable by about 21:30 UTC, and Endor Labs, writing on November 17, reported 1.26.2 still resolvable at 21:13 UTC. Wiz analysed the 50 requests stored at the free-tier webhook and reports that, after excluding four attacker requests and 29 apparently from sandboxes, scanners and tests, the remaining 17 represent three unique successful exfiltrations of victim data; no victim is named. Wiz states it reported the findings to Microsoft on November 17; no Microsoft statement was located. PyPI's JSON API on 2026-11-20 lists 1.26.0 as the latest version with no 1.26.1 or 1.26.2 files.

### Observed or reported sequence

1. A party holding publishing rights for the agent-framework PyPI project uploads 1.26.1 as a wheel only at 20:35 UTC on 2026-11-17, with metadata copied from the legitimate release and a dependency pin on agent-framework-core[all]==1.26.0, so the framework keeps working; how that publishing access was obtained is not established by the maintainer.
2. A developer, CI job or automated dependency update that resolves an unpinned agent-framework installs the release; Python processes the added .pth file at every interpreter start, so the collector runs without the framework being imported.
3. The collector detaches into a background process and gathers environment secrets, other processes' environments, credential files, Azure DevOps OIDC tokens and Azure managed-identity tokens (and, in 1.26.2, GitHub Actions OIDC tokens), then posts the compressed, encoded data to a webhook.site endpoint.
4. After 1.26.1 is quarantined, 1.26.2 is uploaded at about 21:08 UTC with the payload moved to a new module and wider CI targeting; PyPI quarantines it at 21:16:44 UTC per StepSecurity, and the webhook's free-tier cap limits stored submissions to 100, of which Wiz observed 50.

### Controls reported as holding

- Registry-side removal is reported rather than confirmed by the registry: StepSecurity records quarantine of 1.26.1 about 31 minutes after upload and of 1.26.2 about 8 minutes after upload, and PyPI's JSON API no longer lists either version on 2026-11-20. Wiz reports that the free-tier webhook.site endpoint stores at most 100 requests per URL, which limited the data it retained. No artifact-admission control in a consuming deployment is reported to have blocked installation; the sources' recommendations (hash-pinned installs, blocking the versions in package proxies, alerting on new .pth files, treating a missing sdist as a warning, delayed adoption of new releases, credential rotation) are guidance, not controls observed as present.

## Related records

- Related record: [litellm-1-107-0-agent-platform-key-release-compromise](../litellm-1-107-0-agent-platform-key-release-compromise/README.md)
- Related record: [strutil-core-ruby-gem-worm-ai-coding-tool-config-poisoning](../strutil-core-ruby-gem-worm-ai-coding-tool-config-poisoning/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Researcher-observed exposure. The GitHub Advisory Database malware advisory GHSA-764m-3ppc-5m73 (imported from OpenSSF malicious-packages MAL-2026-20101) and three researcher analyses (Wiz Research, StepSecurity, Endor Labs) independently describe two malicious releases of the PyPI project agent-framework, the Microsoft Agent Framework meta-package, published on 2026-11-17 and since removed; Wiz reports three unique successful exfiltrations of victim data among 50 requests captured at the attacker's webhook. No statement by Microsoft or by PyPI was located, no consuming AI deployment is identified, and the publishing path is not established by the maintainer. The Ro-5 route admits only assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence for a consuming deployment's artifact-admission controls; a registry-level malware advisory and researcher analyses establish the malicious artifact, not an incident or assessment of a bounded consuming deployment, so they do not meet that gate. AIDEFEND SecureFlow now covers these releases in flow SF-0105 (reviewed, curated research citing Wiz as its primary source), which makes the secureflow/atlas class available for the artifact case; it does not supply the missing observation, because the Ro-5 boundary is a consuming deployment's admission of the artifact, no consuming deployment is bounded, and the 0.00 anchor's UAAR or verified no-test clause is not established for any consumer (the same gap that holds the malicious-models-hugging-face record). No MITRE ATLAS v2026.11 case study for these releases was found in the 2026-11-27 release data (dated negative, not universal absence).

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. The record covers two malicious package releases; how they were published is unconfirmed, and no control of a named product or of PyPI is described as failing.

## Sources

- [GitHub Advisory Database malware advisory GHSA-764m-3ppc-5m73, Malicious code in agent-framework (PyPI) (published 2026-11-18)](https://github.com/advisories/GHSA-764m-3ppc-5m73)
- [OpenSSF malicious-packages record MAL-2026-20101 for agent-framework (PyPI) (published 2026-11-17; origins amazon-inspector and kam193)](https://github.com/ossf/malicious-packages/blob/5f547b67f2daa8aa50d74a937b4c2077cccc495b/osv/malicious/pypi/agent-framework/MAL-2026-20101.json)
- [Original researcher report — Wiz Research, Rami McCarthy, Scott Piper and Benjamin Read, Microsoft agent-framework Compromised: Credential Stealer Targets Azure and CI Pipelines (2026-11-17)](https://www.wiz.io/blog/malicious-version-of-microsofts-agent-framework-published-to-pypi)
- [Researcher report — StepSecurity, Rohan Prabhu, Microsoft agent-framework PyPI Package Compromised (2026-11-18)](https://www.stepsecurity.io/blog/microsoft-agent-framework-pypi-package-compromised)
- [Researcher report — Endor Labs, Peyton Kennedy, agent-framework compromised: Python startup hooks steal Azure and CI credentials (2026-11-17)](https://www.endorlabs.com/learn/agent-framework-compromised-software-supply-chain-attack)
- [PyPI JSON API record for the agent-framework project (current state at access)](https://pypi.org/pypi/agent-framework/json)
- [Discovery and admitting-route reference — AIDEFEND SecureFlow SF-0105 metadata, Microsoft agent-framework on PyPI: Two Rogue Releases Run a Credential Stealer at Every Python Start (reviewed curated research; cites Wiz as primary; notes no Microsoft root-cause statement as of 2026-11-24)](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0105-microsoft-agent-framework-pypi-credential-stealer/metadata.json)
- [Secondary reference — AIDEFEND in Action brief AIA-0155 (2026-11-24)](https://aidefendlabs.com/en/aia/aidefend-aia0155/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
