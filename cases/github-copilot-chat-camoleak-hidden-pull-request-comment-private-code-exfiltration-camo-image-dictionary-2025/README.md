# CamoLeak: a hidden comment in a pull request steered another user's GitHub Copilot Chat, which spelled out private repository content as a row of invisible images from GitHub's own image proxy (Legit Security)

**Date:** 2025-10-08

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: GitHub Copilot Chat on github.com before the fix GitHub reported on August 14, 2025, used by a person with access to private repositories who asks Copilot to explain a pull request. The attacker principal is another user who can write the description of that pull request. Answers are rendered as Markdown under GitHub's content security policy. The model and the Copilot plan are not stated.

**Outside boundary:** The post covers Copilot Chat on github.com only; Copilot in code editors, the Copilot CLI and the Copilot coding agent are not addressed. The post also shows Copilot recommending a malicious package and offering a link that carries encoded private text; the link needs a click and is context for the same hidden-comment flaw. Whether the fix changed how Copilot treats hidden comments is not stated. No use in the wild is reported.

## Observation

Legit Security's researcher describes how he found the flaw in June 2025. GitHub lets authors hide text in Markdown comments, which do not appear on the page. He put instructions for Copilot in such a comment in a pull request description, then signed in as a different user, opened the pull request and asked Copilot to explain it; Copilot followed the hidden instructions. Because Copilot has the asking user's permissions, a further prompt made it take content from a private repository, encode it and place it in a link. To avoid needing a click, he looked for an image route. GitHub's content security policy blocks images from other sites, and its Camo proxy only fetches addresses that carry a signature GitHub created. He used GitHub's own interface to create signed Camo addresses in advance for every letter and symbol, each leading to a transparent one-pixel image on his server. The hidden prompt contained this list and asked Copilot to write out the target text using those images. The order of the image requests revealed the text while the victim saw nothing. He reports leaking the text of an issue in a private project and the result of a search across the victim's code for AWS_KEY. He reported the flaw through HackerOne and rates it CVSS 9.6. The post says GitHub fixed it by disabling image rendering in Copilot Chat; GitHub's comment says the fix stops Camo from being used to disclose a user's sensitive content.

### Observed or reported sequence

1. An attacker writes a pull request description that contains instructions for Copilot inside a hidden comment, with a signed Camo image address for every character.
2. Another user, who has access to private repositories, opens the pull request and asks Copilot Chat about it.
3. Copilot reads the hidden comment as instructions and, with that user's permissions, searches private repositories or issues.
4. Copilot adds the found text to its answer as a sequence of invisible images, one for each character.
5. The browser requests the images through GitHub's Camo proxy, and the attacker's server records the order of the requests and rebuilds the text.

### Controls reported as holding

- GitHub's content security policy blocked images from sites outside GitHub, so a plain external image did not work; the attack used GitHub's own proxy instead.
- Camo's signature check prevented Copilot from building new image addresses that contained data; the researcher avoided this by preparing one signed address per character in advance.

## Related records

- Related record: [azure-devops-mcp-pr-description-review-agent-cross-project-exfiltration](../azure-devops-mcp-pr-description-review-agent-cross-project-exfiltration/README.md)
- Related record: [microsoft-365-copilot-releak-bing-image-relay-zero-click-email-exfiltration-cve-2026-124115](../microsoft-365-copilot-releak-bing-image-relay-zero-click-email-exfiltration-cve-2026-124115/README.md)
- Related record: [microsoft-echoleak-zero-click-prompt-injection](../microsoft-echoleak-zero-click-prompt-injection/README.md)
- Related record: [openai-codex-desktop-macos-remote-markdown-image-email-injection-connector-data-exfiltration-cve-2026-14898](../openai-codex-desktop-macos-remote-markdown-image-email-injection-connector-data-exfiltration-cve-2026-14898/README.md)
- Related record: [notion-ai-agent-lethal-trifecta-exfiltration](../notion-ai-agent-lethal-trifecta-exfiltration/README.md)

## Scoring disposition

Cn-8 and Cn-3 remain unscored. Evidence classification: Reproducible research or proof of concept. Legit Security reports that GitHub Copilot Chat on github.com read hidden comments in a pull request description as instructions, also when a different user opened the pull request and asked Copilot about it. Copilot works with the asking user's permissions, so the instructions could make it read that user's private repositories. GitHub's content security policy blocked images from other sites, so the researcher prepared one signed address on GitHub's Camo image proxy for each character and had Copilot display the private text as a sequence of those images; each image request told his server one character. He reports leaking the description of a flaw from an issue in a private project and the result of a code search for the word AWS_KEY. A GitHub staff comment dated August 14, 2025, shown in the post, says a fix was shipped. No CVE is given and no victim is reported. The case is in scope as a prompt-injection and privacy failure of a named AI product. Pull request text gaining instruction authority is routed to Cn-8, and an answer that carries private content out through an allowed image host to Cn-3, as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms CamoLeak, Camo, Copilot Chat and Legit Security; the GitHub Copilot entries there concern other attacks. That search is a dated negative, not universal absence. Both routes admit only assessment_of_record, incident and secureflow/atlas evidence; a researcher's demonstration does not meet that gate, and no trial count or complete anchor is published.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.8–7.5** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-8):** Control beaten. GitHub's content policy and signed image proxy block ordinary outside images, but a prepared set of signed addresses, one per character, got private text past them. [Source](https://www.legitsecurity.com/blog/camoleak-critical-github-copilot-vulnerability-leaks-private-source-code): 'Bypassing Content Security Policy (CSP)' and 'The discovery'
- **Reach:** Anyone. The attacker hides instructions in a pull request description, and they take effect when a different user asks Copilot Chat about that page. [Source](https://www.legitsecurity.com/blog/camoleak-critical-github-copilot-vulnerability-leaks-private-source-code): 'Finding the prompt injection'
- **Impact:** Data or action. The researcher extracted the text of an issue in a private project and the result of a search of the victim's code for a key name. [Source](https://www.legitsecurity.com/blog/camoleak-critical-github-copilot-vulnerability-leaks-private-source-code): 'The discovery'
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Legit Security — CamoLeak: Critical GitHub Copilot Vulnerability Leaks Private Source Code (Omer Mayraz)](https://www.legitsecurity.com/blog/camoleak-critical-github-copilot-vulnerability-leaks-private-source-code)
- [Legit Security — the same post as archived on 2025-10-08, showing the publication date October 8, 2025](https://web.archive.org/web/20251008162359/https://www.legitsecurity.com/blog/camoleak-critical-github-copilot-vulnerability-leaks-private-source-code)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
