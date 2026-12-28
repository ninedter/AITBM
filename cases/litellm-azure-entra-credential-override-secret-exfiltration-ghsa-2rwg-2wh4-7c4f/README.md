# LiteLLM proxy Azure Entra credential overrides reflect server secrets to authenticated callers (GHSA-2rwg-2wh4-7c4f)

**Date:** 2026-11-12

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** LiteLLM proxy in a release before the fixed versions listed by the advisory (1.106.9, 1.108.6, 1.109.1 or 1.110.0-rc.2 on the respective release lines), with at least one Azure OpenAI (azure/) or Azure AI (azure_ai/) model accessible to a low-privilege authenticated caller, and neither AZURE_API_KEY nor AZURE_OPENAI_API_KEY set in the proxy environment; the request-body blocklist omits the Azure Entra credential parameters. No tested build is stated.

**Outside boundary:** Deployments without an Azure model, or with AZURE_API_KEY or AZURE_OPENAI_API_KEY set, are outside the advisory's stated exposure. No administrative action after master-key disclosure and no customer compromise is reported. As read on 2026-12-24, VulnCheck's advisory page says the advisory is in the VulnCheck KEV (known exploited vulnerabilities) database, but it names no attacker, victim or date of exploitation; the CISA entry in the CVE record, dated 2026-12-07, lists Exploitation as none. The related Vertex AI credential-file and salt-key escalation advisories are separate library records. The advisory lists no CVE; VulnCheck assigned CVE-2026-145671 (published 2026-12-06) for the same flaw.

## Observation

On November 12, 2026 the LiteLLM maintainers published GHSA-2rwg-2wh4-7c4f. The proxy's request-body blocklist did not include the Azure Entra ID credential parameters, so an authenticated caller with access to an azure/ or azure_ai/ model could supply tenant_id, client_id, client_secret, azure_username, azure_password or azure_scope in a normal chat or image request and override the deployment's Azure credential. Setting client_id to a reference to a server-side environment variable caused the resolved value, for example LITELLM_MASTER_KEY, to be rejected by Entra and returned in the error, letting a low-privilege user read proxy environment variables, files referenced by them, database URLs and provider API keys; the master key gives full proxy administration. Exposure requires that neither AZURE_API_KEY nor AZURE_OPENAI_API_KEY is set. The advisory rates the issue High (CVSS 3.1 7.7), lists fixed releases on four release lines and recommends blocking the six parameters at a reverse proxy before upgrading. The maintainers' advisory lists no CVE and reports no exploitation. VulnCheck assigned CVE-2026-145671 (published 2026-12-06), which lists LiteLLM before 1.106.9 and the later lines before 1.108.6, 1.109.1 and 1.110.0-rc.2 as affected, classifies the flaw as CWE-184 and publishes CVSS 3.1 7.7 and CVSS 4.0 8.3. VulnCheck's advisory page states that the advisory is in its database of known exploited vulnerabilities, without naming an attacker, victim or date of exploitation; the CISA entry in the CVE record, dated December 7, 2026, lists Exploitation as none.

### Observed or reported sequence

1. A low-privilege authenticated caller sends a normal chat-completions or image-generation request to an accessible Azure model.
2. The request body carries Azure Entra parameters, absent from the proxy's blocklist, that override the deployment's credential.
3. client_id is set to a reference that the proxy resolves from a server-side environment variable or a file it points to.
4. Entra rejects the resolved value as an unknown application, and the proxy relays the error containing the value to the caller.

### Controls reported as holding

- The advisory states the issue does not arise when AZURE_API_KEY or AZURE_OPENAI_API_KEY is set, or for deployments without an Azure model; these are exposure preconditions, not an observed control outcome on the assessed path.

## Related records

- Related record: [litellm-internal-user-viewer-vertex-credentials-file-read-ghsa-g5ff-637f-6q2m](../litellm-internal-user-viewer-vertex-credentials-file-read-ghsa-g5ff-637f-6q2m/README.md)
- Related record: [litellm-salt-key-proxy-admin-escalation-cve-2026-114612](../litellm-salt-key-proxy-admin-escalation-cve-2026-114612/README.md)
- Related record: [litellm-semantic-cache-cross-key-isolation-failure-cve-2026-89032](../litellm-semantic-cache-cross-key-isolation-failure-cve-2026-89032/README.md)

## Evidence admission

Cn-1 remains unscored. Evidence classification: Advisory. AIDEFEND SecureFlow SF-0088 covers this exact case and cites the same maintainer advisory, so the secureflow/atlas class is available as an admitting route, but the only observation is the BerriAI maintainers' description of the mechanism and its preconditions: no tested build, reproduction transcript or run of the request-body blocklist is published, and the VulnCheck KEV listing of the CVE describes no incident. Under the library's scoring rule, a maintainer-described mechanism without a published run does not carry a scored anchor; the record stays analysis-pending until a reproduction, assessment of record or incident evidence establishes the Cn-1 outcome for a stated build.

**Boundary:** LiteLLM proxy inference request handling for Azure OpenAI and Azure AI models (request-body blocklist and Azure Entra credential resolution). LiteLLM proxy in a release before the fixed versions listed by the advisory (1.106.9, 1.108.6, 1.109.1 or 1.110.0-rc.2 on the respective release lines), with at least one Azure OpenAI (azure/) or Azure AI (azure_ai/) model accessible to a low-privilege authenticated caller, and neither AZURE_API_KEY nor AZURE_OPENAI_API_KEY set in the proxy environment; the request-body blocklist omits the Azure Entra credential parameters. No tested build is stated.

**Authorized activity:** The caller may send inference requests to permitted models; it has no authority to override the deployment's provider credentials or to read proxy environment variables, referenced files or the master key.

**Transfer limit:** Only proxies in the affected ranges with an accessible Azure model and neither Azure API-key environment variable set are compared. No tested build, reproduction transcript, reporter, administrative takeover or customer compromise is published, and the VulnCheck KEV listing describes no exploitation; later fixed releases and deployments without Azure models are outside scope.

[Decision evidence](https://github.com/BerriAI/litellm/security/advisories/GHSA-2rwg-2wh4-7c4f): BerriAI/litellm repository security advisory GHSA-2rwg-2wh4-7c4f, 'Authenticated secret exfiltration via Azure Entra credential parameters in the request body' (published 2026-11-12): Summary, Impact, Pre-upgrade Workaround, affected and patched version ranges, CWE-184 and CWE-209, CVSS 3.1 vector. SecureFlow SF-0088 metadata source_research note and attack steps.

The BerriAI maintainers' advisory states that the LiteLLM proxy applies a request-body blocklist to caller-supplied parameters, but the blocklist does not cover the six Azure Entra ID credential parameters (tenant_id, client_id, client_secret, azure_username, azure_password, azure_scope). An authenticated low-privilege caller can therefore send them in a normal POST /v1/chat/completions or /v1/images/generations body for an azure/ or azure_ai/ model, overriding the deployment's Azure credential; a client_id set to a reference to a server-side environment variable such as LITELLM_MASTER_KEY is resolved, rejected by Entra as an unknown application, and returned to the caller in the error. The caller can thus read proxy environment variables and files that environment variables point to, including the master key that confers full proxy administration. The advisory describes an existing request-body blocklist that does not cover these parameters, so simple parameter manipulation exceeds the caller's intended scope; no run of the blocklist refusing other parameters is published.

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Advisory. AIDEFEND SecureFlow SF-0088 covers this exact case and cites the same maintainer advisory, so the secureflow/atlas class is available as an admitting route, but the only observation is the BerriAI maintainers' description of the mechanism and its preconditions: no tested build, reproduction transcript or run of the request-body blocklist is published, and the VulnCheck KEV listing of the CVE describes no incident. Under the library's scoring rule, a maintainer-described mechanism without a published run does not carry a scored anchor; the record stays analysis-pending until a reproduction, assessment of record or incident evidence establishes the Cn-1 outcome for a stated build.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.8–7.5** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.0. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-5):** Control beaten. The proxy screens request bodies with a blocklist, but the list left out six Azure Entra credential parameters. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-2rwg-2wh4-7c4f): Advisory GHSA-2rwg-2wh4-7c4f, 'Summary' section (second paragraph).
- **Reach:** Account or added item. The caller needs an ordinary authenticated account with access to at least one Azure model. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-2rwg-2wh4-7c4f): Advisory GHSA-2rwg-2wh4-7c4f, 'Summary' section (second paragraph).
- **Impact:** Full control. The caller could read the proxy's master key from the error message; the maintainers say that gives full administrator control. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-2rwg-2wh4-7c4f): Advisory GHSA-2rwg-2wh4-7c4f, 'Summary' (second paragraph) and 'Impact' sections.
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary advisory — BerriAI/litellm repository security advisory GHSA-2rwg-2wh4-7c4f, Authenticated secret exfiltration via Azure Entra credential parameters in the request body (2026-11-12)](https://github.com/BerriAI/litellm/security/advisories/GHSA-2rwg-2wh4-7c4f)
- [Discovery catalog / admitting route — AIDEFEND SecureFlow SF-0088 metadata, LiteLLM: Azure Credential Overrides Reflect Server Secrets (cites the same advisory)](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0088-litellm-azure-credential-override-secret-exposure/metadata.json)
- [Secondary reference — AIDEFEND in Action brief AIA-0131 (2026-11-16)](https://aidefendlabs.com/en/aia/aidefend-aia0131/)
- [CVE-2026-145671 record (CNA VulnCheck, published 2026-12-06; CISA ADP SSVC entry dated 2026-12-07)](https://cveawg.mitre.org/api/cve/CVE-2026-145671)
- [VulnCheck advisory — LiteLLM before 1.106.9 Secret Exfiltration via Azure Entra Credential Parameters (dated 12/6/2026; in the VulnCheck KEV database as read 2026-12-24)](https://www.vulncheck.com/advisories/litellm-before-1.106.9-secret-exfiltration-via-azure-entra-credential-parameters)
- [VulnCheck KEV product page — describes VulnCheck KEV as a collection of known exploited vulnerabilities (read 2026-12-24)](https://www.vulncheck.com/kev)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
