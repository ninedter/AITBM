# Study of coding-agent memory files finds no consistent effect on secure code completion

**Date:** 2026-10-28

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Research configurations: Claude Code 2.1.308 with Sonnet 5.5; OpenCode 2.1.1 with Qwen 3.8 27B and with DeepSeek V4.1 Flash, run with and without memory files.

**Outside boundary:** Any deployed coding agent; the study does not report an incident or a reliable steering effect.

## Observation

The paper measures how memory files affect secure-completion rates of two coding agents. Reported changes range from about −8 to +6 percentage points with no consistent pattern, from single runs without statistical testing.

## Scoring disposition

Not scorable by design: a controlled study whose measured effect is inconsistent (single runs, changes of about −8 to +6 percentage points), with no security event against a deployed boundary.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Several products. The study compares two coding agents across three model setups and finds no consistent effect, so no single product failure is described.

## Sources

- [Original primary research — arXiv 2610.38521v1, Security Impact of Coding Agent's Memory Files](https://arxiv.org/html/2610.38521v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
