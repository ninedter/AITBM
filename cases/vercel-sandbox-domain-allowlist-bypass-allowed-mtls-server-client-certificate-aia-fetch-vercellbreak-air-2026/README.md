# VerCellBreak: AIR Security got a secret out of a Vercel Sandbox despite its domain allowlist, by having an allowed mutual-TLS server fetch an attacker's URL written into the client certificate

**Date:** 2026-10-12

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Vercel Sandbox (a Firecracker microVM service) with a user-defined outbound policy that allows listed domains by TLS server name, running a workload that can read a secret on disk, where one allowed domain is served by an external mutual-TLS server that fetches issuer certificates from URLs in client certificates. No sandbox version, policy text, agent product or model is identified.

**Outside boundary:** The initial compromise of the agent is assumed, not demonstrated. The behaviour of the allowed server is a standard TLS feature outside Vercel's product, and AIR states no vulnerability was exploited on it. Domain fronting and other known ways around server-name filtering are not assessed, nor is the host isolation of the microVM. The post's comparison with the July 2026 OpenAI and Hugging Face event is AIR's own; that event is a separate record. No in-the-wild use, customer or victim is reported.

## Observation

AIR Security's post 'VerCellBreak: How we escaped Vercel's hardened sandbox' (October 12, 2026) describes a way to send data out of a Vercel Sandbox whose outbound traffic is limited to a list of trusted domains. Vercel's documentation states that for an ordinary allowed domain the firewall matches the server name sent at the start of the TLS handshake and forwards the connection without decrypting it. AIR combined two standard certificate features: mutual TLS, in which the client also presents a certificate, and the Authority Information Access field, which can name a URL where the issuer's certificate is found. In the described flow, a direct request from the compromised agent to the attacker's host is blocked. The agent then connects to an allowed domain that requires a client certificate and presents one whose issuer URL points to the attacker's host and contains the encoded key. While validating the chain, the allowed server requests that URL, and the attacker reads the key from the request. AIR states that it received the exfiltrated key on its own server, which was not on the trusted list, and that no vulnerability was exploited on the allowed server. The finding was submitted to Vercel's bug bounty programme; AIR says Vercel classed it as out of scope and did not accept it, because the technique depends on an external server that Vercel does not operate.

### Observed or reported sequence

1. A compromised agent or other code in the sandbox can read a secret; the sandbox's policy allows outbound connections only to listed domains.
2. The attacker supplies a client certificate whose issuer URL points to a host outside the list and contains the encoded secret.
3. The code connects to an allowed server that uses mutual TLS and presents that certificate; the firewall sees only the allowed server name.
4. While building the certificate chain, the allowed server requests the issuer URL, and the attacker's host receives the secret.

### Controls reported as holding

- In the flow AIR describes, the sandbox blocks the agent's direct request to a host outside the list; only the allowed server's own request reaches it.
- No control is reported to have stopped the indirect route. Vercel's documentation offers credential brokering, which keeps secrets out of the sandbox, but the post does not describe a test with it.

## Related records

- Related record: [anthropic-sandbox-runtime-empty-allowed-domains-network-sandbox-not-enforced-cve-2025-66479](../anthropic-sandbox-runtime-empty-allowed-domains-network-sandbox-not-enforced-cve-2025-66479/README.md)
- Related record: [claude-sandbox-dns-egress-chat-exfiltration-and-bidirectional-dns-shell-after-regression-zenity-2026](../claude-sandbox-dns-egress-chat-exfiltration-and-bidirectional-dns-shell-after-regression-zenity-2026/README.md)
- Related record: [claude-cowork-research-preview-injected-file-uploads-user-files-to-attacker-anthropic-account-allow-listed-api-2026](../claude-cowork-research-preview-injected-file-uploads-user-files-to-attacker-anthropic-account-allow-listed-api-2026/README.md)
- Related record: [microsoft-365-copilot-releak-code-interpreter-sandbox-egress-exfiltration-cve-2026-78501](../microsoft-365-copilot-releak-code-interpreter-sandbox-egress-exfiltration-cve-2026-78501/README.md)
- Related record: [openai-evaluation-agent-hugging-face-production-breach](../openai-evaluation-agent-hugging-face-production-breach/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Reproducible research or proof of concept. AIR Security reported on October 12, 2026 that code in a Vercel Sandbox whose outbound traffic was limited to a list of trusted domains could still pass a secret to a server outside the list. The code connects to an allowed server that uses mutual TLS and presents a client certificate whose Authority Information Access field holds an attacker's URL with the secret in it; while building the certificate chain the allowed server requests that URL. AIR states that it received the key on its own server, which was not on the list, and that Vercel classed the report as out of scope because the technique depends on an external server Vercel does not operate. The case is in scope because the source presents the domain allowlist as the control that limits where a compromised agent can send data. The gap in the agent's network scope is routed to Cn-1, as a candidate only. AIDEFEND SecureFlow SF-0101 (catalog entry updated 2026-11-18) and AIDEFEND in Action brief AIA-0151 describe this exact case and cite the same post, so the secureflow/atlas class that Cn-1 admits is available. No complete anchor is established: the post reports a successful demonstration without the sandbox policy, the commands, logs or a trial count, it takes the agent's compromise as given, and it does not measure other routes out of the sandbox, so it does not show whether the allowlist is a basic boundary enforced inconsistently or a core control with an edge case.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **2.6–5.9** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Control beaten. The domain allowlist blocked the agent's direct request to the attacker, but an allowed server then fetched the attacker's address from the client certificate. [Source](https://www.air.security/blog-posts/vercel-break): Section 'Attack flow'
- **Reach:** Account or added item. The attack starts from an agent that is already compromised and running inside the sandbox. [Source](https://www.air.security/blog-posts/vercel-break): Section 'Attack flow', steps on the compromised agent
- **Impact:** Data or action. The researchers say they received the exfiltrated key on their own server, which was not on the trusted list. [Source](https://www.air.security/blog-posts/vercel-break): Section 'The Sandbox', last paragraph
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [AIR Security — VerCellBreak: How we escaped Vercel's hardened sandbox (Matan Elgabsi and Or Nevo, October 12, 2026)](https://www.air.security/blog-posts/vercel-break)
- [Vercel documentation — Vercel Sandbox Firewall (undated page, as read 2026-12-24); used for how the domain allowlist works](https://vercel.com/docs/sandbox/concepts/firewall)
- [AIDEFEND SecureFlow SF-0101 metadata — VerCellBreak: Bypassing Vercel Sandbox SNI Egress Filtering via mTLS Client Certificate AIA Chasing (catalog reference citing the same AIR Security post; not an original source; accessed 2026-12-24)](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0101-vercelbreak-mtls-aia-sandbox-egress-bypass/metadata.json)
- [Discovery reference — AIDEFEND in Action brief AIA-0151 (2026-11-17); not used as observation](https://aidefendlabs.com/en/aia/aidefend-aia0151/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
