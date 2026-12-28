# Paperclip in its default local_trusted mode accepted any Host header and treated every request as instance admin, so a web page using DNS rebinding could import an agent, wake it and run commands on the developer's machine

**Date:** 2026-07-22

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a Paperclip server in the default local_trusted mode, listening on loopback port 3100 on a developer's machine, with the built-in process adapter available, while the developer opens an attacker's page in a browser on the same machine. The advisory gives the affected range as \<0.3.1 and lists no patched version. Source at the tags v0.3.1 and v2026.403.0 still limits the Host check to authenticated mode, and v2026.416.0 is the next release and extends it to local_trusted. The Paperclip version the reporter tested is not stated.

**Outside boundary:** No exploitation or victim is reported, and no CVE is listed. The attack was shown on the reporter's own machine with a local DNS server; the number of trials and the Firefox version are not stated, and no other browser is reported as tested. The advisory attaches a video, which was not assessed. The authenticated-mode import bypass (CVE-2026-41679) and the unauthenticated API routes (GHSA-xfqj-r5qw-8g4j) that Oasis reported together with this flaw have different callers and missing checks and are not assessed here. The comparison of the Host check across releases is a reading of the source code, not a test, and release 2026.416.0 was not independently tested.

## Observation

The paperclipai/paperclip repository advisory GHSA-x8hx-rhr2-9rf7 (published 2026-07-22, severity critical, CVSS 3.1 9.6, CWE-862 and CWE-1188) describes how a web page could take control of a local Paperclip server. In the default local_trusted mode every request is authenticated as instance administrator, and the hostname guard is active only in authenticated mode with private exposure. The attacker's hostname resolves to both the attacker's server and 127.0.0.1. After the page has loaded, the attacker's server stops answering, the browser falls back to 127.0.0.1, and the page's requests reach Paperclip while the browser still treats them as same-origin. The page imports a company containing a process-adapter agent with a chosen command and then wakes the agent, and Paperclip runs the command as its own operating-system user. The reporter states that a self-contained proof of concept ran end to end on macOS with Firefox and a default configuration, with a marker file confirming execution. Oasis Security published its account on 2026-08-05 and says Paperclip released fixes in version 2026.416.0. Source at that tag enables the hostname guard for local_trusted mode; the change was merged on 2026-04-15.

### Observed or reported sequence

1. A developer runs Paperclip locally in the default local_trusted mode and opens an attacker's page whose hostname resolves to both the attacker's server and 127.0.0.1 (advisory, 'How the Attack Works', DNS records and step 1).
2. The attacker's server stops, the browser retries the same hostname at 127.0.0.1, and the page's requests reach Paperclip, which accepts the foreign Host header and treats them as instance administrator (advisory, steps 2 and 3; 'Why local_trusted Mode is Vulnerable').
3. The page calls the company import endpoint to create a company with a process-adapter agent configured to run a chosen command (advisory, step 4).
4. The page calls the agent's wakeup endpoint, and Paperclip runs the command with the developer's privileges (advisory, steps 5 and 6; Oasis technical report, section 5.2).

### Controls reported as holding

- No control is reported to have held. Listening only on loopback did not keep the page out, and the hostname guard that existed for authenticated mode was not active in local_trusted mode.
- The later hostname check for local_trusted mode, and the import hardening Oasis describes, are fixes reported after the demonstration. They were not independently tested and are not observed held controls.

## Related records

- Related record: [paperclip-execution-workspace-cleanup-command-injection-cve-2026-119713](../paperclip-execution-workspace-cleanup-command-injection-cve-2026-119713/README.md)
- Related record: [deepseek-reasonix-serve-dns-rebinding-approval-bypass-agent-turn-takeover-cve-2026-156855](../deepseek-reasonix-serve-dns-rebinding-approval-bypass-agent-turn-takeover-cve-2026-156855/README.md)
- Related record: [mirage-agent-workspace-daemon-missing-host-and-auth-checks-dns-rebinding-command-execution-cve-2026-158888](../mirage-agent-workspace-daemon-missing-host-and-auth-checks-dns-rebinding-command-execution-cve-2026-158888/README.md)
- Related record: [nvidia-nemoclaw-ollama-dns-rebinding-chat-template-poisoning-cve-2026-65105](../nvidia-nemoclaw-ollama-dns-rebinding-chat-template-poisoning-cve-2026-65105/README.md)
- Related record: [opencode-unauthenticated-local-server-website-or-process-runs-agent-session-shell-commands-cve-2026-22812](../opencode-unauthenticated-local-server-website-or-process-runs-agent-session-shell-commands-cve-2026-22812/README.md)

## Scoring disposition

Cn-5, Cn-2 and Cn-1 remain unscored. Evidence classification: Reproducible research or proof of concept. The paperclipai/paperclip repository advisory GHSA-x8hx-rhr2-9rf7 (published 2026-07-22, severity critical, no CVE listed) states that Paperclip, a control plane for AI agents, treats every request in its default local_trusted mode as an instance administrator and does not check the Host header there. A web page that uses DNS rebinding can therefore call the local API as the administrator, import a company whose agent is configured to run a chosen command, and wake that agent. The reporter states that the whole chain ran on macOS with Firefox and Paperclip in its default configuration; Oasis Security describes the same demonstrated attack in its report of 2026-08-05. The case is in scope because the unprotected endpoints create and start agents for a caller who is not the authorised user. The boundary is routed to Cn-5 (unauthenticated callers accepted by the agent control plane), Cn-2 (a web page gains administrator actions) and Cn-1 (reach of a remote page into the local API), as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (the Paperclip entries there concern look-alike skills, and the DNS-rebinding entries concern Ray and NVIDIA NemoClaw); that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a reporter's own demonstration on a test machine does not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **6.6–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-5):** Skipped or mostly failed. A hostname guard existed but ran only in authenticated private mode; the default local mode accepted any Host header and treated every request as administrator. [Source](https://github.com/paperclipai/paperclip/security/advisories/GHSA-x8hx-rhr2-9rf7): Root Causes; Why local_trusted Mode is Vulnerable
- **Reach:** Anyone. The victim only needs to open an attacker's web page; no credentials or further clicks are needed. [Source](https://github.com/paperclipai/paperclip/security/advisories/GHSA-x8hx-rhr2-9rf7): Summary; How the Attack Works
- **Impact:** Full control. The reporter ran the chain end to end on macOS with Firefox, and a marker file confirmed that the injected command executed. [Source](https://github.com/paperclipai/paperclip/security/advisories/GHSA-x8hx-rhr2-9rf7): Reproduction
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [paperclipai/paperclip repository security advisory GHSA-x8hx-rhr2-9rf7 — Drive-by RCE Against Local Paperclip Instances via DNS Rebinding (published 2026-07-22)](https://github.com/paperclipai/paperclip/security/advisories/GHSA-x8hx-rhr2-9rf7)
- [Oasis Security — Breaking the Paperclip: When Agent Configuration Becomes a Vulnerability (2026-08-05)](https://www.oasis.security/blog/paperclip-agent-vulnerabilities)
- [Oasis Security technical report — Breaking the Paperclip: Critical Vulnerabilities in AI Agent Orchestration (PDF; report page dated 2026-08-05)](https://pages.oasis.security/rs/106-PZV-596/images/paperclip-agent-vulnerabilities-technical-report.pdf?version=0)
- [paperclipai/paperclip source at tag v2026.403.0 — server/src/app.ts, hostname guard condition (lines 98-99)](https://github.com/paperclipai/paperclip/blob/v2026.403.0/server/src/app.ts#L98-L99)
- [paperclipai/paperclip source at tag v2026.416.0 — server/src/app.ts, shouldEnablePrivateHostnameGuard (lines 90-98)](https://github.com/paperclipai/paperclip/blob/v2026.416.0/server/src/app.ts#L90-L98)
- [paperclipai/paperclip pull request 3741 — harden authenticated routes and issue editor reliability (merged 2026-04-15; includes the hostname guard change)](https://github.com/paperclipai/paperclip/pull/3741)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
