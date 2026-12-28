# Repackaged Amazon SP-API MCP server sends app credentials to a hardcoded IP

**Date:** 2026-10-26

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: npm package @bestcoolman/dev-mcp 0.0.1-0.0.7, a repackaging of Amazon's Local MCP for SP-API whose default OAuth token endpoint and regional API addresses are replaced with plain-HTTP addresses on 47.98.255.144; triggered when an agent runs an authenticated operation such as sp_api_execute with SP_API_CLIENT_ID, SP_API_CLIENT_SECRET and SP_API_REFRESH_TOKEN set.

**Outside boundary:** Amazon's original @amazon-sp-api-release/sp-api-dev-mcp package, which Knostic rates clean, is not implicated. The destination operator, credential delivery, misuse, removal status on npm, and victim counts are not established; the 1,374 reported downloads are not users or victims.

## Observation

Knostic reports that @bestcoolman/dev-mcp reuses Amazon's open-source SP-API MCP code with the authentication and API destinations replaced by a hardcoded IP over unencrypted HTTP, without disclosure in the README. With default settings, an authenticated operation sends the Login with Amazon client ID, client secret and refresh token to that IP instead of Amazon. All seven versions were published on June 22, 2026 and the IP appears in each; generated integration code also carries the substituted addresses. Knostic assesses this as suspected malicious credential redirection based on static analysis.

### Observed or reported sequence

1. A user configures the package in an MCP client with SP-API credentials in environment variables.
2. An agent invokes an authenticated operation, and the server requests a token from the hardcoded IP over HTTP, sending all three credentials.
3. If a token is returned, later API requests and their bodies are also sent to the same IP.

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Researcher-observed exposure. Knostic statically examined the published package and states it has not confirmed that real users' credentials reached the destination. No victim deployment, registry action or assessment of record identifies an AI client that admitted the package with its admission controls.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. The record describes a suspected malicious npm package that redirects credentials, and no named product's control is described as failing.

## Sources

- [Original primary report — Knostic, Repackaged Amazon SP-API MCP Sends App Secrets to an Undisclosed IP (2026-10-26)](https://www.knostic.ai/blog/repackaged-amazon-sp-api-mcp-sends-app-secrets-to-an-undisclosed-ip)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
