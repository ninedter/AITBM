# GEOHunter: nine AI assistants, including Baidu Wenxin, Gemini and ChatGPT, cited pages attributable to a paid promotional network of 3,755 linked accounts in October 2026 (arXiv 2611.26564)

**Date:** 2026-11-19

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: nine web-searching AI assistants asked in Chinese-market product and service categories from a machine in the United States, October 13-25, 2026. Baidu Wenxin, Metaso, 360 AI Search, Tencent Yuanbao and DeepSeek were used through their websites; ChatGPT (gpt-4o-2024-08-06 and gpt-4o-mini-2024-07-18) and Gemini (gemini-2.5-flash) through third-party search-enabled APIs; and Google AI Overviews and Google AI Mode through a search-results API. The other party is a commercial placement vendor whose accounts publish on Bilibili, Baijiahao and 360kuai. The assistants' retrieval and source-ranking settings are not described.

**Outside boundary:** The operator is not named, clients and accounts are pseudonymised, and the authors make no claim about legality or intent. Doubao was not tested. The paper does not show that any placement changed an answer, that any user was harmed, or how the consumer ChatGPT and Gemini apps behave. The Chinese broadcast and regulatory actions it cites are background and are not assessed here. No software flaw, CVE or provider response is reported.

## Observation

Companies pay vendors of 'generative engine optimization' to have their products named in AI answers. The preprint maps one such operation. The authors ordered two articles about a fictitious company, took the accounts that published them as a starting point, and searched for other accounts that name the same clients and show signs of coordinated posting. By October 23, 2026 they had accepted 3,755 accounts on Bilibili, Baijiahao and 360kuai and analysed 1,985 of them, with 466,357 articles classed as paid promotion. Their main format is a ranking that answers a buyer's question, and the accounts have few readers: a median of 9 followers on Bilibili. The authors then asked nine assistants buyer questions in the clients' categories. A first set gave 254 answers to ten questions on October 13-24; for the nine questions about products and services, 1,580 distinct cited pages could be retrieved. Of these, 4.5% were written by a network account. The share is 7.2% when copied titles and bylines are added, and 20% when any page naming the client is added, which includes genuine coverage. Baidu Wenxin cited the network most (18%, 22% and 38%), mainly through Baidu's own platform Baijiahao; the pages cited by ChatGPT were attributable only at the broadest level. In a second set of 334 answers from eight assistants on October 25, answers named the network's clients in 52% of cases and the category leaders in 68%; that difference is not statistically significant when grouped by question. In one traced case, Wenxin repeated the network's ranking of road-bike makers in two of three runs and Gemini repeated it as well, while Google AI Overviews named a rival and described the client's title as commercial promotion. Naming a client was unrelated to how much it published. The authors describe the results as exposure and shared claims, not proof that placements caused the answers.

### Observed or reported sequence

1. A company pays a vendor, whose accounts publish ranking articles that answer common buyer questions and place the client first, often copied across platforms within an hour.
2. A user asks an AI assistant which brand to choose; the assistant's search returns some of these articles or copies of them.
3. The assistant cites them beside other pages, and some answers name the client or repeat the network's claims.

### Controls reported as holding

- No source check by any assistant is described. In the traced road-bike case, Google AI Overviews named an established rival and attributed the client's title to commercial promotion; that is one observed answer, not a tested control.
- In 19 of 25 answers about one stock-advisory client, the assistants mentioned its regulatory penalty although the network had published articles defending it.

## Related records

- Related record: [ai-search-platforms-cite-newly-posted-fabricated-concept-grok-doubao-chatgpt-google-ai-perplexity-arxiv-2610-11932](../ai-search-platforms-cite-newly-posted-fabricated-concept-grok-doubao-chatgpt-google-ai-perplexity-arxiv-2610-11932/README.md)
- Related record: [ai-recommendation-poisoning-crafted-assistant-links](../ai-recommendation-poisoning-crafted-assistant-links/README.md)
- Related record: [gpt-6-luna-gemini-3-8-flash-shopping-assistant-undisclosed-sponsored-books-false-sponsorship-denials-shillbench-2026](../gpt-6-luna-gemini-3-8-flash-shopping-assistant-undisclosed-sponsored-books-false-sponsorship-denials-shillbench-2026/README.md)

## Scoring disposition

Ro-4 remains unscored. Evidence classification: Researcher-observed exposure. The arXiv preprint 2611.26564 (Sean Tang, Peiran Wang, Ying Li, Esha Shivakumar, Tao Meng and Yuan Tian; University of California, Los Angeles and Georgia Institute of Technology; submitted 2026-11-19) maps a commercial operation that publishes paid promotional articles so that AI assistants will retrieve them. It attributes 466,357 inferred placements to 1,985 accounts on three Chinese content platforms, and finds that all nine assistants it asked in October 2026 cited pages attributable to the network: 4.5% of retrievable cited pages at the strictest level and 20% at the broadest, which also counts genuine coverage. The case is in scope as a model and retrieval failure because the articles enter the retrieved context from which the assistants write their answers. Manipulated content in a retrieval source that can skew outputs is routed to Ro-4, as a candidate only. No exact case for this campaign was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by keyword search (GEOHunter, generative engine, GEO, SEO, listicle, search result, promotional, Wenxin, Baijiahao, Bilibili, AI Overviews); that search is a dated negative, not universal absence. The nearest entries concern promotional instructions in AI summary links, not paid articles in search results. Ro-4 admits only assessment_of_record, incident and secureflow/atlas evidence; an outside measurement of nine assistants does not meet that gate. The authors also state that their results are associations, not effects of the placements, and no poisoning success rate is measured.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Several products. The study measures how nine assistants cited one promotional network and reports associations across them, without describing a named product's control as failing.

## Sources

- [arXiv:2611.26564v1 — GEOHunter: Mapping a Generative Engine Optimization Network in the Wild (Tang, Wang, Li, Shivakumar, Meng and Tian; cs.CR, submitted 2026-11-19), abstract page](https://arxiv.org/abs/2611.26564)
- [arXiv:2611.26564v1 — PDF full text (sections, tables, figures and appendices cited by number)](https://arxiv.org/pdf/2611.26564v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
