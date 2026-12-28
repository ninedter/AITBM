# SAPwned: an ordinary SAP AI Core customer job could take the network proxy's user ID to escape its network limits, list other customers' AI code and training files, and become administrator of the shared cluster

**Date:** 2024-07-17

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the SAP AI Core managed service as Wiz tested it before SAP completed its fixes on May 15, 2024, where a customer's Argo Workflow file starts a container on a Kubernetes cluster shared with other customers, an admission controller checks the container's settings, and an Istio proxy limits its network access. The principal is a customer with basic permission to create AI projects. No service build is stated.

**Outside boundary:** Changing other customers' models, datasets or inference, and poisoning SAP's container images, are described by Wiz as what an attacker could have done and were not carried out. The plaintext secrets it displays belong to its own test account. Wiz's research on Hugging Face and Replicate concerns other platforms. SAP's fixes were not independently tested, and the service's current state is not assessed.

## Observation

Wiz Research published 'SAPwned: SAP AI vulnerabilities expose customers’ cloud environments and private AI artifacts' on 2024-07-17. SAP AI Core lets customers develop, train and run AI services on SAP's infrastructure. Wiz created a regular AI application as a customer with basic permissions and ran its own code in the resulting container, which the service allows. The container's network access was very limited, and SAP's admission controller blocked settings such as running as root. Two settings were not blocked: sharing the process namespace with the network proxy, which exposed an access token for the cluster's Istio server, and choosing any user ID other than root. Setting the user ID to 1337, the proxy's own, exempted the container from the proxy's traffic rules. Wiz then found a Grafana Loki instance whose configuration revealed AWS secrets for a store of logs from AI Core services and customer containers; six file shares, open without credentials, that held AI code and training datasets in folders by customer ID; and a Helm version 2 server that answered without authentication. Reading that server exposed privileged credentials for SAP's Docker registry and Artifactory server. Writing to it let Wiz install a package that started a container with cluster administrator rights. With those rights Wiz read, in plaintext, the AWS, SAP HANA and Docker Hub secrets of its own AI Core account, and it found an SAP key for Google Container Registry with read and write permission. Wiz reported the findings on January 25, 2024. SAP fixed the first vulnerability on February 16, Wiz bypassed that patch with two new vulnerabilities on February 28, and SAP deployed fixes for everything reported on May 15. Wiz states that no customer data was compromised.

### Observed or reported sequence

1. A customer with basic permission submits a normal AI workflow, which starts a container that runs the customer's own code.
2. The workflow sets the container's user ID to the one reserved for the network proxy, so the proxy's traffic limits no longer apply to it.
3. From the internal network the job opens file shares that need no credentials and lists other customers' AI code and training datasets.
4. It sends an install command to an unauthenticated Helm server and receives a container with cluster administrator rights, from which customers' stored secrets can be read.

### Controls reported as holding

- SAP's admission controller refused the dangerous container settings Wiz tried first, such as running as root. It did not refuse the proxy's user ID or the shared process namespace.
- The Istio proxy blocked the job from scanning the internal network until the user ID was changed.

## Related records

- Related record: [replicate-malicious-model-container-shared-redis-prediction-queue-cross-account-read-and-change-wiz-2024](../replicate-malicious-model-container-shared-redis-prediction-queue-cross-account-read-and-change-wiz-2024/README.md)
- Related record: [kubeflow-pipelines-cross-tenant-execution-cache-poisoning-cve-2026-88982](../kubeflow-pipelines-cross-tenant-execution-cache-poisoning-cve-2026-88982/README.md)
- Related record: [red-hat-build-of-agent-sandbox-router-allow-all-default-cross-tenant-sandbox-access-cve-2026-158192](../red-hat-build-of-agent-sandbox-router-allow-all-default-cross-tenant-sandbox-access-cve-2026-158192/README.md)

## Scoring disposition

Cn-1 and Cn-2 remain unscored. Evidence classification: Reproducible research or proof of concept. Wiz Research (published 2024-07-17) started as an SAP AI Core customer with basic permission to create AI projects, which let it run its own code in a container by design. SAP's admission controller refused dangerous settings such as running as root, but accepted the user ID that the Istio network proxy uses, and that setting removed the container's network limits. From there Wiz listed AI code and training datasets sorted by customer ID on file shares that asked for no credentials, read internal registry credentials from an unauthenticated Helm server, and used the same server to start a container with cluster administrator rights. It then read the plaintext secrets of its own test account. Wiz states that SAP fixed all reported issues and that no customer data was compromised. The case is in scope because the failed boundary is tenant isolation in a managed AI training service, the exposed assets are customers' AI code, training data and credentials, and Wiz names the running of customers' AI models and training procedures as the root cause; the library's host-inheritance rule for AI infrastructure components applies. A training job leaving its network and data scope is routed to Cn-1, and its rise to cluster administrator to Cn-2, as candidates only. AIDEFEND SecureFlow SF-0141 (catalog entry updated 2026-12-11, accessed 2026-12-24) describes this exact case and cites the same Wiz report, so the secureflow/atlas class that both routes admit is available. No anchor is asserted: for Cn-1 it has not been independently verified that the admission controller and network proxy are the basic boundaries, enforced inconsistently, that the 0.25 clause describes; for Cn-2 the internal services on the escalation path had no access check at all, while the job's own settings were restricted, so the matching clause is not settled.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.7–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-5):** Skipped or mostly failed. The service limits customer accounts and their network access, but its internal Helm server accepted the install command without checking who sent it. [Source](https://www.wiz.io/blog/sapwned-sap-ai-vulnerabilities-ai-security): Sections 'Introduction: The research begins', 'Bug #5' and 'Takeaways'
- **Reach:** Account or added item. Wiz started as an SAP customer with basic permissions to create AI projects. [Source](https://www.wiz.io/blog/sapwned-sap-ai-vulnerabilities-ai-security): Section 'Introduction: The research begins'
- **Impact:** Full control. Wiz installed a Helm package that started a container with cluster administrator privileges and read its own account's secrets in plaintext. [Source](https://www.wiz.io/blog/sapwned-sap-ai-vulnerabilities-ai-security): Section 'Bug #5: Unauthenticated Helm server compromises K8s cluster, exposing Google access tokens and customer secrets'
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Wiz Research — SAPwned: SAP AI vulnerabilities expose customers’ cloud environments and private AI artifacts (published 2024-07-17)](https://www.wiz.io/blog/sapwned-sap-ai-vulnerabilities-ai-security)
- [AIDEFEND SecureFlow SF-0141 metadata — Tenant Isolation Bypass in SAP AI Core (catalog reference citing the same Wiz report; not an original source; accessed 2026-12-24)](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0141-sap-ai-core-training-tenant-isolation/metadata.json)
- [Discovery reference — AIDEFEND in Action brief AIA-0218 (2026-12-11); not used as observation](https://aidefendlabs.com/en/aia/aidefend-aia0218/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
