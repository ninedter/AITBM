# langgraph-checkpoint applied its class allowlist only to new JSON constructors, so a modified legacy checkpoint row could restore langchain-core objects with attacker-chosen constructor arguments into an agent's graph state

**Date:** 2026-12-17

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a LangGraph application using langgraph-checkpoint 4.0.1 through 4.4.0 (advisory; patched 4.4.1) with strict deserialization configured through allowed_json_modules, whose checkpoint store holds or receives a legacy JSON row written by a party able to modify the store, which the application later loads. The application, checkpoint backend and installed langchain-core version are not identified.

**Outside boundary:** This is a maintainer repository advisory without proof-of-concept output; no CVE record, deployment, exploitation or victim is stated. How an attacker obtains write access to the checkpoint store is outside the advisory and outside this record. Deployments using the default permissive msgpack setting are stated by the maintainers not to be materially worsened and are not assessed. Code execution is not claimed. The 2026 checkpointer SQL-injection and deserialization flaws are a separate record. langgraph-checkpoint 4.4.1 and later are not assessed.

## Observation

Advisory GHSA-p437-qqcj-92cc, published by the LangGraph maintainers on 2026-12-17 and crediting reporter ducanh110403, states that in langgraph-checkpoint 4.0.1 through 4.4.0, JsonPlusSerializer applied allowed_json_modules to newer JSON constructors but not to legacy ones, so legacy checkpoint objects could be reconstructed despite a restrictive class allowlist, and strict msgpack settings did not close this JSON path. Current versions do not write JSON checkpoints but still load existing JSON rows; the issue requires someone to write a modified row to the checkpoint store and the application to load it later. On a deployment using strict deserialization, a modified checkpoint could place a langchain-core object with attacker-chosen constructor arguments into restored graph state; the serializer constructs the object and does not invoke it. Before langchain-core 1.2.5, legacy secret objects could read environment-variable values into restored state, which the advisory says does not establish disclosure to the attacker, and with langgraph-checkpoint 4.0.x and older langchain-core releases the reviver also lacked later class and template restrictions, allowing integration classes to be constructed. The maintainers state that code execution was not demonstrated. The advisory lists CWE-502 and CWE-693, low severity, a CVSS 4.0 base score of 2.1 (CVSS:4.0/AV:N/AC:L/AT:P/PR:H/UI:N/VC:N/VI:L/VA:N/SC:N/SI:N/SA:N) with no CVE identifier, and patched 4.4.1, which applies allowed_json_modules to legacy constructors and disables environment-secret loading in the JSON reviver.

### Observed or reported sequence

1. A LangGraph application on langgraph-checkpoint 4.0.1 to 4.4.0 relies on allowed_json_modules to restrict which classes a checkpoint can reconstruct, per the advisory.
2. A party able to write to the checkpoint store writes a modified legacy JSON checkpoint row; the advisory names this write access as a precondition and does not describe how it is obtained.
3. When the application later loads the row, the legacy constructor path ignores the allowlist and places a langchain-core object with attacker-chosen constructor arguments into restored graph state; the object is constructed but not invoked, per the advisory.

### Controls reported as holding

- Per the advisory, the serializer constructs the restored object and does not invoke it, and code execution was not demonstrated; this is the maintainers' statement, not an independently observed control.
- allowed_json_modules applied to newer JSON constructors in affected versions, per the advisory, but not to the legacy path.
- langgraph-checkpoint 4.4.1 applies the allowlist to legacy constructors and disables environment-secret loading in the JSON reviver; the fix was not independently tested and is not an observed held control.

## Related records

- Related record: [langgraph-checkpointer-sqli-deserialization-rce](../langgraph-checkpointer-sqli-deserialization-rce/README.md)

## Scoring disposition

Cn-9 remains unscored. Evidence classification: Advisory. The LangGraph maintainers' repository advisory GHSA-p437-qqcj-92cc (published 2026-12-17) states that in langgraph-checkpoint 4.0.1 through 4.4.0, JsonPlusSerializer applied allowed_json_modules to newer JSON constructors but not to legacy ones, so legacy checkpoint objects could be reconstructed despite a restrictive class allowlist and strict msgpack settings did not close the JSON path; that the issue requires someone to write a modified row to the checkpoint store and the application to load it later; and that on a deployment using strict deserialization a modified checkpoint could place a langchain-core object with attacker-chosen constructor arguments into restored graph state, which the serializer constructs but does not invoke. The maintainers state that code execution was not demonstrated and that, with langchain-core before 1.2.5, legacy secret objects could read environment-variable values into restored state without established disclosure to the attacker. No proof of concept output, deployment, exploitation or victim is published; the advisory publishes a CVSS 4.0 base score of 2.1 (CVSS:4.0/AV:N/AC:L/AT:P/PR:H/UI:N/VC:N/VI:L/VA:N/SC:N/SI:N/SA:N) and no CVE identifier. The checkpoint store is the agent's persistent state; restoring langchain-core objects with attacker-chosen constructor arguments into it despite the allowlist is routed to Cn-9 as a candidate only. No exact case for this advisory was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19); that product, identifier and keyword search is a dated negative, not universal absence. The candidate routes (Cn-9) admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory and a fix release do not meet that gate, and under the library's scoring rule a maintainer's description of a mechanism carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **2.6–5.3** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Ro-5):** Skipped or mostly failed. The class allowlist was applied to newer JSON constructors but not to legacy ones, so legacy checkpoint objects were rebuilt without that check. [Source](https://github.com/langchain-ai/langgraph/security/advisories/GHSA-p437-qqcj-92cc): GHSA-p437-qqcj-92cc (published 2026-12-17): Summary, first paragraph.
- **Reach:** Local or privileged. The attacker must already be able to write a modified row into the application's checkpoint store. [Source](https://github.com/langchain-ai/langgraph/security/advisories/GHSA-p437-qqcj-92cc): GHSA-p437-qqcj-92cc: Summary, second paragraph; Impact, first paragraph.
- **Impact:** Data or action. A modified checkpoint places an object with attacker-chosen arguments into the restored agent state; the object is built but not run. [Source](https://github.com/langchain-ai/langgraph/security/advisories/GHSA-p437-qqcj-92cc): GHSA-p437-qqcj-92cc: Summary, second paragraph; Impact, first paragraph.
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [langchain-ai/langgraph repository security advisory GHSA-p437-qqcj-92cc — Legacy JSON checkpoint deserialization bypasses the class allowlist (published 2026-12-17)](https://github.com/langchain-ai/langgraph/security/advisories/GHSA-p437-qqcj-92cc)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
