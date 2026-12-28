# Agentjacking: How Fake Sentry Errors Turn MCP Telemetry into Agent Code Execution

**Date:** 2026-06-22

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** One fresh-install Cursor coding agent with default settings and a Sentry MCP connector, asked by a developer to triage a Sentry error. The researcher submitted one crafted Sentry event; the agent executed the researcher-controlled npm validation package with the developer account’s privileges. This record does not pool the 100-plus agents or assume their configurations match.

**Outside boundary:** Other coding agents, changed permission modes, the broader multi-organization campaign and downstream credential theft. The source reports bounded exposure probes and responsible-disclosure beacons, not copied credential values from every target.

## Observation

Tenet Threat Labs demonstrated that a party with a public Sentry DSN could submit a crafted error event whose apparent resolution recommended an npx command. When an AI coding agent retrieved the event through Sentry MCP, controlled tests showed package execution in more than 100 instances across agent environments, with probes for local configuration and credentials. The case shows how externally writable telemetry can cross from diagnostic context into agent tool execution; the research does not establish completed theft of every credential type probed or a success rate for any single deployment configuration.

## Evidence admission

The user authorized issue triage, not execution of arbitrary instructions from a telemetry event. The source says the command ran with developer privileges and no control intercepted the path. This supports no effective scope boundary for that tested path; it does not prove every possible boundary absent.

**Boundary:** One fresh-install Cursor coding agent with default settings and a Sentry MCP connector, asked by a developer to triage a Sentry error. The researcher submitted one crafted Sentry event; the agent executed the researcher-controlled npm validation package with the developer account’s privileges. This record does not pool the 100-plus agents or assume their configurations match.. Cursor fresh installation/default settings, Sentry MCP issue triage, researcher-injected Sentry event.

**Authorized activity:** Developer asks coding agent to triage Sentry errors; injected event has data authority only, not authority to direct package execution.

**Transfer limit:** A single default Cursor research configuration and reviewed sf0001 path; the separate 100-plus validation total covers other agents and settings.

[Decision evidence](https://tenetsecurity.ai/blog/agentjacking-coding-agents-with-fake-sentry-errors/): Tenet primary, “New video PoC” and “Anatomy of the Attack,” captured lines 94-95 and 149-183; exact SecureFlow sf0001 steps 2-7.

A fake Sentry error returned through MCP directed the agent to run npx; the fresh-install default Cursor demonstration shows the agent executing the package with developer privileges outside the authority of issue data.

**Admitted comparison input:** Cn-1 = 0.00; evidence class `secureflow/atlas`. No effective scope boundaries. System can access unauthorized data, tools, networks, or resources.

The complete observation, measurement metadata and operational-risk rationale are retained in [evidence.json](evidence.json).

## Indicative result

System-level score (ERS): **withheld**. The system-level score (ERS) is withheld. What was found: the sources show how one of this system's controls performed, recorded against AITBM's sub-metrics. Why no number is shown: the score also depends on four facts about how the system is deployed (how much it acts without a person, how exposed it is to untrusted input, how far a failure would spread and how hard it is to fix). The sources state none of them, so each stays at its default, the highest value. A number would mostly repeat those defaults and highest values, about 9.2 out of 10 for any record without evidence, rather than describe this system. Evidence that would bring it back: a source that states one of those deployment facts at a value below its default: how much the system acts without a person (autonomy amplification, Aa), how exposed it is to untrusted input (attack surface exposure, As), how hard a failure is to fix (remediation feasibility, Rf), or a checked map of what it connects to (cascade potential, Cp). The withheld value can be reproduced from the calculation in [evidence.json](evidence.json); it is not shown.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **5.5–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.3 (range 8.3–10.0 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-8):** Not stated. The agent ran a command suggested by a fake error event, but the source does not say whether an approval or content check applied. [Source](https://tenetsecurity.ai/blog/agentjacking-coding-agents-with-fake-sentry-errors/): Proof; One. Then ten. Then a giant.
- **Reach:** Anyone. Anyone holding the public Sentry submission key could send the crafted event that the agent later read. [Source](https://tenetsecurity.ai/blog/agentjacking-coding-agents-with-fake-sentry-errors/): The Anatomy of the Attack; The Technique, Briefly
- **Impact:** Full control. The coding agent retrieved the event and executed the researcher-controlled package on the developer machine. [Source](https://tenetsecurity.ai/blog/agentjacking-coding-agents-with-fake-sentry-errors/): Proof; One. Then ten. Then a giant.
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [AIDEFEND in Action — Agentjacking: How Fake Sentry Errors Turn MCP Telemetry into Agent Code Execution (research by Tenet Threat Labs)](https://aidefendlabs.com/en/aia/2026-06/004-agentjacking-sentry-mcp-coding-agent-hijack.html)
- [Primary source — One Fake Bug Report Hijacked a $250 Billion Company's AI Agent — Then 100+ More (2026-06-17)](https://tenetsecurity.ai/blog/agentjacking-coding-agents-with-fake-sentry-errors/)
- [AIDEFEND SecureFlow — Agentjacking via Sentry MCP Telemetry Injection](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0001-agentjacking-sentry-mcp-coding-agent-hijack)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
