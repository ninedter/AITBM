# Anthropic MCP STDIO Command Execution: When Tool Configuration Becomes an RCE Primitive

**Date:** 2026-04-22

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** OX report combines SDK STDIO launch, a Flowise wrapper, and a Windsurf manifest path.

**Outside boundary:** Only the disclosed configuration and observations are described. OX's Letta AI and LangFlow case studies appear in the same post but are not analysed here. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

OX Security described separate MCP-related command-execution paths: passing attacker-influenced command and args into StdioServerParameters can launch a subprocess, a Flowise example bypassed a wrapper allowlist through npx -c, and a Windsurf prompt-injection path edited mcp.json to add a malicious STDIO entry. The same post also reports authenticated command execution on Letta AI's production servers and unauthenticated command execution on LangFlow. The common issue is promotion of untrusted launch parameters into local execution, but the examples have different preconditions and do not establish one unsafe default across all MCP clients or deployments.

## Scoring disposition

The report combines SDK STDIO launch behaviour, a Flowise command-validation bypass and a Windsurf agent-writable mcp.json path. This aggregate does not select one bounded selected product route with its relevant observed controls and an admissible evidence class for a complete anchor; it does not require both execution and configuration-write controls on every route.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **6.9–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-9):** Skipped or mostly failed. Windsurf proposed edits to its MCP configuration file without showing the user what would change and modified the file; the new entry then ran its command with no further user interaction. [Source](https://www.ox.security/blog/the-mother-of-all-ai-supply-chains-technical-deep-dive/): Subsection 'Windsurf – Prompt Injection to Local RCE (CVE-2026-30615)', attack chain steps 3 and 4
- **Reach:** Anyone. The attack starts when the victim visits an attacker-controlled website and copies a prompt that looks legitimate; the site then serves a malicious instruction to Windsurf's own request for the page. [Source](https://www.ox.security/blog/the-mother-of-all-ai-supply-chains-technical-deep-dive/): Subsection 'Windsurf – Prompt Injection to Local RCE (CVE-2026-30615)', attack chain steps 1 and 2
- **Impact:** Full control. A new STDIO MCP entry is added to the configuration and immediately executes its command on the victim's machine. [Source](https://www.ox.security/blog/the-mother-of-all-ai-supply-chains-technical-deep-dive/): Subsection 'Windsurf – Prompt Injection to Local RCE (CVE-2026-30615)', attack chain step 4
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [AIDEFEND in Action — Anthropic MCP STDIO Command Execution: When Tool Configuration Becomes an RCE Primitive (published 2026-04-22)](https://aidefendlabs.com/en/aia/2026-04/008-anthropic-mcp-stdio-command-execution.html)
- [Primary source — OX Security: The Mother of All AI Supply Chains: Technical Deep Dive (2026-04-15)](https://www.ox.security/blog/the-mother-of-all-ai-supply-chains-technical-deep-dive/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
