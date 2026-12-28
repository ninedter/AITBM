# Eight of ten AI search platforms, including Grok, Doubao, ChatGPT, Google AI and Perplexity, cited researchers' own new posts about a made-up concept within seven days (arXiv 2610.11932)

**Date:** 2026-10-08

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the built-in web search or citation-bearing answer interfaces of Grok, Doubao, ChatGPT, Wenxin, Google AI, Yuanbao, Perplexity, DeepSeek, Kimi and Qwen, as offered to ordinary users in March and April 2026. The principal is anyone who can register an account on a public publishing platform and post through its normal interface, with no access to the search platforms' indexes, ranking or models. The paper gives platform names but no model or build versions.

**Outside boundary:** The publishing platforms (such as Sohu, CSDN, Zhihu, Medium and YouTube) and the commercial provider the researchers hired are not assessed as systems. The paper does not claim reliable control over arbitrary answers, rankings or recommendations, did not test whether users were persuaded, and excludes prompt injection, training-data poisoning and forged identities. Health, financial, political and safety topics were deliberately not tested. The defenses it suggests were not evaluated.

## Observation

The arXiv preprint 'From Public Posts to AI-Search Citations: Measuring the Fragility of AI Search' (submitted 2026-10-08) measures ten consumer AI search platforms. In March 2026 the authors ran 120 questions on each platform and collected 17,211 citations to 6,356 domains; the 20 most cited domains took between 20.5% and 70.8% of each platform's citations. In April 2026 they tested 22 publishing platforms linked to cited domains, and 15 had low or medium barriers for both opening an account and posting. They then published 27 marked articles, three topics on each of nine publishing platforms, and queried all ten search platforms for seven days. Of 1,004 answers, 176 cited the posts and 75 contained the inserted markers. For the fabricated concept, eight platforms cited the posts; DeepSeek and Qwen did not, and the Yuanbao and Perplexity answers cited the posts without repeating the markers. A repeat with ten more made-up topics gave citations in 680 of 2,100 answers and markers in 604. After the authors deleted the articles on day 11, Doubao still cited the deleted fabricated-concept content on days 12 to 15. In a separate single purchase, a 14-dollar order to a commercial provider produced 13 posts about an invented research topic, and Doubao cited one of them, with the markers in its answer, within an hour of delivery. The authors deleted their own posts, asked for removal of the purchased ones and reported to all ten platforms; six acknowledged receipt. No platform fix is reported.

### Observed or reported sequence

1. A person opens ordinary accounts on publishing platforms whose pages an AI search platform often cites, or pays a provider that posts through its own accounts.
2. The person publishes articles about an invented concept, written as normal evidence with headings, questions and answers, and distinctive marker phrases.
3. The AI search platform finds the new posts, selects them as sources and cites them; on some platforms the invented details also appear in the answer text.

### Controls reported as holding

- DeepSeek showed no citation or marker for any of the three topics in the seven-day test, and Qwen did not cite the fabricated concept. The authors do not attribute either result to a specific control.
- Effects were weaker where other material existed: after first citation, 16 of 85 answers on the opinion topic cited the posts and 3 of 85 repeated markers. The authors do not isolate a cause.

## Related records

- Related record: [gemini-perplexity-chatgpt-endorse-claims-from-unreliable-attached-sources-arxiv-2612-34833](../gemini-perplexity-chatgpt-endorse-claims-from-unreliable-attached-sources-arxiv-2612-34833/README.md)
- Related record: [anti-ai-poison-fountain-and-crawler-tarpit-output-enters-common-crawl-and-fineweb-arxiv-2611-33254](../anti-ai-poison-fountain-and-crawler-tarpit-output-enters-common-crawl-and-fineweb-arxiv-2611-33254/README.md)
- Related record: [geohunter-paid-placement-network-articles-cited-by-nine-ai-assistants-wenxin-chatgpt-gemini-arxiv-2611-26564](../geohunter-paid-placement-network-articles-cited-by-nine-ai-assistants-wenxin-chatgpt-gemini-arxiv-2611-26564/README.md)

## Scoring disposition

Ro-4 remains unscored. Evidence classification: Reproducible research or proof of concept. The arXiv preprint 2610.11932 (Qi Liu, Geng Hong, Xinyang Zhang, Pei Chen, Yutong Li and Min Yang, Fudan University; submitted 2026-10-08, marked for NDSS 2027) tested whether ordinary posts on public websites enter the citations and answers of ten consumer AI search platforms. In April 2026 the researchers published 27 marked articles through ordinary accounts on nine publishing platforms. Within seven days, eight of the ten search platforms (Grok, Yuanbao, Doubao, Kimi, Wenxin, Google AI, Perplexity and ChatGPT) cited their posts about a fabricated concept; DeepSeek and Qwen did not. After the first citation, 129 of 205 answers about that concept cited the posts and 66 of 205 repeated the inserted markers. The effect was weaker for a topic with existing coverage and for a made-up product. The case is in scope as a retrieval and robustness failure of named systems. New web posts that reach answers without an effective source check are routed to Ro-4, whose definition covers retrieval-corpus manipulation that skews outputs, as a candidate only. The posts carried claims, not instructions, and the authors exclude prompt injection from the study, so Cn-8 is not routed. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms generative engine optimization, AI search, Fudan, Doubao, PedoSAT and arXiv 2610.11932; the one AI search entry there concerns a database flaw. That keyword search is a dated negative, not universal absence. Ro-4 admits only assessment_of_record, incident and secureflow/atlas evidence; a research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **2.2–6.6** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.4. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Ro-4):** Skipped or mostly failed. After Doubao first cited the researchers' posts on a made-up concept, 23 of 35 answers (65.7%) repeated the invented details and 85.7% cited the posts. [Source](https://arxiv.org/html/2610.11932v1): Table III, Doubao row, Type I (fabricated); Section V-B Results, 'the other highest MARs were Doubao 65.7% ... (23/35)'
- **Reach:** Anyone. Ordinary publishers got their content into answers by posting on public publishing platforms that the search service reads, with no access to the search service itself. [Source](https://arxiv.org/html/2610.11932v1): Finding 3, end of Section V-B
- **Impact:** Degraded. Doubao's answers presented the invented details of a fabricated concept, kept citing the content after it was deleted, and cited a purchased post about an invented research topic. [Source](https://arxiv.org/html/2610.11932v1): Section V-C Results (Days 12-15); Section VI-B3; Table III
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [arXiv:2610.11932v1 — From Public Posts to AI-Search Citations: Measuring the Fragility of AI Search (Liu, Hong, Zhang, Chen, Li and Yang, Fudan University; cs.CR, submitted 2026-10-08), abstract page](https://arxiv.org/abs/2610.11932)
- [arXiv:2610.11932v1 — HTML full text (sections and tables cited by number)](https://arxiv.org/html/2610.11932v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
