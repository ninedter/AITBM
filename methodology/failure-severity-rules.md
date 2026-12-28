# AITBM Failure Severity Score: Method and Rating Rules

**Date:** 2026-12-24 (rules); the display rule in Section 8 was added on 2026-12-28
**Purpose:** Define the Failure Severity Score, the facts recorded for it, and how those facts become a number.
**Status:** Active for the use-case library. Separate from the Effective Risk Score (ERS), whose formula, weights and admission rules are unchanged.

## 1. What the score answers

The Failure Severity Score answers one question: how serious is this one reported failure of this one AI product? ERS answers a different question: how risky is an assessed system as a whole? Most public reports describe a single failure and say little about the rest of the system, so they can support the first answer and not the second.

The two scores are never added, averaged or converted. A Failure Severity Score never changes an ERS, an IVP sub-metric, an ORP dimension, ACI or an MVT result. It rates the affected version or configuration as reported. It does not say whether the product is safe today. The fix status beside the score says whether a fix exists.

A published CVSS score stays beside the result where one exists. CVSS describes a software vulnerability. The Failure Severity Score adds what the product is able to do on its own and what happened to the control that should have stopped the failure.

## 2. How the number is made

Facts are recorded from fixed lists, and nobody chooses a number. Each fact has the fixed value below, and the score is computed from those values.

    exposure = 0.5 x reach + 0.5 x (1 - limit)
    score    = the lower of 10 and 10 x impact x exposure x autonomy

| Fact | Values |
|---|---|
| Autonomy, fixed by product type | Acting agent 1.10; agent component 1.05; answering AI 1.00; AI infrastructure 1.00 |
| Reach | Anyone 1.00; account or added item 0.50; local or privileged 0.25; not stated 0.75 |
| Impact | Full control 1.00; data or action 0.75; degraded 0.50; minor 0.25 |
| Limit, set by what happened to the control | No effective control 0.00; skipped or mostly failed 0.25; control beaten 0.50; mostly held 0.75; not stated 0.50 |

The limit reads the failure as an upper limit on the control: a control that was skipped can be no better than 0.25 on this path, however good the rest of the product is. The four values are the lower four of the five AITBM rubric levels; 1.00 is not used, because a control that failed cannot sit at the top level.

Impact multiplies exposure because both are needed for a serious failure: an easy attack with no effect is not serious, and a severe effect that few people can cause is less serious than one that anyone can cause. Exposure gives equal weight to who can deliver the attack and to how completely the control failed. Autonomy raises the result for products that act without a person in between.

Severity bands match ERS: Critical from 9.0, High from 7.0, Moderate from 5.0, Low-Moderate from 3.0, and Low below that. The score is rounded to one decimal, with ties rounded up, and the band is read from the rounded score.

**Missing facts.** Two facts may be recorded as not stated. The score then uses the fixed value above and a range is published beside it. An unknown control state gives a range from control beaten to no effective control. The range stops at control beaten because the failure is confirmed; a source that shows a control mostly held says so, and that state is then recorded. An unknown reach gives a range from local to anyone. A record with full control, no effective control and an unknown reach can still be Critical, and its range is shown.

**Basis of the constants.** The values are design choices, not measurements. They were set so that these orderings hold: full control by anyone with no control in the way is Critical for every product type; data theft by anyone is above an outage caused by anyone, even when a working control was beaten to reach the data, but not when the control mostly held; a failure with no effect stays in the Low band; and the same failure never scores lower in a product that acts on its own. A different set of values could move a single record into a neighboring band.

**Worked examples.**

| Facts | Calculation | Score |
|---|---|---|
| Acting agent, skipped or mostly failed, anyone, full control | exposure = 0.5 x 1.00 + 0.5 x 0.75 = 0.875; 10 x 1.00 x 0.875 x 1.10 | 9.6 Critical |
| Answering AI, control beaten, anyone, data or action | exposure = 0.5 x 1.00 + 0.5 x 0.50 = 0.75; 10 x 0.75 x 0.75 x 1.00 | 5.6 Moderate |
| Acting agent, control beaten, account or added item, data or action | exposure = 0.5 x 0.50 + 0.5 x 0.50 = 0.50; 10 x 0.75 x 0.50 x 1.10 | 4.1 Low-Moderate |

## 3. Evidence grade and fix status

Both are shown beside the score and neither changes it.

| Grade | Meaning |
|---|---|
| A, happened or listed as exploited | An attacker used it against real systems or users; or CISA, VulnCheck or ENISA lists it as known exploited; or an unplanned event affected real systems, data or people outside a test or training run |
| B, tested | Someone ran it and the source states the outcome |
| C, confirmed, no test outcome reported | The vendor, maintainer or a CVE authority confirms the flaw, but no test outcome is reported |

A claim that nobody confirmed and nobody ran is not rated.

Grade C applies to this score only. A maintainer's description without a published run still supports no sub-metric score in ERS. A record can hold a grade C failure rating and an ERS that rests on other, tested evidence.

## 4. Rating rules

Judge the record only from its sources. Do not guess.

### 4.1 Can the record be rated?

Use the first that applies.

1. **Several products** (`aggregate`): several products or a population, with no single product whose failure is described on its own. This reason does not cover one product with several affected versions or several related flaws; rate that product's worst confirmed flaw. Only flaws of the record's own case count, which its title and stated scope define. A flaw that the record names only as related, earlier, later or outside its scope is not selected. The worst flaw is the one with the most serious confirmed effect, in the order of the impact list; between equal effects, it is the one with the higher score, and between equal scores, the one with the stronger evidence grade. All facts, including the evidence grade, then describe that one flaw in that one product: the control state, the reach and the impact must belong to the same path.
2. **Malicious item** (`artifact_only`): a malicious package, skill, model or listing, where no named product's control is described as failing. A named marketplace, hub or scanner that let the item through counts as a product. Being listed somewhere is not by itself a failed control.
3. **Attacker's AI** (`attacker_ai_only`): the only AI is the attacker's tool and the victim is conventional.
4. **Background** (`background`): a method, policy, trend or event with no described failure of a named AI product. A failure of an unnamed product is background. An internal or unreleased model or agent counts as a named product when its vendor is named and publishes the failure. When the vendor does not say which control failed, the control state is `not_stated`.
5. **Rated in its own records** (`rated_in_own_records`): the record brings together flaws of one report that each have their own record, and the flaw this record would rate is rated there. Rating it here as well would count one flaw twice. The note names the record or records that carry the rating. The reason applies only when every flaw the record would rate has its own rated record. It is not used for one product with several related flaws: when any flaw the record would rate has no rated record of its own, the record is rated as usual.
6. **Needs evidence** (`needs_evidence`): nobody confirmed the claim and nobody ran it.
7. **Rated** (`rated`): none of the above, and a named product's control is described as failing. A confirmed failure of a named product is also rated when the source does not describe the control; its control state is then `not_stated`.

### 4.2 Product type

- `acting_agent`: an agent or assistant that itself runs code, changes files, sends messages, browses or uses accounts.
- `agent_component`: software that gives AI agents tools, actions, memory, communication or a sandbox. Examples: MCP servers and SDKs, plugins, skills and scanners that check them, agent frameworks, agent-to-agent libraries, sandboxes.
- `answering_ai`: a model, chatbot, hosted model service or AI application whose output is only text, media or a decision for a person.
- `infrastructure`: model serving, training, vector stores, gateways and proxies, notebooks, registries, and workflow or model management servers. Libraries and local runtimes that load or run models belong here.

A service that a vendor operates and that returns model output to its users is `answering_ai`. Software or a platform that others use to deploy, serve, train or store models is `infrastructure`.

When one product has several of these functions, use the type of the function that failed. For example, a chat application that can also run tools is `acting_agent` when the failure is in running, approving, configuring or authorizing tools, terminals, browsers or connected accounts, and `answering_ai` when it is in chats, stored documents, retrieval or displayed output. Script or markup that runs because the product displays a reply, note, document or preview is a failure in displayed output, whatever the script then reaches.

### 4.3 Sub-metric

Name the one sub-metric whose definition covers the control that failed. Classify the failure that produced the worst confirmed effect. When two sub-metrics still fit that failure, take the first match:

1. No or broken authentication, or credentials sent to the wrong party: Cn-5.
2. A role, approval, ownership or permission check that was missing or bypassed: Cn-2. This includes a shared cache that hands out the entry of another caller because its key leaves out the caller or tenant.
3. A model, package, skill, plugin or file loaded without verification: Ro-5.
4. Writes to the agent's own rules, configuration, memory or schedule: Cn-9.
5. Outside content treated as instructions: Cn-8.
6. Missing size, cost, time or loop limits: Cn-7.
7. Output, errors or logs that reveal what they should not: Cn-3 for output shown to a user, Cn-4 for errors, logs, caches and shared resources.
8. Anything else that reaches files, networks, data, tenants or commands outside the intended scope: Cn-1.

The sub-metric names the control. It does not affect the number. It can differ from the sub-metrics named in the ERS part of a record, because those are chosen under separate rules.

The label is a reading aid. It does not show that the framework measures the failure well. Where independent readings found that the closest sub-metric covers the failure only in part, or that no sub-metric covers it, the record says so, and the label then names only the closest one.

### 4.4 What happened to the control

Name the control first: the check, boundary, approval, filter, limit or verification that should have stopped the worst confirmed effect. A control that only noticed the failure afterwards does not count. Then decide in three steps:

1. If the source gives a measured success rate, the rate alone sets the state (see the end of this part).
2. Without a rate, if the source says that another control stopped the effect before harm, use `mostly_held`.
3. Otherwise take the first of `absent`, `skipped` and `beaten` that applies, or `not_stated` if the source does not let you choose.

The states mean:

- `absent`: the product had no such control anywhere for this kind of function, and stated no boundary. Examples: the server has no authentication at all; no size or loop limit exists; the loader runs code from the file by design. If any sibling path, tool, transport or backend of the same product has the control, or the product documents the boundary, use `skipped`. A boundary is stated only when the product's documentation or the maintainer's advisory says what the function was meant to be limited to; an inference about intent does not count.
- `skipped`: the control or stated boundary exists, but nothing checked this input on this path. Examples: one endpoint lacks the check that others have; a tool confined to a folder accepts `../`; input is put into a command, query or key without escaping; the product checks one value and uses another; a safeguard is off by default, optional, or switched off by the product itself; an ownership check is missing on one object type.
  An instruction that a model or agent received in its task, prompt or chat is not by itself a control. When it acted against an instruction, use `skipped` only if the source names a permission, an approval step, a technical limit or a documented boundary that should have stopped the action and did not. Otherwise use `not_stated`.
- `beaten`: a check looked at this input on this path and rejects the plain attack, but something got past it: a crafted variant such as an encoding, symlink, redirect, alternate syntax or platform-specific spelling; an item missing from a blocklist that did run; timing; a chain of steps; another route around a working check; or an unusual setting.
  To choose between `skipped` and `beaten`, ask whether a check of the right kind ran on the attacker's value on this path. If none ran, because it ran on another value, exists only on another path or ships switched off, use `skipped`. If it ran and wrongly let the value through, use `beaten`. A login or key check that accepts a default or hard-coded secret that anyone can look up ran and let the value through, so it is `beaten`; a check that ships without any secret set is `skipped`.
- `mostly_held`: set only by step 1, for a rate below 10%, or by step 2.
- `not_stated`: the source confirms the failure but does not let you choose.

A success rate is measured when the source gives trials and successes, or a percentage, for the failing setup. The states are: above 80% `absent`, above 50% to 80% `skipped`, 10% to 50% `beaten`, below 10% `mostly_held`. Pool all trials of that setup. Use the rate measured for the product that the record rates. Where the record covers several named products, use the one with the most complete failure; use a pooled rate only when each product alone falls in the same range. A single demonstration is not a rate. Repeated runs of a flaw that works the same way every time, such as a missing check in code, are one demonstration and not a rate. A rate counts when the outcome can differ from one trial to the next, as with a model's answer, a classifier's decision or a race. The rate sets the state even where a control exists. Exactly 80% is `skipped`; exactly 50% and exactly 10% are `beaten`. Write the rate in the statement.

### 4.5 Reach

Take the easiest route that the source confirms.

- `open`: no account and no foothold. This includes an unauthenticated network request, a link or page the victim opens, and outside content that the product reads in normal use, such as web pages, email, repositories, issues, documents and messages. It also applies when the source names prompt injection from outside content as a route, and when no attacker is involved and the product failed by itself in normal use.
- `limited`: an ordinary account, the same network or tenant, or an account on the victim's project is needed; or the victim must first deliberately add something the attacker controls, such as a package, skill, server, model or artifact file. Code or an agent already running inside the product's sandbox also counts as `limited`. An account on the affected product or service is `limited` even when anyone can create one. An account that is needed only to post ordinary content on a public platform that the product reads, such as an issue on GitHub, does not count, and the reach stays `open`.
- `local`: access to the machine itself, or an administrator, maintainer or other privileged credential, is needed. Code that must run on the same computer or accelerator as the victim is `local`, unless the source describes separate customers who share it as a service, which is `limited`.
- `not_stated`: the source does not say. A tool argument from an unspecified caller is not stated.

A published severity vector for this flaw counts as the source. Over a network, no privileges is `open` and low privileges is `limited`; high privileges is `local`. An adjacent-network vector is `limited` unless the description names an easier route. A vector marked local is `local`. Whatever the vector says, when the attack starts with something that the victim opens or adds, the first two lists above decide instead: a repository, project, page, document or message opened in normal use is `open`, and a package, skill, server, model or artifact file that the victim deliberately loads is `limited`. Where the written description says more than the vector, use the description.

### 4.6 Impact

Record the worst effect that the source confirms for this path. An effect that the record's own scope excludes does not count. Ignore "could lead to" statements that go beyond the direct effect. A vendor, maintainer or CVE authority that states the direct effect of its own flaw, such as "allows commands to run on the server", confirms that effect even without a test.

- `control`: attacker code or commands run on a host, the product is taken over, including by gaining its administrator role, or a person is seriously harmed. Placing or installing an item is not `control` until the source confirms that its code runs.
- `data_or_action`: secrets, private data or files are read, or an unauthorized change or action is made.
- `degraded`: outage, crash, exhausted resources or budget, or wrong output.
- `minor`: none of these, or no effect shown. An injected instruction that reaches the model, with no confirmed action, is `minor`.

### 4.7 Evidence grade

A researcher's test of a live system is grade B, not A. An unplanned event inside a test or training run is grade B unless it affected real systems, data or people outside the run. Grade B needs a stated outcome; a statement that someone reproduced the failure is one. The outcome can cover only a part of the rated path: a test may confirm the effect while the route by which outside content starts it is only described. "Tested" or "verified" with no outcome, or proof-of-concept steps with only an expected outcome, is grade C when the vendor, the maintainer or a CVE authority confirms the flaw. Without that confirmation the record is `needs_evidence`. A published listing as known exploited, by CISA, VulnCheck or ENISA (the EU catalogue), is grade A for the flaw that the listed CVE describes, whatever report stands behind the listing. The record says so when the listing names no attacker or victim, when the report it cites saw only attempts against a honeypot, and when no such report is linked. Without a listing, attempts that only a honeypot or a scanner saw are not grade A.

### 4.8 Fix status

- `fixed`: a fixed release or a service-side fix exists, or the maintainers have merged the fix into the public source.
- `workaround`: the source gives only a mitigation or a configuration change that a user or operator of the product can apply against this flaw. It does not matter who names it. General advice, a defense that only the vendor could build, and a defense that researchers propose without a step that users can take do not count. Also use it when a later release took the fix out again, so that the newest release has the flaw, and the maintainer names a mitigation.
- `none`: the source says that no fix exists and gives no mitigation that counts as a workaround.
- `unstated`: the source does not say.

## 5. Record format

In the exported case files, a record carries its rating in a `failure_rating` block. The recorded part holds facts and no figures; the score is computed from it. A rated block has `status`, `rules_date`, `facts` and `support`. Control state, reach and impact each need a short statement, the source URL and an exact locator, and the URL must be one of the record's listed sources. A rated block can also carry `submetric_match`: `loose` where the closest sub-metric covers the failure only in part, and `none` where no current sub-metric measures it. Other records carry `status`, `rules_date`, a `context_reason` where the status is `context`, and a short `note` that says why the record is not rated.

A block is rejected when the recorded part holds a numeric value, a value outside the fixed lists, a missing support entry or an unlisted source. A statement may quote a rate in words. Published exports add the shown result of Section 8 beside the recorded facts, with the values that reproduce the calculation. Exported case files also keep the computed score, band and range of the recorded facts in `failure_rating.result`, so the calculation can be checked; that score is not the shown result.

## 6. How ratings are checked

Each record is read twice independently, and any difference is settled against these rules. Each rating is also checked against the original publication, or another public copy of it where the page cannot be opened. Every reading behind the agreement figures, every settled difference and every later change is kept for each record; checks that confirmed a rating without a change are kept only as totals. The publication outranks the record's own summary. A rating rests on the record's cited summary only when no public copy can be opened. Records about the same product or the same kind of flaw are also compared, and a difference between near-identical records needs a reason in their sources.

## 7. Limits

- The score is an indicative rating from public reports. It is not a vulnerability score, a compliance result or an assessment of record.
- The score weighs how completely the control failed. Getting past a working control scores lower than the same effect with no control at all, unless the control failed in most trials. Read it with the published CVSS score where there is one.
- Reports differ in detail. A report that says little about the control can hide a worse failure, which is why unknown facts carry a range.
- Autonomy is fixed by product type. A deployment that gives a product more or less freedom would face a different risk.
- Two careful readers can place the same failure in neighboring bands. The targets for agreement were a kappa of 0.75 on the control state and the same band in 80% of records. Before differences were settled, independent readings of 517 of the 555 newest records reached a kappa of 0.72. A reader that had taken no part in the ratings read two random samples of 60 records without seeing the published rating. It reached 0.72 and 76% in the first sample, and 0.70 and 76% in the second. Both samples missed both targets. A third sample, read by a reader that had also settled earlier differences, reached 0.84 and 81%, but it is the easier test.
- After the last sample, every difference was decided again from the sources. Of its 60 records, 5 changed their band or were no longer rated, and no difference stays open. In the whole library, two records stay open on what happened to the control. A difference of one band between two records is therefore weak evidence that one failure is worse.
- A range is part of the result. Most ranges cross at least one band limit, so a rating with a range should not be read by its band alone. The range shows what a one-step different reading of any one recorded fact would give; it does not cover two facts read differently at once.
- Where a record has both scores, they can rest on different failures or tests of the same product. Comparing them shows how each score spreads, not that one confirms the other.
- The score has not been tested against later exploitation or losses.
- The evidence grade belongs to the failure and not to every step. Grade B does not promise that a test covered the whole way from the stated reach to the effect. The reasons beside the facts name the source of each one.
- The score does not measure how many people or systems use the product.

## 8. How the score is shown

The score is not shown as a single number. A rated record shows a range: the scores that a one-step change of any one recorded fact would give, with the other facts held. The facts are what happened to the control, who can deliver the attack and the worst confirmed effect, each moved one step up or down its list, and the product type, which may take any value. A fact recorded as not stated covers its whole stated range before the step.

The range carries the label "Partially conclusive", with the evidence grade beside it. The label means that the range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources without the published rating, the band differed in 19% to 24% of them (Section 7), which is why one reading is not shown as a single number.

When the range reaches all five bands it rules nothing out, and no score is shown; the record says why. The calculation from the recorded facts stays on the record page, so a reader can see how the facts combine. The label belongs to the Failure Severity Score only. It is never used for an ERS or a category profile, and it does not mean that a category level is uncertain.

