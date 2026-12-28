# IDEsaster Shows How Agent File Writes Can Activate Trusted IDE Features

**Date:** 2026-08-05

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** No deployment assessed.

**Outside boundary:** All deployment-specific scoring inputs. The cited source is retained as research context; this record assigns no AIDEFEND control mappings.

## Observation

The IDEsaster research describes prompt injection that reaches sensitive behavior through built-in IDE features after attacker-controlled content, such as rule files, MCP server output or added URLs, enters the agent's context. It reports findings across multiple products, so it defines a vulnerability class rather than one deployment boundary suitable for a single score.

## Related records

- Related record: [cursor-agent-json-schema-auto-fetch-cve-2025-49150](../cursor-agent-json-schema-auto-fetch-cve-2025-49150/README.md)
- Related record: [roo-code-search-files-schema-boundary-cve-2025-53097](../roo-code-search-files-schema-boundary-cve-2025-53097/README.md)
- Related record: [cursor-agent-editor-settings-write-cve-2025-54130](../cursor-agent-editor-settings-write-cve-2025-54130/README.md)
- Related record: [roo-code-editor-settings-autoapproval-cve-2025-53536](../roo-code-editor-settings-autoapproval-cve-2025-53536/README.md)
- Related record: [zed-agent-project-settings-permission-cve-2025-55012](../zed-agent-project-settings-permission-cve-2025-55012/README.md)
- Related record: [cursor-agent-code-workspace-settings-cve-2025-61590](../cursor-agent-code-workspace-settings-cve-2025-61590/README.md)
- Related record: [roo-code-code-workspace-autoapproval-cve-2025-58372](../roo-code-code-workspace-autoapproval-cve-2025-58372/README.md)
- Related record: [copilot-vscode-multi-root-workspace-cve-2025-64660](../copilot-vscode-multi-root-workspace-cve-2025-64660/README.md)

## Scoring disposition

IDEsaster describes more than ten AI IDE products and multiple mechanisms. Product/CVE paths have separate case records and admission decisions. Remaining variants need a reconciled product-specific boundary and control outcome; the aggregate has no single ERS.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Several products. The research reports one class of flaw across several AI coding products, and the record describes no single product's failure on its own.

## Sources

- [AIDEFEND in Action — IDEsaster Shows How Agent File Writes Can Activate Trusted IDE Features](https://aidefendlabs.com/en/aia/2026-08/004-idesaster-ai-ide-native-feature-abuse.html)
- [Primary source — IDEsaster: A Novel Vulnerability Class in AI IDEs](https://maccarita.com/posts/idesaster/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
