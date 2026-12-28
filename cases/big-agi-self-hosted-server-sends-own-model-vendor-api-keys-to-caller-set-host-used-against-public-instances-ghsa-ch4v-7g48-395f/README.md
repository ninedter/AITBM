# Self-hosted big-AGI servers before 2.1.2 sent their own model-vendor API keys to any host a caller named, without a login, and the maintainers report this was used against public instances in December 2026

**Date:** 2026-12-23

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a self-hosted big-AGI server before 2.1.2 with one or more model-vendor API keys set on the server and no access control in front of it, reachable by a network caller with no account. The affected vendors depend on the version: up to 2.0.3 they include OpenAI, Anthropic, Azure OpenAI and the OpenAI-compatible vendors with a configurable host, and Gemini from 2.0.0; from 2.0.4 the OpenAI key is no longer affected. The attacked instances, their versions and their operators are not identified.

**Outside boundary:** Keys that users type into the app were not exposed by this defect, according to the advisory. The relay defect on Vercel (GHSA-pgm3-ff6f-2h8m) and the use of server-held keys on other vendor endpoints (GHSA-c2pp-358g-m9pc) involve different controls and are not assessed here. The advisory does not say who used the flaw, how many instances were affected or what was done with any key, and does not mention the maintainers' own hosted service. Release 2.1.2 and later are not assessed.

## Observation

The big-AGI maintainers' advisory GHSA-ch4v-7g48-395f (published December 23, 2026, severity high, CWE-522 and CWE-918, no CVE listed) states that on a self-hosted instance with model-vendor keys set on the server and no access control in front, anyone who could reach it could obtain those keys. A request that left the key blank and named a host made the server send its own key to that host; one request was enough and no login was needed. The maintainers state that this has been used against public instances in December 2026 and tell operators of reachable instances to treat their keys as taken. Every tagged release from 1.5.0 was checked. Up to 2.0.3 the affected keys include OpenAI, Anthropic, Azure OpenAI and OpenAI-compatible vendors with a configurable host, and Gemini from 2.0.0; the OpenAI key was fixed first, in 2.0.4; and 2.1.2, released October 25, 2026, sends a server key only to the vendor's own host or to the host set on the server. Keys that users typed into the app were not exposed by this. The advisory asks operators to replace every vendor key at the vendor, to delete or protect old deployments on Vercel and Cloudflare Pages that stay online with old code and old keys, and to put access control in front of the instance. The 2.2.0 release notes of the same day repeat that the flaw has been used in attacks. No victim, attacker, count or date within December is given.

### Observed or reported sequence

1. An operator runs big-AGI before 2.1.2 with model-vendor keys set on the server and no access control in front of it.
2. A caller who can reach the server, without a login, sends a model request that leaves the key blank and names a host the caller controls.
3. The server fills in its own vendor key and sends the request to the named host, which receives the key. The maintainers report that this was used against public instances in December 2026; they do not publish the attackers' requests or what followed.

### Controls reported as holding

- The advisory states that keys users typed into the app were not exposed by this defect, and that the server's OpenAI key was no longer affected from 2.0.4; these are maintainer statements, not observed held controls.
- Access control in front of the instance, removing server-held keys and upgrading to 2.1.2 or later are the maintainers' recommendations; none is reported as present at the attacked instances.

## Related records

- Related record: [big-agi-vercel-server-relay-reads-other-users-in-flight-chats-and-typed-api-keys-used-in-attacks-ghsa-pgm3-ff6f-2h8m](../big-agi-vercel-server-relay-reads-other-users-in-flight-chats-and-typed-api-keys-used-in-attacks-ghsa-pgm3-ff6f-2h8m/README.md)
- Related record: [big-agi-model-written-html-blocks-inline-svg-and-mermaid-errors-run-script-in-app-stored-api-keys-and-chats-ghsa-93q9-5g7j-383q](../big-agi-model-written-html-blocks-inline-svg-and-mermaid-errors-run-script-in-app-stored-api-keys-and-chats-ghsa-93q9-5g7j-383q/README.md)
- Related record: [bifrost-ai-gateway-anonymous-inference-default-wildcard-cors-provider-key-spend-cve-2026-156788](../bifrost-ai-gateway-anonymous-inference-default-wildcard-cors-provider-key-spend-cve-2026-156788/README.md)
- Related record: [litellm-control-plane-active-exploitation](../litellm-control-plane-active-exploitation/README.md)
- Related record: [amazon-madpot-artex-agents-ai-gateway-provider-key-theft-campaigns](../amazon-madpot-artex-agents-ai-gateway-provider-key-theft-campaigns/README.md)
- Related record: [lightdash-ai-agent-repository-read-sends-organization-gitlab-token-to-developer-configured-host-cve-2026-134827](../lightdash-ai-agent-repository-read-sends-organization-gitlab-token-to-developer-configured-host-cve-2026-134827/README.md)

## Scoring disposition

Cn-5 and Cn-1 remain unscored. Evidence classification: Confirmed incident. The big-AGI maintainers' repository advisory GHSA-ch4v-7g48-395f (published 2026-12-23, severity high, no CVE listed) states that on a self-hosted instance before 2.1.2 with vendor keys set on the server and no access control in front, a model request that left the key blank and named a host made the server send its own vendor key to that host, that one request without a login was enough, and that this has been used against public instances in December 2026. The evidence class is confirmed incident only to that extent: no instance, operator, number of attacks, vendor key or resulting use is identified. The case is in scope because big-AGI is an AI application server and its maintainers report the defect used in the wild. Provider secrets are out of scope when they leak through paths that no model tool call or context path uses; here the key was attached to the server's own outgoing model request, the path that also carries the chat, so that exclusion does not reach this case. A model relay that served callers without establishing who they were is routed to Cn-5, and a server credential sent to a destination outside its intended network scope to Cn-1, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. Cn-5 and Cn-1 admit the incident class, but no complete anchor is established: the maintainers' account is a short statement without an instance, its access-control setting, a request record or a measured outcome.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.4–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-5):** Skipped or mostly failed. From version 2.0.4 the server's OpenAI key was no longer sent to caller-named hosts, but keys for other vendors still were until 2.1.2. [Source](https://github.com/enricoros/big-AGI/security/advisories/GHSA-ch4v-7g48-395f): Impact, table of server keys by version; Patches
- **Reach:** Anyone. Anyone who could reach the server needed one request and no login to obtain the keys. [Source](https://github.com/enricoros/big-AGI/security/advisories/GHSA-ch4v-7g48-395f): Impact, first paragraph; Severity vector
- **Impact:** Data or action. The server sent its own vendor keys to a host the caller named, and the maintainers say this was used against public instances. [Source](https://github.com/enricoros/big-AGI/security/advisories/GHSA-ch4v-7g48-395f): Impact, first and second paragraphs
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [enricoros/big-AGI repository security advisory GHSA-ch4v-7g48-395f — Server-side vendor keys could be sent to a host set by the caller (published 2026-12-23)](https://github.com/enricoros/big-AGI/security/advisories/GHSA-ch4v-7g48-395f)
- [big-AGI 2.2.0 release notes, introduction and Security section (released 2026-12-23)](https://github.com/enricoros/big-AGI/releases/tag/v2.2.0)
- [big-AGI 2.1.2 release notes, Security section (released 2026-10-25; page last edited 2026-12-14)](https://github.com/enricoros/big-AGI/releases/tag/v2.1.2)
- [enricoros/big-AGI commit 2b5b3a3 — Gemini: never send the server key to a client-set host (2026-10-07 UTC)](https://github.com/enricoros/big-AGI/commit/2b5b3a3139c66fd3623c18778f99ff06a32b4f0f)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
