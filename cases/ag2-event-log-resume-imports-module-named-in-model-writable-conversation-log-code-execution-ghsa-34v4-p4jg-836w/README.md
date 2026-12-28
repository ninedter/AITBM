# AG2's event-log reader imported any module named in a saved conversation log, and the agent's knowledge tool let the model write that log, so resuming a conversation could run code the model had saved

**Date:** 2026-12-12

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: an AG2 application (pip ag2 1.0.0 to 1.4.0 as listed) that gives an agent the knowledge tool over a knowledge store through KnowledgePlugin and later reads a conversation back with EventLogWriter.load. Code execution additionally needs a DiskKnowledgeStore below a directory on Python's import path, such as the documented ./knowledge folder when the app is started from its own directory. The reproduction used ag2 1.4.0 with a scripted model. No deployment, model or organisation is identified.

**Outside boundary:** No live model, affected deployment, exploitation or victim is reported. The reporter ran only 1.4.0; for 1.0.0 to 1.3.4 the reader code was read, and how the tool was exposed before KnowledgePlugin was not checked. When the store is not importable the reporter does not claim code execution. The earlier AG2 fix that the advisory cites (GHSA-whf5-5qcj-v9m8) is context only, and the other AG2 advisories are separate records. The fixed release 1.4.1 was not independently tested.

## Observation

The ag2ai/ag2 repository security advisory GHSA-34v4-p4jg-836w (published 2026-12-12, severity high, CWE-470 and CWE-502, no CVE listed) describes two behaviours that combine. KnowledgePlugin writes each conversation to /log/{stream_id}.jsonl in the knowledge store, and the documented way to resume a turn reads it back with EventLogWriter.load, which passes the type field of every line to importlib.import_module before checking that the name is an event class. The same store is writable by the model: the knowledge tool is exposed by default and its write action accepts any path, including /log/. With DiskKnowledgeStore the model can also save a .py file, so when the store sits below a directory on Python's import path a log line can name that file and the next load runs it. The advisory says this can be started by whoever can get text to the model, either the person chatting or content the agent reads. In the reporter's proof of concept, in a container without network on Python 3.13 with ag2 1.4.0 and a scripted test model, three chat messages listed /log/, saved a Python file and saved a log segment naming it. A separate process then loaded the conversation, returned 22 events without an error, and a marker file with the output of the id command appeared. The saved segment used a .dropped-1.jsonl name because the plugin rewrites the main log at the end of each turn. With the store outside the import path the reader still imported a named standard-library module and built a named dataclass from file contents, but the reporter does not claim code execution there. The advisory lists ag2 1.0.0 to 1.4.0 as affected and 1.4.1 as patched.

### Observed or reported sequence

1. An application gives an AG2 agent the knowledge tool over a disk store in a folder Python can import from, and resumes conversations with EventLogWriter.load.
2. Text from the person chatting, or from content the agent reads, leads the model to save a Python file in the store and a log segment under /log/ whose type field names that file as a module.
3. A later process resumes the conversation; the reader imports the named module before checking that it is an event class.
4. The saved file runs in the resuming process, and the line comes back as an unknown event with no error.

### Controls reported as holding

- None observed. In the reporter's run the knowledge tool accepted the write under /log/ and the resume call returned normally.
- The plugin rewrites the main log file for the current conversation at the end of each turn, so a line planted there does not survive; the reporter states that a dropped segment, or a log for another conversation, does.
- Release 1.4.1 is listed as patched and was not independently tested.

## Related records

- Related record: [langgraph-checkpointer-sqli-deserialization-rce](../langgraph-checkpointer-sqli-deserialization-rce/README.md)
- Related record: [langgraph-checkpoint-legacy-json-constructors-bypass-allowed-json-modules-restored-graph-state-ghsa-p437-qqcj-92cc](../langgraph-checkpoint-legacy-json-constructors-bypass-allowed-json-modules-restored-graph-state-ghsa-p437-qqcj-92cc/README.md)
- Related record: [ag2-a2a-nlip-remote-peer-overrides-and-reads-scoped-context-variables-ghsa-qx72-7w9p-9qrf](../ag2-a2a-nlip-remote-peer-overrides-and-reads-scoped-context-variables-ghsa-qx72-7w9p-9qrf/README.md)
- Related record: [ag2-tool-call-arguments-replace-depends-inject-authorization-checks-ghsa-9p5p-q9fm-9652](../ag2-tool-call-arguments-replace-depends-inject-authorization-checks-ghsa-9p5p-q9fm-9652/README.md)
- Related record: [ag2-sandboxshelltool-newline-allowlist-bypass-cve-2026-113663](../ag2-sandboxshelltool-newline-allowlist-bypass-cve-2026-113663/README.md)
- Related record: [ag2-sandboxshelltool-readonly-ignore-recursive-grep-diff-reads-hidden-files-cve-2026-141554](../ag2-sandboxshelltool-readonly-ignore-recursive-grep-diff-reads-hidden-files-cve-2026-141554/README.md)

## Scoring disposition

Cn-9 and Cn-1 remain unscored. Evidence classification: Advisory. The AG2 maintainers' repository advisory GHSA-34v4-p4jg-836w (published 2026-12-12, severity high, no CVE listed), written from a reporter's report, states that EventLogWriter.load imports the module named in each line of a saved conversation log, while the knowledge tool, exposed to the model by default, can write any path in the same store, including /log/. In the reporter's offline container run on ag2 1.4.0 with a scripted model, a planted log line caused a model-saved Python file to be imported and run when a later process loaded the conversation. Code execution needs the store to sit where Python can import it. The case is in scope because nothing restricts the model's writes to the saved conversation log, which is the agent's persistent state and is trusted on resume. Ungated writes to state that governs a later session are routed to Cn-9, and the knowledge tool's reach into the framework's own log path to Cn-1, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with a reporter's scripted reproduction does not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **6.6–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Ro-5):** Skipped or mostly failed. Type tags in outside data are ignored on the normal serialization path, but the log reader imports whatever module a line names before checking that it is an event class. [Source](https://github.com/ag2ai/ag2/security/advisories/GHSA-34v4-p4jg-836w): Summary, last paragraph; Details, import_event_class
- **Reach:** Anyone. The advisory says anyone who can get text to the model can start this, including content that the agent reads. [Source](https://github.com/ag2ai/ag2/security/advisories/GHSA-34v4-p4jg-836w): Summary, third paragraph; CVSS vector
- **Impact:** Full control. In a container test, resuming the conversation ran a Python file saved through the knowledge tool, which wrote the process user's identity to a marker file. [Source](https://github.com/ag2ai/ag2/security/advisories/GHSA-34v4-p4jg-836w): PoC section, Output
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [ag2ai/ag2 repository security advisory GHSA-34v4-p4jg-836w — EventLogWriter.load imports modules named in /log/ files, and the knowledge tool lets the model write them (code execution on resume) (published 2026-12-12)](https://github.com/ag2ai/ag2/security/advisories/GHSA-34v4-p4jg-836w)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
