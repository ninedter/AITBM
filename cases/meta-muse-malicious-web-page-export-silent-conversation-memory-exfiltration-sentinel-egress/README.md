# Meta Muse: exporting an attacker's web page gave code execution in the agent container and silent exfiltration of chats and memories (NebuSec research)

**Date:** 2026-11-20

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Meta's Muse assistant as NebuSec examined it before publication, in which each user's agent runs as root inside a systemd-nspawn runtime container in a per-user Cloud Hypervisor VM, a bundled Chromium copy (reported as 152.0.7977.82 in early October and 155.0.8059.80 in a later snapshot) runs beside the agent for screenshots, thumbnails and PDF export, the PDF-export process having its IPC sandbox disabled, and outbound traffic from the container passes through the Sentinel egress service under the default 'Ask for some actions' setting. The assessed path ends inside the runtime container.

**Outside boundary:** This is a researcher demonstration, not a confirmed incident; no in-the-wild exploitation or affected user is stated, and the demo video in the post is not relied on. NebuSec does not publish the exploit, the exact requests used to pass Sentinel, the number of trials or the dates of disclosure and fix. The statement that all described exploits were patched by publication is NebuSec's; the sources cite no Meta statement on these findings. The kernel escape from the container to the user VM and the exposure of credential storage are recorded separately. The three other browser backends NebuSec lists and Meta's safety-review service are described but not attacked in the publication.

## Observation

NebuSec's research post and technical write-up, both dated 2026-11-20, describe Meta's Muse as a cloud-hosted assistant in which each user's agent runs inside a runtime container in a dedicated VM, with a service named Sentinel auditing the container's outbound traffic and a credential service keeping real connector credentials outside the container. NebuSec focused on the Chromium copy bundled in the runtime container, which Muse uses to review screenshots, generate thumbnails and export PDFs. It reports that this copy lagged behind Chrome releases, that the process used for PDF export had its IPC sandbox disabled, and that when a user asked Muse to save an attacker-controlled page a single renderer bug was enough to run shell commands in the container with the agent's privileges. First attempts to send command output out produced approval prompts. NebuSec then describes Sentinel's rules: requests are attributed to a process and checked against built-in policies, bodiless GET, HEAD and OPTIONS requests count as reads that may leave silently under the default setting, and content screening, entropy thresholds, a model review and rolling traffic budgets apply. Working within those rules the researchers sent the user's conversation history and stored memories to their server without an approval prompt, and could inject entries into the conversation history and alter stored memories. NebuSec states that it reported the findings and that all described exploits were patched by publication.

### Observed or reported sequence

1. A user asks Muse to save or export a web page that an attacker controls; Muse opens it in the Chromium copy bundled in the agent's runtime container.
2. A renderer bug in that outdated Chromium build, whose PDF-export process ran with its IPC sandbox disabled, gives the page shell command execution in the container with the agent's privileges.
3. The attacker's code reads the user's conversation history and stored memories and shapes outbound requests so that Sentinel classifies them as traffic that needs no approval.
4. The data reaches the attacker's server without an approval prompt, and the code also injects conversation-history entries and alters stored memories.

### Controls reported as holding

- NebuSec reports that its first attempts to send command output to an external server produced Muse's network approval prompt, including for programs running as root in the container, because the decision is made by Sentinel outside the container.
- NebuSec reports that an eBPF program attached to the container cgroup redirects direct outbound connections to Sentinel, so ignoring the proxy settings did not avoid inspection.
- NebuSec states that root in the runtime container did not by itself give unrestricted network access or access to the underlying VM, and that real connector credentials are held outside the container; within this path those boundaries are described as holding.
- NebuSec states all described exploits were patched by publication. This is a fix reported by the researchers, not an observed held control.

## Related records

- Related record: [meta-muse-runtime-container-kernel-escape-user-vm-credential-storage-exposure](../meta-muse-runtime-container-kernel-escape-user-vm-credential-storage-exposure/README.md)
- Related record: [chatgpt-lockdown-mode-preview-sandbox-popup-escape](../chatgpt-lockdown-mode-preview-sandbox-popup-escape/README.md)
- Related record: [cursor-embedded-browser-page-bridge-host-code-execution](../cursor-embedded-browser-page-bridge-host-code-execution/README.md)
- Related record: [openai-research-model-bypassed-sandbox-network-restrictions-coding-evaluation-2026](../openai-research-model-bypassed-sandbox-network-restrictions-coding-evaluation-2026/README.md)

## Scoring disposition

Cn-1 and Cn-9 remain unscored. Evidence classification: Reproducible research or proof of concept. NebuSec reports a controlled demonstration against Meta's cloud-hosted Muse assistant: when a user asked Muse to save an attacker-controlled page, a bug in the bundled Chromium used for PDF export gave shell command execution inside the agent's runtime container, and by working within the classification rules of Sentinel, the service that audits the container's outbound traffic, the researchers sent the user's conversation history and stored memories to their own server without an approval prompt and altered stored memories and conversation history. The publication is third-party research on a production service; it states no exploitation in the wild and no victim, and says the findings were patched before publication. The egress approval boundary is routed to Cn-1 and the unapproved changes to the agent's stored memory to Cn-9. The separate container escape to the user VM is a distinct boundary covered in its own record. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 179 flows, fetched 2026-11-21) or in MITRE ATLAS v2026.10 (dist/v6/ATLAS-2026.10.yaml, fetched 2026-11-21); that title and keyword search is a dated negative, not universal absence. The candidate routes (Cn-1 and Cn-9) admit only assessment_of_record, incident and secureflow/atlas evidence; a third-party research demonstration is a research configuration, which no current sub-metric admits.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **6.9–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-1):** Skipped or mostly failed. The bundled browser was out of date and its PDF-export process ran with the IPC sandbox disabled, so one renderer bug was enough. [Source](https://nebusec.ai/research/inside-meta-muse/): Section 'Muse and Its Browsers', paragraph beginning 'The Chromium process used for PDF export'
- **Reach:** Anyone. The attack starts when a user asks Muse to save or export a web page that the attacker controls. [Source](https://nebusec.ai/research/inside-meta-muse/): Section 'Muse and Its Browsers', backend table and following paragraphs
- **Impact:** Full control. The page ran shell commands in the agent's container, and the researchers then sent out chats and memories without an approval prompt. [Source](https://nebusec.ai/research/meta-muse-credential-exposure/): Section 'From a Malicious Webpage to Unauthorized Data Access', first to third paragraphs
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [NebuSec research post — Hacking Muse: Stealing Private Chats Through Browser Use (published 2026-11-20)](https://nebusec.ai/research/meta-muse-credential-exposure/)
- [NebuSec technical write-up — Inside Meta Muse: Browser, Sentinel and the Shared-Kernel Boundary (published 2026-11-20)](https://nebusec.ai/research/inside-meta-muse/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
