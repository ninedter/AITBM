# OpenAI Privacy Filter left 51% of direct identifiers and 73% of quasi-identifiers in 254 court judgments, and an attacker model picked the right synthetic person out of 100,000 from its redacted output in 92% of cases (arXiv 2612.17485)

**Date:** 2026-12-06

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: OpenAI Privacy Filter, a 1.5-billion-parameter token classifier with eight label types (names, emails, phone numbers, addresses, dates, account numbers, URLs and secrets), used by the authors to redact text before release, both as shipped at its default operating point and after fine-tuning on 101 court cases. The release version is not stated. The attacker sees only the redacted text and a directory of candidate people. Tests used the 254 judgments in the development and test splits of the Text Anonymization Benchmark and 300 synthetic profiles inside a 100,000-person synthetic directory.

**Outside boundary:** No organization that used OPF, no real person re-identified and no data release is reported. The paper's idealized redactor with a longer list of categories and its comparison with a small general-purpose model are context, not assessed systems. Other redaction products, other OPF operating points and writing-style analysis were not tested. OPF's detection scores in OpenAI's own model card are not assessed.

## Observation

The arXiv preprint 2612.17485 (What OpenAI Privacy Filter Leaves Behind, by Akshat Agarwal and Praneeth Vepakomma, listing MBZUAI and Massachusetts General Hospital as affiliations; submitted 2026-12-06) tests how far text redacted by OPF is from anonymous. On 254 court judgments with human labels, 51.4% of 755 direct identifiers survived. Most of the remainder were codes such as court application numbers, 97.5% of which survived because no OPF label fits them; 23.2% of names survived, and OPF removed every direct identifier from only 2 of 253 judgments. Of 9,804 quasi-identifiers, 72.9% survived, including 99.3% of those with no matching label, such as organizations, professions and quantities. Fine-tuning on 101 cases cut surviving direct identifiers to 6.6% and cleared 218 of 253 judgments, but 97.3% of quasi-identifiers without a label remained. In the second test, 300 synthetic biographies built from U.S. census attributes were redacted by OPF and given to an attacker model together with a directory of 100,000 synthetic people. OPF removed the email in every profile and the name in most, but the attacker re-identified 92.0% of people, against 99.7% from the original text. Even an idealized redactor that removed a longer list of attributes without error left 27.3% re-identifiable, through details such as certifications and children's ages. The authors note that their linkage rates are upper bounds for an attacker who holds such a record. OpenAI's model card, published in August 2026, describes OPF as a data-minimization component and not an anonymization guarantee, and lists relying on default settings without checking them on the target text among potential misuses.

### Observed or reported sequence

1. Text is passed through OPF, which marks only the kinds of personal detail that its eight labels define.
2. Case numbers, employers, professions, locations and other details without a fitting label stay in the text that is released.
3. An attacker who sees only the redacted text infers the person's attributes from what is left and matches them against a directory to pick out the individual.

### Controls reported as holding

- In the synthetic profiles OPF removed the email address in every case and left the name in 5.8% of outputs; in the judgments, names survived in 23.2% of mentions.
- Fine-tuning on the same kind of text reduced surviving direct identifiers from 51.4% to 6.6% and left 218 of 253 judgments with none, but it did not remove identifier types that have no label.

## Related records

- Related record: [anonyma-pii-redaction-fullwidth-characters-bypass-sanitizeforllm-sends-pii-to-llm-cve-2026-149075](../anonyma-pii-redaction-fullwidth-characters-bypass-sanitizeforllm-sends-pii-to-llm-cve-2026-149075/README.md)

## Scoring disposition

Pr-4 remains unscored. Evidence classification: Reproducible research or proof of concept. The arXiv preprint 2612.17485 (Akshat Agarwal and Praneeth Vepakomma; submitted 2026-12-06) measures what OpenAI Privacy Filter (OPF), an open-weight model that marks personal information for redaction, leaves in text. On 254 European Court of Human Rights judgments from a public benchmark, 51.4% of human-labelled direct identifiers and 72.9% of quasi-identifiers survived OPF at its default operating point. After the authors fine-tuned it on the same kind of text, 6.6% of direct identifiers survived, but 97.3% of quasi-identifiers of a type for which OPF has no label still did. On 300 synthetic profiles redacted by OPF, an attacker model picked the right person out of 100,000 candidates in 92.0% of cases. Linking redacted text back to a person with auxiliary data is routed to Pr-4 (re-identification risk), and the paper reports the kind of linkage result that Pr-4 measures. OpenAI's model card presents OPF as a data-minimization aid and says it should not be treated as an anonymization guarantee, so the result measures the limit of using it alone for that purpose, not a failure of a guarantee that OpenAI gave. No exact case was found in the AIDEFEND SecureFlow catalog (235 flows), the AIDEFEND in Action brief index (227 briefs) or MITRE ATLAS v2026.11 (85 case studies), all checked 2026-12-24. That search is a dated negative, not universal absence. Pr-4 admits only assessment_of_record, incident and secureflow/atlas evidence; a research configuration is a boundary kind, not an admitted scoring class, and no deployment that relied on OPF is identified.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **5.0–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.5. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Pr-4):** No effective control. After redaction by the filter as shipped, an attacker model re-identified 92.0% of 300 synthetic people among 100,000 candidates. [Source](https://arxiv.org/html/2612.17485v1): Section 6, Table 3 and the paragraph 'OPF removes the name and email and little else'
- **Reach:** Anyone. The attacker needs only the released redacted text and a directory of candidate people, with no access to the filter or the original text. [Source](https://arxiv.org/html/2612.17485v1): Section 6, Table 3 and surrounding paragraphs
- **Impact:** Data or action. Attributes left in the redacted text let the attacker model pick the right synthetic person out of the full directory in most cases. [Source](https://arxiv.org/html/2612.17485v1): Section 6, Table 3 (row for the full directory)
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [arXiv:2612.17485v1 — What OpenAI Privacy Filter Leaves Behind: Removes identifiers yet leaks identities (Akshat Agarwal, Praneeth Vepakomma; cs.CR preprint, submitted 2026-12-06), abstract page](https://arxiv.org/abs/2612.17485)
- [arXiv:2612.17485v1 — HTML full text (sections and tables cited by number)](https://arxiv.org/html/2612.17485v1)
- [Provider model card — OpenAI, Model Card for OpenAI Privacy Filter (arXiv:2608.18274v1, submitted 2026-08-18), HTML full text](https://arxiv.org/html/2608.18274v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
