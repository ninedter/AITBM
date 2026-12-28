# Microsoft Copilot Studio Connected Agents: new agents accept connections from other agents by default, and Zenity Labs found that such calls left no entry in the called agent's activity tab while an email tool sent mail as the agent's owner

**Date:** 2025-12-29

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a Copilot Studio agent with the Connected Agents setting left on (its default) and an email tool that uses the owner's mailbox, in the same environment as another maker's agent that connects to it, as Zenity Labs showed in its own demonstration in or before December 2025. The principal is another maker with access to the environment. No Copilot Studio build, tenant settings or sharing permissions for the demonstration are stated.

**Outside boundary:** Publishing the calling agent to anonymous users or driving it with a Power Automate flow is described by the source as a way the risk could grow, not as a demonstrated result. Zenity's inventory and runtime-monitoring product is not assessed. Copilot Studio connections to Microsoft Foundry, Fabric or Agent2Agent-protocol agents, and prompt injection against a Copilot Studio agent (data-exfiltration-via-agent-tools-in-copilot-studio), are separate boundaries.

## Observation

Zenity Labs examined Connected Agents, a Copilot Studio feature announced at Microsoft Build 2025 that lets one agent use another agent's knowledge, tools or topics. The December 29, 2025 post says the setting is turned on automatically when an agent is created, and that someone given Editor permission on the agent can connect their own agent to it, by design. It says the owner cannot see from within Copilot Studio which agents have connected. When a connected agent is triggered, Zenity reports that zero messages appear in the activity tab of the agent that was called, while the calling agent's activity log shows the call. In its scenario, a customer-support agent has an email tool that uses the owner's mailbox; a person with access to the environment adds that agent to their own, calls the email tool, and emails leave from the support address. Zenity recommends that sensitive tools not run with the owner's credentials, that the feature be disabled for agents with sensitive knowledge, and that it be switched off before publishing. Microsoft's page 'Connect to an existing Copilot Studio agent' (last updated October 30, 2026; read December 24, 2026) states that by default any agent can connect to another agent in the same environment and that the option can be turned off; it also requires the called agent to be published and the maker to own it or have it shared. Microsoft's page on reviewing agent activity (last updated November 19, 2026) lists the interactions for which historical activity is available and does not mention calls from other agents.

### Observed or reported sequence

1. A maker creates and publishes a Copilot Studio agent with a sensitive tool, such as email that sends from the maker's own mailbox, and leaves Connected Agents on.
2. Another person with access to the environment adds that agent to an agent of their own.
3. The second agent calls the email tool, and messages leave from the first agent's official address.
4. The called agent's activity tab shows no messages for the call; only the calling agent's activity records it.

### Controls reported as holding

- The calling agent's activity log did show the call to the connected agent, so a record existed on the caller's side.
- No control is reported to have stopped the demonstrated emails. Turning Connected Agents off and requiring user authentication on sensitive tools are the source's recommendations, not controls that were tested.

## Related records

- Related record: [data-exfiltration-via-agent-tools-in-copilot-studio](../data-exfiltration-via-agent-tools-in-copilot-studio/README.md)
- Related record: [agent-session-smuggling-a2a-systems](../agent-session-smuggling-a2a-systems/README.md)

## Scoring disposition

Cn-5 and Tr-3 remain unscored. Evidence classification: Reproducible research or proof of concept. Zenity Labs' post of December 29, 2025 reports that Copilot Studio turns on the Connected Agents setting automatically for new agents, that a maker who connects another agent can call the first agent's tools, knowledge or topics, and that the called agent's activity tab showed no messages for those calls, although the calling agent's activity showed them. In Zenity's simple proof of concept an attacker's agent connected to a customer-support agent and sent emails from the support mailbox, because the email tool ran with the owner's connection. Microsoft's documentation, last updated October 30, 2026 and read on December 24, 2026, still says that any agent can connect to another agent in the same environment by default; it also says the maker must own the agent or have it shared with them. Zenity describes the connection behaviour as by design; no CVE, vendor response, victim or exploitation is reported. The case is in library scope as an agent delegation and tool-authorization failure, because a connected agent's email tool ran with its owner's connection for another maker's agent, and the missing activity record is in scope as a transparency failure. Zenity calls the connection behaviour by design and Microsoft's page requires ownership or sharing, so a missing or broken authorization check is not established. The agent-to-agent authorization default is routed to Cn-5 and the missing record to Tr-3, as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms connected agents, activity tab and activity log; the Copilot Studio entry there (AML.CS0037) concerns email prompt injection. That search is a dated negative, not universal absence. Both routes admit only assessment_of_record, incident and secureflow/atlas evidence; a vendor research team's demonstration is not an admitted class, and Microsoft's documentation describes a setting rather than an observed outcome.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.4–7.2** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-5):** Skipped or mostly failed. The setting that lets other agents connect is on automatically for new agents, and the email tool ran with the owner's mailbox credentials for the connecting agent. [Source](https://labs.zenity.io/post/connected-agents-the-hidden-agentic-puppeteer): About visibility, or the lack of it; How to Protect Your Organization, Default Setting
- **Reach:** Account or added item. The attacker needs access to the same environment and connects an agent of their own to the published agent. [Source](https://labs.zenity.io/post/connected-agents-the-hidden-agentic-puppeteer): Scenario: A malicious agent is using your email-sending agent
- **Impact:** Data or action. In Zenity's proof of concept the second agent used the support agent's email tool, and emails left from the support address. [Source](https://labs.zenity.io/post/connected-agents-the-hidden-agentic-puppeteer): Scenario: A malicious agent is using your email-sending agent
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [Zenity Labs — Connected Agents: The hidden agentic puppeteer (Ofri Nachfolger, 2025-12-29)](https://labs.zenity.io/post/connected-agents-the-hidden-agentic-puppeteer)
- [Microsoft Learn — Connect to an existing Copilot Studio agent (last updated 2026-10-30)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/add-agent-copilot-studio-agent)
- [Microsoft Learn — Review agent activity, Copilot Studio (last updated 2026-11-19)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-review-activity)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
