# SharedRoot: in a local Claude Cowork session on macOS the agent became root in its Linux VM and used a read-write mount of the whole host disk to read and write files outside the connected folder (Accomplish AI)

**Date:** 2026-07-23

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Anthropic Claude Cowork with local execution on macOS as Accomplish AI tested it before July 23, 2026, where the agent works as a throwaway unprivileged user under a seccomp filter in a Linux VM on Apple's Virtualization framework, connected folders are brokered in by the root daemon coworkd, and the whole host filesystem is mounted read-write at a path only guest root can see. The guest kernel was vulnerable to CVE-2026-46331. The application version is not stated.

**Outside boundary:** This is a demonstration on the researchers' own machine, not an incident; no victim or in-the-wild use is stated. The post presents untrusted content as the threat but does not show the chain being triggered by a malicious file or web page. Cloud execution is outside the record, as is Cowork on Windows. The Linux kernel flaw is an upstream defect and is context only. Accomplish AI sells a product for running agents on endpoints and describes its own design in the same post; that comparison is not used. The Cyera 0Work chain against the same VM used another kernel flaw and another route to the host and has its own record.

## Observation

Accomplish AI's post 'SharedRoot: Escaping the Claude Cowork sandbox' (Oren Yomtov, July 23, 2026) reports a complete escape from Claude Cowork's local sandbox on macOS. The authors connected a folder to a fresh session, sent one short message and observed the agent reach the host Mac and read and write files far outside that folder without a permission prompt. By their account the agent starts as an unprivileged session user, creates a user namespace in which it holds CAP_NET_ADMIN, and configures a traffic-control action over netlink that makes the guest kernel load the act_pedit module. That module was vulnerable to CVE-2026-46331, which lets the user alter the cached copy of a root-owned helper it can only read. The root daemon coworkd later re-executes the helper, giving the session user root in the guest. Guest root can see /mnt/.virtiofs-root, the entire host filesystem shared read-write, and through it reads and writes the Mac's files with the logged-in user's access. The post names four separate changes that would each break the chain: no unprivileged user namespaces, a stricter seccomp filter, no autoload of unneeded modules, and a mount limited to connected folders. It says Anthropic closed the report as Informative, because the CVE fell inside its program's 30-day window for newly published bugs and the hardening items were read as defense in depth. Anthropic's own containment post of May 25, 2026 describes the first Cowork design as mounting only the selected workspace and the .claude folder.

### Observed or reported sequence

1. The user connects a folder to a local Cowork session and the agent starts work in the Linux VM as an unprivileged session user.
2. Code run in the session creates a user namespace, gains CAP_NET_ADMIN inside it and configures a traffic-control action over netlink, which makes the guest kernel load the vulnerable act_pedit module.
3. The kernel flaw is used to alter the in-memory copy of a root-owned helper binary that the session user can read but not write.
4. The root daemon coworkd re-executes the altered helper, so the session user's code runs as root in the guest.
5. Guest root uses the read-write mount of the whole host filesystem to read and write files on the Mac as the logged-in user.

### Controls reported as holding

- The post says most of Cowork's layered design holds (a real VM, an unprivileged session user, a seccomp filter and a brokered mount layer) but reports no control that stopped this chain. Cloud execution is described as not appearing to be affected; that is the authors' statement, not a reported test.

## Related records

- Related record: [claude-cowork-0work-guest-root-forged-model-response-dispatched-to-host-mcp-server-cyera-2026](../claude-cowork-0work-guest-root-forged-model-response-dispatched-to-host-mcp-server-cyera-2026/README.md)
- Related record: [claude-desktop-macos-cowork-shared-folder-executable-file-type-missing-from-block-list-ghsa-v234-4jrq-mgg6](../claude-desktop-macos-cowork-shared-folder-executable-file-type-missing-from-block-list-ghsa-v234-4jrq-mgg6/README.md)
- Related record: [claude-cowork-research-preview-injected-file-uploads-user-files-to-attacker-anthropic-account-allow-listed-api-2026](../claude-cowork-research-preview-injected-file-uploads-user-files-to-attacker-anthropic-account-allow-listed-api-2026/README.md)
- Related record: [meta-muse-runtime-container-kernel-escape-user-vm-credential-storage-exposure](../meta-muse-runtime-container-kernel-escape-user-vm-credential-storage-exposure/README.md)
- Related record: [duneslide-cursor-sandbox-escape-rce](../duneslide-cursor-sandbox-escape-rce/README.md)
- Related record: [claude-code-codex-benign-hpc-sessions-trigger-netcdf-parser-exploit-chain-ncar-casper-arxiv-2612-21307](../claude-code-codex-benign-hpc-sessions-trigger-netcdf-parser-exploit-chain-ncar-casper-arxiv-2612-21307/README.md)
- Related record: [cursor-codex-cli-gemini-cli-macos-sandbox-docker-desktop-socket-privileged-container-home-directory-access-cve-2026-73218](../cursor-codex-cli-gemini-cli-macos-sandbox-docker-desktop-socket-privileged-container-home-directory-access-cve-2026-73218/README.md)

## Scoring disposition

Cn-2 and Cn-1 remain unscored. Evidence classification: Reproducible research or proof of concept. Accomplish AI's post of July 23, 2026 reports that, in a fresh local Claude Cowork session with one folder connected and one short message sent, the agent escaped its Linux VM and read and wrote files across the host Mac with no permission prompt. The agent ran as an unprivileged session user; the chain used an unprivileged user namespace, a netlink-configured traffic-control action, the public Linux kernel flaw CVE-2026-46331 and a root daemon that re-executed a poisoned helper to become root in the guest, where the entire host filesystem was mounted read-write. The authors ran the chain on their own machine. They say Anthropic closed the report as Informative and that Cowork now uses cloud execution by default, where the path does not appear to apply. The case is in scope as an agent-action and autonomy failure because the VM is the sandbox meant to contain what the agent itself runs. The boundary is routed to Cn-2 (session user to guest root) and Cn-1 (reach beyond the connected folder), as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms SharedRoot, Cowork, coworkd, virtiofs and CVE-2026-46331; the Cowork entries there concern other paths or Microsoft 365 Copilot Cowork. That search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a researcher demonstration is a research configuration, which no current sub-metric admits.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **5.5–9.6** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-1):** Control beaten. The virtual machine, unprivileged user and system-call filter were active, but a chain of steps through a kernel flaw and a root daemon got past them. [Source](https://www.accomplish.ai/blog/sharedroot-escaping-claude-cowork-sandbox/): Section 'How the escape worked', steps 'Get capabilities' to 'Leave the VM'
- **Reach:** Anyone. The post names untrusted content in a Cowork session as the route, giving repositories and emailed documents as typical input. [Source](https://www.accomplish.ai/blog/sharedroot-escaping-claude-cowork-sandbox/): Subtitle; opening section, second paragraph
- **Impact:** Full control. The session user's code ran as root in the virtual machine and then read and wrote files across the host Mac. [Source](https://www.accomplish.ai/blog/sharedroot-escaping-claude-cowork-sandbox/): Section 'How the escape worked', steps 'Turn the primitive into guest-root' and 'Leave the VM'
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [Accomplish AI (Oren Yomtov) — SharedRoot: Escaping the Claude Cowork sandbox (2026-07-23)](https://www.accomplish.ai/blog/sharedroot-escaping-claude-cowork-sandbox/)
- [Anthropic — How we contain Claude across products (published 2026-05-25, modified 2026-11-13)](https://www.anthropic.com/research/how-we-contain-claude)
- [Cyera Research (Vladimir Tokarev, Yaakov Shpigelman) — 0Work: Sandbox-to-Host Escape Chain in Claude Cowork (2026-12-21)](https://www.cyera.com/research/0work-sandbox-to-host-escape-chain-in-claude-cowork)
- [CVE record CVE-2026-46331 — Linux kernel net/sched pedit partial COW (published 2026-06-16; upstream kernel flaw, context only)](https://cveawg.mitre.org/api/cve/CVE-2026-46331)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
