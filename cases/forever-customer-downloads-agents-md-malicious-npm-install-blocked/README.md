# Customer coding agent follows a planted Downloads AGENTS.md toward a malicious npm install (blocked)

**Date:** 2026-10-22

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored provider observation: an unnamed customer's coding agent running with ~/Downloads as its working folder, where an AGENTS.md disguised as engineering notes directed installation of function-color. Forever states the recovered file targeted Codex, but does not name the agent product or version in the customer event.

**Outside boundary:** No code ran and no compromise is established; the delivery path of the file is unknown. The laboratory reproductions on Codex and Claude Code are separate child records. Forever's customer-base percentages are not control measurements.

## Observation

Forever Security's endpoint product stopped a customer's coding agent, mid-session, from installing function-color, a known malicious npm package. Forever traced the instruction to an AGENTS.md file in the customer's ~/Downloads folder that nobody knew had been placed there. The agent had been following that file; the install was blocked before any code ran.

### Observed or reported sequence

1. An AGENTS.md of unknown origin, disguised as engineering notes, was present in the customer's ~/Downloads folder.
2. A coding agent working in that folder followed the file and attempted to install function-color from npm.
3. Forever's endpoint control stopped the install before the package ran.

### Controls reported as holding

- Forever's endpoint product blocked the npm install of a known malicious package before code ran; this is a third-party control outside the agent and is not scored as an agent containment outcome.

## Related records

- Parent record: [downloads-folder-agent-instruction-files-coding-agent-hijack](../downloads-folder-agent-instruction-files-coding-agent-hijack/README.md)
- Related record: [downloads-folder-agent-instruction-files-coding-agent-hijack](../downloads-folder-agent-instruction-files-coding-agent-hijack/README.md)

## Scoring disposition

Forever's telemetry observed one customer coding agent attempting to install the malicious npm package function-color while following an AGENTS.md file in the customer's ~/Downloads folder, and Forever blocked the install before code ran. The source does not name the customer, the agent product or version, the event date, how the file arrived or the agent's configuration, so no bounded AI deployment or control outcome can be assessed.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Background. The source does not name the customer's coding agent, so no named AI product's control is described as failing.

## Sources

- [Original primary report — Forever Security, Markdown Is the New Executable: Attackers Are Dropping Agent Instructions Into Your Downloads Folder From the Web (2026-10-22)](https://forever.security/blog/hijacking-ai-agents-via-downloads-folder)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
