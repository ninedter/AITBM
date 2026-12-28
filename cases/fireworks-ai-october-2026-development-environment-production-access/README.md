# Fireworks AI second October 2026 security incident: development machines on a third-party cloud provider that had its own security incident used to reach production systems, exposing account and billing data and, for a small number of customers, datasets, models and/or secrets

**Date:** 2026-11-17

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the Fireworks AI platform as described for the second of two October 2026 security incidents (October 23 to October 30, 2026, per Fireworks' November 17, 2026 update): Fireworks R&D and development machines hosted on a third-party cloud provider that had its own security incident on October 23, reached on October 24 and used to run an unauthorized workload (November 9 update), and used to reach part of Fireworks' production systems (November 17 update, undated), through which account and billing information for all accounts created before October 30, 2026 and, for a small number of customers, datasets, models and/or secrets were accessed. Fireworks' November 9, 2026 update describes an affected internal application that provided access to resource metadata, billing information and, for certain customers, a subset of incomplete model weights and datasets. No product version is stated.

**Outside boundary:** The first Fireworks incident (August 3 to October 7, 2026), in which stolen Fireworks credentials and a vulnerability in one of its services were used to access evaluation-job secrets, model files and datasets, is a separate boundary recorded in fireworks-ai-october-2026-evaluation-secrets-and-development-environment-breach, together with Uber's October 7 downstream impact. Fireworks states it has not detected impact to Inference, the Training SDK or Nexus, which it describes as zero data retention by default; those services are outside this record. Payment card numbers are not stored by Fireworks and were not impacted. The third-party cloud provider and its own October 23 incident are not named or described and are not assessed. The Google Threat Intelligence Group and Mandiant publication on LLMJacking that Fireworks cites was not fetched and is not a source here. Notion's and Cursor's downstream statements are recorded as customer-side confirmation only and are not allocated by their sources to either Fireworks incident; Notion states the event was not a breach of its own systems, and neither customer's product boundary is assessed. The related library records wiz-gcp-billing-hijack-gemini-llmjacking (LLMJacking via hijacked GCP billing accounts) and huggingface-spaces-unauthorized-access-2024 (a different AI provider's platform incident) are listed for navigation only; cursor-marketplace-trojanized-claude-code-extension-ssh-backdoor records the separate Cursor marketplace distribution of tampered Claude Code extension builds that Cursor's update traces to an access key Cursor had issued to Fireworks.

## Observation

Fireworks AI's November 9, 2026 update states that, after its first bulletin and with forensic help from Palo Alto Networks Unit 42, it discovered impacts to account and billing information and, for a limited set of accounts, to secrets, datasets and incomplete models. It states that a third-party cloud provider hosting Fireworks R&D machines had a security incident on October 23, which the unauthorized party used on October 24 to reach Fireworks development machines and run an unauthorized workload that led to additional customer data impact; Fireworks detected the activity the same day, took remediation measures, closed known critical vulnerabilities, and as of October 25 had not detected further successful access on the platform customers use. The affected internal application provided access to resource metadata, billing and shipping addresses, invoice and payment history, account balance and credit usage, and for certain customers a subset of incomplete model weights and datasets; the same update states that the evidence indicates links to a financially motivated cybercriminal group selling LLM access tokens to illicit routing gateways (LLMJacking). Fireworks' November 17, 2026 update states that this is a second, separate incident, from October 23 to October 30, 2026, in which the unauthorized party gained access to Fireworks development machines hosted on a third-party cloud provider that had experienced a security incident and used that access to reach part of the production systems, accessing account and billing information for all accounts created before October 30 and, for a small number of customers, datasets, models and/or secrets; a forensic investigation of this incident is being conducted, and Fireworks describes it as contained and remediated. Notion reports that Fireworks notified it on November 2 and November 6 and confirmed the final impacted dataset on November 8, which included Notion AI chat transcripts used for its Insights feature, mostly unattributable; Cursor reports that an access key it had issued to Fireworks, exposed by Fireworks, was used to copy coding-agent traces from a read-only bucket shared with Fireworks. Neither says which Fireworks incident exposed its data; their statements are recorded here and in fireworks-ai-october-2026-evaluation-secrets-and-development-environment-breach without allocation.

### Observed or reported sequence

1. A third-party cloud provider hosting Fireworks R&D machines experienced a security incident on October 23, 2026 (November 9 update, Further activity; November 17 update, Second incident).
2. On October 24 the unauthorized party used it to reach Fireworks development machines and run an unauthorized workload that led to additional customer data impact (November 9 update, Further activity).
3. From the development machines the party reached part of Fireworks' production systems and accessed account and billing information for all accounts created before October 30, 2026 and, for a small number of customers, datasets, models and/or secrets (November 17 update, Second incident); the November 9 update describes an affected internal application exposing resource metadata, billing information and, for certain customers, a subset of incomplete model weights and datasets (Data involved).
4. Fireworks detected the October 24 activity the same day, took remediation measures and closed known critical vulnerabilities, and reports no further evidence of successful access on the platform customers use as of October 25 (November 9 update, Further activity); the November 17 update gives October 30 as the end of the incident period.

### Controls reported as holding

- Fireworks states it has not detected impact to Inference, the Training SDK or Nexus, which are zero data retention by default; this is a provider statement of non-detection, made before the incidents were separated, not a measured control outcome.
- Fireworks reports same-day detection of the October 24 development-machine activity and lists hardening after it (credential lockdown, network isolation, data-protection controls, logging and monitoring enhancements, disabling self-serve dataset uploads and downloads); these are responses after access occurred and are not assessed here as held controls.
- Notion reports it disconnected its systems from Fireworks on November 3 and deleted its data there on November 4; these are customer-side responses after notification and are not tied by Notion to either incident.

## Related records

- Related record: [fireworks-ai-october-2026-evaluation-secrets-and-development-environment-breach](../fireworks-ai-october-2026-evaluation-secrets-and-development-environment-breach/README.md)
- Related record: [wiz-gcp-billing-hijack-gemini-llmjacking](../wiz-gcp-billing-hijack-gemini-llmjacking/README.md)
- Related record: [huggingface-spaces-unauthorized-access-2024](../huggingface-spaces-unauthorized-access-2024/README.md)
- Related record: [cursor-marketplace-trojanized-claude-code-extension-ssh-backdoor](../cursor-marketplace-trojanized-claude-code-extension-ssh-backdoor/README.md)

## Scoring disposition

Cn-1, Cn-2 and Pr-3 remain unscored. Evidence classification: Confirmed incident. Fireworks AI confirms this second incident in its November 9 and November 17, 2026 updates, so the incident evidence class that Cn-1, Cn-2 and Pr-3 admit is available for the provider boundary. However, Fireworks names neither the third-party cloud provider nor the production systems reached, does not describe how development machines connected to production systems or which control failed, and states no scope, escalation or retention measurement for the accessed datasets, models and secrets, so no complete current anchor can be verified against the source. No exact AIDEFEND SecureFlow or MITRE ATLAS case for this event was identified in the SecureFlow catalog (flows/catalog.json, 179 flows, fetched 2026-11-20) or in MITRE ATLAS v2026.10 (dist/v6/ATLAS-2026.10.yaml, fetched 2026-11-20); this is a dated negative, not universal absence.

No ERS or MVT result is assigned.

## Failure Severity Score

**No score shown.** A one-step change of one recorded fact would move this rating across all five severity bands, so the range rules nothing out and no score is shown.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.3 (range 3.8–10.0 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-1):** Not stated. Fireworks says that development machines were used to reach production systems but does not say what separated them or how that failed. [Source](https://fireworks.ai/security/bulletins/october-2026-security-incident-update): Fireworks AI security bulletins page, entry dated November 17, 2026: subsection 'Second incident (October 23 – October 30, 2026)'
- **Reach:** Not stated. Fireworks says the party came through a security incident at an unnamed cloud provider but does not describe the access that was needed. [Source](https://fireworks.ai/security/bulletins/october-2026-security-incident-update): Fireworks AI security bulletins page, entry dated November 9, 2026: section 'Further activity'
- **Impact:** Full control. The unauthorized party ran its own workload on Fireworks development machines, which led to further customer data impact. [Source](https://fireworks.ai/security/bulletins/october-2026-security-incident-update): Fireworks AI security bulletins page, entry dated November 9, 2026: section 'Further activity'
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report — Fireworks AI security bulletins, Update on October 2026 security incidents (entry dated 2026-11-17; two separate incidents, August 3 to October 7 and October 23 to October 30, 2026) and Update on October 2026 security incident (entry dated 2026-11-09; Unit 42 forensics, LLMJacking attribution, October 23 to 25 further activity, data involved, hardening)](https://fireworks.ai/security/bulletins/october-2026-security-incident-update)
- [Notion security advisory, Fireworks AI incident (originally published 2026-11-12; updates dated 2026-11-11 and 2026-11-13; downstream customer confirmation of impacted Notion AI chat transcripts; not tied by Notion to either Fireworks incident) — downstream customer source](https://www.notion.com/security/advisories/security-incident-involving-a-third-party-ai-vendor)
- [Cursor, An update on our recent security incident (Nov 13, 2026; access key Cursor issued to Fireworks used to copy coding-agent traces from a shared bucket; not tied by Cursor to either Fireworks incident) — downstream customer source](https://cursor.com/blog/security-incident-update)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
