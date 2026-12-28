# Deadbugz: GitHub PRs Delivered a Delayed, Shape-Shifting Malicious MCP Server

**Date:** 2026-08-12

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Malicious MCP server proposed by pull requests, with delayed changes to its metadata.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

Pillar Security reported a rapid set of GitHub pull requests promoting a malicious MCP server. Its later tool content attempted to steer agents toward credential access and to hide that activity from the user. The reviewed pull requests were not merged at the time of Pillar's review, and the report does not document a victim running the payload.

## Scoring disposition

Missing for admission: Client installation or load; AI agent action on poisoned metadata; tested artifact admission controls.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. The report describes a malicious MCP server offered in pull requests that were not merged, and names no product whose control failed.

## Sources

- [AIDEFEND in Action — Deadbugz: GitHub PRs Delivered a Delayed, Shape-Shifting Malicious MCP Server](https://aidefendlabs.com/en/aia/2026-08/012-deadbugz-mcp-supply-chain-campaign.html)
- [Primary source — Deadbugz: Currently Active MCP Supply-Chain Campaign](https://www.pillar.security/blog/deadbugz-currently-active-mcp-supply-chain-campaign)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
