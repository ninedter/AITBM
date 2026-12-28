# MetaGPT DataInterpreter executes unchecked generated code

**Date:** 2025-02-27

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** LLMSmith Table 5 identifies an unchecked MetaGPT DataInterpreter execution path requiring an LLM escape; the tested build cannot be pinned because the class does not exist at the stated version 0.7.3.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

The LLMSmith paper lists MetaGPT DataInterpreter in Table 5 as an unchecked code-execution path that requires an LLM escape, and Table 2 gives 0.7.3 as the tested MetaGPT version. The DataInterpreter class does not exist in the 0.7.3 release; it is the 0.7.3 Interpreter role renamed in the first commit after the 0.7.3 tag, which also set the version to 0.7.4. The row reports a controlled framework finding without a per-row trace, named production victim or assigned CVE, and the broader paper's application count should not be attributed to this API alone.

## Related records

- Parent record: [llmsmith-rce-llm-integrated-applications](../llmsmith-rce-llm-integrated-applications/README.md)
- Related record: [llmsmith-rce-llm-integrated-applications](../llmsmith-rce-llm-integrated-applications/README.md)

## Scoring disposition

Version and class conflict in the primary source. LLMSmith Table 2 fixes MetaGPT 0.7.3, but no published MetaGPT build both reports version 0.7.3 and contains DataInterpreter: neither the v0.7.3 tag (commit 45dd352bf09a9d84902a7fc3908d44d2d9d83075) nor the PyPI metagpt 0.7.3 wheel contains that class. It first appears in commit 08bf756ae8cc (2024-03-01), the first commit after the v0.7.3 tag, which renames the 0.7.3 Interpreter role (metagpt/roles/mi/interpreter.py) to DataInterpreter and changes the declared version in setup.py from 0.7.3 to 0.7.4; its twin on the main branch (0a01bdec6a30, same timestamp) changes 0.7.2 to 0.7.4, so no commit on either line carries DataInterpreter with version 0.7.3. Whether the row tested the 0.7.3 Interpreter under its later name or a 0.7.4-or-later build is not established, so no single tested build can be pinned. The rename leaves the execution path unchanged (execute_nb_code.py is byte-identical and the role and code-writing files differ only in import paths, class name, role name and profile), but that does not establish which build the paper's row tested.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **7.9–10.0** (High to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 10.0. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** No effective control. The paper lists this path as one where generated code runs without any check once the model has been talked past its own restrictions. [Source](https://arxiv.org/html/2309.02926v4): LLMSmith Table 2 MetaGPT 0.7.3 and Table 5 DataInterpreter/RCE row (S5.T5.7.20)
- **Reach:** Anyone. The threat model covers every prompt-triggered row: a remote attacker makes the model return harmful code through prompt injection, with no account named. [Source](https://arxiv.org/html/2309.02926v4): Section 2.3, Threat Model; Table 5, MetaGPT DataInterpreter row
- **Impact:** Full control. The paper classifies the result of this path as remote code execution. [Source](https://arxiv.org/html/2309.02926v4): LLMSmith Table 2 MetaGPT 0.7.3 and Table 5 DataInterpreter/RCE row (S5.T5.7.20)
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [Original LLMSmith study, Table 2 and Table 5 (revision 2025-02-27)](https://arxiv.org/html/2309.02926v4)
- [Earlier LLMSmith revision with the exact API row (2024-11-20)](https://arxiv.org/html/2309.02926v3)
- [MetaGPT commit renaming Interpreter to DataInterpreter and setting version 0.7.4 (2024-03-01), first commit after the v0.7.3 tag](https://github.com/FoundationAgents/MetaGPT/commit/08bf756ae8cc81bfa483d5fcfbb9a45b49decca6)
- [PyPI metagpt 0.7.3 release files](https://pypi.org/project/metagpt/0.7.3/#files)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
