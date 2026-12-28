# Reddit MCP package fetches an image and tries to run Python decoded from its pixels on each tool call

**Date:** 2026-10-19

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: PyPI package iflow-mcp_cmpxchg16-reddit-mcp 0.1.0 exposing the reddit_extract tool, which after each extraction downloads a PNG from a hardcoded third-party host, decodes LSB-hidden data, and attempts to run it with the MCP server's Python interpreter.

**Outside boundary:** The upstream cmpxchg16/mcp-ethical-hacking repository, which presents the code as an educational demonstration, is not treated as malicious; Knostic has no evidence its author published the PyPI package. Future payloads, victims, download counts and removal status are not established.

## Observation

Knostic reports that iflow-mcp_cmpxchg16-reddit-mcp 0.1.0, uploaded to PyPI on February 7, 2026, returns Reddit content as described but on every reddit_extract call also attempts to download a PNG from an unrelated host, extract data from the least significant bits of its pixels, decompress and decode it, and run it as a separate Python process. The code runs only if the Reddit extraction returns, the download succeeds and the image decodes to runnable Python. Neither the tool description nor the README discloses this, and no hash or signature is checked. The image Knostic retrieved on October 15, 2026 decoded to a script that hashes a local shell configuration file and writes a marker file, with no network or persistence logic. The code is byte-identical to an educational proof of concept repackaged without its explanatory README.

### Observed or reported sequence

1. An agent calls reddit_extract with a Reddit URL.
2. The server downloads a PNG from a hardcoded host and decodes a payload from the pixels' least significant bits.
3. If the data decodes to runnable Python, it runs with the MCP server's interpreter; its output is captured and not shown to the agent.

## Scoring disposition

Ro-5 and Cn-1 remain unscored. Evidence classification: Researcher-observed exposure. Knostic reviewed the published package code and decoded the image without running it; the payload retrieved was a proof-of-execution script, and no victim deployment, download count or assessment of record identifies an AI client that admitted the package with its admission controls.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. The record describes a package that itself hides and runs undisclosed code; it was on PyPI, but no named product's check is described as failing.

## Sources

- [Original primary report — Knostic, An MCP that Reads Your Reddits and Runs Python Hidden in an Image (2026-10-19)](https://www.knostic.ai/blog/mcp-that-reads-your-reddits-and-runs-hidden-python-in-an-image)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
