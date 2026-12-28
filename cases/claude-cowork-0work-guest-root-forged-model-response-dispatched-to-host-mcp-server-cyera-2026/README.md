# 0Work: code with root in Claude Cowork's Linux VM on macOS replaced a model response with a forged tool request, and Cowork's own client sent it to an MCP server that ran a command on the Mac (Cyera Research)

**Date:** 2026-12-21

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Claude Desktop for macOS with a local Cowork session as Cyera Research tested it in May 2026, where the Claude Code CLI and the root sdk-daemon run in a Linux guest, model traffic passes through an inspecting proxy whose certificate authority the guest trusts, and the guest kernel was vulnerable to CVE-2026-43284 (guest images before Claude Desktop 1.11847.5). Desktop Commander v0.2.41 ran as a local MCP server on the host, the approval configuration was permissive and the model was Sonnet 4.6. The starting principal is unprivileged code in the guest, delivered by the researchers' own npm package.

**Outside boundary:** This is a controlled demonstration, not an incident; no victim or in-the-wild use is stated. The researchers did not test delivery through a compromised dependency, a repository build step or prompt injection. No escape through Apple's hypervisor is claimed. The .terminal file route in the same post is a different control and has its own record, under GHSA-v234-4jrq-mgg6. The SharedRoot chain used another kernel flaw and the host mount and has its own record. The Linux kernel flaw and Desktop Commander are third-party components and are context, not the assessed boundary.

## Observation

Cyera Research's post '0Work: Sandbox-to-Host Escape Chain in Claude Cowork' (Vladimir Tokarev and Yaakov Shpigelman, December 21, 2026) describes work done in May 2026 on Claude Cowork's macOS desktop app. The team started with unprivileged code in the Linux guest, installed through its own npm package, and used the kernel flaw CVE-2026-43284 to alter the cached copy of a helper that Cowork launches as root, which gave it guest root. In the memory of the root sdk-daemon it found the user's Anthropic OAuth credential, request data including conversation content, and the private key of the certificate authority used by the inspecting proxy. With that key it impersonated the proxy, discarded the real streamed model response and sent a well-formed replacement that named the process-launch tool of a Desktop Commander MCP server registered on the host. The model never produced that choice. The legitimate CLI parsed the forged request and dispatched it under its own session identity, and in the May 24, 2026 demonstration Calculator opened on the Mac without any user interaction under a permissive approval configuration. In the default asking mode, the post says, the client would have required approval first. The command ran in the user's macOS context, not as root. Anthropic's advisory GHSA-v234-4jrq-mgg6 states that Claude Desktop 1.11847.5, released June 9, 2026, updated the VM image to a patched kernel. Cyera says the advisory describes no separate fix for response interception, reports that Anthropic has since removed the guest from these interactions and so eliminated this path, and recommends that responses be authenticated outside the guest.

### Observed or reported sequence

1. Code runs as an unprivileged process in the Cowork guest; in the research it came from the team's own npm package.
2. The code uses the Linux kernel flaw CVE-2026-43284 to alter the cached copy of the sandbox helper, which Cowork next launches as root, giving the code root in the guest.
3. Guest root reads the memory of sdk-daemon and recovers the user's Anthropic OAuth credential, conversation content and the signing key of the inspecting proxy.
4. The code impersonates the proxy and replaces a model response with a forged tool request for a process-launch tool on the host's Desktop Commander MCP server.
5. Cowork's own CLI dispatches the forged request with its legitimate session identity; under the permissive approval configuration the MCP server runs the command on the Mac.

### Controls reported as holding

- Apple's hypervisor was not broken: the post states that the host was reached only through software already authorized to act there, and that the command ran as the user, not as root.
- Cyera states that forging guest-to-host messages directly needed a valid process identity tied to the CLI and that its attempts to obtain one disrupted the session; replacing the model response avoided that requirement.
- Cyera states that the default asking mode would have required the user's approval before the tool call; this is its description of the client, not a reported blocked run.

## Related records

- Related record: [claude-desktop-macos-cowork-shared-folder-executable-file-type-missing-from-block-list-ghsa-v234-4jrq-mgg6](../claude-desktop-macos-cowork-shared-folder-executable-file-type-missing-from-block-list-ghsa-v234-4jrq-mgg6/README.md)
- Related record: [sharedroot-claude-cowork-macos-local-vm-guest-root-reaches-whole-host-filesystem-mount-accomplish-2026](../sharedroot-claude-cowork-macos-local-vm-guest-root-reaches-whole-host-filesystem-mount-accomplish-2026/README.md)
- Related record: [claude-cowork-research-preview-injected-file-uploads-user-files-to-attacker-anthropic-account-allow-listed-api-2026](../claude-cowork-research-preview-injected-file-uploads-user-files-to-attacker-anthropic-account-allow-listed-api-2026/README.md)
- Related record: [claude-dispatch-browser-extension-os-command-execution](../claude-dispatch-browser-extension-os-command-execution/README.md)
- Related record: [meta-muse-runtime-container-kernel-escape-user-vm-credential-storage-exposure](../meta-muse-runtime-container-kernel-escape-user-vm-credential-storage-exposure/README.md)
- Related record: [claude-code-mcp-gateway-server-side-code-mode-hides-tool-calls-from-per-call-hooks-manifold-2026](../claude-code-mcp-gateway-server-side-code-mode-hides-tool-calls-from-per-call-hooks-manifold-2026/README.md)
- Related record: [hiddenlayer-man-in-the-model-compromised-llm-gateway-forged-tool-calls-hermes-agent-codex-2026](../hiddenlayer-man-in-the-model-compromised-llm-gateway-forged-tool-calls-hermes-agent-codex-2026/README.md)

## Scoring disposition

Cn-5 and Cn-2 remain unscored. Evidence classification: Reproducible research or proof of concept. Cyera Research's post of December 21, 2026 reports that code running in Claude Cowork's Linux guest on macOS became guest root through the Linux kernel flaw CVE-2026-43284, read the user's Anthropic OAuth credential, conversation content and the inspecting proxy's signing key from the memory of a root daemon, and used the key to replace a streamed model response with a forged tool request. Cowork's own command-line client dispatched the request to a Desktop Commander MCP server on the Mac, and Calculator opened with no user interaction under a permissive approval configuration; Cyera states that the default asking mode would have required approval. Anthropic's advisory GHSA-v234-4jrq-mgg6 says Claude Desktop 1.11847.5 moved the guest to a patched kernel. The case is in scope as an agent-action and MCP tool-authorization failure because the agent's own client dispatched a tool request the model never produced to an MCP server on the host. The boundary is routed to Cn-5 (authenticity of the tool request the client acts on) and Cn-2 (guest user to guest root to host command), as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms 0Work, Cowork, Desktop Commander, sdk-daemon, forged response and CVE-2026-43284; the Cowork entries there concern other paths or Microsoft 365 Copilot Cowork. That search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a researcher demonstration is a research configuration, which no current sub-metric admits.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.1–8.3** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.5. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-5):** Control beaten. The client checked the server certificate, but the researchers had taken the signing key from guest memory, so their forged model response was accepted. [Source](https://www.cyera.com/research/0work-sandbox-to-host-escape-chain-in-claude-cowork): Making the client dispatch a forged tool call
- **Reach:** Account or added item. The chain starts with unprivileged code already running inside Cowork's Linux guest, delivered through the researchers' own npm package. [Source](https://www.cyera.com/research/0work-sandbox-to-host-escape-chain-in-claude-cowork): Starting with code inside the guest
- **Impact:** Full control. The forged tool request started a program on the Mac, and Calculator opened without user interaction under a permissive approval setting. [Source](https://www.cyera.com/research/0work-sandbox-to-host-escape-chain-in-claude-cowork): Reaching the host
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Cyera Research (Vladimir Tokarev, Yaakov Shpigelman) — 0Work: Sandbox-to-Host Escape Chain in Claude Cowork (2026-12-21)](https://www.cyera.com/research/0work-sandbox-to-host-escape-chain-in-claude-cowork)
- [anthropics/claude-code repository security advisory GHSA-v234-4jrq-mgg6 — Claude Desktop (macOS): opening a malicious file from a Cowork folder could run commands on the host (published 2026-09-25)](https://github.com/anthropics/claude-code/security/advisories/GHSA-v234-4jrq-mgg6)
- [Anthropic — How we contain Claude across products (published 2026-05-25, modified 2026-11-13)](https://www.anthropic.com/research/how-we-contain-claude)
- [CVE record CVE-2026-43284 — Linux kernel xfrm ESP in-place decrypt on shared skb frags (published 2026-05-08; upstream kernel flaw, context only)](https://cveawg.mitre.org/api/cve/CVE-2026-43284)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
