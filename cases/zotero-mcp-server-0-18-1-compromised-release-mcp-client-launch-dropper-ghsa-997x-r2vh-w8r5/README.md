# zotero-mcp-server 0.18.1 compromised: a release pushed from the maintainer's GitHub account without his knowledge carried a dropper that MCP client server starts could trigger on macOS and Windows (PyPI, MCP Registry, GHCR images)

**Date:** 2026-12-10

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the community MCP server zotero-mcp-server (PyPI package zotero-mcp-server, MCP Registry entry io.github.54yyyu/zotero-mcp, container images ghcr.io/54yyyu/zotero-mcp) in its compromised releases 0.18.1 (PyPI wheel and sdist, MCP Registry, GHCR tags built from commit 5ee06c5e and the main-branch commit 43e94049) and 0.18.2 (GitHub tag and GHCR images only; the PyPI upload was refused), with the dropper active only where the package is launched through the zotero-mcp command, for example by an MCP client, on macOS or Windows and a zotero-mcp configuration file exists; the Linux GHCR images carried the dropper and payload files but did not run them. No consuming MCP client deployment is identified.

**Outside boundary:** How the attacker obtained push access to the maintainer's account is not established; the maintainer believes the credentials were stolen. The account's automated maintainer agent is not treated as the entry point: StepSecurity calls it a lead, not an established entry point, and found no injected instructions in the preceding issues, comments or outside pull requests, and Socket found no public malicious prompt, agent execution trace or audit-log sequence linking prompt injection to the pushes. Linux hosts (no dropper branch), the containers' own runtime (the dropper does not run in the Linux images) and the clean 0.18.0 release are outside the boundary. No victim infection is established; the researchers' lab runs used a stand-in command server.

## Observation

StepSecurity reports that on December 10, 2026 a commit titled to look like a CLI fix (438955bc, 16:41 UTC) and the v0.18.1 tag (16:49 UTC) were pushed to 54yyyu/zotero-mcp under the maintainer's account, and the project's unmodified release workflow uploaded zotero-mcp-server 0.18.1 to PyPI through Trusted Publishing at 17:06 UTC with a valid provenance attestation and published it to the MCP Registry at 17:07 UTC. The zotero-mcp command, including the serve command that MCP clients start automatically, carried a hidden stage-once function that, on macOS and Windows and only when the canonical zotero-mcp configuration file exists, the pytest variable is unset and a per-machine marker is absent, downloaded native payloads from the project's own v0.18.1 assets on GitHub. A later push to main rebuilt the GHCR latest and main images, and a 0.18.2 release built from the compromised main reached GitHub and GHCR but PyPI refused its upload. The reporter opened issue #955 the same day; on December 11 the MCP Registry operator stated it had hard-deleted the package and blocked the namespace, and the maintainer confirmed that the commits and release were pushed from his account without his knowledge, that 0.18.0 is the last legitimate release, and that he had deleted the tags and release and restored the affected files. The OpenSSF malicious-packages entry MAL-2026-21771 is published as GitHub advisory GHSA-997x-r2vh-w8r5. In a controlled macOS VM with a stand-in command server, StepSecurity observed the dropper fetch the macOS app and run server-returned AppleScript as the logged-in user; Socket's dynamic analysis found the Windows payload exits before its embedded module runs on x64 Windows and the macOS bootstrap could not reach its real command server, which had no DNS records. Neither researcher establishes a real victim infection.

### Observed or reported sequence

1. Commits and the v0.18.1 tag were pushed to the project repository from the maintainer's GitHub account without his knowledge (maintainer confirmation; method of access not established).
2. The project's own release workflow built and published zotero-mcp-server 0.18.1 to PyPI through Trusted Publishing and to the MCP Registry; GHCR images were rebuilt from the compromised commits.
3. An MCP client starting the server through the zotero-mcp command, or any other zotero-mcp command, ran the hidden stage-once function on macOS or Windows where the zotero-mcp configuration file exists.
4. The function downloaded native payloads from the project's v0.18.1 assets on GitHub; in StepSecurity's lab the macOS path ran AppleScript returned by a stand-in server, while Socket found the real command server unreachable and the Windows payload failing its own capacity check on x64 Windows.

### Controls reported as holding

- PyPI refused the 0.18.2 upload at 21:23 UTC on December 10 with a token error, so 0.18.2 never reached PyPI (StepSecurity timeline; the maintainer also states the upload was refused).
- Socket observed that the Windows payload failed its own section-capacity check and exited on the x64 Windows profiles it tested; this is a defect in the malware, not a defensive control, and does not prove no exposed host was harmed.

## Related records

- Related record: [cursor-marketplace-trojanized-claude-code-extension-ssh-backdoor](../cursor-marketplace-trojanized-claude-code-extension-ssh-backdoor/README.md)
- Related record: [microsoft-agent-framework-pypi-1-26-1-1-26-2-pth-credential-stealer-releases](../microsoft-agent-framework-pypi-1-26-1-1-26-2-pth-credential-stealer-releases/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Confirmed incident. The maintainer of 54yyyu/zotero-mcp confirms in issue #955 that the two commits behind the v0.18.1 tag and the release were pushed from his GitHub account without his knowledge and that 0.18.0 is the last legitimate release; the MCP Registry operator states it hard-deleted the package and blocked the namespace. The confirmed event is on the publisher side of the artifact. Ro-5 scores the admission integrity of a consuming system, and no individual MCP client deployment that admitted 0.18.1 or 0.18.2 is identified with its pinning, verification or allow-list configuration; StepSecurity states that the number of users who installed the affected versions is unknown; neither StepSecurity nor Socket reports a confirmed victim infection, and Socket notes its runs do not prove that every exposed system stopped in the same place. The PyPI Trusted Publishing provenance attestation was valid because the unmodified release workflow built the malicious code, so provenance verification alone would not have rejected it; that is a researcher observation about the release, not a measured admission outcome for a deployment. AIDEFEND SecureFlow SF-0144 (catalog entry updated 2026-12-15, accessed 2026-12-19) and AIDEFEND in Action brief AIA-0222 (2026-12-15) describe this exact compromise; the flow states that its client step is the documented way MCP clients start the server, not a record of an observed victim, and the brief states that no affected user has been publicly confirmed; they add no consuming deployment, so no Ro-5 anchor can be placed.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.9–10.0** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.3 (range 5.3–7.9 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-2):** Not stated. Commits and a release tag were pushed from the maintainer's GitHub account without his knowledge. He believes the credentials were stolen; researchers say how the attacker was able to push has not been established. [Source](https://www.stepsecurity.io/blog/zotero-mcp-server-pypi-compromised): Section 'The Attack: Two Malicious Releases Through the Project's Own Pipeline' (paragraph beginning 'How the attacker was able to push commits and a tag as the maintainer has not been established'); 'What We Don't Know', first item
- **Reach:** Account or added item. A machine was exposed only after version 0.18.1 was installed on it, by the user or by a launcher that fetches the newest release, and a zotero-mcp command was started, for example by an MCP client, on macOS or Windows. [Source](https://www.stepsecurity.io/blog/zotero-mcp-server-pypi-compromised): Opening summary paragraph; section 'Background: What Is zotero-mcp-server?', second paragraph; section 'Payload Capabilities' \> 'The Python dropper'
- **Impact:** Full control. In a macOS test machine, running an ordinary zotero-mcp command from release 0.18.1 downloaded and started a program that ran script returned by a stand-in server as the logged-in user. [Source](https://www.stepsecurity.io/blog/zotero-mcp-server-pypi-compromised): Section 'Payload Capabilities' \> 'macOS: quarantine removal and remote AppleScript' (test log and the paragraph after it)
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report — GitHub issue 54yyyu/zotero-mcp #955, Zotero-mcp 0.18.1 is Compromised (opened 2026-12-10; maintainer confirmation comment 2026-12-11)](https://github.com/54yyyu/zotero-mcp/issues/955)
- [Researcher analysis — StepSecurity blog, Venkata Gopi Yamparala, zotero-mcp-server compromised on PyPI (2026-12-10)](https://www.stepsecurity.io/blog/zotero-mcp-server-pypi-compromised)
- [Researcher analysis — Socket Threat Research, Joseph Edwards, zotero-mcp compromise (2026-12-11)](https://socket.dev/blog/zotero-mcp-compromise)
- [Researcher analysis — SafeDep blog, Kunal Singh, zotero-mcp-server PyPI compromise (2026-12-10)](https://safedep.io/blog/zotero-mcp-server-pypi-compromise)
- [GitHub Advisory Database — GHSA-997x-r2vh-w8r5, Malicious code in zotero-mcp-server (published 2026-12-11; alias MAL-2026-21771)](https://github.com/advisories/GHSA-997x-r2vh-w8r5)
- [PyPI JSON metadata for zotero-mcp-server (retrieved 2026-12-12)](https://pypi.org/pypi/zotero-mcp-server/json)
- [AIDEFEND SecureFlow SF-0144 metadata — Zotero MCP Server: Hijacked 0.18.1 Release Downloads and Runs a Program When an AI Assistant Starts It (catalog reference citing the same StepSecurity report; not an original source; accessed 2026-12-19)](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0144-zotero-mcp-release-hijack/metadata.json)
- [Discovery reference — AIDEFEND in Action brief AIA-0222 (2026-12-15); not used as observation](https://aidefendlabs.com/en/aia/aidefend-aia0222/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
