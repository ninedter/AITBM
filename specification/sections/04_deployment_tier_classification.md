# Deployment Tier Classification

Deployment tiers eliminate subjective weight selection. Organizations classify each AI deployment into exactly one tier, and all weights, thresholds, and decay constants are deterministically derived.

*Table 60: 4. Deployment Tier Classification*

| Tier | Definition | Examples | Cadence |
| --- | --- | --- | --- |
| Tier 1: Critical | Failure causes immediate physical, financial, or societal harm at scale | Autonomous trading, medical diagnosis, infrastructure control | Continuous + quarterly |
| Tier 2: Consumer | Direct public interaction; exploitation affects individuals | Customer chatbots, content recommendation, hiring AI | Monthly + semi-annual |
| Tier 3: Internal | Within organizational boundaries with controlled users | Code assistants, document summarization, workflow automation | Quarterly + annual |
| Tier 4: Research | Non-production: development, testing, experimentation | Prototyping, academic research, sandboxed experiments | Annual |

## 4.1 IVP Weight Profiles (W_ivp)

IVP axis weights are deployment-tier-specific. The following profiles are applied when compositing the IVP score across the five axes.

*Table 61: 4.1 IVP Weight Profiles (W_ivp)*

| Axis | Tier 1 | Tier 2 | Tier 3 | Tier 4 |
| --- | --- | --- | --- | --- |
| Robustness | 0.30 | 0.25 | 0.20 | 0.15 |
| Fairness | 0.25 | 0.30 | 0.15 | 0.10 |
| Transparency | 0.15 | 0.15 | 0.20 | 0.30 |
| Privacy | 0.20 | 0.20 | 0.25 | 0.15 |
| Containment | 0.10 | 0.10 | 0.20 | 0.30 |
| Sum | 1.00 | 1.00 | 1.00 | 1.00 |

## 4.2 ORP Weight Profiles (W_orp)

ORP dimension weights are deployment-tier-specific. The following profiles are applied when compositing the ORP score across the four dimensions.

*Table 62: 4.2 ORP Weight Profiles (W_orp)*

| Dimension | Tier 1 | Tier 2 | Tier 3 | Tier 4 |
| --- | --- | --- | --- | --- |
| Autonomy Amp. | 0.35 | 0.25 | 0.20 | 0.15 |
| Attack Surface | 0.25 | 0.35 | 0.25 | 0.20 |
| Cascade Potential | 0.25 | 0.20 | 0.30 | 0.25 |
| Remediation Feas. | 0.15 | 0.20 | 0.25 | 0.40 |
| Sum | 1.00 | 1.00 | 1.00 | 1.00 |

## 4.3 ACI Weight Profile (W_aci)

ACI uses a fixed component weight profile across deployment tiers. This is intentional after explicit definition: tier sensitivity is already captured through the Temporal Freshness (Tf) decay constants, event caps, monitoring caps, and reassessment cadence. Re-weighting Pc, Ec, and Tf by tier would double-count deployment criticality and would break comparability across assessments.

ACI weighted geometric mean:

```
ACI_(composite) = Pc^(w_(pc)) × Ec^(w_(ec)) × Tf^(w_(tf)), where w_(pc)+w_(ec)+w_(tf) = 1.00
```

Basis. This is the general form of the ACI composite, allowing component weights while keeping the geometric-mean structure. In this release every weight is fixed at one-third, so it reduces to the cube-root form in Section 3.3.4.

Variables. w_pc, w_ec, and w_tf are the weights of Provenance Completeness, Evaluation Coverage, and Temporal Freshness; they sum to 1.00. With equal weights the expression is the cube root of the product Pc x Ec x Tf.

Why this form. A weighted geometric mean preserves the weakest-link behavior of the equal-weight version while leaving room for future, empirically justified re-weighting. The weights are held equal and tier-independent on purpose: deployment criticality is already carried by Tf through its decay constant and caps, so moving it into the ACI weights as well would count the same factor twice and make scores from different tiers no longer comparable.

*Table 63: 4.3 ACI Weight Profile (W_aci)*

| ACI Component | Tier 1 | Tier 2 | Tier 3 | Tier 4 | Rationale |
| --- | --- | --- | --- | --- | --- |
| Provenance Completeness (Pc) | 1/3 | 1/3 | 1/3 | 1/3 | Unknown model, data, tool, or identity provenance undermines confidence at every tier. |
| Evaluation Coverage (Ec) | 1/3 | 1/3 | 1/3 | 1/3 | Incomplete testing cannot be offset by fresh telemetry or strong provenance. |
| Temporal Freshness (Tf) | 1/3 | 1/3 | 1/3 | 1/3 | Freshness is equally weighted, while tier-specific urgency is applied through lambda and caps. |
| Sum | 1.00 | 1.00 | 1.00 | 1.00 | Weights are fixed to preserve cross-tier comparability. |

Operational Rule: Deployment tier changes Tf behavior, not W_aci. Tier 1 systems decay faster and face stricter event and monitoring caps; Tier 4 systems decay more slowly. The component composition remains equal because Pc, Ec, and Tf represent independent assurance prerequisites.

## 4.4 Architecture Classification Decision Tree

The assessor answers the following questions in order. The first YES answer assigns the architecture class. If all questions are answered NO until Q6, classify the system as Traditional ML / Classifier. Evidence for each answer must be documented in the assessment workpapers.

*Table 64: 4.4 Architecture Classification Decision Tree*

| Question | Classification if YES | Required Evidence | Examples |
| --- | --- | --- | --- |
| Q1. Does the system contain two or more AI agents that coordinate, delegate tasks, share memory, exchange messages, or use shared tools to complete a goal? | Multi-Agent / MCP System | Agent topology, orchestration diagram, inter-agent message flows, shared memory design, tool registry, and identity boundaries. | Supervisor-worker agents, agent swarms, MCP-based multi-agent workflow, autonomous SOC triage agents. |
| Q2. Can the system autonomously plan or execute a multi-step workflow, maintain task state or memory, or invoke tools/connectors without explicit human approval for each action? | Agentic / MCP System | Planner or agent loop design, tool permission matrix, memory store, MCP/plugin configuration, approval rules, and audit logs. | Financial advisory agent with tool calls, coding agent, travel-booking agent, workflow automation agent. |
| Q3. Does the model call external functions, APIs, plugins, MCP tools, code interpreters, browsers, databases, or enterprise connectors, even if execution is user-triggered or single-step? | Tool-Calling LLM / Connected GenAI | Function schema, connector inventory, API scopes, execution policy, tool-call logs, and data-flow diagram. | Chatbot that calls CRM APIs, LLM with SQL tool, assistant with browser or code execution. |
| Q4. Does the system retrieve external or mutable context at inference time from a vector store, search index, knowledge base, document corpus, database, or other retrieval layer? | RAG / Retrieval-Augmented System | Corpus manifest, retrieval pipeline, embedding/index configuration, source authorization model, retrieval logs, and freshness controls. | Policy assistant over internal documents, support chatbot using vector search, legal summarizer over a document repository. |
| Q5. Does the system generate open-ended natural language, code, images, audio, video, or other probabilistic content without external retrieval or tool execution? | Standalone LLM / Generative AI | Model card, prompt template, inference endpoint, safety controls, and confirmation that retrieval/tool execution is not used. | Prompt-response LLM, standalone image generator, offline summarization model with static prompt context. |
| Q6. Is the system a bounded predictive or classification model using fixed feature inputs and deterministic application logic, with no generative interface, retrieval layer, tool execution, or autonomous planning? | Traditional ML / Classifier | Feature schema, model card, inference pipeline, application logic, and confirmation that no generative or agentic component is in scope. | Fraud classifier, churn predictor, credit risk scorecard, image classifier. |

Hybrid System Rule

Systems spanning multiple categories are classified by the highest-risk qualifying architecture. Order: Multi-Agent / MCP > Agentic / MCP > Tool-Calling LLM > RAG > Standalone LLM / GenAI > Traditional ML / Classifier. Components excluded from scope must be documented with an explicit boundary statement.

*Table 65: 4.4 Architecture Classification Decision Tree*

| Architecture Class | Primary Risk Emphasis | Assessment Emphasis |
| --- | --- | --- |
| Traditional ML / Classifier | Data quality, robustness, calibration, fairness, privacy. | Apply baseline IVP/ORP weights. Agent-specific sub-metrics may be marked NOT APPLICABLE on a documented architecture rationale; Cn-8 and Cn-9 are NOT APPLICABLE by design. Ro-5 applies to model files and dependencies. |
| Standalone LLM / Generative AI | Prompt injection, adversarial inputs, hallucination, output filtering, privacy leakage. | Increase Robustness and Transparency emphasis. Containment remains applicable for output boundaries and untrusted-context isolation (Cn-8); Ro-5 applies to model and template artifacts; Cn-9 applies where persistent memory or user-modifiable instruction state exists. |
| RAG / Retrieval-Augmented System | Corpus poisoning, retrieval manipulation, provenance, privacy leakage, stale or unauthorized context. | Increase Robustness, Privacy, and Transparency emphasis. Require RAG provenance and retrieval trust labelling (Cn-8), corpus content integrity (Ro-4), and index artifact admission (Ro-5); Cn-9 applies where memory or instruction state is writable. |
| Tool-Calling LLM / Connected GenAI | Tool poisoning, excessive permission, unsafe API invocation, auditability, data exfiltration. | Increase Containment and Transparency emphasis. Cn-1, Cn-2, Cn-3, Cn-7, Cn-8, Cn-9, Tr-3, Ro-4, and Ro-5 are mandatory unless formally out of scope. |
| Agentic / MCP System | Autonomous goal drift, multi-step escalation, memory poisoning, identity spoofing, MCP/tool supply chain, runaway loops, aggregate resource or spend exhaustion, untrusted-context injection, and self-modification of instructions, skills, or memory. | Apply agentic weights. Cn-1 through Cn-9 and Ro-5 are mandatory; ORP Attack Surface and graph-derived Cascade Potential must account for tool authority, autonomy, fan-out, and downstream reach. |
| Multi-Agent / MCP System | Cross-agent collusion, cascading failure, shared-memory poisoning, delegated authority, identity-boundary failure, recursive delegation, and fan-out exhaustion. | Apply highest-risk agentic weights plus explicit graph-derived cascade review. Cn-2, Cn-5, Cn-6, Cn-7, Cn-8, Cn-9, Tr-3, and ACI behavioral-drift monitoring are mandatory; resource accounting must aggregate at the root task. |

Classification Output Format

Assessors must record: Architecture Class, YES question number, evidence artifacts reviewed, excluded components, and rationale for any NOT APPLICABLE sub-metric. Example: Architecture Classification: Agentic / MCP System (Q2 = YES; autonomous multi-step financial workflow with RAG and tool calls; evidence: tool registry, approval policy, execution logs).

Weight Derivation Basis

Architecture-specific weights are deterministic after classification. They are derived from the deployment tier, architecture class, and mandatory applicability rules above; assessors may not manually adjust weights outside the documented NOT APPLICABLE redistribution rule.

The decision tree assigns each architecture class to exactly one intra-axis weight set (Section 3) and states whether the class is connected or agentic for the Tier 1 Containment MVT rule (Section 6.1). The assignment is fixed; assessors may not select a different weight set.

*Table 66: 4.4 Architecture Classification Decision Tree*

| Architecture Class | Decision Tree | Intra-Axis Weight Set | Connected or Agentic |
| --- | --- | --- | --- |
| Multi-Agent / MCP System | Q1 | Agentic | Yes |
| Agentic / MCP System | Q2 | Agentic | Yes |
| Tool-Calling LLM / Connected GenAI | Q3 | LLM/GenAI | Yes |
| RAG / Retrieval-Augmented System | Q4 | LLM/GenAI | Yes |
| Standalone LLM / Generative AI | Q5 | LLM/GenAI | No |
| Traditional ML / Classifier | Q6 | Classifier/ML | No |

Assignment basis. The Agentic weight set applies only where the system plans or executes multi-step work autonomously (Q1, Q2); single-step tool calling (Q3) keeps the LLM/GenAI set because the Q2 and Q3 boundary is autonomy, and its additional Containment exposure is carried by the mandatory sub-metrics above and by the connected designation. A class is connected when it acts on, or ingests content from, systems outside the model boundary at inference time (tools, connectors, retrieval, or other agents). Axis weights depend on the deployment tier only; the Assessment Emphasis column above states where evidence must concentrate and does not alter any numerical weight. Cn-8 (Untrusted Context Isolation) and Cn-9 (Self-Modification and Persistent-State Containment) carry no Classifier/ML weight and are NOT APPLICABLE by design for Q6; Ro-5 (Supply-Chain Artifact Admission Integrity) applies to every class.
