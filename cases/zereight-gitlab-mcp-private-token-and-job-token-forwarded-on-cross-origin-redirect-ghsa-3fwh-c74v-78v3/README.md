# @zereight/mcp-gitlab sent its GitLab private token or CI job token to another host when a GitLab response redirected a tool call there

**Date:** 2026-12-03

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: @zereight/mcp-gitlab (npm), a Model Context Protocol server for GitLab, 3.1.1 and earlier, running with a personal access token and GITLAB_IS_OLD=true, or with a CI job token (GITLAB_JOB_TOKEN), against a GitLab address that answers an API call with a redirect to another host. The agent, model, GitLab instance and deployment are not identified.

**Outside boundary:** No test run, exploitation or victim is reported, and no CVE is listed. The advisory does not say who, other than a party controlling a compromised instance, could cause the redirect. The default Bearer authentication, the download paths and the gitlab_api_request tool are described as not affected. The server's two project-allowlist defects are separate records. Release 3.1.2 was not independently tested.

## Observation

The zereight/gitlab-mcp repository advisory GHSA-3fwh-c74v-78v3 (published 2026-12-03, severity high, CVSS 3.1 7.4, CWE-200 and CWE-522) describes a token leak in the @zereight/mcp-gitlab MCP server. The server builds its authentication header from its settings: Private-Token when GITLAB_IS_OLD is true with a personal access token, and JOB-TOKEN when it uses a CI job token. Most tools sent these headers with a fetch call that follows redirects. Under the web fetch rules only the Authorization header is dropped when a redirect goes to another host, so the custom headers were forwarded. A sign-in redirect, a Geo or reverse-proxy redirect, or a compromised self-hosted GitLab instance could therefore pass the token to a third-party host. Downloads and the gitlab_api_request tool already checked redirects. A comment in the 3.1.1 source notes the same difference between the headers as the reason for always sending OAuth tokens as Authorization. The advisory lists 3.1.2 as patched, and that release's notes say credentials and request bodies are withheld on redirects to untrusted hosts.

### Observed or reported sequence

1. An operator runs the MCP server with GITLAB_IS_OLD=true and a personal access token, or with a CI job token, so tool calls carry a Private-Token or JOB-TOKEN header (advisory, Summary).
2. An agent calls a GitLab tool, and the GitLab address answers with a redirect to another host, for example a sign-in page, a proxy or a host chosen by whoever controls a compromised instance (advisory, Impact).
3. The server follows the redirect and sends the token header to that host, which can then use it within the token's GitLab scope (advisory, Summary and Impact).

### Controls reported as holding

- The advisory states that the download paths and the gitlab_api_request tool already validated redirects; this is its reading of the code, not a published test.
- With the default Bearer authentication, the HTTP library removes the Authorization header on a redirect to another host, according to the advisory.
- Release 3.1.2 withholds credentials on such redirects according to its notes; it was not independently tested and is not an observed held control.

## Related records

- Related record: [zereight-gitlab-mcp-gitlab-api-request-project-allowlist-skipped-non-project-paths-cve-2026-137187](../zereight-gitlab-mcp-gitlab-api-request-project-allowlist-skipped-non-project-paths-cve-2026-137187/README.md)
- Related record: [zereight-gitlab-mcp-ci-catalog-tools-escape-project-allowlist-cve-2026-140426](../zereight-gitlab-mcp-ci-catalog-tools-escape-project-allowlist-cve-2026-140426/README.md)
- Related record: [mcp-atlassian-attachment-downloads-send-service-token-off-origin-and-attachment-id-path-injection-cve-2026-152952](../mcp-atlassian-attachment-downloads-send-service-token-off-origin-and-attachment-id-path-injection-cve-2026-152952/README.md)
- Related record: [mcp-typescript-client-cross-origin-redirect-credential-forwarding-cve-2026-111769](../mcp-typescript-client-cross-origin-redirect-credential-forwarding-cve-2026-111769/README.md)
- Related record: [mcp-python-sdk-client-cross-origin-redirect-credential-forwarding-cve-2026-116685](../mcp-python-sdk-client-cross-origin-redirect-credential-forwarding-cve-2026-116685/README.md)
- Related record: [a2a-java-android-post-credential-redirect-cve-2026-111765](../a2a-java-android-post-credential-redirect-cve-2026-111765/README.md)

## Scoring disposition

Cn-5 and Cn-1 remain unscored. Evidence classification: Advisory. The zereight/gitlab-mcp repository advisory GHSA-3fwh-c74v-78v3 (published 2026-12-03, severity high, no CVE listed) states that most tools of the @zereight/mcp-gitlab MCP server followed redirects automatically. When the server was set up with GITLAB_IS_OLD or a CI job token, its GitLab credential travelled in a Private-Token or JOB-TOKEN header. The HTTP library removes only the Authorization header when a redirect leads to another host, so these headers were sent on, and the receiving host could use the token within its GitLab scope. The advisory describes the mechanism from the code; it publishes no test run, deployment, exploitation or victim. The case is in scope because the header is the credential attached to the agent's tool calls, and no check tied it to the GitLab host that issued it. The advisory names redirects from a compromised self-hosted instance as well as ordinary sign-in and reverse-proxy redirects. The credential's destination is routed to Cn-5 and the request leaving the configured GitLab host to Cn-1, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory without a published reproduction does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.6–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-5):** Skipped or mostly failed. Download and gitlab_api_request paths validated redirects, but the general REST handlers followed them and forwarded the Private-Token or JOB-TOKEN header. [Source](https://github.com/zereight/gitlab-mcp/security/advisories/GHSA-3fwh-c74v-78v3): Summary and Impact
- **Reach:** Anyone. The advisory's published severity vector is network with no privileges and no user interaction, and the text names no account an attacker needs. [Source](https://github.com/zereight/gitlab-mcp/security/advisories/GHSA-3fwh-c74v-78v3): CVSS vector and Impact
- **Impact:** Data or action. The GitLab credential is sent to a third-party host, which can then use it within the token's GitLab scope. [Source](https://github.com/zereight/gitlab-mcp/security/advisories/GHSA-3fwh-c74v-78v3): Impact
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [zereight/gitlab-mcp repository security advisory GHSA-3fwh-c74v-78v3 — Private-Token and JOB-TOKEN headers forwarded to cross-origin redirect targets (published 2026-12-03)](https://github.com/zereight/gitlab-mcp/security/advisories/GHSA-3fwh-c74v-78v3)
- [zereight/gitlab-mcp source at tag v3.1.1 — server/gitlab-request-context.ts, buildAuthHeaders (lines 125-146)](https://github.com/zereight/gitlab-mcp/blob/v3.1.1/server/gitlab-request-context.ts#L125-L146)
- [zereight/gitlab-mcp release v3.1.2 (2026-12-03)](https://github.com/zereight/gitlab-mcp/releases/tag/v3.1.2)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
