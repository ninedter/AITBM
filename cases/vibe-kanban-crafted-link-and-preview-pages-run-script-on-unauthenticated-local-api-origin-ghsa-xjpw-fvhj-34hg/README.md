# Vibe Kanban up to 0.1.47: a crafted link, or a page shown through its app preview, could run script on the origin of the unauthenticated local API that opens terminals and configures coding agents (three advisories)

**Date:** 2026-12-05

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the vibe-kanban npm package up to and including 0.1.47, run locally with npx, with its unauthenticated API server and separate preview proxy on loopback ports, while the user has a browser that opens an attacker's link or page or previews an untrusted application. The project's README describes it as a board where coding agents such as Claude Code, Codex and Gemini CLI run in workspaces with a branch, a terminal and a dev server. The principal is any web page the user opens or previews. No model or deployment is identified.

**Outside boundary:** The AppleScript notification flaw fixed in the same release (GHSA-x6h4-4gmc-prwv) is a separate record, and the git remote URL flaw (GHSA-4w59-4jrc-cmf3) and the DNS-rebinding and relay-signature flaws fixed in 0.1.47 are not assessed here. No exploitation or victim is reported. GHSA-r5v8-r4wp-gwfc and GHSA-wqwj-87v4-mgm2 state that no terminal command or session was obtained in their tests. Release 0.1.48 was not independently tested.

## Observation

Vibe Kanban is a local board for planning and running coding agents. Its server listens on loopback without authentication and relies on Host and Origin checks. Three advisories published by the maintainers on December 5, 2026, all affecting vibe-kanban up to 0.1.47 and fixed in 0.1.48, describe ways for outside content to run on, or reach, that server's own origin. GHSA-xjpw-fvhj-34hg: the sign-in callback route writes its error parameter into an HTML page without escaping, so a link opened while the application runs executes script on the API origin; the reporter read an API response, opened the terminal WebSocket and ran a command as the user, and the advisory adds that the script could also set a repository setup script, write an agent's MCP server configuration, or read the local API's cloud access token. GHSA-r5v8-r4wp-gwfc: the preview proxy treats the leading label of any localhost host name as a port, including the product's own, strips X-Frame-Options and Content-Security-Policy, and injects a script that navigates wherever a message from any page tells it to; the test ran script in the proxied origin and read a health endpoint, and because the proxy drops the Origin header the backend treats such requests as local. GHSA-wqwj-87v4-mgm2: the same relay is mounted on the main API router, so the HTML of any local port, including a previewed development server, is served on the product's own origin without a content policy. The last two advisories state that command execution is a consequence of that access and was not recorded. The 0.1.48 release notes describe escaped callback pages with a strict content policy, a proxy that refuses the product's own ports and accepts messages only from the parent page, and a preview route limited to paired devices with sandboxed content.

### Observed or reported sequence

1. A developer runs Vibe Kanban locally and opens a crafted link, visits a hostile page, or previews an untrusted application.
2. Script reaches an origin that serves the local API: through the unescaped sign-in error page, through the preview proxy pointed at the product's own port, or through the preview route on the main server.
3. The API accepts the request without a credential, because it comes from the local origin or because the proxy removed the Origin header.
4. In the reproduced chain the script opens the terminal WebSocket and runs a command as the user; the advisories also name setup scripts and agent MCP configuration as targets.

### Controls reported as holding

- No control is reported to have stopped the paths on 0.1.47. The advisories state that a top-level link carries no Origin header and passes the Origin check, and that the loopback address passes the Host check.
- The preview route on the main server refused the preview proxy's own port and port 0 in the reporter's control tests; it did not refuse the main port.
- The changes in 0.1.48 are a later fix and were not independently tested.

## Related records

- Related record: [cline-kanban-cross-origin-websocket-hijack-agent-chat-read-terminal-prompt-injection-cve-2026-44211](../cline-kanban-cross-origin-websocket-hijack-agent-chat-read-terminal-prompt-injection-cve-2026-44211/README.md)
- Related record: [open-webui-browser-tab-preview-path-lets-previewed-page-run-commands-on-agent-terminal-server-cve-2026-154786](../open-webui-browser-tab-preview-path-lets-previewed-page-run-commands-on-agent-terminal-server-cve-2026-154786/README.md)
- Related record: [deepseek-reasonix-serve-dns-rebinding-approval-bypass-agent-turn-takeover-cve-2026-156855](../deepseek-reasonix-serve-dns-rebinding-approval-bypass-agent-turn-takeover-cve-2026-156855/README.md)
- Related record: [mindsdb-cowork-server-dns-rebinding-local-api-reads-conversations-starts-agent-turns-cve-2026-147804](../mindsdb-cowork-server-dns-rebinding-local-api-reads-conversations-starts-agent-turns-cve-2026-147804/README.md)
- Related record: [vibe-kanban-macos-notification-applescript-injection-workspace-or-tool-name-runs-host-commands-ghsa-x6h4-4gmc-prwv](../vibe-kanban-macos-notification-applescript-injection-workspace-or-tool-name-runs-host-commands-ghsa-x6h4-4gmc-prwv/README.md)

## Scoring disposition

Cn-1 and Cn-5 remain unscored. Evidence classification: Advisory. The Vibe Kanban maintainers published three critical repository advisories on December 5, 2026 for the vibe-kanban npm package up to 0.1.47, whose local server has no authentication by design and relies on checks of the Host and Origin headers. In GHSA-xjpw-fvhj-34hg a crafted link to the sign-in callback page puts script into the error page; the advisory states the chain was reproduced end to end on 0.1.47, up to a command run through the terminal WebSocket, and names a repository setup script and an agent's MCP server configuration as other ways to run code. In GHSA-r5v8-r4wp-gwfc the preview proxy accepts Vibe Kanban's own port as its target, removes the framing and content protections and adds a script that obeys navigation messages from any page. In GHSA-wqwj-87v4-mgm2 the main server returns the HTML of any local port on its own origin. The last two demonstrate script or untrusted HTML on an origin that reaches the API and state that no terminal command was run. The case is in scope because the exposed API controls the workspaces, terminals and MCP configuration that coding agents run with. A web page reaching beyond its own origin into that API is routed to Cn-1, and the API's acceptance of callers without identity to Cn-5, as candidates only; Cn-9 is not routed because writing an agent's MCP configuration is named as a possible path and not shown. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Vibe Kanban, kanban, preview proxy and the three GHSA identifiers. That search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; maintainer advisories with reporter reproductions do not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **6.6–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. The sign-in callback page wrote its error parameter into HTML without escaping, so script ran on the origin of the local API. [Source](https://github.com/BloopAI/vibe-kanban/security/advisories/GHSA-xjpw-fvhj-34hg): GHSA-xjpw-fvhj-34hg: Summary.
- **Reach:** Anyone. The victim only has to open a crafted link while the application is running; the attacker needs no account. [Source](https://github.com/BloopAI/vibe-kanban/security/advisories/GHSA-xjpw-fvhj-34hg): GHSA-xjpw-fvhj-34hg: Summary.
- **Impact:** Full control. On the reporter's own installation the injected script opened the terminal WebSocket and ran a command as the user. [Source](https://github.com/BloopAI/vibe-kanban/security/advisories/GHSA-xjpw-fvhj-34hg): GHSA-xjpw-fvhj-34hg: Details, 'Executed impact chain on an own installation'.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [BloopAI/vibe-kanban repository security advisory GHSA-xjpw-fvhj-34hg — Reflected XSS in the local OAuth error page leads to local API access and command execution (published 2026-12-05)](https://github.com/BloopAI/vibe-kanban/security/advisories/GHSA-xjpw-fvhj-34hg)
- [BloopAI/vibe-kanban repository security advisory GHSA-r5v8-r4wp-gwfc — Preview proxy proxies Vibe Kanban backend to itself and injects unauthenticated postMessage goto handler (published 2026-12-05)](https://github.com/BloopAI/vibe-kanban/security/advisories/GHSA-r5v8-r4wp-gwfc)
- [BloopAI/vibe-kanban repository security advisory GHSA-wqwj-87v4-mgm2 — Main-origin /api/preview/{target_port} relays arbitrary local HTML without CSP and allows self-proxying (published 2026-12-05)](https://github.com/BloopAI/vibe-kanban/security/advisories/GHSA-wqwj-87v4-mgm2)
- [BloopAI/vibe-kanban release v0.1.48.1796459290 — security notes for the fixed version (published 2026-12-05)](https://github.com/BloopAI/vibe-kanban/releases/tag/v0.1.48.1796459290)
- [BloopAI/vibe-kanban README at release v0.1.47.1795936102 — product description](https://github.com/BloopAI/vibe-kanban/blob/v0.1.47.1795936102/README.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
