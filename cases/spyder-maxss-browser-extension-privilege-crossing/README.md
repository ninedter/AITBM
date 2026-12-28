# Spyder and MaXSS Let Ordinary Webpages Inherit AI Extension Privileges

**Date:** 2026-08-25

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** No deployment assessed.

**Outside boundary:** All deployment-specific scoring inputs. The cited source is retained as research context; this record assigns no AIDEFEND control mappings.

## Observation

Forever Security Research described separate vulnerabilities in Sider and MaxAI browser extensions. One used a synthetic browser gesture and embedded Gemini view; the other passed a forged page message into a privileged background bridge. The two flaws sit in different products and use different mechanisms, so this record does not score them as a single system.

## Related records

- Related record: [sider-spyder-cross-origin-synthetic-gesture](../sider-spyder-cross-origin-synthetic-gesture/README.md)
- Related record: [maxai-maxss-privileged-browser-api-bridge](../maxai-maxss-privileged-browser-api-bridge/README.md)

## Scoring disposition

The combined item describes two different browser extensions and two unrelated privilege paths. Each path has its own product-specific record: the Sider record is scored and the MaxAI record is retained unscored; the parent retains the source synthesis without an aggregate ERS.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Several products. The record combines two different browser extensions, Sider and MaxAI, with separate flaws, so it does not describe one product's failure.

## Sources

- [AIDEFEND in Action — Spyder and MaXSS Let Ordinary Webpages Inherit AI Extension Privileges](https://aidefendlabs.com/en/aia/2026-08/025-spyder-maxss-browser-extension-privilege-crossing.html)
- [Primary source — MaXSS & Spyder: How two Chrome extensions allow websites to compromise over 10 million browsers (Gal Weizman and Gal Bashan, Forever Security Research, 2026-06-10; this address redirects to forever.security)](https://rebora.io/blog/spyder-and-maxss-chrome-extension-vulnerabilities-put-millions-at-risk/)
- [AIDEFEND SecureFlow — MaXSS: MaxAI Generic Background API Bridge to UXSS](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0042-maxss-maxai-background-api-bridge)
- [AIDEFEND SecureFlow — Spyder: Sider Cross-Origin Synthetic-Gesture Attack](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0041-spyder-sider-cross-origin-gesture)
- [Original researcher — Sider Spyder path](https://forever.security/blog/spyder-vulnerability-in-chrome-extension-leads-to-uxsg)
- [Original researcher — MaxAI MaXSS path](https://forever.security/blog/maxss-vulnerability-in-chrome-extension-leads-to-uxss)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
