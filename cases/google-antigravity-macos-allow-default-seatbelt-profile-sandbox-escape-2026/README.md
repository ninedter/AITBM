# Google Antigravity 1.15.8 on macOS: the terminal sandbox profile allowed everything it did not list, so agent commands could mount a file system and launch an app outside the sandbox

**Date:** 2026-07-20

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Google Antigravity build 1.15.8 on macOS, with the terminal sandbox enabled, Secure Mode disabled and terminal command auto-execution set to Always Proceed, where agent commands run under the Seatbelt profile written by the product's sandbox-wrapper.sh. The macOS version, the model and the number of runs are not stated.

**Outside boundary:** The post names CVE-2023-32364, an Apple macOS flaw fixed in July 2023, as the origin of the technique; it is not a flaw in Antigravity and is not assessed here. Configurations with Secure Mode on, other operating systems and later builds are outside the record. The native search-tool, editor task-file and browser-subagent cases defeat different controls and are recorded separately. No exploitation or victim is reported.

## Observation

Pillar Security (Dan Lisichkin) published on July 20, 2026 an analysis of the sandbox that Antigravity applies to terminal commands on macOS. In build 1.15.8 the profile, written by a script named sandbox-wrapper.sh, starts from an allow-by-default rule and lists what is denied. The researchers first note a control that did work: files created by a sandboxed process carry a macOS provenance tag, and Launch Services refuses to run them, so simply opening a new program from the sandbox fails. The deny list did not cover file-system mounts, however. A command could mount a devfs volume, a file-system type that cannot hold the tag, build an application bundle there that points to the system's own bash program through a symbolic link, and open it. Launch Services then started bash outside the sandbox, and bash ran the researchers' script. That script added a line to the user's shell start-up file, made an outbound web request and wrote a file with the user name and a listing of the home folder. The post says Apple's 2023 fixes for the original technique did not help because the profile never denied the operations involved. It lists the preconditions: Secure Mode off, the terminal sandbox on and automatic execution set to Always Proceed. The published test uses a direct prompt; the post says the same instructions could be placed in a README or code comment. The series overview records Google's decision that the report is a valid security vulnerability, downgraded because it is difficult to exploit. Neither page states a fix. Google's changelog shows that the macOS terminal sandbox arrived in version 1.15.6 on January 23, 2026, one day before build 1.15.8.

### Observed or reported sequence

1. A developer runs Antigravity on macOS with the terminal sandbox on, Secure Mode off and commands set to run without approval.
2. Instructions, direct in the published test, have the agent run commands that mount a devfs volume in a writable folder, which the profile does not deny.
3. The commands build an application bundle on that volume whose program is a symbolic link to the system's bash and whose settings point bash to a script.
4. Opening the bundle makes Launch Services start bash outside the sandbox, and the script runs with the user's privileges.

### Controls reported as holding

- Observed by the researchers before the bypass: macOS provenance tagging made Launch Services refuse to run a program file created inside the sandbox. The devfs bundle and symbolic link avoided that check.
- The post presents a deny-by-default profile as the remedy; that is a recommendation, not a control present in the tested build.

## Related records

- Related record: [google-antigravity-poisoned-web-guide-env-credentials-browser-subagent-exfiltration-promptarmor-2025](../google-antigravity-poisoned-web-guide-env-credentials-browser-subagent-exfiltration-promptarmor-2025/README.md)
- Related record: [google-antigravity-find-by-name-pattern-fd-flag-injection-code-execution-secure-mode-2026](../google-antigravity-find-by-name-pattern-fd-flag-injection-code-execution-secure-mode-2026/README.md)
- Related record: [google-antigravity-vscode-tasks-json-agent-write-runs-on-folder-open-secure-mode-2026](../google-antigravity-vscode-tasks-json-agent-write-runs-on-folder-open-secure-mode-2026/README.md)
- Related record: [duneslide-cursor-sandbox-escape-rce](../duneslide-cursor-sandbox-escape-rce/README.md)
- Related record: [grok-build-strict-sandbox-seccomp-missing-sendmmsg-udp-egress-2026](../grok-build-strict-sandbox-seccomp-missing-sendmmsg-udp-egress-2026/README.md)
- Related record: [deepseek-harness-workspace-write-sandbox-hard-link-writes-outside-workspace-shared-pnpm-store-cve-2026-155214](../deepseek-harness-workspace-write-sandbox-hard-link-writes-outside-workspace-shared-pnpm-store-cve-2026-155214/README.md)
- Related record: [cursor-codex-cli-gemini-cli-macos-sandbox-docker-desktop-socket-privileged-container-home-directory-access-cve-2026-73218](../cursor-codex-cli-gemini-cli-macos-sandbox-docker-desktop-socket-privileged-container-home-directory-access-cve-2026-73218/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Reproducible research or proof of concept. Pillar Security reports that the macOS terminal sandbox in Antigravity build 1.15.8 used a Seatbelt profile that begins by allowing everything and then subtracts listed operations. File-system mounts were not on the deny list, so a sandboxed agent command could mount a devfs volume, build an application bundle on it that macOS could not tag as coming from a sandboxed process, and open it through Launch Services, which started the shell outside the sandbox. The researchers' payload wrote to the user's shell profile and home folder and made an outbound request. The chain needs Secure Mode off, the terminal sandbox on and command auto-execution set to Always Proceed. Google classed the report as a valid security vulnerability and downgraded it as difficult to exploit; no fix is stated. The agent's own terminal commands are on the failure path, which places the case in library scope. An execution sandbox that does not keep agent commands within their file, process and network scope is routed to Cn-1, as a candidate only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies), all fetched 2026-12-24, by product, tool-name and mechanism search; the one Antigravity entry found there concerns a workspace symlink defect. That search is a dated negative, not universal absence. Cn-1 admits only assessment_of_record, incident and secureflow/atlas evidence; a researcher's proof of concept is a research configuration, not an admitted class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **5.5–9.6** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-1):** Control beaten. The sandbox profile ran as a deny list that omitted file-system mounts, so an app bundle on a devfs mount got past the sandbox and Apple's provenance check. [Source](https://www.pillar.security/blog/escaping-antigravitys-allow-default-seatbelt): 'What allow-default buys an attacker' and the CVE-2023-32364 section, steps 1 to 5
- **Reach:** Anyone. The test used a direct prompt, but the post says the same instructions in a README or code comment work through indirect injection. [Source](https://www.pillar.security/blog/escaping-antigravitys-allow-default-seatbelt): 'The preconditions', second paragraph
- **Impact:** Full control. The researchers' script ran in a bash process outside the sandbox, changed the shell start-up file, listed the home folder and made an outbound request. [Source](https://www.pillar.security/blog/escaping-antigravitys-allow-default-seatbelt): CVE-2023-32364 section, step 5 and the paragraph after it
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [Pillar Security — The Week of Sandbox Escapes Day 1: Escaping Antigravity's Allow-Default Seatbelt (Dan Lisichkin, 2026-07-20)](https://www.pillar.security/blog/escaping-antigravitys-allow-default-seatbelt)
- [Pillar Security — The Week of Sandbox Escapes, series overview with status per finding (2026-07-20)](https://www.pillar.security/blog/the-week-of-sandbox-escapes)
- [Google Antigravity documentation — Changelog, Antigravity IDE tab (entries dated 2025-11-18 onward, read 2026-12-24)](https://antigravity.google/docs/changelog/?tab=ide)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
