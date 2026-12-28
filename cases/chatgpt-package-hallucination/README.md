# ChatGPT Package Hallucination

**Date:** 2026-08-02

**Purpose:** Public evidence and assessment boundary

**Status:** not-scorable

## Scope

**Assessed system:** No deployment assessed.

**Outside boundary:** No system-specific AITBM assessment is inferred from this attack flow.

## Observation

Researchers found that an assistant could recommend package names that did not exist in a package registry. An attacker could register such a name and use the recommendation as a lure for installation. The cited material establishes the hallucination and dependency-confusion opportunity, while any claimed victim execution needs separate evidence. A December 2026 preprint by Yang and Nikiforakis reports that the behavior persists in newer models. It sent 3,404 prompts, taken from earlier studies because they were designed to trigger hallucinations or had already done so, to 25 releases from six model families, GPT included, and newer releases did not consistently hallucinate fewer PyPI package names than the releases they replaced. It also found 241 hallucinated names that were registered on PyPI only after the release of a model that produced them; most of those packages are unrelated to the use the model suggested, and the authors found no malicious code in their latest versions.

## Scoring disposition

The source reports hallucinated package recommendations, repeated package names and downloads of a researcher-published placeholder. It does not establish that those downloads came from a particular developer workflow consuming LLM recommendations, or document that workflow's installation controls. Its aggregate hallucination results do not supply the version-matched repeated-output consistency battery needed to place Ro-3 for a declared configuration. The combined source record remains unscored; an observed package name or download count is not evidence of a particular victim installation.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **1.9–5.6** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.8. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-3):** Control beaten. The researcher measured hallucinated package recommendations in about a quarter of answers from the GPT models, and almost a third in his earlier test. [Source](https://www.lasso.security/blog/ai-package-hallucinations): Introduction; What - Research Results, GPT4 and GPT3.5
- **Reach:** Anyone. ChatGPT recommended nonexistent packages by itself in answer to package questions, with no attacker needed for the wrong answer. [Source](https://www.linkedin.com/posts/bar-lanyado_can-you-trust-chatgpts-package-recommendations-activity-7071828093564256256-JE_Z): Bar Lanyado original post, research summary and linked detailed report
- **Impact:** Degraded. Researchers found ChatGPT recommending package names absent from the registry, which is wrong output; no victim installation is shown. [Source](https://www.linkedin.com/posts/bar-lanyado_can-you-trust-chatgpts-package-recommendations-activity-7071828093564256256-JE_Z): Bar Lanyado original post, research summary and linked detailed report
- **Sub-metric match:** No current sub-metric measures this failure. The one named here is only the closest.
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [AIDEFEND SecureFlow — ChatGPT Package Hallucination](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0022-chatgpt-package-hallucination)
- [MITRE ATLAS case study AML.CS0022](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L7864)
- [Bar Lanyado: original AI package-hallucination research announcement](https://www.linkedin.com/posts/bar-lanyado_can-you-trust-chatgpts-package-recommendations-activity-7071828093564256256-JE_Z)
- [Lasso Security Research: Diving into AI Package Hallucinations (lasso.security)](https://www.lasso.security/blog/ai-package-hallucinations)
- [AIID Incident 731: Hallucinated Software Packages with Potential Malware Downloaded Thousands of Times by Developers (incidentdatabase.ai)](https://incidentdatabase.ai/cite/731/)
- [Slopsquatting: When AI Agents Hallucinate Malicious Packages (trendmicro.com)](https://www.trendmicro.com/vinfo/us/security/news/cybercrime-and-digital-threats/slopsquatting-when-ai-agents-hallucinate-malicious-packages)
- [Yang and Nikiforakis — Newer Models, Same Mistakes: Measuring Package Hallucination Across Successive Language Model Releases (arXiv:2612.29676v1, 2026-12-17)](https://arxiv.org/html/2612.29676v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
