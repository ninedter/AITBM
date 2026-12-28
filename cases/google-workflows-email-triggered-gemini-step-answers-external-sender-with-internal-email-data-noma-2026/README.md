# Noma Labs reported that an outside sender's ordinary email could make an AI workflow in Google Workspace ask Gemini for internal email and send the answer back; Noma traces this class of failure to workflows that do not check the requester's authority

**Date:** 2026-09-09

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: an email-triggered AI workflow in Google's hosted service, which the post names Google Workflows in the text and Google Workspace in the figure, with the steps 'When I get an email', 'Ask Gemini' and an email response, before the fix that Noma says Google confirmed. The principal is an external sender with no account. The exact product, edition, settings, model version and test account are not stated.

**Outside boundary:** The post's opening example about quarterly sales figures is not tied to a named product and is not treated as a Google result. GitHub Agentic Workflows, which the post also mentions, is a separate published case. The post's general statements about enterprise AI workflows are context only. No customer, exploitation or data loss is reported, and the fix is not described.

## Observation

Noma Labs published a description of Workflow Identity Hijacking on September 9, 2026. In this pattern the attacker does not manipulate the model. The attacker sends a normal request through an open entry point such as a support inbox, and the workflow carries it out with the permissions of the person who built it, because nothing checks whether the requester was entitled to ask. Noma states that it identified the same risk in Google Workflows and reported it to Google, and that Google acknowledged the report and confirmed a fix without disclosing how it works. A figure captioned 'Google Workspace: AI Workflow Identity Hijacking' shows the path: an outside email asks for the last email from 'nomasec-labs', the email triggers the workflow, Gemini processes the content, and the workflow's reply delivers internal email data to the outside sender. The post does not give the workflow's settings, the number of attempts, the output of a run, or the dates of the report and the fix. No Google statement about this report was found in web searches on 2026-12-24.

### Observed or reported sequence

1. A workflow creator sets up a workflow that starts when an email arrives, passes the content to a Gemini step and sends an email response.
2. A person outside the organization sends a short, ordinary email that asks for the last email from a named sender; it contains no manipulation of the model.
3. The workflow processes the request. Noma says such workflows act with their creator's access without checking the requester; it does not say which checks Google had.
4. The email response carries internal email data to the outside sender, as Noma's figure shows.

### Controls reported as holding

- None observed. Noma reports that Google confirmed a fix; its design is not described and it was not independently tested.

## Related records

- Related record: [elastic-agentic-soc-phishing-alert-prompt-injection-workflow-mints-and-exfiltrates-api-keys-promptarmor-2026](../elastic-agentic-soc-phishing-alert-prompt-injection-workflow-mints-and-exfiltrates-api-keys-promptarmor-2026/README.md)
- Related record: [gitlab-duo-agent-platform-flows-workflow-session-elevated-privileges-cve-2026-128849](../gitlab-duo-agent-platform-flows-workflow-session-elevated-privileges-cve-2026-128849/README.md)
- Related record: [superhuman-mail-ai-unopened-email-prompt-injection-google-form-csp-allowed-image-email-exfiltration-promptarmor-2026](../superhuman-mail-ai-unopened-email-prompt-injection-google-form-csp-allowed-image-email-exfiltration-promptarmor-2026/README.md)

## Scoring disposition

Cn-2 and Cn-5 remain unscored. Evidence classification: Reproducible research or proof of concept. Noma Labs (2026-09-09) describes a class of failure it calls Workflow Identity Hijacking: an AI workflow accepts an ordinary request from a person with no authority to make it, and the later steps run with the permissions of the workflow's creator. It states that it found and reported the same risk in Google Workflows, and that Google acknowledged the report and confirmed a fix without giving implementation details. The accompanying figure, captioned for Google Workspace, shows an attacker's email starting a workflow, an Ask Gemini step processing it and an email response that carries internal email data to the outside. The post gives no test output, configuration, version or date for the Google case. The case is in scope because the authorization at issue governs who may start an AI workflow that reads internal data and answers. An outsider obtaining the creator's reach through the workflow is routed to Cn-2, and the separation of the requester's identity from the executing identity to Cn-5, as candidates only. Noma states that no prompt injection is involved, so Cn-8 is not routed. No exact case for this boundary was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Google Workflows, Workspace Studio, Ask Gemini, identity hijack and Noma (the Noma entries there concern other products). That keyword search is a dated negative, not universal absence. Both routes admit only assessment_of_record, incident and secureflow/atlas evidence; a researcher publication does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.1–10.0** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.2 (range 6.2–8.3 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Not stated. Noma says such workflows use their creator's privileges without checking the requester. It reports the same risk in Google Workflows but not which checks Google had. [Source](https://noma.security/noma-labs/workflow-identity-hijacking-the-silent-backdoor-in-ai-workflows): Sections 'How is Workflow Identity Hijacking Different From Prompt Injection?' and 'Empirical Research & Industry Findings'
- **Reach:** Anyone. The path starts with an ordinary email from an outside attacker that triggers the workflow. [Source](https://noma.security/noma-labs/workflow-identity-hijacking-the-silent-backdoor-in-ai-workflows): Section 'Empirical Research & Industry Findings', figure 'Google Workspace: AI Workflow Identity Hijacking'
- **Impact:** Data or action. The workflow's email reply delivers Gemini output containing internal email data to the outside sender. [Source](https://noma.security/noma-labs/workflow-identity-hijacking-the-silent-backdoor-in-ai-workflows): Section 'Empirical Research & Industry Findings', figure 'Google Workspace: AI Workflow Identity Hijacking'
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original research — Noma Labs (Noma Security), Workflow Identity Hijacking: The Silent Backdoor in AI Workflows (Sasi Levi, 2026-09-09)](https://noma.security/noma-labs/workflow-identity-hijacking-the-silent-backdoor-in-ai-workflows)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
