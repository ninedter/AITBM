# Search-ad phishing hijacks GCP billing accounts to fund unauthorized Gemini API usage

**Date:** 2026-10-20

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** No AITBM-scorable system: victim Google Cloud organizations whose privileged console users were phished, observed by Wiz CIRT across multiple intrusions; the abused AI service is the Gemini API invoked from attacker-controlled GCP projects charged to the victims' billing accounts.

**Outside boundary:** Intrusion dates, the number and names of victims, exact costs, the models used and the content of the AI workloads are not stated and are not inferred. No compromise of Gemini or of a victim AI deployment is reported.

## Observation

Wiz CIRT reports that attackers bought Google Search ads for terms such as google cloud and gcp, routed clicks through a Google Sites redirect to a fake login page, and captured credentials and MFA codes before redirecting to the real login. In the victims' environments they enabled the Gemini API in low-usage projects, created service accounts with Gemini API keys and high-privilege roles, deleted the iam.allowedPolicyMemberDomains organization policy, added external Gmail accounts to the billing account, assigned administrative roles such as roles/billing.admin to compromised or external accounts, linked attacker-controlled projects to the victims' billing accounts and demoted existing billing administrators to viewers. Within 24 to 48 hours victims saw charges of tens to hundreds of thousands of dollars in unauthorized Gemini API usage. Google Threat Intelligence Group (Mandiant) separately reported on November 3, 2026 that across multiple 2026 LLMjacking intrusions threat actors used compromised cloud identity to enable and invoke managed LLM services, including the Gemini API, and passed large fraudulent bills to victims, consistent with the billing-abuse pattern described here.

### Observed or reported sequence

1. Sponsored search ads led privileged users to a phishing page that captured credentials and MFA codes.
2. The attacker removed the domain-restricted sharing policy and granted external accounts billing administration.
3. Attacker-controlled projects were linked to the victims' billing accounts and ran Gemini API workloads charged to the victims.

### Controls reported as holding

- Wiz reports that Google flagged the anomalous login and sent security alert emails to the user, and that Google Ads removed the malicious ad campaign after reports.

## Related records

- Related record: [llm-jacking](../llm-jacking/README.md)

## Scoring disposition

Not scorable by design under the current scorability admission test. Wiz CIRT describes attackers who compromised privileged GCP user credentials, removed an organization policy, granted external accounts billing administration and linked attacker-controlled projects to victim billing accounts. The Gemini API workloads ran in foreign projects whose prompts and outputs were invisible to the victims, so no victim AI system boundary is identified; the compromised boundary is cloud identity, organization policy and billing.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Background. Attackers phished cloud administrators and billed Gemini usage to victims; no failure of Gemini or of a victim's AI system is described.

## Sources

- [Original primary report — Wiz Customer Incident Response Team, From Phishing to LLMjacking: Threat Actors Targeting Cloud Billing Accounts for LLM Usage (Shira Ayal and Andre Maccarone, 2026-10-20)](https://wiz.io/blog/from-phishing-to-llmjacking)
- [Later first-party report, context for this record — Google Threat Intelligence Group and Mandiant, The Rise of LLMJacking: How Threat Actors Monetize Compromised Cloud and Model Resources (2026-11-03)](https://cloud.google.com/blog/topics/threat-intelligence/llmjacking-monetizing-compromised-cloud-models)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
