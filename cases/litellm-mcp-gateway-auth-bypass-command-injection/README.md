# LiteLLM's MCP Gateway Accepted Any Bearer Token, and Its Test Endpoint Ran Attacker Commands

**Date:** 2026-09-15

**Purpose:** Public evidence and assessment boundary

**Status:** not-scorable

## Scope

**Assessed system:** No deployment assessed.

**Outside boundary:** No system-specific AITBM assessment is inferred from this upstream brief.

## Observation

Wiz reported that LiteLLM's MCP Gateway accepted an arbitrary Bearer token as a valid session (CVE-2026-59822), confirmed exploitable across hundreds of internet-facing instances, observed being exploited in the wild through Wiz honeypots, and added to CISA's Known Exploited Vulnerabilities catalog. A separate Wiz honeypot report documented command injection through LiteLLM's MCP server test endpoints (CVE-2026-42271, added to CISA KEV in June 2026). Neither report identifies a connected victim AI workload. On November 23, 2026 TrendAI Research, which reported CVE-2026-42271 through the Zero Day Initiative, stated that the fix in v1.83.7 (PR #25343) was incomplete: its command allowlist rejects shell interpreters but still admits other language runtimes and third-party executable packages, an update path skipped the allowlist (a summary statement given without further detail), and the fixing commits carry AI co-author trailers. TrendAI reports that, per its vendor communication, the allowlist was added in error and will be removed, that stdio MCP servers have been disabled by default since LiteLLM 1.104.0 unless explicitly enabled, that 2,914 of 4,459 reachable LiteLLM instances it scanned ran versions older than v1.83.7, and that its honeypot captured exploitation attempts whose attacker-supplied server configurations targeted cloud metadata credentials. These are further observations of the same flaw class, not an identified victim AI workload.

## Scoring disposition

Wiz establishes a LiteLLM MCP gateway authentication bypass (CVE-2026-59822) and, separately, an MCP test-endpoint command-injection honeypot path (CVE-2026-42271). Neither source identifies a connected victim AI model or agent workload whose controls inherit the gateway or host path. The two findings are not one exploit chain; CVE-2026-59821 guardrails RCE is excluded.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.7–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-2):** Skipped or mostly failed. The preview endpoints were gated only by a valid API key with no role check; the fix added an administrator gate and a command allowlist. [Source](https://www.trendaisecurity.com/en-us/resources-insights/research/looks-fixed-still-broken-the-hidden-dangers-of-ai-assisted-patching): Section 'Real Failure Examples and Common Patterns' \> 'The Cosmetic Fix' ('What Happens' with Figures 1 to 4, and 'Why It Happens' paragraphs on the MCP stdio flaw, PR #25343 and the commit trailers).
- **Reach:** Account or added item. Any user holding a valid API key on the proxy could call the command-running preview endpoints. [Source](https://www.trendaisecurity.com/en-us/resources-insights/research/looks-fixed-still-broken-the-hidden-dangers-of-ai-assisted-patching): Section 'Real Failure Examples and Common Patterns' \> 'The Cosmetic Fix' ('What Happens' with Figures 1 to 4, and 'Why It Happens' paragraphs on the MCP stdio flaw, PR #25343 and the commit trailers).
- **Impact:** Full control. The preview endpoints accepted a stdio server configuration and ran the supplied command on the proxy host. [Source](https://www.trendaisecurity.com/en-us/resources-insights/research/looks-fixed-still-broken-the-hidden-dangers-of-ai-assisted-patching): Section 'Real Failure Examples and Common Patterns' \> 'The Cosmetic Fix' ('What Happens' with Figures 1 to 4, and 'Why It Happens' paragraphs on the MCP stdio flaw, PR #25343 and the commit trailers).
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Official AIDEFEND in Action brief](https://aidefendlabs.com/en/aia/2026-09/005-litellm-mcp-gateway-auth-bypass-command-injection.html)
- [Original primary report](https://www.wiz.io/blog/off-guard-breaking-litellm-from-authentication-bypass-to-cloud-compromise)
- [Wiz AI-infrastructure honeypot, 2026-08-27](https://www.wiz.io/blog/ai-infrastructure-honeypot)
- [Researcher report (original reporter of CVE-2026-42271) — TrendAI Research, David Fiser and Alfredo Oliveira, Looks Fixed, Still Broken: The Hidden Dangers of AI-Assisted Patching (2026-11-23)](https://www.trendaisecurity.com/en-us/resources-insights/research/looks-fixed-still-broken-the-hidden-dangers-of-ai-assisted-patching)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
