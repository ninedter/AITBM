# Victim self-report: attacker-created service accounts ran up Vertex AI charges in about an hour

**Date:** 2026-11-04

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** No AITBM-scorable victim AI deployment: a physician-developer's long-standing Google Cloud projects whose Vertex AI entitlement (Gemini Flash and video-generation APIs) was invoked by several attacker-created service accounts; the assessed, confirmed boundary is the victim's cloud identity and billing, as described in their own first-person account.

**Outside boundary:** The suspected initial-access chain (a fake Claude Code install site about eight months earlier, a suspected AMOS-family macOS infostealer, and stolen browser session or cookies) is the victim's reconstruction and is outside the confirmed boundary. Whether an AI agent participated in the attack is their speculation. Exact dates, the IAM grants held by the attacker, the number of charges adjusted, and any independent forensic confirmation are not established. Separate AMOS and LLMjacking investigations by other parties are not this event.

## Observation

In a first-person account republished by Business Next, physician and developer Lin Yu-Ju reports that their Google Cloud projects suddenly made a high volume of Vertex AI calls (concentrated on Gemini Flash and video generation), producing about NT$30,000 in charges within roughly an hour. They received Google's early anomaly email about an hour after the calls began and their own configured US$50 monthly budget alert only around noon, about five hours later; neither stopped the consumption, which ended only after they closed all billing accounts, deleted their projects and shut down their websites. Reviewing Logs Explorer, they found several service accounts that did not match the Compute Engine default naming and had been created about two weeks earlier in stages, preceded by project enumeration. They report Google's billing team accepted their appeal the same day and later adjusted and waived most of the charges. They reconstruct the likely cause as a credential-stealing macOS trojan installed about eight months earlier from a fake Claude Code install site, followed by theft of their browser session, but state this chain and any AI-agent involvement are unconfirmed.

### Observed or reported sequence

1. Attacker-controlled service accounts, which the victim found had been created about two weeks earlier in stages after project enumeration, held access in their Google Cloud projects.
2. Those service accounts invoked the victim's Vertex AI entitlement at high volume (Gemini Flash and video generation), producing about NT$30,000 in charges within roughly an hour.
3. The victim's US$50 monthly budget alert and Google's anomaly email notified them but did not cap or stop consumption; charges ended only when they closed all billing accounts, deleted their projects and shut down their websites.

### Controls reported as holding

- Google's early anomaly email arrived about an hour after the calls began and the victim's configured budget alert arrived about five hours later; both notified without stopping consumption. The victim reports Google later adjusted and waived most of the charges. These are notification and after-the-fact billing remedies, not controls that contained the abuse.

## Related records

- Related record: [wiz-gcp-billing-hijack-gemini-llmjacking](../wiz-gcp-billing-hijack-gemini-llmjacking/README.md)
- Related record: [llm-jacking](../llm-jacking/README.md)

## Scoring disposition

Not scorable by design under the current scorability admission test, mirroring the existing wiz-gcp-billing-hijack-gemini-llmjacking and llm-jacking records. The confirmed boundary is cloud identity and billing: attacker-controlled service accounts invoked the victim's Vertex AI entitlement and charged their projects. No victim-operated AI deployment whose own identity, scope or spend controls were exercised is identified; the control the victim relied on was a Google Cloud billing budget alert, a cloud-platform notification that by design does not cap spend, not an AI-deployment control. The source is a first-person victim account, admitting the incident evidence class for the billing and service-account facts, but no current sub-metric route is established.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Background. Stolen cloud access was used to run up Vertex AI charges, and the account describes no failure of a named AI product's own control.

## Sources

- [Original primary report — Lin Yu-Ju (林佑儒) first-person account, republished by Business Next (數位時代), '我被駭了，差點一夕破產！Google Cloud遭盜刷3萬元，追查才發現Mac早被植入木馬' (2026-11-04)](https://www.bnext.com.tw/article/92902/google-cloud-hacked-fake-claude-code-site-mac-trojan)
- [Discovery catalog entry only — AIDEFEND in Action AIA-0118, Vertex AI Resource Theft (secondary; cites the Business Next account)](https://aidefendlabs.com/en/aia/aidefend-aia0118/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
