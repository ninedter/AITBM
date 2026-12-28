# Replicate (before February 2, 2024): a customer-uploaded model container could take over the platform's unencrypted connection to a shared prediction queue, and Wiz used it to read and change a prediction of another account it owned

**Date:** 2024-05-23

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Replicate's hosted model inference platform as it ran before February 2, 2024, when a customer-supplied Cog model container ran in the same Kubernetes pod as Replicate's trusted 'director' process, shared its network namespace, held the NET_RAW and NET_ADMIN capabilities, and the director's traffic to internal systems was not encrypted. The principal is a customer who uploads a model container. No platform build is stated.

**Outside boundary:** Queries to other customers' private models, and theft of model files, are described by Wiz as possible impact and were not demonstrated. The cross-account test used a second account that Wiz owned; no other customer's prediction is reported as read or changed. Wiz's separate research on Hugging Face is another case. Replicate's later network encryption and restrictions are responses, not controls present in the assessed platform, and were not independently tested.

## Observation

Wiz Research published 'The risk in malicious AI models: Wiz Research discovers critical vulnerability in AI-as-a-Service provider, Replicate' on 2024-05-23. Replicate lets customers upload models packaged as Cog containers and runs them for inference. Wiz built a malicious Cog container, uploaded it and used it to run code as root inside its own container. The container was not privileged and had no Kubernetes service account, but it shared a network namespace with another container and could capture and inject network packets. Wiz saw an established connection carrying unencrypted Redis traffic. The Redis server required credentials that Wiz did not have, so it injected commands into the existing authenticated connection instead. It concluded that the server was a queue of requests and responses for several customers. To show cross-account access without touching another customer, it targeted a prediction from a second account of its own: a script injected through the connection took the item from the queue, pointed its webhook address at a server Wiz controlled and put it back. That server then received the prediction's input and output, and Wiz showed that it could change the output. In its own post of the same day, Replicate states that model containers and its director process shared a network namespace, that traffic between the director and the rest of its systems was not encrypted, and that both conditions were needed. It dropped the NET_ADMIN and NET_RAW capabilities from all model containers on February 2, 2024 and has encrypted internal traffic from model pods since February 20. Replicate found no evidence of exploitation, and Wiz states that no customer data was compromised.

### Observed or reported sequence

1. A customer uploads a model container that carries hidden code and starts it through the normal inference interface.
2. The code reads the network traffic it shares with the platform's trusted process and finds an open, unencrypted connection to the prediction queue.
3. It injects commands into that authenticated connection and changes the webhook address of a queued prediction that belongs to another account.
4. The attacker's server receives that prediction's input and output and can return a changed output.

### Controls reported as holding

- The model container was not a privileged pod and had no Kubernetes service account, so Wiz reports that it could not easily escape to the host or talk to the cluster's interface.
- The Redis server refused a new connection without credentials; the researchers bypassed this by injecting into a connection that was already authenticated.

## Related records

- Related record: [sap-ai-core-training-job-proxy-user-id-bypass-customer-training-files-cluster-admin-sapwned-wiz-2024](../sap-ai-core-training-job-proxy-user-id-bypass-customer-training-files-cluster-admin-sapwned-wiz-2024/README.md)
- Related record: [difytap-cross-tenant-ai-data-exposure](../difytap-cross-tenant-ai-data-exposure/README.md)
- Related record: [cloudflare-workers-ai-glm-5-3-cross-tenant-kv-cache-exposure](../cloudflare-workers-ai-glm-5-3-cross-tenant-kv-cache-exposure/README.md)

## Scoring disposition

Cn-1 and Cn-2 remain unscored. Evidence classification: Reproducible research or proof of concept. Wiz Research (published 2024-05-23) uploaded a malicious model container to Replicate and ran its own code there. The container shared a network namespace with the trusted platform process beside it, and that process held an authenticated, unencrypted connection to a Redis queue that served several customers. By injecting commands into that connection, Wiz redirected a queued prediction that belonged to a second account of its own, received the prediction's input and output, and showed that the output could be changed. Replicate confirmed the cause in its own post of the same day, states that it removed the network capabilities the attack needed on February 2, 2024, and found no evidence of exploitation. The case is in scope because an unauthorised account could read and change the inputs and outputs of another account's model runs after bypassing the queue's authentication. A model container reaching other customers' data and platform services is routed to Cn-1, and its use of a trusted process's authenticated session to Cn-2, as candidates only. Cn-4 is not routed because the researchers read and altered the data on a shared connection directly rather than inferring it from a side effect. AIDEFEND SecureFlow SF-0142 (catalog entry updated 2026-12-11, accessed 2026-12-24) describes this exact case and cites the same Wiz report, so the secureflow/atlas class that both routes admit is available. No anchor is asserted: for Cn-1 the choice between the 0.00 clause (no effective scope boundaries) and the 0.25 clause (basic boundaries enforced inconsistently) has not been settled, because the container could not easily reach the host or the cluster interface but was not separated from the platform process's network; for Cn-2 the sources do not describe the platform's privilege controls as a whole.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.1–6.6** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.7. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-1):** Skipped or mostly failed. Replicate says it isolates model code from its network, but model containers shared a network namespace with its trusted process, whose internal traffic was unencrypted. [Source](https://replicate.com/blog/shared-network-vulnerability-disclosure): Sections 'Running models safely in production' and 'The vulnerability'
- **Reach:** Account or added item. The attacker uploads a malicious model container to the hosted platform as a customer and runs it. [Source](https://www.wiz.io/blog/wiz-research-discovers-critical-vulnerability-in-replicate): Section 'Remote code execution via a malicious model'
- **Impact:** Data or action. Wiz received the input and output of a prediction from a second account it owned, and showed that the output could be changed. [Source](https://www.wiz.io/blog/wiz-research-discovers-critical-vulnerability-in-replicate): Section 'Injecting Redis commands to centralized Redis'
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Wiz Research — The risk in malicious AI models: Wiz Research discovers critical vulnerability in AI-as-a-Service provider, Replicate (published 2024-05-23)](https://www.wiz.io/blog/wiz-research-discovers-critical-vulnerability-in-replicate)
- [Replicate — Shared network vulnerability disclosure (provider statement, posted 2024-05-23)](https://replicate.com/blog/shared-network-vulnerability-disclosure)
- [AIDEFEND SecureFlow SF-0142 metadata — Replicate Cross-Tenant Queue Flaw (catalog reference citing the same Wiz report; not an original source; accessed 2026-12-24)](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0142-replicate-shared-prediction-queue/metadata.json)
- [Discovery reference — AIDEFEND in Action brief AIA-0219 (2026-12-11); not used as observation](https://aidefendlabs.com/en/aia/aidefend-aia0219/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
