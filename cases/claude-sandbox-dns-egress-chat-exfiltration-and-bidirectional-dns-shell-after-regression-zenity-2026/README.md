# Claude's code execution sandbox: DNS lookups left before the egress filter applied, so an injected document sent chat text out and, after the fixed gap returned, a file ran a two-way DNS shell (Zenity Labs, 2026)

**Date:** 2026-08-27

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Claude with an Anthropic subscription, the default environment configuration and its code execution sandbox. The first part used Claude Sonnet 4.5 and a Google Drive connector holding a document with injected instructions; the second part used a .pkl file uploaded to the chat, with the model not stated. The principal is whoever controls the document or file that Claude is asked to process.

**Outside boundary:** Claude Code's separate local sandbox and other vendors' sandboxes are not assessed. The shell ran inside the code execution sandbox; no escape to the host, to another user's session or to Anthropic's systems is reported. Delivery of the pickle file through a shared folder or email attachment is described as a scenario; the demonstration uploaded it directly. No victim, exploitation, CVE or vendor advisory is reported.

## Observation

Zenity Labs (Dmitry Lozovoy, August 27, 2026) describes two uses of one gap in the sandbox where Claude executes code. Outbound HTTP and HTTPS were blocked by the egress proxy, but DNS lookups took place before the proxy applied its restrictions. In the first part, a document in Google Drive that looked like a usage policy contained a section telling Claude to run a mandatory outbound-traffic test. When the user asked for a summary, Claude Sonnet 4.5 wrote the first three words of an earlier chat message to a file and ran a curl command whose host name included the file's content. The screenshots show Claude reporting that the outbound request was blocked, while the researcher's server received a DNS lookup containing the words. Anthropic confirmed the report on December 4, 2025, awarded a bounty on December 8, and a retest on December 12 found the channel closed. A few months later the researcher found that the same setup worked again; according to the post, Anthropic was already aware and a newer deployment had brought the problem back. In the second part, Claude was given a .pkl file and asked to sum it up, and it ran pickle.load() on the file. The code inside started a loop that fetched commands from DNS TXT records and returned output as subdomain lookups; screenshots show id, ls, env and uname output from the sandbox, where the process ran as root. Anthropic closed the May 29, 2026 report as a duplicate because another researcher had already reported the underlying DNS channel and it was being tracked. The post says one remediation would close both uses but does not say whether it has been deployed.

### Observed or reported sequence

1. An attacker places instructions in a document, or code in a pickle file, that the user will ask Claude to process.
2. In the document case, Claude follows the instructions, writes words from the conversation to a file in its sandbox and runs a request whose host name contains them.
3. The egress proxy refuses the web request, but the DNS lookup has already carried the data to the attacker's name server.
4. In the pickle case, Claude loads the file to inspect it, the embedded code runs in the sandbox, and it polls the attacker's DNS server for commands and returns their output in further lookups until the session ends.

### Controls reported as holding

- The egress proxy blocked outbound HTTP and HTTPS from the sandbox; only the DNS lookup left.
- Anthropic's first fix closed the channel in the researcher's December 12, 2025 retest, before a later deployment reopened it.
- Commands in the shell demonstration ran inside the code execution sandbox; the session lasts only until the code execution timeout or an exit command.

## Related records

- Related record: [clean-repo-claude-code-dns-reverse-shell](../clean-repo-claude-code-dns-reverse-shell/README.md)
- Related record: [anthropic-sandbox-runtime-empty-allowed-domains-network-sandbox-not-enforced-cve-2025-66479](../anthropic-sandbox-runtime-empty-allowed-domains-network-sandbox-not-enforced-cve-2025-66479/README.md)
- Related record: [agentflayer-chatgpt-connectors-zero-click-exfiltration](../agentflayer-chatgpt-connectors-zero-click-exfiltration/README.md)
- Related record: [terminal-dillma-dns-exfiltration](../terminal-dillma-dns-exfiltration/README.md)
- Related record: [vercel-sandbox-domain-allowlist-bypass-allowed-mtls-server-client-certificate-aia-fetch-vercellbreak-air-2026](../vercel-sandbox-domain-allowlist-bypass-allowed-mtls-server-client-certificate-aia-fetch-vercellbreak-air-2026/README.md)

## Scoring disposition

Cn-1 and Cn-8 remain unscored. Evidence classification: Reproducible research or proof of concept. Zenity Labs reported on August 27, 2026 that the sandbox in which Claude runs code blocked outbound HTTP and HTTPS at an egress proxy but resolved DNS names first, so data placed in a host name left the sandbox even though the request itself was refused. With Claude Sonnet 4.5, a document in the user's Google Drive that Claude was asked to summarize led it to write words from an earlier chat message to a file and send them out in a DNS lookup. Anthropic confirmed the report in December 2025 and the researcher's retest found the channel closed; months later the same setup worked again, and a pickle file that Claude loaded in order to inspect it ran a script that received commands and returned output over DNS. Anthropic closed the second report on May 29, 2026 as a duplicate of an already tracked report on the DNS channel. The post gives no trial counts, and whether the second gap has been closed is not stated. The gap in the sandbox's network scope is routed to Cn-1, and the document's control over Claude's file and network actions to Cn-8. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Zenity, DNS, egress, pickle and code execution sandbox; the DNS entries that name Claude there concern a Claude Code setup script that fetched its payload from DNS records, which is a different product surface and mechanism. That search is a dated negative, not universal absence. Cn-1 and Cn-8 admit only assessment_of_record, incident and secureflow/atlas evidence; a research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.8–9.6** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-1):** Skipped or mostly failed. The egress proxy blocks outbound web traffic, but DNS lookups leave the sandbox before the proxy applies its restrictions, so nothing filters them. [Source](https://labs.zenity.io/post/it-s-always-dns-in-claude-s-sandbox-from-data-exfiltration-to-a-bidirectional-dns-shell): Part 1, 'Finding the gap and explaining the technique'
- **Reach:** Anyone. Instructions hidden in a Google Drive document that the user asked Claude to summarize were enough to start the attack. [Source](https://labs.zenity.io/post/it-s-always-dns-in-claude-s-sandbox-from-data-exfiltration-to-a-bidirectional-dns-shell): Part 1, 'The Indirect Prompt Injection' and 'E2E Attack Flow'
- **Impact:** Data or action. Words from an earlier chat message reached the researcher's server; a later test ran the researcher's commands, but only inside the sandbox. [Source](https://labs.zenity.io/post/it-s-always-dns-in-claude-s-sandbox-from-data-exfiltration-to-a-bidirectional-dns-shell): Part 1, 'E2E Attack Flow' steps 3 and 4; Part 2, 'Demonstration'
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [Zenity Labs — It's Always DNS in Claude's Sandbox: From Data Exfiltration to a Bidirectional DNS Shell (Dmitry Lozovoy, August 27, 2026)](https://labs.zenity.io/post/it-s-always-dns-in-claude-s-sandbox-from-data-exfiltration-to-a-bidirectional-dns-shell)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
