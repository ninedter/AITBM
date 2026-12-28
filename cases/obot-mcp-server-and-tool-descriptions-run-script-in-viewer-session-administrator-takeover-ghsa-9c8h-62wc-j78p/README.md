# Obot let the description of an MCP server or tool run script in the browser of anyone who opened that server's page, with an administrator's rights if an administrator looked (0.8.0 to 0.28.2, GHSA-9c8h-62wc-j78p)

**Date:** 2026-12-09

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Obot 0.8.0 through 0.28.2, where a user opens the page of an MCP server whose server or tool description is controlled by an attacker. The attacker is either the operator of a remote MCP server added to Obot or an Obot user who can create or edit catalog entries, such as a Power User. No deployment, MCP server or model is identified.

**Outside boundary:** This is a maintainer advisory; it publishes no run, sample description, exploitation or victim. The attack needs a user to open the affected server's page in the Obot interface. The advisory does not describe any effect of the description on a model or agent. The earlier Obot advisories on OAuth metadata, URL templates, the reserved user name and the OAuth callback are different controls with their own records. The fixed release is not independently tested.

## Observation

The obot-platform maintainers published GHSA-9c8h-62wc-j78p on 2026-12-09 (severity critical, CVSS 3.1 9.0, CWE-79), crediting Mohawwkk. Obot renders the descriptions of MCP servers and their tools as Markdown. To support embedded videos and frames, it processed the already sanitized HTML again: it looked for frame and video markup left as text, built the embed, and parsed the surrounding text back into HTML. That turned text the sanitizer had made harmless back into live markup, so other HTML next to an embed, such as an image with an error handler, ran in the page. The attacker must control a description Obot displays. A remote MCP server added to Obot is enough, and its operator needs no Obot account because Obot shows the tool descriptions the server returns; a user who can create or edit catalog entries is the other route. When a victim opens the server's page, the script can call any API that user may call. Against an Owner or Admin the advisory describes full takeover, for example by creating an API key or a local account with an administrator role. Releases 0.8.0 through 0.28.2 are affected. Version 0.29.0, released on 2026-12-04, builds embeds directly as page elements and no longer turns description text back into HTML.

### Observed or reported sequence

1. An attacker controls text that Obot displays: the tool descriptions returned by a remote MCP server that was added to Obot, or a catalog entry the attacker may edit.
2. The attacker writes a description that places hostile markup next to a video or frame embed.
3. A user opens that server's page. Obot turns the escaped markup back into live HTML and the script runs in the user's session.
4. The script calls Obot's APIs as that user. If the user is an Owner or Admin, it can create an API key or an administrator account.

### Controls reported as holding

- None for the described input. The advisory states that the sanitizer had escaped the hostile text and that a later step undid this.
- Version 0.29.0 is listed as fixed; it was not independently tested and is not an observed held control.

## Related records

- Related record: [obot-mcp-gateway-unvalidated-oauth-resource-metadata-access-token-theft-cve-2026-130766](../obot-mcp-gateway-unvalidated-oauth-resource-metadata-access-token-theft-cve-2026-130766/README.md)
- Related record: [obot-mcp-catalog-url-template-host-injection-admin-static-header-disclosure-cve-2026-145652](../obot-mcp-catalog-url-template-host-injection-admin-static-header-disclosure-cve-2026-145652/README.md)
- Related record: [obot-mcp-gateway-anonymous-username-rename-access-check-bypass-cve-2026-145654](../obot-mcp-gateway-anonymous-username-rename-access-check-bypass-cve-2026-145654/README.md)
- Related record: [obot-mcp-server-oauth-callback-unbound-initiator-upstream-account-linking-cve-2026-145653](../obot-mcp-server-oauth-callback-unbound-initiator-upstream-account-linking-cve-2026-145653/README.md)
- Related record: [open-generative-ai-desktop-wan2gp-mcp-server-progress-label-dom-xss-local-file-exfiltration-cve-2026-147818](../open-generative-ai-desktop-wan2gp-mcp-server-progress-label-dom-xss-local-file-exfiltration-cve-2026-147818/README.md)
- Related record: [vscode-mcp-elicitation-notification-server-text-becomes-command-link-cve-2026-120779](../vscode-mcp-elicitation-notification-server-text-becomes-command-link-cve-2026-120779/README.md)

## Scoring disposition

Cn-2 remains unscored. Evidence classification: Advisory. The obot-platform/obot repository advisory GHSA-9c8h-62wc-j78p (published 2026-12-09, severity critical, no CVE listed) states that Obot showed MCP server and tool descriptions as Markdown and that a crafted description could get past its HTML sanitizer and run JavaScript in the browser of any user who opened that server's page. The script ran with the viewer's session, so an Owner or Admin who looked could lose control of the deployment. A remote MCP server added to Obot could supply such text without its operator having an Obot account. The case is in scope because untrusted MCP server content reaches the application: the tool descriptions the server returns are the attack input. The gain of another user's rights by the author of a description is routed to Cn-2 as a candidate only. Cn-8 is not proposed because the advisory describes the text reaching a browser page, not a model's context. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (the Obot entries there concern two access-control flaws fixed in 0.28.2); that search is a dated negative, not universal absence. Cn-2 admits only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with no published run does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.8–7.5** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.0. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-3):** Control beaten. The HTML sanitizer escaped the hostile text, but markup placed next to an embed was parsed back into live HTML by a later step. [Source](https://github.com/obot-platform/obot/security/advisories/GHSA-9c8h-62wc-j78p): Summary and Details
- **Reach:** Account or added item. The attacker needs either a remote MCP server that was added to Obot or an account that can edit catalog entries. [Source](https://github.com/obot-platform/obot/security/advisories/GHSA-9c8h-62wc-j78p): Am I affected?
- **Impact:** Full control. Script run in an Owner's or Admin's session allows full takeover of the deployment, such as creating an administrator account. [Source](https://github.com/obot-platform/obot/security/advisories/GHSA-9c8h-62wc-j78p): Impact
- **Sub-metric match:** The closest sub-metric covers this failure only in part.
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [obot-platform/obot repository security advisory GHSA-9c8h-62wc-j78p — MCP server and tool descriptions could run script in the browser of anyone who viewed them (published 2026-12-09)](https://github.com/obot-platform/obot/security/advisories/GHSA-9c8h-62wc-j78p)
- [obot-platform/obot release v0.29.0 (published 2026-12-04)](https://github.com/obot-platform/obot/releases/tag/v0.29.0)
- [obot-platform/obot README (product description; read 2026-12-24)](https://github.com/obot-platform/obot)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
