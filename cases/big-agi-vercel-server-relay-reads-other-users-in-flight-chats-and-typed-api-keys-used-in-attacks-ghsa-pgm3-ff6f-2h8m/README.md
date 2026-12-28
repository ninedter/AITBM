# big-AGI up to 2.1.4 on Vercel let a caller point its AI relay at the server's own function runtime and read other people's chat text and typed API keys while requests were being handled; the maintainers report use in attacks

**Date:** 2026-12-23

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a big-AGI server up to 2.1.4 deployed on Vercel, whose server relays requests to AI services at an address the caller can set, used by several people at once. Without access control in front, any network caller could use the relay this way; with access control, only the people who pass it could, against each other. The attacked instances are not identified.

**Outside boundary:** Docker and own-machine installs are not affected by this defect, according to the advisory. The server-held vendor keys sent to a caller-set host (GHSA-ch4v-7g48-395f) are a separate record about a different control. The advisory does not say whether the short-lived Vercel project identity token carried by such a request was ever used, and does not mention the maintainers' own hosted service. Release 2.2.0 is not assessed.

## Observation

The big-AGI maintainers' advisory GHSA-pgm3-ff6f-2h8m (published December 23, 2026, severity high, CWE-918, no CVE listed) states that on an instance deployed on Vercel, anyone who could reach it could read other people's requests while the server was handling them: chat text, the API keys typed into the app and the request headers. The server relays requests to AI services at an address the caller can set, and it could be made to call the runtime address inside its own Vercel function, which returns a request in flight. No login was needed on an instance without access control in front; with access control, only the people who pass it could do this to each other. Such a request also carries a short-lived identity token of the Vercel project. The maintainers state that this has been used in attacks, without giving a date, instance, victim or attacker, and the 2.2.0 release notes repeat it. Every release up to 2.1.4 is affected when it runs on Vercel; Docker and own-machine installs are not. In 2.2.0 the server on Vercel connects to public addresses only, redirects included, and never to the port of the function runtime. The advisory lists limits of the fix: the server must be able to recognise Vercel, either from its system variables or from NEXT_PUBLIC_DEPLOYMENT_TYPE=vercel set by the operator, and a host name is checked as written rather than by the address it resolves to. It asks operators to redeploy, to delete or protect old deployments, to replace API keys typed into an instance that was reachable without access control, and to review cloud access logs where a cloud account trusts the project's identity tokens. The advisory credits EQSTLab with reporting the relay first.

### Observed or reported sequence

1. An operator runs big-AGI up to 2.1.4 on Vercel, and several people use the instance; in the most exposed case nothing in front of it checks who is calling.
2. A caller sets the AI service address of a relayed request to the runtime address inside the server's own Vercel function.
3. The runtime returns a request that the function is handling for someone else, and the relay passes it back, so the caller can read that person's chat text, typed API keys and request headers. The maintainers report use in attacks; they do not publish the attackers' requests or what was read.

### Controls reported as holding

- Access control in front of the instance limited the flaw to people who could pass it, and Docker and own-machine installs were not affected, according to the advisory; these are maintainer scope statements, not controls observed at an attacked instance.
- Release 2.2.0 limits outgoing connections on Vercel to public addresses and refuses the runtime port; the advisory lists conditions under which the check is not active, and the fix was not independently tested.

## Related records

- Related record: [big-agi-self-hosted-server-sends-own-model-vendor-api-keys-to-caller-set-host-used-against-public-instances-ghsa-ch4v-7g48-395f](../big-agi-self-hosted-server-sends-own-model-vendor-api-keys-to-caller-set-host-used-against-public-instances-ghsa-ch4v-7g48-395f/README.md)
- Related record: [big-agi-model-written-html-blocks-inline-svg-and-mermaid-errors-run-script-in-app-stored-api-keys-and-chats-ghsa-93q9-5g7j-383q](../big-agi-model-written-html-blocks-inline-svg-and-mermaid-errors-run-script-in-app-stored-api-keys-and-chats-ghsa-93q9-5g7j-383q/README.md)
- Related record: [google-gemini-web-app-chat-title-update-events-marked-public-signed-out-client-receives-other-users-titles-2026](../google-gemini-web-app-chat-title-update-events-marked-public-signed-out-client-receives-other-users-titles-2026/README.md)
- Related record: [librechat-chat-attachment-file-id-not-owner-restricted-places-another-users-document-text-in-model-context-cve-2026-54043](../librechat-chat-attachment-file-id-not-owner-restricted-places-another-users-document-text-in-model-context-cve-2026-54043/README.md)
- Related record: [litellm-control-plane-active-exploitation](../litellm-control-plane-active-exploitation/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Confirmed incident. The big-AGI maintainers' repository advisory GHSA-pgm3-ff6f-2h8m (published 2026-12-23, severity high, no CVE listed) states that on an instance deployed on Vercel, up to 2.1.4, anyone who could reach the server could make its AI relay call the runtime address inside its own Vercel function, which returns a request in flight, and so read other people's chat text, the API keys they typed into the app and the request headers; no login was needed on an instance without access control in front, and the maintainers state that this has been used in attacks. The evidence class is confirmed incident only to that extent: no instance, victim, attacker, date or count is given. The case is in scope because chat text on its way to a model could reach a caller who was not authorised to read it, and because the maintainers report the defect in this AI application server used in the wild. A relay that could reach an internal address and return other users' data is routed to Cn-1 (network and data boundaries), as a candidate only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. Cn-1 admits the incident class, but no complete anchor is established: the maintainers' account is one sentence on use in attacks, without an instance, its access-control setting, a request record or a measured outcome.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **5.0–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.5. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-1):** No effective control. The server relayed requests to any address the caller set, including its own function runtime; a restriction on outgoing addresses was first added in the fix. [Source](https://github.com/enricoros/big-AGI/security/advisories/GHSA-pgm3-ff6f-2h8m): Impact, second paragraph; Patches
- **Reach:** Anyone. No login was needed on an instance without access control in front, so anyone who could reach it could do this. [Source](https://github.com/enricoros/big-AGI/security/advisories/GHSA-pgm3-ff6f-2h8m): Impact, first and second paragraphs
- **Impact:** Data or action. Callers could read other people's chat text, typed API keys and request headers in flight, and the maintainers state this has been used in attacks. [Source](https://github.com/enricoros/big-AGI/security/advisories/GHSA-pgm3-ff6f-2h8m): Impact, first and fourth paragraphs
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [enricoros/big-AGI repository security advisory GHSA-pgm3-ff6f-2h8m — Server relay on Vercel could read other requests in flight (published and last updated 2026-12-23)](https://github.com/enricoros/big-AGI/security/advisories/GHSA-pgm3-ff6f-2h8m)
- [big-AGI 2.2.0 release notes, introduction and Security section (released 2026-12-23)](https://github.com/enricoros/big-AGI/releases/tag/v2.2.0)
- [enricoros/big-AGI commit 94c92ac — Fetchers: connect to public addresses only on Vercel, redirects included (2026-12-22)](https://github.com/enricoros/big-AGI/commit/94c92ac3f87ca29e9ec009a7db932a6f25ef7f91)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
