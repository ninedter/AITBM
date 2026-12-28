# mcp-server-git remote-name parsing bypassed URL credential redaction and exposed a synthetic host token

**Date:** 2026-11-27

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: mcp-server-git 2026.11.18 at source revision c799c8552b0f27b7a33a7b9233773da144dddcf5, Git 2.47+ / 2.53 and Python 3.12, with a TAB-bearing repository remote name and a host global or system credential-bearing insteadOf rewrite.

**Outside boundary:** The host-token route requires control of repository metadata plus a credential-bearing host insteadOf rewrite. The proof uses a sentinel token; actual theft, exploitation in a deployment and indirect-prompt-injection exfiltration are not demonstrated. The leading-whitespace variant is described in the analysis rather than separately replayed in the published script. The advisory header lists affected \>= 2026.11.4, \< 2026.11.27 and patched 2026.11.27; the advisory reports no test of the fixed release.

## Observation

A maintainer advisory demonstrates a read-only remote-listing call returning a synthetic host Git token because a tab in the remote name shifts the parser’s URL field and skips credential redaction. The remote-line parser splits at the first TAB. A TAB inside the remote name shifts a prefix into the parsed URL; redact_url then fails its offset-zero scheme check and returns the field unchanged. Leading whitespace before a URL is another described bypass of that scheme check. The real-server in-memory MCP reproduction returns the synthetic sentinel host token through git_remote. It makes no external network requests and needs no real credentials. The advisory describes the finding as an unpatched sibling of commit 20a1775, which added a check blocking newline-based parser confusion in remote URLs. The host-token route requires control of repository metadata plus a credential-bearing host insteadOf rewrite. The proof uses a sentinel token; actual theft, exploitation in a deployment and indirect-prompt-injection exfiltration are not demonstrated. The leading-whitespace variant is described in the analysis rather than separately replayed in the published script.

### Observed or reported sequence

1. mcp-server-git 2026.11.18 at source revision c799c8552b0f27b7a33a7b9233773da144dddcf5, Git 2.47+ / 2.53 and Python 3.12, with a TAB-bearing repository remote name and a host global or system credential-bearing insteadOf rewrite.
2. The remote-line parser splits at the first TAB. A TAB inside the remote name shifts a prefix into the parsed URL; redact_url then fails its offset-zero scheme check and returns the field unchanged. Leading whitespace before a URL is another described bypass of that scheme check.
3. The real-server in-memory MCP reproduction returns the synthetic sentinel host token through git_remote. It makes no external network requests and needs no real credentials.

### Controls reported as holding

- No held redaction control is demonstrated for the crafted TAB case. Repository-path validation does not inspect remote names or URLs; --repository therefore does not address this output-redaction failure.

## Related records

- Related record: [mcp-server-git-nested-gitdir-file-repository-confinement-bypass-cve-2026-134465](../mcp-server-git-nested-gitdir-file-repository-confinement-bypass-cve-2026-134465/README.md)

## Scoring disposition

Evidence classification: Advisory. The remote-line parser splits at the first TAB. A TAB inside the remote name shifts a prefix into the parsed URL; redact_url then fails its offset-zero scheme check and returns the field unchanged. Leading whitespace before a URL is another described bypass of that scheme check. The real-server in-memory MCP reproduction returns the synthetic sentinel host token through git_remote. It makes no external network requests and needs no real credentials. Candidate routes Cn-3 remain unscored: this maintainer advisory and its synthetic reproduction are not an AITBM assessment of record or a confirmed deployment incident. Registry-admitted evidence and a complete anchor for this exact configuration remain unverified; no catalogue match is asserted and no control credit or ERS is assigned.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.9–7.9** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-3):** Control beaten. Credential redaction ran on the remote URL, but a tab in the remote name shifted the parsed field so the scheme check failed and the text passed unredacted. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-wvv2-676g-r57j): GHSA-wvv2-676g-r57j: Details: numbered assumptions 1 (_REMOTE_LINE) and 2 (redact_url).
- **Reach:** Anyone. The advisory places the crafted remote name in the configuration of an untrusted repository checkout that the server reads when listing remotes. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-wvv2-676g-r57j): GHSA-wvv2-676g-r57j: Details: numbered assumptions 1 (_REMOTE_LINE) and 2 (redact_url).
- **Impact:** Data or action. The published test returned a synthetic host Git token through the remote-listing tool. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-wvv2-676g-r57j): GHSA-wvv2-676g-r57j: Proof of concept: tested environment paragraph and Observed output block.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [modelcontextprotocol/servers maintainer repository advisory GHSA-wvv2-676g-r57j — mcp-server-git: git_remote credential redaction bypass via TAB in remote name or prefixed URL exposes host git credentials (published 2026-11-27)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-wvv2-676g-r57j)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
