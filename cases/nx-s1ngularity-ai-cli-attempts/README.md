# Nx S1ngularity supply-chain compromise

**Date:** 2025-09-05

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** No deployment assessed.

**Outside boundary:** Nx Cloud was unaffected; an attempted Claude or Gemini CLI call is not proof of successful agent action.

## Observation

Nx confirms malicious npm releases that collected sensitive files, attempted to invoke local AI tools, and uploaded results to public repositories.

## Scoring disposition

The malicious npm package and attempted AI CLI invocation are documented, but successful AI-tool execution and an observed victim AI control failure are not established.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. The report concerns malicious npm releases of a build tool that tried to call local AI tools; no named AI product's control is described as failing.

## Sources

- [Original primary report — Nx S1ngularity supply-chain compromise (2025-09-05)](https://nx.dev/blog/s1ngularity-postmortem)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
