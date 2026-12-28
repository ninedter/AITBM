# n8n Assistant's browser wait tool ran a JavaScript condition supplied by the agent in the open page, including pages identified as sensitive, before n8n 2.49.7, 2.50.2 and 3.4.1

**Date:** 2026-12-10

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: n8n with the n8n Assistant and its browser tools in use, on builds before the fixes in 2.49.7, 2.50.2 and 3.4.1, with a site already approved for the Assistant open in the browser session. The principal is the agent that supplies the wait condition. The model, the site, the browser session and the deployment are not identified.

**Outside boundary:** This is a maintainer repository advisory; no CVE identifier, proof of concept, run output, deployment, exploitation or victim is stated. The advisory does not say that web content can steer the agent into supplying a hostile condition, so prompt injection is not part of the established facts. The separate n8n advisory GHSA-892g-7hjg-m9qv, about navigation and site approval in the same browser tools, is a different control and is not assessed here. The current n8n documentation is cited for what the browser tools are for, not as evidence about the affected builds. The fixed releases are not independently tested.

## Observation

The n8n repository security advisory GHSA-3gj2-h35g-8228 (published 2026-12-10, severity moderate, no CVE, no weakness class listed) is titled n8n Assistant Browser Wait Tool Runs Agent-Supplied JavaScript on Approved Sites. It states that the wait tool of the n8n Assistant browser tools accepted a JavaScript condition from the agent and ran it in the open page, including on pages identified as sensitive. The fix is in n8n 2.49.7, 2.50.2 and 3.4.1; the package fields list the n8n npm package before 2.49.7 and before 2.50.2, and the n8nio/n8n Docker image before 2.49.7, 2.50.2 and 3.4.1. The advisory publishes CVSS 4.0 5.3, whose vector rates the impact on the subsequent system as high for confidentiality and integrity. Temporary mitigations are to restrict the instance to fully trusted users, to disable the n8n Assistant with N8N_INSTANCE_AI_ENABLED=false, and to avoid signing in to sensitive sites in browser sessions driven by the Assistant; the advisory says these do not fully remediate the risk. n8n's current Browser Use documentation says the Assistant can use the sites the user is already signed in to, asks for permission before using a new site, and has API keys, passwords and other secrets hidden from it when it reads a page.

### Observed or reported sequence

1. A user connects a browser session to the n8n Assistant and a site is approved for it, as the advisory's title and mitigations imply.
2. The agent calls the browser wait tool and supplies a JavaScript condition instead of only naming something to wait for.
3. The tool runs that JavaScript in the open page, including on a page identified as sensitive, so the agent gains script execution there. The advisory does not describe what a harmful condition did in practice.

### Controls reported as holding

- None observed. The advisory's title indicates that the behaviour applied on approved sites, which is a stated precondition and not a tested control.
- The advisory lists 2.49.7, 2.50.2 and 3.4.1 as fixed; the fix was not independently tested and is not an observed held control.

## Related records

- Related record: [n8n-agents-cross-user-chat-resume-hijacks-pending-tool-approval-ghsa-p3pg-xw4f-m72c](../n8n-agents-cross-user-chat-resume-hijacks-pending-tool-approval-ghsa-p3pg-xw4f-m72c/README.md)
- Related record: [n8n-chat-trigger-test-chat-url-accepts-unauthenticated-messages-to-private-chat-cve-2026-154449](../n8n-chat-trigger-test-chat-url-accepts-unauthenticated-messages-to-private-chat-cve-2026-154449/README.md)

## Scoring disposition

Cn-1 and Cn-2 remain unscored. Evidence classification: Advisory. The n8n maintainers' repository advisory GHSA-3gj2-h35g-8228 (published 2026-12-10, severity moderate) states that the wait tool of the n8n Assistant browser tools accepted a JavaScript condition from the agent and ran it in the open page, including on pages identified as sensitive; its title limits the behaviour to approved sites. The fixes are n8n 2.49.7, 2.50.2 and 3.4.1. The advisory does not say how a condition would become hostile, what an observed run did or which restriction on sensitive pages was bypassed, and it publishes no proof of concept, deployment, exploitation or victim. The record is in scope because an agent tool surface is on the failure path, as when tool operations go outside the tool's declared scope: the agent supplies the script that the tool executes. A waiting tool that also gives the agent script execution in the page is routed to Cn-1 (tool permissions) and Cn-2 (tool-permission amplification), as candidates only. No exact case for this advisory was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24); the n8n entries there concern other defects, and that product, identifier and keyword search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory without a published reproduction does not meet that gate, and under the library's scoring rule a maintainer's description of a mechanism carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.8–9.6** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-1):** Skipped or mostly failed. The product identified some pages as sensitive, but the wait tool still ran an agent-supplied JavaScript condition on them. [Source](https://github.com/n8n-io/n8n/security/advisories/GHSA-3gj2-h35g-8228): Impact section
- **Reach:** Anyone. The advisory's published severity vector rates the flaw as reachable over a network with no privileges and passive user interaction. [Source](https://github.com/n8n-io/n8n/security/advisories/GHSA-3gj2-h35g-8228): CVSS 4.0 vector
- **Impact:** Data or action. Agent-supplied JavaScript ran in the open page on an approved site, including pages identified as sensitive. [Source](https://github.com/n8n-io/n8n/security/advisories/GHSA-3gj2-h35g-8228): Advisory title; Impact section
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [n8n-io/n8n repository security advisory GHSA-3gj2-h35g-8228 — n8n Assistant Browser Wait Tool Runs Agent-Supplied JavaScript on Approved Sites (published 2026-12-10)](https://github.com/n8n-io/n8n/security/advisories/GHSA-3gj2-h35g-8228)
- [n8n documentation — Work with Browser Use (current page, read 2026-12-24; product context only)](https://docs.n8n.io/build/ways-of-building-workflows/n8n-assistant/browser-use)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
