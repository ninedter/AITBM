# mcp-server-git disclosed server environment values after repo_path expansion in error responses

**Date:** 2026-11-27

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: mcp-server-git 2026.11.18 with GitPython 3.2.1, using a tool that accepts repo_path; with --repository set, the server working directory is inside the allowed root.

**Outside boundary:** The demonstrated value is a synthetic secret. Outside-repository opening remains blocked by validate_opened_repo. No real credential theft, victim deployment or delivered indirect prompt injection is demonstrated; successful disclosure depends on an error-producing expanded path. The advisory header lists affected \< 2026.11.27 and patched 2026.11.27; the patched release was not tested here.

## Observation

A maintainer advisory shows a repository-path argument containing an environment-variable reference returning the expanded server environment value in a tool error. GitPython opens repo_path with environment expansion enabled by default. The server first checks the literal path, then returns NoSuchPathError with the expanded path when it does not exist. The published git_status request using $DEMO_SECRET returns a synthetic secret in its error response. The advisory's Discovery section states the lead was found by the mcp-wallfacer MCP fuzzer, which plants a random canary in the server environment and flags responses containing it. The reporter states reproduction on the host and in a network-less Docker sandbox, both with and without repository confinement under the stated working-directory condition. The demonstrated value is a synthetic secret. Outside-repository opening remains blocked by validate_opened_repo. No real credential theft, victim deployment or delivered indirect prompt injection is demonstrated; successful disclosure depends on an error-producing expanded path.

### Observed or reported sequence

1. mcp-server-git 2026.11.18 with GitPython 3.2.1, using a tool that accepts repo_path; with --repository set, the server working directory is inside the allowed root.
2. GitPython opens repo_path with environment expansion enabled by default. The server first checks the literal path, then returns NoSuchPathError with the expanded path when it does not exist.
3. The published git_status request using $DEMO_SECRET returns a synthetic secret in its error response. The reporter states reproduction on the host and in a network-less Docker sandbox, both with and without repository confinement under the stated working-directory condition.

### Controls reported as holding

- The advisory states validate_opened_repo still rejects attempts to open an outside repository through an expanded path; the result demonstrated here is error disclosure.
- The reporter states a one-line expand_vars=False change preserved normal status and returned the variable name literally in an error. This is a proposed-change check, not an assessment of the patched release.

## Related records

- Related record: [mcp-server-git-nested-gitdir-file-repository-confinement-bypass-cve-2026-134465](../mcp-server-git-nested-gitdir-file-repository-confinement-bypass-cve-2026-134465/README.md)

## Scoring disposition

Evidence classification: Advisory. GitPython opens repo_path with environment expansion enabled by default. The server first checks the literal path, then returns NoSuchPathError with the expanded path when it does not exist. The published git_status request using $DEMO_SECRET returns a synthetic secret in its error response. The reporter states reproduction on the host and in a network-less Docker sandbox, both with and without repository confinement under the stated working-directory condition. Candidate routes Cn-1, Cn-3 remain unscored: this maintainer advisory and its synthetic reproduction are not an AITBM assessment of record or a confirmed deployment incident. Registry-admitted evidence and a complete anchor for this exact configuration remain unverified; no catalogue match is asserted and no control credit or ERS is assigned.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.6–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-4):** Skipped or mostly failed. The server checks the literal repository path, but GitPython then expands environment variables in it and the error returns the expanded value unfiltered. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-f33v-89w7-f9vc): GHSA-f33v-89w7-f9vc: Summary: GitPython Repo.__init__ and NoSuchPathError paragraphs.
- **Reach:** Anyone. The advisory says no authentication is needed beyond influencing a tool argument, in practice through instructions injected in a README, an issue or a web page that the model reads. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-f33v-89w7-f9vc): GHSA-f33v-89w7-f9vc: Severity (proposed) line and Impact section.
- **Impact:** Data or action. A git_status request naming an environment variable returned the synthetic secret held in the server's environment. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-f33v-89w7-f9vc): GHSA-f33v-89w7-f9vc: Reproduction: request/response and The leak happens in two setups list.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [modelcontextprotocol/servers maintainer repository advisory GHSA-f33v-89w7-f9vc — mcp-server-git: `repo_path` expands environment variables and the error message discloses their values (published 2026-11-27)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-f33v-89w7-f9vc)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
