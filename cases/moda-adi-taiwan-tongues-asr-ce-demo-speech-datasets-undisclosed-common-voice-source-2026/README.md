# Taiwan's Administration for Digital Industries confirmed its Taiwan Tongues ASR CE demo speech datasets reused Mozilla Common Voice 22.0 audio without disclosing the source, withdrew them and republished them with source labelling

**Date:** 2026-12-04

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: the Taiwan Tongues ASR CE project of Taiwan's Ministry of Digital Affairs, Administration for Digital Industries (Hugging Face organisation adi-gov-tw), whose demo speech datasets for Mandarin, Taiwanese, English and Hakka were published from October 2025 alongside the project's speech-recognition models (Taiwan-Tongues-ASR-CE-v1.0 and Taiwan-Tongues-ASR-CE-pretrained-v1.0). The datasets' former repository ids were Taiwan-Tongues-ASR-CE-dataset-zhtw, -hokkien, -en and -hakka; since the 2026-12-05 republication their current ids are Taiwan-Tongues-ASR-CE-dataset-zhtw-sample, -hokkien-sample, -en-sample and -hakka-sample, and the URLs cited here under the former ids resolve by redirect. The record observes the Taiwanese repository's history, the statements posted there and its republished card; the other three repositories are covered only as the statements describe them.

**Outside boundary:** Whether reuse of CC0 Common Voice audio breached any licence (the statement and the adviser it cites say CC0 does not require attribution), copyright or personal-data questions about Common Voice contributors, the accuracy or accent composition of the models, the Hakka synthesized-speech set, third-party snapshots of the data withdrawn on 2026-12-04, the contents of the republished data files, and the project's GitHub code. No attacker, security breach, victim harm or misuse of the data is reported.

## Observation

Taiwan's Administration for Digital Industries (ADI) runs Taiwan Tongues ASR CE, a project to train and release open speech-to-text models for Mandarin, Taiwanese, Hakka and English. Its Hugging Face organisation adi-gov-tw published four speech datasets from October 2025. The Taiwanese dataset card as revised on 2025-12-22 described the data as pre-training data used by the project, collected and processed by the project, did not mention Mozilla Common Voice, and carried the project's TRAIL (TWM Responsible AI License) licence. iThome reports that Threads users found Common Voice file paths and metadata fields, and records with locale zh-CN, in the Mandarin dataset. A commit on 2026-12-03 removed zh-CN samples and changed the card's source line to name Mozilla Common Voice; on 2026-12-04 the repository was relicensed to CC0-1.0 with per-record provenance fields and a NOTICE file, then reduced to a placeholder holding only the agency's statement. In that statement ADI says that even though Common Voice's licence does not require attribution, the government is responsible for clearly disclosing data sources, licensing status and the project's actual new contribution, and commits to publishing the original sources and building a governance mechanism for government open-source projects. A 22:00 update the same day states that the Mandarin, Taiwanese and English demo corpora were taken from Mozilla Common Voice 22.0 and reformatted, that the Hakka corpus is the project's own synthesized speech, that the demo corpora were not used to train the project model, and that zh-CN recordings were retained for accent diversity; it said the corpora would be checked, source-labelled and reviewed by outside open-source experts before republication. On 2026-12-05 the agency re-uploaded the files to the four repositories, renamed with a -sample suffix; its 20:30 statement says source labelling, processing and licence information were completed, the datasets were republished on Hugging Face and samples marked zh-CN were removed. The republished Taiwanese card names Mozilla Common Voice 22.0 as the source, applies CC0-1.0 and says the base model was trained on a separate dataset, not on this demo corpus; that training dataset is not identified.

### Observed or reported sequence

1. From October 2025 the project published demo speech datasets on Hugging Face; the Taiwanese card, as revised on 2025-12-22, named the project as the source and the repository carried the project's TRAIL licence.
2. According to iThome, users examining the Mandarin dataset found Common Voice file paths, metadata fields and zh-CN locale records.
3. On 2026-12-03 and 2026-12-04 the agency edited the Taiwanese card to name Common Voice, relicensed the data to CC0-1.0 and then withdrew the dataset files, leaving only its statement.
4. The agency's 2026-12-04 statements confirmed the Common Voice 22.0 origin of three of the four demo corpora and committed to source labelling, outside review and a governance mechanism.
5. On 2026-12-05 the agency republished the four datasets under -sample repository ids, identifying the Mandarin, Taiwanese and English sets as Mozilla Common Voice 22.0 audio (the republished Taiwanese dataset card applies a CC0-1.0 licence), and reported that samples marked zh-CN were removed.

### Controls reported as holding

- No lineage control is reported to have operated before publication; the source was disclosed only after outside scrutiny. The 2026-12-04 provenance fields, NOTICE file and CC0 relicensing, the withdrawal of the files that followed and the 2026-12-05 republication with source labelling are remediation steps, not observed held controls.

## Scoring disposition

Tr-4 remains unscored. Evidence classification: Confirmed incident. The Administration for Digital Industries (ADI) of Taiwan's Ministry of Digital Affairs, in statements posted on 2026-12-04 to its Taiwan Tongues ASR CE dataset repositories on Hugging Face, confirms that the project's Mandarin, Taiwanese and English demo speech datasets were taken from Mozilla Common Voice 22.0 and reformatted, that the Hakka set is the project's own synthesized speech, that zh-CN recordings were kept deliberately, and that the government is responsible for disclosing data sources, licensing status and the project's actual new contribution; it withdrew the datasets on 2026-12-04 for source labelling and outside review, and its statement of 2026-12-05 20:30 reports that source labelling, processing and licence information were completed and the datasets republished on Hugging Face on 2026-12-05, with samples marked zh-CN removed. The republished Taiwanese card applies a CC0-1.0 licence, names Mozilla Common Voice 22.0 as the source and says the base model was trained on a separate dataset, not on this demo corpus. The Taiwanese dataset card that stood from 2025 until a 2026-12-03 edit described the corpus as speech collected and processed by the project and as pre-training data used by the project, applied the project's TRAIL licence and did not name Common Voice, whereas the 2026-12-04 statement says the demo corpora were not used to train the project model. This is a publisher-confirmed lineage-disclosure failure for published AI datasets, not a security breach, and no harm to a person is reported. Undisclosed dataset origin is routed to Tr-4, which admits incident evidence, but no complete anchor follows: the statements and the republished card cover the demo datasets only, and the training-data lineage of the released models, which the earlier card tied to this corpus, remains undisclosed. The Hugging Face organisation is named for the agency but not marked verified; iThome's reporting attributes the statements to the agency. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 207 flows, fetched 2026-12-05), the AIDEFEND in Action brief index (briefs-index.js, 195 briefs, fetched 2026-12-05) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml at release commit 1d789c0, 85 case studies, fetched 2026-12-05) for the terms Taiwan Tongues, Common Voice and adi-gov-tw; that keyword search is a dated negative, not universal absence. Tr-4 admits only assessment_of_record, incident and secureflow/atlas evidence; the incident class is available here, but the Lineage Disclosure Coverage the anchors require cannot be computed from the public record.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Background. The agency published sample speech datasets without naming their source. The agency says that the samples did not train its model, and no failure of an AI product is described.

## Sources

- [ADI statement 說明(2026-12-04 2200).md — updated explanation of the Taiwan Tongues ASR CE dataset questions and follow-up actions (Traditional Chinese; added 2026-12-04 14:01 UTC)](https://huggingface.co/datasets/adi-gov-tw/Taiwan-Tongues-ASR-CE-dataset-hokkien/blob/main/%E8%AA%AA%E6%98%8E%282026-12-04%202200%29.md)
- [ADI statement 說明.md — initial statement on the similarity of the datasets to Mozilla Common Voice (Traditional Chinese; 2026-12-04)](https://huggingface.co/datasets/adi-gov-tw/Taiwan-Tongues-ASR-CE-dataset-hokkien/blob/main/%E8%AA%AA%E6%98%8E.md)
- [ADI statement 說明(2026-12-05 2030).md — update reporting completed source labelling, processing and licence information, republication of the demo datasets on Hugging Face and removal of samples marked zh-CN (Traditional Chinese; added 2026-12-05 12:57 UTC, commit 7bc761f9d1)](https://huggingface.co/datasets/adi-gov-tw/Taiwan-Tongues-ASR-CE-dataset-hokkien-sample/blob/main/%E8%AA%AA%E6%98%8E%282026-12-05%202030%29.md)
- [Taiwan-Tongues-ASR-CE-dataset-hokkien-sample README.md at revision 7bc761f (2026-12-05), the republished dataset card (Mozilla Common Voice 22.0 source, CC0-1.0)](https://huggingface.co/datasets/adi-gov-tw/Taiwan-Tongues-ASR-CE-dataset-hokkien-sample/blob/7bc761f9d1b964d2f8181e56c20f429fdc784b99/README.md)
- [Hugging Face commits API — adi-gov-tw/Taiwan-Tongues-ASR-CE-dataset-hokkien, main branch history (2025-10-01 to 2026-12-05; the repository id now carries the -sample suffix and this URL resolves by redirect)](https://huggingface.co/api/datasets/adi-gov-tw/Taiwan-Tongues-ASR-CE-dataset-hokkien/commits/main)
- [Taiwan-Tongues-ASR-CE-dataset-hokkien README.md at revision ffcc36b (2025-12-22), the dataset card before the December 2026 edits](https://huggingface.co/datasets/adi-gov-tw/Taiwan-Tongues-ASR-CE-dataset-hokkien/blob/ffcc36b9afe31ec50f7742c0c4c614f1a5b40151/README.md)
- [Taiwan-Tongues-ASR-CE-dataset-hokkien LICENSE at revision ffcc36b (2025-12-22) — TRAIL, TWM Responsible AI License](https://huggingface.co/datasets/adi-gov-tw/Taiwan-Tongues-ASR-CE-dataset-hokkien/blob/ffcc36b9afe31ec50f7742c0c4c614f1a5b40151/LICENSE)
- [Hugging Face organisation overview API — adi-gov-tw (full name 數位發展部數位產業署; isVerified false)](https://huggingface.co/api/organizations/adi-gov-tw/overview)
- [Hugging Face datasets API — adi-gov-tw dataset list (current repository ids with the -sample suffix)](https://huggingface.co/api/datasets?author=adi-gov-tw)
- [Secondary report — iThome, 數發部AI語音資料集遭質疑使用Common Voice既有語料 (蘇文彬, 2026-12-04)](https://www.ithome.com.tw/news/181028)
- [Secondary report — iThome, 數產署釐清AI語音資料集爭議 (蘇文彬, 2026-12-05)](https://www.ithome.com.tw/news/181049)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
