# Instatic's MCP endpoint kept accepting access tokens after the owning user's account was suspended, because the token lookup never checked the account's status

**Date:** 2026-12-18

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Instatic 0.0.7 to before 0.0.22 (container image ghcr.io/corebunch/instatic) with the MCP endpoint /_instatic/mcp reachable, and a user who created an MCP access token before the account was suspended. The published run used source commit 2e6b4263 on a local host. No deployment, organisation, model or MCP client is identified.

**Outside boundary:** This is a maintainer repository advisory; no CVE, exploitation or victim is stated. The reproduction used throwaway accounts on a local instance and a token limited to the site.read and ai.chat capabilities. The report says that OAuth-issued MCP tokens should be checked for the same gap and shows no run for them; the maintainers state that the affected range covers both credential types. Instatic's other advisories published the same day, including GHSA-3w5h-rwwx-mjf8 about collaboration WebSockets that keep access after revocation, are separate defects. The fixed release was not independently tested.

## Observation

The Instatic maintainers published GHSA-95mq-c75h-ffm9 on 2026-12-18 (severity high, CVSS 3.1 7.5, CWE-287 and CWE-613, no CVE listed). It states that an MCP personal access token kept working after its owner's account was suspended, because the lookup in the connector table checked only the token hash, revocation and expiry. The report adds that a role downgrade did not revoke tokens either. In the published run an owner created a temporary admin user, that user created a token with the site.read and ai.chat capabilities, and the owner then suspended the user. A tools/list request with the token still returned HTTP 200 and the tool list, while a password login by the same user returned 401. The advisory describes the effect as defeating suspension as an incident response control, with reach limited to the token's capabilities and its own expiry. The maintainers list 0.0.7 to 0.0.21 as affected and 0.0.22 as patched, and state that the fix checks the owner's current status and role on every MCP request and blocks OAuth code exchange and refresh for suspended or deleted owners. The code at tag v0.0.22 contains that check. The advisory text still says 0.0.22 is not released, although the project's release page dates it 2026-11-16.

### Observed or reported sequence

1. A user creates an MCP access token for the user's own account (advisory, Proof of concept, step 2).
2. An owner suspends that user's account, for example after offboarding or a suspected compromise (step 4).
3. The holder of the token sends a request to /_instatic/mcp; the lookup finds a valid, unexpired, unrevoked token and does not look at the account's status (Details).
4. The endpoint answers as before. In the published run it returned the MCP tool list to the suspended user, while a password login was refused (step 5 and the control).

### Controls reported as holding

- In the reporter's control, a normal password login by the suspended user was refused with HTTP 401, and the advisory states that the cookie session path rechecks the account's status on every request. Neither check applied to the MCP token path.
- The token's own expiry and explicit revocation were still enforced by the lookup. The maintainers list 0.0.22 as patched; it was not independently tested for this record.

## Related records

- Related record: [instatic-mcp-content-read-tools-object-authorization-bypass-cve-2026-121458](../instatic-mcp-content-read-tools-object-authorization-bypass-cve-2026-121458/README.md)
- Related record: [opena2a-aim-sdk-verifydelegation-chain-ignores-signed-expiry-expired-agent-delegations-valid-cve-2026-82400](../opena2a-aim-sdk-verifydelegation-chain-ignores-signed-expiry-expired-agent-delegations-valid-cve-2026-82400/README.md)
- Related record: [mcp-python-sdk-bearer-token-audience-not-validated-cve-2026-116684](../mcp-python-sdk-bearer-token-audience-not-validated-cve-2026-116684/README.md)

## Scoring disposition

Cn-5 and Cn-2 remain unscored. Evidence classification: Advisory. The CoreBunch/Instatic repository advisory GHSA-95mq-c75h-ffm9 (published 2026-12-18, severity high, no CVE listed) states that an access token for the content management system's MCP endpoint kept working after the owning user's account was suspended: the token lookup checked the hash, revocation and expiry in the connector table but never joined to the user's status, while the cookie session path rechecks that the account is active on every request. The report publishes a run at one source commit in which a suspended test account's token still received the MCP tool list, while the same account's password login was refused. The run shows the tool list only, not a tool call. No deployment, exploitation or victim is reported. The case is in scope because the missing check is the authentication of the endpoint through which MCP clients list and call the system's tools. The boundary is routed to Cn-5 (revocation of the identity behind an MCP connection) and Cn-2 (access kept after the authority for it was withdrawn), as candidates only. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24); that product, identifier and keyword search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with a reporter's reproduction does not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.3–6.9** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-5):** Skipped or mostly failed. Cookie sessions recheck that the account is active on every request, but the MCP token lookup checked only the token's hash, revocation and expiry. [Source](https://github.com/CoreBunch/Instatic/security/advisories/GHSA-95mq-c75h-ffm9): Summary; Details, first two paragraphs.
- **Reach:** Account or added item. The attacker must hold an MCP access token that a signed-in user created before that user's account was suspended. [Source](https://github.com/CoreBunch/Instatic/security/advisories/GHSA-95mq-c75h-ffm9): Proof of concept, steps 2 and 4.
- **Impact:** Data or action. A suspended user's token still received the MCP tool list, and the advisory says such a user keeps read access to the content system through MCP. [Source](https://github.com/CoreBunch/Instatic/security/advisories/GHSA-95mq-c75h-ffm9): Proof of concept, step 5; Details, 'Practical effect' paragraph.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [CoreBunch/Instatic repository security advisory GHSA-95mq-c75h-ffm9 — MCP bearer tokens survive user suspension (published 2026-12-18)](https://github.com/CoreBunch/Instatic/security/advisories/GHSA-95mq-c75h-ffm9)
- [CoreBunch/Instatic source at tag v0.0.21 — MCP connector store, token lookup](https://github.com/CoreBunch/Instatic/blob/v0.0.21/server/ai/mcp/connectors/store.ts)
- [CoreBunch/Instatic source at tag v0.0.22 — MCP request authentication](https://github.com/CoreBunch/Instatic/blob/v0.0.22/server/ai/mcp/auth.ts)
- [CoreBunch/Instatic release v0.0.22 (published 2026-11-16)](https://github.com/CoreBunch/Instatic/releases/tag/v0.0.22)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
