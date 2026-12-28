# LangChain.js could let a run caller switch an application's fixed chat model to a different model or provider, which may then process the run on the deployment's credentials

**Date:** 2026-12-18

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a LangChain.js application using the npm langchain package from 0.2.11 up to but not including 1.6.7 (advisory; patched 1.6.7) that selects a fixed chat model, accepts runs from less-trusted callers and holds credentials for at least one other model provider. The application, its providers and the callers are not identified.

**Outside boundary:** This is a maintainer repository advisory without a published mechanism, proof of concept or run output; no CVE record, deployment, exploitation or victim is stated. How a caller causes the switch, which model or provider configurations are reachable and what content was processed are not described. Applications that accept runs only from trusted callers, or that hold credentials for a single provider, fall outside the condition the advisory states. langchain 1.6.7 and later are not assessed.

## Observation

Advisory GHSA-ppp2-gjxq-m9fw, published by the LangChain maintainers on 2026-12-18 and crediting reporter oct0pus7, states that in affected langchain releases an application that selects a fixed chat model may allow a run caller to cause a different model or provider to be used. It limits the effect to deployments that accept runs from less-trusted users and have credentials available for the alternate provider. The request to the alternate provider uses the deployment's credentials; the caller does not receive them. The advisory states that the unintended provider may process the run's content and that the deployment may incur unexpected usage. It lists npm langchain \>=0.2.11, \<1.6.7 as affected and 1.6.7 as patched, classifies the flaw as CWE-284 with medium severity, and publishes a CVSS 4.0 base score of 6.3 (CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:L/VI:L/VA:N/SC:N/SI:N/SA:N) and no CVE identifier. As a workaround it advises restricting run access to trusted users and notes that authentication alone is not sufficient if authenticated users are not trusted to choose the provider.

### Observed or reported sequence

1. A LangChain.js application on langchain 0.2.11 to 1.6.6 selects a fixed chat model, accepts runs from less-trusted callers and holds credentials for another provider, per the advisory's stated conditions.
2. A run caller causes the run to use a different model or provider than the fixed selection; the advisory does not publish how.
3. The alternate provider may process the run's content on the deployment's credentials, and the deployment may incur unexpected usage, per the advisory.

### Controls reported as holding

- The advisory states that the caller does not receive the deployment's credentials for the alternate provider; this is the maintainers' statement, not an independently observed control.
- langchain 1.6.7 is listed as patched; the fix was not independently tested and is not an observed held control.

## Related records

- Related record: [litellm-team-key-router-settings-fallbacks-restricted-model-access-bypass-cve-2026-147681](../litellm-team-key-router-settings-fallbacks-restricted-model-access-bypass-cve-2026-147681/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Advisory. The LangChain maintainers' repository advisory GHSA-ppp2-gjxq-m9fw (published 2026-12-18) states that in the npm package langchain from 0.2.11 up to but not including 1.6.7, an application that selects a fixed chat model may allow a run caller to cause a different model or provider to be used; that this affects deployments that accept runs from less-trusted users and have credentials available for the alternate provider; that the request to the alternate provider uses the deployment's credentials, which the caller does not receive; and that the unintended provider may process the run's content and the deployment may incur unexpected usage. The advisory publishes no mechanism, proof of concept or run output; it publishes a CVSS 4.0 base score of 6.3 (CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:L/VI:L/VA:N/SC:N/SI:N/SA:N) and no CVE identifier; no deployment, exploitation or victim is stated. The case is in scope because the defect lets an unauthorised principal control which model and provider execute a run. A caller moving model execution outside the application's fixed model choice is routed to Cn-1 as a candidate only. No exact case for this advisory was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19); that product, identifier and keyword search is a dated negative, not universal absence. The candidate routes (Cn-1) admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory and a fix release do not meet that gate, and under the library's scoring rule a maintainer's description of a mechanism carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.9–10.0** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.9 (range 5.9–7.9 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Not stated. The advisory confirms that a caller can override the fixed model choice but does not say how, or whether any check examined the request. [Source](https://github.com/langchain-ai/langchainjs/security/advisories/GHSA-ppp2-gjxq-m9fw): GHSA-ppp2-gjxq-m9fw (published 2026-12-18): Impact, first paragraph.
- **Reach:** Anyone. The advisory covers deployments that accept runs from less-trusted users, and its CVSS vector lists network access with no privileges or user interaction. [Source](https://github.com/langchain-ai/langchainjs/security/advisories/GHSA-ppp2-gjxq-m9fw): GHSA-ppp2-gjxq-m9fw (published 2026-12-18): Impact, first paragraph; CVSS 4.0 vector.
- **Impact:** Data or action. A run caller may be able to make the application use a different model or provider than the fixed one. That request uses the deployment's credentials, so an unintended provider may process the run's content and the deployment may incur unexpected usage. [Source](https://github.com/langchain-ai/langchainjs/security/advisories/GHSA-ppp2-gjxq-m9fw): GHSA-ppp2-gjxq-m9fw (published 2026-12-18): Impact, first paragraph (the application 'may allow a run caller to cause a different model or provider to be used') and second paragraph.
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [langchain-ai/langchainjs repository security advisory GHSA-ppp2-gjxq-m9fw — Fixed chat model selection can be overridden in langchain (published 2026-12-18)](https://github.com/langchain-ai/langchainjs/security/advisories/GHSA-ppp2-gjxq-m9fw)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
