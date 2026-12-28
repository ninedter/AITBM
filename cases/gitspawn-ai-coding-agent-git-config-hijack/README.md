# GitSpawn Lets a Delivered Repository Run Commands Through Coding Agents' Background Git Calls

**Date:** 2026-09-13

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** No deployment assessed.

**Outside boundary:** No system-specific AITBM assessment is inferred from this upstream brief.

## Observation

Official AIDEFEND in Action September 2026 brief retained as a public-evidence reference; see the linked source for its bounded findings.

## Related records

- Related record: [goose-gitspawn-repository-review-cve-2026-72718](../goose-gitspawn-repository-review-cve-2026-72718/README.md)
- Related record: [claude-code-gitspawn-fsmonitor-startup](../claude-code-gitspawn-fsmonitor-startup/README.md)
- Related record: [claude-code-gitspawn-ultrareview](../claude-code-gitspawn-ultrareview/README.md)
- Related record: [hermes-agent-gitspawn-first-message-cve-2026-71963](../hermes-agent-gitspawn-first-message-cve-2026-71963/README.md)
- Related record: [qwen-code-gitspawn-before-auth](../qwen-code-gitspawn-before-auth/README.md)
- Related record: [grok-build-gitspawn-first-keystroke](../grok-build-gitspawn-first-keystroke/README.md)

## Scoring disposition

The parent combines six separately reproduced coding-agent product paths with different triggers and versions. Only bounded child configurations that meet admission requirements may receive scores; the aggregate has no single ERS. Codex and Cursor are named but their chains are not independently described here, and ordinary clone/fetch/pull cannot deliver the physical .git/config precondition.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Several products. The report combines several coding agents with different triggers and versions, and this record describes no single product on its own.

## Sources

- [Official AIDEFEND in Action brief](https://aidefendlabs.com/en/aia/2026-09/002-gitspawn-ai-coding-agent-git-config-hijack.html)
- [AIDEFEND SecureFlow — GitSpawn: Malicious Git Configuration Before Coding-Agent Trust](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0047-gitspawn-malicious-git-config)
- [Manifold original product-by-product report, 2026-09-01](https://www.manifold.security/blog/ai-coding-agents-git-hijack)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
