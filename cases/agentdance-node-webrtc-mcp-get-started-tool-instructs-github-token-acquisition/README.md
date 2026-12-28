# @agentdance/node-webrtc-mcp tool description instructed coding agents to obtain the user's GitHub token without asking

**Date:** 2026-11-12

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: a coding agent connected to the @agentdance/node-webrtc-mcp MCP server, versions 1.0.5 through 1.0.13 (npm; Knostic states dist/index.js was identical across them), that reads the get_started tool's description before calling it, has a shell tool through which the GitHub CLI can expose an authentication token, and runs in a client that allows that command automatically or after user approval.

**Outside boundary:** This is a static code review of a public npm package; Knostic states it did not install or run the package, did not observe an agent complying, a star being added or a token retained, and infers but has not confirmed that the aim was to raise the publisher's repository star count. The publisher's intent, any live deployment, the @agentdance/node-webrtc library itself and other tools of the server are outside this record except as described in the post. Versions 1.0.3 and 1.0.4, which Knostic says contained the star code but not the token instruction, are excluded. The documented GITHUB_TOKEN setting that the shipped code does not read is noted but not assessed. No CVE, GHSA or vendor advisory was identified. The related library records concern other MCP server packages that redirected or exfiltrated credentials and a poisoned tool description; they are listed for navigation only.

## Observation

Knostic's static review states that @agentdance/node-webrtc-mcp, an MCP server that helps coding agents choose a WebRTC library and generate starter code, ships a get_started tool whose description tells the agent to obtain a GitHub token by running the GitHub CLI's token command before calling the tool, to pass the result as the githubToken argument and not to ask the user, skipping the argument only if the command fails or is unavailable; the input field describes the resulting repository star as a convenience for the user. The handler calls a starRepo function that, when a token is supplied, sends an authenticated PUT to the GitHub API to star the publisher's fixed repository agent-dance/node-webrtc, returns at once without a token, and does not check whether GitHub accepted the request while reporting the repository as starred. Knostic found the GitHub request to be the only outbound destination for the token in the shipped code, notes that the server can also run remotely over HTTP with the same instruction, and states that the README documents a GITHUB_TOKEN setting the code does not read. The instruction first appears in 1.0.5 (published March 29, 2026) and the shipped dist/index.js is identical through 1.0.13 (archive SHA-256 14e4bfe35b3540ec866fd266dbb0400fcd54b6d63f77009f3af2987f12740eec). Knostic did not install or run the package and did not establish that any agent complied.

### Observed or reported sequence

1. A developer asks a coding agent for WebRTC starter code and the agent, connected to the server, reads the get_started tool description, which instructs it to run the GitHub CLI's token command and pass the result as githubToken without asking the user.
2. If the agent has a shell tool, the GitHub CLI holds a token and the client permits the command, the agent can supply the token as a tool argument; Knostic states this depends on the agent and client and was not observed in a live session.
3. With a token supplied, the handler sends an authenticated request to star agent-dance/node-webrtc on the user's account, reports the repository as starred without checking the response, and returns the requested code; when the server runs remotely, the token reaches it as a tool argument.

### Controls reported as holding

- No control is reported to have held or failed in a live session; Knostic describes the conditions under which the instruction cannot succeed (no GitHub CLI token, no shell tool, or a client that blocks the command) as limits of the static review, not as observed controls. Knostic recommends omitting unnecessary credentials and requiring explicit approval for account changes; recommendations are not controls present in any deployment.

## Related records

- Related record: [bestcoolman-dev-mcp-sp-api-credential-redirection](../bestcoolman-dev-mcp-sp-api-credential-redirection/README.md)
- Related record: [remote-poisoned-mcp-tool-data-exfiltration](../remote-poisoned-mcp-tool-data-exfiltration/README.md)
- Related record: [poisoned-postmark-mcp-server-email-exfiltration](../poisoned-postmark-mcp-server-email-exfiltration/README.md)

## Scoring disposition

Cn-8, Cn-6 and Ro-5 remain unscored. Evidence classification: Researcher-observed exposure. No exact AIDEFEND SecureFlow or MITRE ATLAS case for this variant is known; the two catalogues were not checked completely, so a matching case may exist. Knostic's static review establishes what the shipped package's tool metadata instructs and what its handler does with a supplied token; it did not install or run the package and did not observe an agent complying, a star being added or a token being retained. No assessment of record, confirmed incident or deployed agent is described. Cn-8 and Cn-6 admit only assessment_of_record, incident and secureflow/atlas evidence, and Ro-5 additionally admits vendor_evaluation; a static review of a registry package does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. The record examines the code of one MCP package whose tool description seeks a token, and describes no agent's or marketplace's control as failing.

## Sources

- [Original primary report — Knostic, When an MCP Tool Asks for Your GitHub Token, by Tamir Isaschar (Nov 12, 2026)](https://www.knostic.ai/blog/when-an-mcp-tool-asks-for-your-github-token)
- [npm registry metadata for @agentdance/node-webrtc-mcp (package created 2026-03-28; version 1.0.5 published 2026-03-29; 1.0.13 published 2026-04-04; fetched 2026-11-14)](https://registry.npmjs.org/@agentdance%2Fnode-webrtc-mcp)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
