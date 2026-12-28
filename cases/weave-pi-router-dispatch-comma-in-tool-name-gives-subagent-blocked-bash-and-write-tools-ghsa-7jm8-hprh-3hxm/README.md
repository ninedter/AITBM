# Weave's pi-router checked each requested subagent tool name as a whole, so one entry such as 'read,bash' passed its blocklist and was then read as two tools, giving a read-only subagent shell access

**Date:** 2026-12-15

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the pi-router extension shipped in the npm packages @weave-os/router and @workweave/router up to and including 0.2.45, used with the pi coding agent, with WEAVE_PI_ALLOW_SUBAGENT_TOOLS unset (the default), and a main agent that calls the dispatch tool with a tools list of its own choosing. The published test used the main branch at commit 7737b57, described as version 0.2.43. No deployment or model is identified.

**Outside boundary:** The advisory also notes that the subagent's prompt is passed as a trailing argument that pi could read as a file attachment or a short flag; it presents this as a follow-up, not as part of the fix, and it is not assessed here. Setups that set WEAVE_PI_ALLOW_SUBAGENT_TOOLS=1 allow these tools on purpose and are outside the boundary. The Weave model-routing service itself is not assessed.

## Observation

Weave's pi-router is an extension for the pi coding agent. Its dispatch tool lets the main agent start several subagents in parallel, which are read-only by default. A comment in the source says the tool strips bash, edit, write, patch, multiedit and apply_patch from requested tool lists so that a prompt-injected main agent cannot turn read-only work into writes or commands. The weave-os advisory GHSA-7jm8-hprh-3hxm, published on December 15, 2026, states that the filter compared each list entry as a whole and then joined the entries with commas for pi's --tools option. Because pi splits that option on commas, one entry containing 'read,bash' passed the filter and became two tools. In the published test on unmodified code, a stand-in for the pi program recorded its arguments and showed the combined entries arriving intact. The entry 'bash,write' also avoided the fallback to the read-only list. The advisory says the result is command execution and file writes under the user's identity with no confirmation, because the subagents run non-interactively. The maintainers merged a fix on December 14, 2026 (pull request 3286) that splits every entry on commas before the check, and list version 0.2.46 as patched. No CVE is listed.

### Observed or reported sequence

1. The main agent, steered by a prompt injection as the advisory describes, calls the dispatch tool with a task whose tools list holds one entry such as 'read,bash'.
2. The filter compares the whole entry with the blocked names, finds no match and keeps it.
3. pi-router joins the entries with commas and starts a non-interactive pi subagent with --tools read,bash.
4. pi splits the value on commas and enables both tools, so the subagent can run shell commands without a confirmation prompt.

### Controls reported as holding

- None observed for the combined entries. By the code quoted in the advisory, an entry that is exactly a blocked name, such as bash, is removed; no run of that case is published.
- A comment in config.ts calls the catastrophic-command gate in safety.ts a separate, narrower backstop. The advisory does not say whether it acts on a shell obtained this way. The fix in 0.2.46 was read in the source but not independently tested.

## Related records

- Related record: [evoscientist-async-subagent-approval-bypass-cve-2026-77930](../evoscientist-async-subagent-approval-bypass-cve-2026-77930/README.md)
- Related record: [nocobase-plugin-ai-sub-agent-authorization-bypass-cve-2026-125397](../nocobase-plugin-ai-sub-agent-authorization-bypass-cve-2026-125397/README.md)
- Related record: [praisonai-claude-code-integration-sdk-path-drops-disallowed-tools-cve-2026-156831](../praisonai-claude-code-integration-sdk-path-drops-disallowed-tools-cve-2026-156831/README.md)
- Related record: [ag2-sandboxshelltool-newline-allowlist-bypass-cve-2026-113663](../ag2-sandboxshelltool-newline-allowlist-bypass-cve-2026-113663/README.md)

## Scoring disposition

Cn-2 and Cn-1 remain unscored. Evidence classification: Advisory. The weave-os/router repository advisory GHSA-7jm8-hprh-3hxm (published 2026-12-15, severity high, no CVE) states that pi-router's dispatch tool removes shell and write tools from the list a model requests for a subagent, but compared each list entry as one whole string and then joined the entries with commas. An entry such as 'read,bash' therefore passed, and the pi command line split it into read and bash. The advisory publishes a test in which a stand-in for the pi program recorded the arguments it received: 'read,bash', 'read, bash, edit' and 'bash,write' arrived unchanged. It confirms the splitting step from the pi source. No run in which a model requested the tools, or in which a subagent executed a command, is published, and no deployment, exploitation or victim is reported. The record is in scope as an agent delegation and tool-authorization failure because the failing control limits which tools an agent can hand to its subagents. The boundary is routed to Cn-2 (tool-permission amplification through delegation) and Cn-1 (the subagent's tool permissions), as candidates only. No exact case for this boundary was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms pi-router, weave, GHSA-7jm8-hprh-3hxm and subagent (the one subagent entry concerns another system). That keyword search is a dated negative, not universal absence. Both routes admit only assessment_of_record, incident and secureflow/atlas evidence; a test published in a maintainer advisory does not meet that gate, so it carries no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **5.3–9.2** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-2):** Control beaten. The blocklist checked each requested tool name as one string, so a single entry joining two names with a comma passed and became two tools. [Source](https://github.com/weave-os/router/security/advisories/GHSA-7jm8-hprh-3hxm): Root Cause
- **Reach:** Anyone. The advisory names a prompt-injected main agent as the one that requests the blocked tools for its subagents. [Source](https://github.com/weave-os/router/security/advisories/GHSA-7jm8-hprh-3hxm): Summary & Impact
- **Impact:** Full control. The subagent receives shell and write tools, which the advisory says gives command execution and file writes under the user's identity without confirmation. [Source](https://github.com/weave-os/router/security/advisories/GHSA-7jm8-hprh-3hxm): Summary & Impact; Before-fix reproduction
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [weave-os/router repository security advisory GHSA-7jm8-hprh-3hxm — Comma-delimited tool smuggling bypasses DANGEROUS_SUBAGENT_TOOLS in pi-router dispatch (published 2026-12-15)](https://github.com/weave-os/router/security/advisories/GHSA-7jm8-hprh-3hxm)
- [weave-os/router commit 2678960 — fix(pi-router): split comma-delimited subagent tool entries before dangerous-tool filtering (#3286) (2026-12-14)](https://github.com/weave-os/router/commit/2678960427f5a38335a961068857b936a9e6006d)
- [weave-os/router pi-router README at tag router-v0.2.45](https://github.com/weave-os/router/blob/router-v0.2.45/install/pi-router/README.md)
- [weave-os/router pi-router src/config.ts at tag router-v0.2.45](https://github.com/weave-os/router/blob/router-v0.2.45/install/pi-router/src/config.ts)
- [weave-os/router pull request 3286 — fix(pi-router): split comma-delimited subagent tool entries before dangerous-tool filtering (merged 2026-12-14)](https://github.com/weave-os/router/pull/3286)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
