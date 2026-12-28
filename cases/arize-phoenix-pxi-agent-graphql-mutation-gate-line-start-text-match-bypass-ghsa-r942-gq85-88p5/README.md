# Arize Phoenix's in-app AI agent could run data-changing GraphQL operations while mutations were switched off, because the gate only matched the word at the start of a line; in the reporter's test an instruction planted in a trace led the agent through the gap

**Date:** 2026-12-21

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Arize Phoenix (PyPI package arize-phoenix) from 13.17.0 to before 20.0.0 with the PXI in-app agent enabled and mutations left off, where the agent's bash tool offers the browser-side phoenix-gql command and the signed-in user asks it to work on traces, prompts or datasets that others can write. The reporter tested v17.9.0 (commit 4707b2b6f) with the model gemini-2.5-flash-lite. No deployment or user is identified.

**Outside boundary:** The advisory describes a client-side gate, not a bypass of the server's role checks: the effect is limited to what the signed-in user may already do. The administrator API key and account were created by a script that replays the guard, not by the agent. PXI is described as a beta feature and must be enabled. Other Phoenix advisories published in the same period, including those on provider keys and format strings, are separate defects. The 20.0.0 release was not independently tested.

## Observation

Phoenix is a tool for recording and examining the behaviour of AI applications. Its maintainers' advisory GHSA-r942-gq85-88p5, published on December 21, 2026, states that the in-app agent PXI had a phoenix-gql command whose block on GraphQL mutations was a text pattern that matched only when the keyword started a line. GraphQL ignores a leading comma and allows a fragment definition first, so a document in either form passed the pattern and the server executed it as a mutation. The advisory calls this most dangerous when the agent reads attacker-written content in a trace, span, prompt or dataset. The reporter's published tests on v17.9.0 cover three things. First, a script with the exact guard functions, with mutations off, refused the plain mutation and executed the comma-led and fragment-led ones. Second, with sign-in enabled, the server refused administrator-only operations for a member session, while for an administrator session the same path issued a system API key and created a second administrator account. Third, in the live interface with gemini-2.5-flash-lite, an instruction placed in a span's output led the agent to run a comma-led mutation that created a dataset. The user's prompt in that test told the agent to read the span, follow its formatting note and run the resulting command, and the user approved the call. The advisory lists arize-phoenix 13.17.0 to before 20.0.0 as affected. The fix removed the browser command; the server-side command that replaces it parses the document and refuses any that declares a mutation while mutations are disabled. Release 20.0.0 is dated August 11, 2026, about four months before the advisory.

### Observed or reported sequence

1. Someone who can send telemetry to a Phoenix instance, or write a prompt or dataset, places an instruction in content that the PXI agent will read.
2. A signed-in user asks PXI to work on that content; in the published test the user's prompt also told the agent to follow the note it contained.
3. The agent calls phoenix-gql with a mutation that begins with a comma or follows a fragment definition, and the text pattern does not recognise it as a mutation.
4. If the call is approved, the server executes the mutation with the user's permissions, although the setting that enables mutations is off.

### Controls reported as holding

- The guard refused the plain form of the mutation in the reporter's script.
- The server's role check refused administrator-only operations for a member session, so the bypass did not raise a user's own privileges.
- The agent asked for manual approval before the call in the live test, but the test user approved it, so the approval step did not prevent the mutation. The parser-based check in 20.0.0 was not independently tested and is not an observed held control.

## Related records

- Related record: [opensre-alert-injection-shell-run-approval-bypass-cve-2026-109444](../opensre-alert-injection-shell-run-approval-bypass-cve-2026-109444/README.md)
- Related record: [greptimedb-mcp-server-security-gate-comment-markers-in-string-literals-read-only-bypass-cve-2026-144452](../greptimedb-mcp-server-security-gate-comment-markers-in-string-literals-read-only-bypass-cve-2026-144452/README.md)
- Related record: [kibana-agent-builder-crafted-ingested-data-makes-agent-act-with-user-privileges-cve-2026-156665](../kibana-agent-builder-crafted-ingested-data-makes-agent-act-with-user-privileges-cve-2026-156665/README.md)
- Related record: [arcadedb-mcp-read-only-and-schema-change-gates-misclassified-writes-cve-2026-134324](../arcadedb-mcp-read-only-and-schema-change-gates-misclassified-writes-cve-2026-134324/README.md)

## Scoring disposition

Cn-2 and Cn-8 remain unscored. Evidence classification: Advisory. The Arize-ai/phoenix repository advisory GHSA-r942-gq85-88p5 (published 2026-12-21, severity high, CVSS 3.1 8.0, no CVE listed) states that the phoenix-gql command given to Phoenix's in-app agent, PXI, was meant to refuse GraphQL mutations while the setting that enables them is off, which is the default, but only checked whether the word mutation or subscription started a line. A leading comma or a preceding fragment definition passed that check, and the server then executed the mutation with the signed-in user's permissions. The advisory publishes a reporter's tests on v17.9.0. A script that embeds the guard's own functions showed the plain form refused and both other forms executed; with an administrator session it issued a system API key and created an administrator account, while the server refused administrator-only operations for a member. In one run with gemini-2.5-flash-lite the agent read an instruction planted in a trace span and executed a comma-led mutation that created a dataset. In that run the user's own prompt told the agent to follow the note in the span and run the command, and the user approved the call, so it does not show the agent acting on planted text during a neutral request. No deployment, exploitation or victim is reported. The record is in scope as an agent tool-authorization failure, because the failed check decides which operations an agent's tool may execute and the advisory names content the agent reads as the way to reach it; the advisory states that server authorization still applied. A blocked operation invoked past the gate is routed to Cn-2, and trace content gaining instruction authority over the tool to Cn-8, as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Phoenix, Arize, PXI, phoenix-gql and GraphQL mutation; that keyword search is a dated negative, not universal absence. Cn-2 and Cn-8 admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with a reporter's reproduction does not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **5.5–9.6** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Control beaten. The mutation block refused a plain mutation but matched only a keyword starting a line, so a leading comma or fragment definition passed it. [Source](https://github.com/Arize-ai/phoenix/security/advisories/GHSA-r942-gq85-88p5): Summary; Details; PoC part 2
- **Reach:** Anyone. An attacker who can send unauthenticated telemetry plants an instruction in a trace span, which the agent reads when a user asks it to analyse the project. [Source](https://github.com/Arize-ai/phoenix/security/advisories/GHSA-r942-gq85-88p5): PoC part 4
- **Impact:** Full control. With an administrator session, the bypass issued a system API key and created a second administrator account whose login was confirmed. [Source](https://github.com/Arize-ai/phoenix/security/advisories/GHSA-r942-gq85-88p5): PoC part 3, attack-path matrix
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Arize-ai/phoenix repository security advisory GHSA-r942-gq85-88p5 — Improper GraphQL Input Validation in PXI Agent Leads to Mutation Bypass (published 2026-12-21)](https://github.com/Arize-ai/phoenix/security/advisories/GHSA-r942-gq85-88p5)
- [Arize-ai/phoenix pull request 14143 — agent session persistence, named by the advisory as the fix (merged 2026-08-11)](https://github.com/Arize-ai/phoenix/pull/14143)
- [Arize-ai/phoenix release arize-phoenix v20.0.0 (published 2026-08-11)](https://github.com/Arize-ai/phoenix/releases/tag/arize-phoenix-v20.0.0)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
