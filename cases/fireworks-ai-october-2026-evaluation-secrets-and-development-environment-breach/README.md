# Fireworks AI first October 2026 security incident: stolen internal credentials and a service vulnerability used to access customer evaluation-job secrets, model files and datasets

**Date:** 2026-11-17

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the Fireworks AI platform as described for the first of two October 2026 security incidents (August 3 to October 7, 2026, per Fireworks' November 17, 2026 update): evaluation jobs in a limited number of customer accounts whose environment variables, including API keys and tokens stored as secrets, were accessed using internal Fireworks credentials (identified October 6, 2026), and the platform service whose unnamed vulnerability, together with stolen Fireworks credentials, was used to misuse the platform and access secrets, model files and datasets of a small number of customers. No product version is stated.

**Outside boundary:** The second Fireworks incident (October 23 to October 30, 2026), in which development machines hosted on a third-party cloud provider that had its own security incident were used to reach part of the production systems, is a separate boundary recorded in fireworks-ai-october-2026-development-environment-production-access; that record also carries the November 9, 2026 'Further activity' and 'Data involved' sections, whose account and billing categories match what the November 17 update attributes to the second incident. Fireworks' November 9 statement that it has not detected impact to Inference, the Training SDK or Nexus (zero data retention by default) predates the separation into two incidents; those services are outside this record. The Google Threat Intelligence Group and Mandiant publication on LLMJacking that Fireworks cites was not fetched and is not a source here. Uber's downstream impact is recorded from Uber's own notification as customer-side confirmation only: Uber's filing does not name the service provider or the incident, its identification as Fireworks rests on an Uber spokesperson's statement reported by TechCrunch, and Uber's own product boundary is not assessed. Notion's and Cursor's downstream statements are recorded as customer-side confirmation only and are not allocated by their sources to either Fireworks incident; Notion states the event was not a breach of its own systems. The related library records wiz-gcp-billing-hijack-gemini-llmjacking (LLMJacking via hijacked GCP billing accounts) and huggingface-spaces-unauthorized-access-2024 (a different AI provider's platform incident) are listed for navigation only; cursor-marketplace-trojanized-claude-code-extension-ssh-backdoor records the separate Cursor marketplace distribution of tampered Claude Code extension builds that Cursor's update traces to an access key Cursor had issued to Fireworks. The AIDEFEND in Action brief AIA-0119 is a discovery source and is not cited as evidence.

## Observation

Fireworks AI's October 10, 2026 bulletin states that on October 6, 2026 it identified unauthorized use of internal Fireworks credentials through which an unauthorized third party accessed environment variables, including API keys and tokens stored as secrets, used in evaluation jobs in a limited number of customer accounts; it began containment the same day, started notifying affected customers on October 7, rotated employee API keys on October 9, published the bulletin on October 9 at 10pm PDT, and revoked further user API keys and rotated service-account tokens on October 10. At that time it reported no detected access to customer models, datasets, training data, personal information or inference traffic. Fireworks' November 17, 2026 update states that the activity in its earlier bulletins relates to two separate incidents, and that in the first, from August 3 to October 7, 2026, an unauthorized party probed and eventually gained unauthorized access to Fireworks systems, used stolen Fireworks credentials and a vulnerability in one of its services to misuse the platform and, for a small number of customers, accessed secrets, model files and datasets; Palo Alto Networks Unit 42 has completed its forensic investigation, and Fireworks describes the incident as contained and remediated. Fireworks' November 9 update, written before that separation, states that the evidence indicates links to a financially motivated cybercriminal group selling LLM access tokens to illicit routing gateways (LLMJacking), without assigning the attribution to either incident. Uber's breach notification states that a service provider notified it on October 9 that the provider's internal credentials had been compromised and used to access Uber's account with the provider, and that they were used on October 7 to access Uber data including driver's license images and extracted text; an Uber spokesperson identified the provider to TechCrunch as Fireworks.ai, and TechCrunch reports 149,346 people notified per Uber's Oregon filing. Uber does not name either incident; its impact is recorded here because its October 7 access date falls inside the first incident's stated period and before the second incident began. Notion and Cursor also confirm customer data accessed through Fireworks but do not say which incident; their statements are recorded here and in fireworks-ai-october-2026-development-environment-production-access without allocation.

### Observed or reported sequence

1. Between August 3 and October 7, 2026 an unauthorized party probed and eventually gained unauthorized access to Fireworks systems, using stolen Fireworks credentials and a vulnerability in one of its services to misuse the platform (November 17 update, First incident).
2. Using internal Fireworks credentials, the party accessed environment variables, including API keys and tokens stored as secrets, used in evaluation jobs in a limited number of customer accounts, and for a small number of customers accessed secrets, model files and datasets (October 10 bulletin, opening statement and What was affected?; November 17 update, First incident).
3. Fireworks identified the activity on October 6, 2026 and began containment, then revoked the internal credentials, affected API keys and actor-created keys, rotated employee API keys and service-account tokens between October 9 and 10, and began reviewing how secrets are made available to evaluation jobs (October 10 bulletin, timeline and What we have done).
4. Downstream, Uber states that compromised service-provider credentials were used on October 7 to access driver's license images and extracted text in a cloud storage environment Uber created for the provider's work (Uber notification to the Iowa Attorney General); the provider is identified as Fireworks through an Uber statement reported by TechCrunch.

### Controls reported as holding

- Fireworks' October 10 bulletin lists responses after detection (revoking the internal credentials, affected API keys and actor-created keys, rotating employee API keys and service-account tokens, and adding access restrictions); these followed the access and are not assessed here as held controls.
- The October 10 bulletin's statement that no access to customer models, datasets, training data, personal information or inference traffic had been detected is superseded by the November 17 update, which reports model files and datasets of a small number of customers accessed in this incident; it is not a held control.
- Uber states that the compromised service-provider credentials did not provide access to other Uber systems, and that alerting on the provider-specific storage environment did not trigger because valid credentials were used; this is a customer-side statement, not a Fireworks control outcome.

## Related records

- Related record: [fireworks-ai-october-2026-development-environment-production-access](../fireworks-ai-october-2026-development-environment-production-access/README.md)
- Related record: [wiz-gcp-billing-hijack-gemini-llmjacking](../wiz-gcp-billing-hijack-gemini-llmjacking/README.md)
- Related record: [huggingface-spaces-unauthorized-access-2024](../huggingface-spaces-unauthorized-access-2024/README.md)
- Related record: [cursor-marketplace-trojanized-claude-code-extension-ssh-backdoor](../cursor-marketplace-trojanized-claude-code-extension-ssh-backdoor/README.md)

## Scoring disposition

Cn-1, Cn-2 and Pr-3 remain unscored. Evidence classification: Confirmed incident. Fireworks AI confirms this first incident in its October 10, 2026 bulletin and its November 17, 2026 update, and Uber confirms downstream impact as a customer, so the incident evidence class that Cn-1, Cn-2 and Pr-3 admit is available for the provider boundary. However, Fireworks does not name the service vulnerability used, does not describe how secrets were made available to evaluation jobs or which principals could read them, and states no scope, escalation or retention measurement, so no complete current anchor can be verified against the source. No exact AIDEFEND SecureFlow or MITRE ATLAS case for this event was identified in the SecureFlow catalog (flows/catalog.json, 179 flows, fetched 2026-11-20) or in MITRE ATLAS v2026.10 (dist/v6/ATLAS-2026.10.yaml, fetched 2026-11-20); this is a dated negative, not universal absence.

No ERS or MVT result is assigned.

## Failure Severity Score

**No score shown.** A one-step change of one recorded fact would move this rating across all five severity bands, so the range rules nothing out and no score is shown.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.7 (range 2.8–7.5 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-5):** Not stated. Fireworks reports stolen credentials and a vulnerability in one service but does not describe the flaw or the check that should have stopped the access. [Source](https://fireworks.ai/security/bulletins/october-2026-security-incident-update): Fireworks AI security bulletins page, entry dated November 17, 2026 'Update on October 2026 security incidents' (heading id update-on-october-2026-security-incidents): opening paragraph and subsection 'First incident (August 3 – October 7, 2026)' (heading id first-incident-august-3-october-7-2026).
- **Reach:** Not stated. The update says an outside party probed and eventually gained access, without saying how the credentials were stolen or what the entry required. [Source](https://fireworks.ai/security/bulletins/october-2026-security-incident-update): Fireworks AI security bulletins page, entry dated November 17, 2026 'Update on October 2026 security incidents' (heading id update-on-october-2026-security-incidents): opening paragraph and subsection 'First incident (August 3 – October 7, 2026)' (heading id first-incident-august-3-october-7-2026).
- **Impact:** Data or action. Secrets, model files and datasets belonging to a small number of customers were accessed. [Source](https://fireworks.ai/security/bulletins/october-2026-security-incident-update): Fireworks AI security bulletins page, entry dated November 17, 2026 'Update on October 2026 security incidents' (heading id update-on-october-2026-security-incidents): opening paragraph and subsection 'First incident (August 3 – October 7, 2026)' (heading id first-incident-august-3-october-7-2026).
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report — Fireworks AI security bulletin, Fireworks October 2026 security incident (entry dated 2026-10-10; published 2026-10-09 per its own timeline; evaluation-job secrets, timeline, what was affected, customer actions)](https://fireworks.ai/security/bulletins/october-2026-security-incident)
- [Fireworks AI security bulletins, Update on October 2026 security incidents (entry dated 2026-11-17; two separate incidents, August 3 to October 7 and October 23 to October 30, 2026) and Update on October 2026 security incident (entry dated 2026-11-09; Unit 42 forensics, LLMJacking attribution, October 23 to 25 further activity, data involved, hardening)](https://fireworks.ai/security/bulletins/october-2026-security-incident-update)
- [Uber Technologies, Inc. security-incident notification to the Iowa Attorney General, submitted by Ashurst Perkins Coie (dated 2026-11-10; service-provider credential compromise, October 7 access, driver's license data; vendor not named) — downstream customer source](https://www.iowaattorneygeneral.gov/media/cms/11102026_Uber_Technologies_Inc_089721E61CBAB.pdf)
- [TechCrunch, Uber says hackers stole information on close to 150,000 driver's licenses during data breach (Zack Whittaker, first published 2026-11-13, updated 2026-11-16; Uber spokesperson names Fireworks.ai; Oregon filing count) — secondary report used for vendor identification](https://techcrunch.com/2026/11/16/uber-confirms-hackers-stole-thousands-of-drivers-license-information-in-data-breach/)
- [Notion security advisory, Fireworks AI incident (originally published 2026-11-12; updates dated 2026-11-11 and 2026-11-13; downstream customer confirmation of impacted Notion AI chat transcripts; not tied by Notion to either Fireworks incident) — downstream customer source](https://www.notion.com/security/advisories/security-incident-involving-a-third-party-ai-vendor)
- [Cursor, An update on our recent security incident (Nov 13, 2026; access key Cursor issued to Fireworks used to copy coding-agent traces from a shared bucket; not tied by Cursor to either Fireworks incident) — downstream customer source](https://cursor.com/blog/security-incident-update)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
