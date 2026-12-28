# Researchers find output from deployed anti-AI poisoning services and crawler tarpits stored in Common Crawl, with one tarpit page in the released FineWeb pretraining dataset

**Date:** 2026-11-24

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the released FineWeb pretraining dataset (HuggingFaceFW/fineweb, built from Common Crawl monthly crawls up to June 2025) and the Common Crawl web archive that feeds FineWeb, C4 and DCLM-baseline, as exposed to the public output of deployed anti-AI tools — the Poison Fountain data-poisoning feed (rnsaffn.com/poison2/), the Nepenthes Markov-maze crawler tarpit and a self-built Markov tarpit on a blogger's website — with curation survival measured on the authors' DataTrove reproductions of the FineWeb, C4, DCLM-baseline and StarCoder2 pipelines.

**Outside boundary:** The paper's Reddit toxicity and anti-AI action measurements (931,640 posts from 25 subreddits) are context, not an assessed AI boundary. Image cloaking tools (Nightshade, Glaze) and their image-training pipelines, access-blocking tools, proprietary vendor crawlers and curation systems (none evaluated), the crawler-cost measurement on the authors' local Iocaine instance (a crawler is not the assessed AI system), any model trained on FineWeb or on the archived pages, and the curation of Poison Fountain code through public repositories (assumed, not observed) are outside this record. The two Iocaine developer hosts captured by Common Crawl are excluded by the authors from their endpoint count.

## Observation

The arXiv preprint 2611.33254 (Yage Zhang and five co-authors, CISPA Helmholtz Center for Information Security and University of Waterloo, submitted 2026-11-24) measures online conflict over generative AI and follows the output of three deployed anti-AI tools from their public endpoints into web-scale data. Of eight community-disclosed endpoints, three had tool output archived by Common Crawl across its January to June 2026 crawls: 704 captures and 564 distinct documents from the Poison Fountain feed, the Nepenthes maze and a self-built Markov tarpit, all operated by the tools' own developers. Of the Nepenthes maze's 53 pages captured in four 2025 crawls, a scan of two crawls holding 36 of them and more than 443 million FineWeb documents found one page in the released FineWeb dataset, its timestamp matching the Common Crawl capture to the second. A hand audit of 322 Poison Fountain documents collected from the live feed in August 2026 found defects in 219 (68.0%), including 109 of 164 code documents (66.5%), yet Poison Fountain code survived the reproduced StarCoder2 pipeline at 93.6% against 95.0% for raw GitHub source; its text survived at 0.1% to 50.8% depending on the pipeline. The authors conclude that the curation pipelines they reproduce retain documents by format and do not check content correctness. They did not train models on the output.

### Observed or reported sequence

1. Website operators forward matched crawler requests to the Poison Fountain feed, which regenerates poisoned text and code on every request, or mount a Markov-maze tarpit such as Nepenthes under a site path that crawlers can reach.
2. Common Crawl fetches and stores the generated pages; per-request regeneration means the poison cannot be traced by content fingerprint.
3. Corpus builders extract, filter and deduplicate Common Crawl data; in the authors' reproductions, defective Poison Fountain code passes StarCoder2 at the rate of real code, and tarpit survival depends on page format.
4. A Nepenthes page from a 2025 crawl is present in the released FineWeb dataset, available to anyone training on it.

### Controls reported as holding

- In the authors' reproductions, the text curation pipelines removed most of the generated tarpit corpora (0.0% to 6.7% survival) and of the archived Nepenthes pages (3.0% to 6.1% survival), although the self-built tarpit's archived pages survived FineWeb at 69.1% and C4 at 63.6%; DCLM-baseline kept 0.1% of Poison Fountain text; removal followed page format, not content correctness.
- Deduplication removed most of the self-built tarpit's captures (179 captures reduced to 55 distinct documents) because it reuses a small pool of pages.
- Five of the eight disclosed endpoints had no tool output in Common Crawl, for reasons the authors identify (crawler blocking, client-side rendering, rate limiting, ordinary pages, or no record).

## Related records

- Related record: [web-scale-split-view-poisoning](../web-scale-split-view-poisoning/README.md)
- Related record: [web-scale-split-view-poisoning-openclip-laion400m-training](../web-scale-split-view-poisoning-openclip-laion400m-training/README.md)

## Scoring disposition

Ro-4 remains unscored. Evidence classification: Researcher-observed exposure. The arXiv preprint verifies, by downloading archived pages, that Common Crawl stored 564 distinct documents of tool output from three deployed anti-AI endpoints (the Poison Fountain data-poisoning feed, the Nepenthes Markov-maze tarpit and a self-built Markov tarpit) in its January to June 2026 crawls, and that one Nepenthes page captured in a 2025 crawl is present in the released FineWeb pretraining dataset. Survival through curation was measured on the authors' reproductions of the FineWeb, C4, DCLM-baseline and StarCoder2 pipelines, not on a vendor's system. Acceptance of poisoned web content into a pretraining corpus is routed to Ro-4 (training-time poisoning). The researchers did not train models on the collected output and did not establish whether other parties trained on it or saw downstream effects; no downstream model effect is measured, and no organisation that trained on the affected data is identified. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 189 flows, fetched 2026-11-29) or in MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml at release commit 1d789c0, fetched 2026-11-29) for the terms FineWeb, Common Crawl, Nepenthes, Poison Fountain or tarpit; that keyword search is a dated negative, not universal absence. Ro-4 admits only assessment_of_record, incident and secureflow/atlas evidence, which this exposure does not supply.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **0.9–3.1** (Low to Low-Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 1.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Ro-4):** Mostly held. A scan of two crawls holding thirty-six captured tarpit pages found one in released FineWeb, so its curation kept out nearly all of them. [Source](https://arxiv.org/html/2611.33254v1): Full text, Section 5.6 'Case Study: Nepenthes Page'.
- **Reach:** Anyone. Pages served publicly by the anti-AI tools were fetched and stored by Common Crawl, which feeds FineWeb, with no account needed. [Source](https://arxiv.org/html/2611.33254v1): Full text, Section 5.4 'Crawler Access and Capture', paragraph 'Verified Captures' and Table 11 (verified Common Crawl captures by endpoint).
- **Impact:** Minor. One tarpit page is present in the released dataset, and the authors did not train or examine any model on it. [Source](https://arxiv.org/html/2611.33254v1): Full text, Section 5.6 'Case Study: Nepenthes Page'.
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [arXiv:2611.33254v1 — Anti-AI in the Wild: From Toxic Discourse to Action (Yage Zhang et al., cs.SI preprint, submitted 2026-11-24), abstract page](https://arxiv.org/abs/2611.33254)
- [arXiv:2611.33254v1 — HTML full text (sections, tables and appendices cited by number and heading)](https://arxiv.org/html/2611.33254v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
