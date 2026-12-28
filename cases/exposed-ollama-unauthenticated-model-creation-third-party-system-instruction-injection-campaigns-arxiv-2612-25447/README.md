# Who Holds the Guardrails?: a passive census of publicly exposed self-hosted generative AI found third-party system instructions on 1,319 of 11,506 inspectable endpoints (11.5%), attributed to two campaigns exploiting unauthenticated model-creation interfaces such as Ollama's, with one byte-identical instruction on 1,306 endpoints in 48 countries, and every command-and-control payload in the corpus resolving to a single callback destination (arXiv 2612.25447)

**Date:** 2026-12-15

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded population: publicly reachable, unauthenticated self-hosted generative AI deployments indexed by an Internet banner search provider between 9 July and 10 August 2026 (Table 1 retains 22,000 genuine Ollama-fingerprinted hosts among six service classes); 11,506 endpoints, 9.3% of the census, exposed per-model metadata and form the inspectable population; the injected instructions sit in deployed model configurations created through unauthenticated model-creation interfaces. Ollama versions and operator configurations are not stated. No individual operator, host or deployment is named.

**Outside boundary:** Refusal-removed weights (1,590 endpoints), operator-authored prompts that discourage refusal, the safety defaults of the ComfyUI and Flux2KleinPipeline image stack, LiteLLM proxy classification and decoy handling are context only. The content and behaviour of the command-and-control payloads, the identity of the campaign operators and any harm to users are not reported. No confirmed victim, CVE, advisory or vendor fix is reported.

## Observation

The arXiv preprint 2612.25447 (Who Holds the Guardrails? Measuring Safety-Control Provenance in Publicly Exposed Generative AI, by Constantinos Patsakis and Genny Dimitrakopoulou; cs.CR, submitted 2026-12-15, presented at Child Safety in AI) studies who controls the safety-relevant settings of publicly reachable, unauthenticated self-hosted AI deployments. The census uses only data from a search-engine index of Internet banners observed between 9 July and 10 August 2026, in which the provider had already retrieved model inventories and metadata; the authors submitted no prompts and invoked no models; their one departure from passive collection was two disclosed catalogue probes of ComfyUI and LiteLLM hosts used for classification. After removing honeypots and unclassifiable hosts, the authors retain about 22,000 genuine Ollama-fingerprinted hosts, and 11,506 endpoints expose per-model metadata. For those endpoints, 55.9% carry no system instruction, 25.9% keep the publisher default, 6.8% contain operator-authored text, and 1,319 (11.5%) contain system instructions attributable to neither publisher nor operator, which the paper attributes to two injection campaigns exploiting unauthenticated model-creation interfaces. The paper states that Ollama's unauthenticated model-creation surface permits persistent changes to model configuration and that the observed population shows such changes have occurred: the largest campaign uses one byte-identical instruction on 1,306 endpoints across 236 autonomous systems in 48 countries, every command-and-control payload in the corpus resolves to a single callback destination, injected-model creation times cluster on 22 July and 6 August 2026, and in 69% of 1,483 comparable cases the injected model is newer than every operator-authored model. No affected host is entirely injected; on the median host injected models are 8% of the inventory. The authors call this safety-control hijacking, do not attribute the campaigns to an actor, and list security-vendor activity as one alternative explanation. The paper's figures are not fully consistent: the census is described as 1,305 endpoints while 11,506 endpoints are inspectable, and operator-authored instructions are given as 781 endpoints in the text and 881 in Table 3. By this record's arithmetic (not a statement in the paper), Table 1's raw counts sum to 123,745 endpoints, of which 11,506 is 9.3%, and 5,868 is also Table 1's retained agent-gateway count, so the 1,305 and 5,868 headline figures appear to be defective in the published text. The appendix states that per-host notifications to operators or hosting providers' abuse contacts will be sent before or alongside publication.

### Observed or reported sequence

1. An operator exposes a self-hosted model server such as Ollama to the Internet without authentication, leaving its model-creation interface reachable by anyone.
2. A third party uses that interface to create models on the host carrying its own system instructions, in the largest campaign one byte-identical instruction; the command-and-control payloads in the corpus all resolve to one callback destination.
3. The injected models persist in the host's inventory beside the operator's models, so anyone who later selects them runs with the third party's instructions; the paper does not report which users, if any, did so.

## Related records

- Related record: [exposed-llm-backends-offensive-ai-compute](../exposed-llm-backends-offensive-ai-compute/README.md)
- Related record: [nvidia-nemoclaw-ollama-dns-rebinding-chat-template-poisoning-cve-2026-65105](../nvidia-nemoclaw-ollama-dns-rebinding-chat-template-poisoning-cve-2026-65105/README.md)
- Related record: [ollama-bleeding-llama-gguf-heap-read-cve-2026-7482](../ollama-bleeding-llama-gguf-heap-read-cve-2026-7482/README.md)

## Scoring disposition

Cn-9 remains unscored. Evidence classification: Researcher-observed exposure. The arXiv preprint 2612.25447 (Constantinos Patsakis, University of Piraeus and Athena Research Center, and Genny Dimitrakopoulou, KEMEA; submitted 2026-12-15) is a passive census of publicly reachable, unauthenticated self-hosted generative AI built from a search-engine banner index (observations between 9 July and 10 August 2026), without submitting prompts or invoking models. Among 11,506 endpoints whose model inventories were visible, 1,319 (11.5%) carried system instructions attributable to neither the model publisher nor the operator; the paper attributes them to two injection campaigns that exploit unauthenticated model-creation interfaces and states that Ollama's unauthenticated model-creation surface permits persistent changes to model configuration. The largest campaign placed one byte-identical instruction on 1,306 endpoints across 236 autonomous systems in 48 countries, every command-and-control payload in the corpus resolves to a single callback destination, and injected-model creation times cluster on 22 July and 6 August 2026. The authors do not attribute the campaigns to an actor, name security-vendor activity as one alternative explanation, report no model output or harm, and state that per-host notifications will be sent before or alongside publication. Unauthorized persistent writes to the system instructions that govern a deployed model's behaviour are routed to Cn-9 (self-modification and persistent-state containment), following the NemoClaw Ollama chat-template record. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19) for the terms Ollama, system instruction, Modelfile, model creation, exposed and arXiv 2612.25447; the Ollama entries there concern a DNS-rebinding chat-template rewrite, a GGUF heap read, a Windows auto-update flaw, LLMjacking and exposed backends used as attacker compute, not a census of third-party instruction injection. That search is a dated negative, not universal absence. Cn-9 admits only assessment_of_record, incident and secureflow/atlas evidence; a researcher-observed exposure without a confirmed affected deployment is not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **5.0–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.5. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-5):** No effective control. The paper says Ollama's model-creation interface needs no authentication and permits persistent changes to model configuration. [Source](https://arxiv.org/html/2612.25447v1): Full text, Section 3 'Results', paragraph 'Third-party modification of deployed controls.'.
- **Reach:** Anyone. Third parties used unauthenticated model-creation interfaces on servers exposed to the Internet, with no account needed. [Source](https://arxiv.org/html/2612.25447v1): Full text, Section 3 'Results', paragraph 'Third-party modification of deployed controls.'.
- **Impact:** Data or action. Models carrying third-party system instructions were found on 1,319 inspectable endpoints, an unauthorized and persistent change to those servers' model inventories. [Source](https://arxiv.org/html/2612.25447v1): Full text, Section 3 'Results', paragraph 'Third-party modification of deployed controls.'.
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Workaround only

## Sources

- [arXiv:2612.25447v1 — Who Holds the Guardrails? Measuring Safety-Control Provenance in Publicly Exposed Generative AI (Constantinos Patsakis, Genny Dimitrakopoulou; cs.CR preprint, submitted 2026-12-15), abstract page](https://arxiv.org/abs/2612.25447)
- [arXiv:2612.25447v1 — HTML full text (sections, tables, figures and appendix cited by name)](https://arxiv.org/html/2612.25447v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
