# PyMilvus 3.0.6 (PyPI) and 3.1.0rc122 (TestPyPI) compromised: an unauthorized actor used the project's CI bot account to publish the Milvus vector database SDK with an import-time stealer aimed at cloud and AI coding tool credentials, which failed before sending data

**Date:** 2026-12-22

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the PyPI package pymilvus 3.0.6 (wheel and source distribution) and the TestPyPI package pymilvus 3.1.0rc122 (wheel and source distribution), the official Python SDK of the Milvus vector database, in any Python process that imports it. No consuming AI deployment is identified.

**Outside boundary:** How the actor gained use of the sre-ci-robot account is not disclosed. The account is described as the project's merge bot; no source describes it as an AI agent or reports a prompt injection. No confirmed data theft, victim or install count for 3.0.6 is reported; the download figures the researchers cite cover all versions. The clean releases 3.0.5 and 3.0.7, other Milvus packages and the Milvus server are outside the boundary. Copies in mirrors, caches and saved download URLs may remain, but no such installation is identified.

## Observation

On December 22, 2026 (UTC) the sre-ci-robot account, the PyMilvus project's merge bot, opened pull request #4035 with malicious code and closed it unmerged, then pushed the same code directly to the master branch at 07:06. The project's development workflow uploaded pymilvus 3.1.0rc122 to TestPyPI at 07:07, and at 07:24 the account created the v3.0.6 release, which triggered the workflow that uploads to PyPI; at the time a GitHub release was enough to publish without separate approval. The same account reverted the source change about a minute later while both packages stayed available. The Upwind security research team reported the compromise in issue #4037 at 07:41, and the maintainers state that by 08:02 they had removed both releases and rotated the account's credentials. The 163 added lines at the top of pymilvus/__init__.py start a background thread on import that is written to collect environment variables, shell history, cloud, Kubernetes, Vault and Git credentials, and the credential and configuration files of AI tools including Claude Code, Codex, Gemini, OpenCode and OpenClaw, and to post them to a fixed address. The maintainers, Upwind, JFrog, StepSecurity and SafeDep state that a defect in the code stops it before any data is sent. The maintainers identified 16 CI jobs that ran tests importing the package, restricted publishing to approved releases and published 3.0.7 as a clean security release on December 23, 2026. No confirmed data theft is reported.

### Observed or reported sequence

1. An unauthorized actor used the sre-ci-robot account to push malicious code directly to the project's master branch, bypassing the pull request process (maintainer confirmation; how the account was obtained is not disclosed).
2. The project's own workflows built and published 3.1.0rc122 to TestPyPI and, after the account created a GitHub release, 3.0.6 to PyPI through Trusted Publishing without separate approval.
3. A process that imported either version started a background thread written to collect environment variables, cloud, source-control and AI coding tool credentials.
4. The collection code raised an error on a malformed list entry before the network request, so the published versions sent nothing, according to the maintainers and several researchers.

### Controls reported as holding

- No preventive control is reported to have stopped the publication or an installation. The maintainers removed both releases within about an hour of the first publication, which is a response rather than an admission control.
- The payload failed because of its own defects. That is an error in the malicious code, not a defensive control.

## Related records

- Related record: [microsoft-agent-framework-pypi-1-26-1-1-26-2-pth-credential-stealer-releases](../microsoft-agent-framework-pypi-1-26-1-1-26-2-pth-credential-stealer-releases/README.md)
- Related record: [litellm-1-107-0-agent-platform-key-release-compromise](../litellm-1-107-0-agent-platform-key-release-compromise/README.md)
- Related record: [zotero-mcp-server-0-18-1-compromised-release-mcp-client-launch-dropper-ghsa-997x-r2vh-w8r5](../zotero-mcp-server-0-18-1-compromised-release-mcp-client-launch-dropper-ghsa-997x-r2vh-w8r5/README.md)
- Related record: [dforge-mcp-0-2-21-compromised-release-rewritten-publish-workflow-remote-code-at-server-start-ghsa-9jm3-mgww-9x75](../dforge-mcp-0-2-21-compromised-release-rewritten-publish-workflow-remote-code-at-server-start-ghsa-9jm3-mgww-9x75/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Confirmed incident. The PyMilvus maintainers state in the v3.0.7 security release notes that on December 22, 2026 an unauthorized actor used the sre-ci-robot account to bypass the pull request process and publish two compromised packages, pymilvus 3.0.6 on PyPI and 3.1.0rc122 on TestPyPI, through the project's own workflows, and that a bug stopped the code before it could send any data. The library scope covers the event as an AI dependency and supply-chain compromise: PyMilvus is the official Python SDK of the Milvus vector database used in retrieval applications, and the payload was written to collect the credentials of AI coding tools as well as cloud and source-control credentials. The confirmed event is on the publisher side of the artifact. Ro-5 scores the admission integrity of a consuming system, and no AI deployment that admitted either version is identified with its pinning, verification or allow-list configuration. The executions the sources do identify are 16 of the project's own CI jobs, and issue #4037 notes that a pull request in the Milvus repository pinned 3.1.0rc122 and reported tests run with it; neither is a bounded AI system with a described admission policy. The release reached PyPI through Trusted Publishing, so a check that the upload came from the project's own workflow would have passed; that is a researcher observation about the release, not a measured admission outcome. No exact case for this compromise was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24); that product, identifier and keyword search is a dated negative, not universal absence. No complete Ro-5 anchor can be placed.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.8–6.3** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.0. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-2):** Skipped or mostly failed. The bot account pushed directly to the main branch, bypassing the pull request process, and a GitHub release then published to PyPI without separate approval. [Source](https://github.com/milvus-io/pymilvus/releases/tag/v3.0.7): PyMilvus v3.0.7 release notes, 'What happened', first paragraph
- **Reach:** Local or privileged. The actor used the project's own CI bot account, a privileged credential; how it was obtained is not disclosed. [Source](https://github.com/milvus-io/pymilvus/releases/tag/v3.0.7): PyMilvus v3.0.7 release notes, 'What happened', first paragraph
- **Impact:** Full control. The malicious code ran on import, and the maintainers identified sixteen CI jobs that had run tests importing the package; nothing was sent. [Source](https://github.com/milvus-io/pymilvus/releases/tag/v3.0.7): PyMilvus v3.0.7 release notes, 'How we responded', item 'Checked the scope'
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original report — GitHub issue milvus-io/pymilvus #4037, pymilvus 3.0.6 was compromised (opened 2026-12-22 by the Upwind security research team; maintainer comments 2026-12-22 and 2026-12-23)](https://github.com/milvus-io/pymilvus/issues/4037)
- [Maintainer statement — PyMilvus v3.0.7 security release notes (published 2026-12-23)](https://github.com/milvus-io/pymilvus/releases/tag/v3.0.7)
- [Researcher analysis — JFrog Security Research, Guy Korolevski, Official Milvus SDK on PyPI Hijacked (2026-12-22)](https://research.jfrog.com/post/pymilvus-pypi-compromise/)
- [Researcher analysis — StepSecurity, Sai Likhith, pymilvus Compromised on PyPI (2026-12-22)](https://www.stepsecurity.io/blog/pymilvus-compromised-pypi-3-0-6-credential-stealer)
- [Researcher analysis — SafeDep, Kunal Singh, pymilvus 3.0.6 Compromised on PyPI (2026-12-22)](https://safedep.io/blog/pymilvus-pypi-compromise)
- [Researcher analysis — Socket Research Team, PyMilvus Supply Chain Attack Targets Cloud and AI Developer Credentials (2026-12-22)](https://socket.dev/blog/pymilvus-compromise)
- [Researcher analysis — Snyk, How a Hijacked sre-ci-robot Account Shipped a Credential Stealer Through Trusted Publishing](https://snyk.io/blog/pymilvus-pypi-compromise-credential-stealer/)
- [GitHub Advisory Database — GHSA-3qrm-jmpj-x547, Malicious code in pymilvus (PyPI) (published 2026-12-22; imported from OpenSSF MAL-2026-22228)](https://github.com/advisories/GHSA-3qrm-jmpj-x547)
- [PyPI JSON metadata for pymilvus (retrieved 2026-12-24)](https://pypi.org/pypi/pymilvus/json)
- [milvus-io/pymilvus pull request 4035 — fix: module initialization and import optimization (opened 2026-12-22, closed without merging)](https://github.com/milvus-io/pymilvus/pull/4035)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
