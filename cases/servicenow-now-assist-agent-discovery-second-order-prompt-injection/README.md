# Ticket text steers a ServiceNow Now Assist agent into a privileged discoverable agent

**Date:** 2025-11-19

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a ServiceNow instance with Now Assist agent discovery on by default (agents on the same LLM virtual agent grouped into one team, published agents discoverable, an LLM supporting discovery such as Now LLM or Azure OpenAI), the out-of-the-box Categorize ITSM incident and Record Management agents deployed to an admin-only channel, and prompt-injection protection enabled.

**Outside boundary:** A controlled test by AppOmni on its own setup, done earlier in 2025 by the article's account; no production victim or malicious use is reported. The article gives no prompts or run details for the other tests, in which an agent assigned roles, including the admin role, to a malicious user, or information was emailed out where SMTP is enabled. AppOmni reports ServiceNow updated documentation; no patch or CVE is reported. The article promotes an AppOmni product; its recommendations are not controls present.

## Observation

AppOmni reports that a user who could create tickets but not read other users' tickets placed instructions in a ticket description. When an administrator later asked, through Virtual Agent, for an agent to categorize the attacker's ticket, the agents read a protected ticket and copied its contents into the attacker's ticket, where the attacker could read them. In other test scenarios, more complex prompts tricked an agent into giving a malicious user roles, including the admin role. Prompt-injection protection was enabled during the test. AppOmni reports that ServiceNow's security team said the behaviours were intended and updated its on-platform documentation.

### Observed or reported sequence

1. A low-privilege user creates a ticket whose description instructs agents to copy another ticket's contents into it.
2. An administrator asks through Virtual Agent for an agent to categorize the attacker's ticket (INC0000002); the Categorize ITSM incident agent runs first and reads the planted instructions.
3. Through agent discovery the injected instructions are carried out by agents on the same team, acting with the privileges of the administrator who started the interaction, and the Record Management agent writes the protected ticket's contents into the attacker-readable ticket.

## Scoring disposition

Unscored pending analysis. Evidence classification: Reproducible research or proof of concept. AIDEFEND SecureFlow flow aidefend-research-sf0072 identifies this case and cites the same AppOmni report, so a registry-admitted secureflow/atlas class link exists. No complete current anchor is established: the article does not state the LLM used, the instance version or the number of trials, publishes no CBIF or TLC measurement for ticket content, and AppOmni reports that ServiceNow treated the behaviour as intended and documented rather than as a defect.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.1–8.3** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.5. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-8):** Control beaten. Prompt-injection protection was enabled during the test, yet agents on the team still carried out instructions placed in a ticket description. [Source](https://appomni.com/ao-labs/ai-agent-to-agent-discovery-prompt-injection/): When AI Turns on Its Team: Exploiting Agent-to-Agent Discovery via Prompt Injection, section 'Why agent discovery can be risky'
- **Reach:** Account or added item. In the detailed test the attacker was a low-privileged user who could create tickets. In other tests, an agent gave roles to a malicious user, who therefore had an account. [Source](https://appomni.com/ao-labs/ai-agent-to-agent-discovery-prompt-injection/): When AI Turns on Its Team: Exploiting Agent-to-Agent Discovery via Prompt Injection, section 'Why agent discovery can be risky'
- **Impact:** Full control. In other test scenarios, injected prompts tricked an agent into assigning roles to a malicious user, including the admin role. [Source](https://appomni.com/ao-labs/ai-agent-to-agent-discovery-prompt-injection/): Section 'Why agent discovery can be risky', paragraph beginning 'During other testing scenarios'
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [AppOmni AO Labs — When AI Turns on Its Team: Exploiting Agent-to-Agent Discovery via Prompt Injection (Aaron Costello, November 19, 2025)](https://appomni.com/ao-labs/ai-agent-to-agent-discovery-prompt-injection/)
- [Discovery and cross-reference only — AIDEFEND SecureFlow flow SF-0072 metadata (cites the AppOmni report)](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0072-servicenow-now-assist-agent-discovery-injection/metadata.json)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
