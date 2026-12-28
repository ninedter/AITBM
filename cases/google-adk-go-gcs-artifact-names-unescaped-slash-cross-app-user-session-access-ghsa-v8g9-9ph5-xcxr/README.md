# Google ADK for Go built Cloud Storage artifact names from unescaped IDs, so a slash in an app name, user ID or session ID could let one owner reach another's agent artifacts

**Date:** 2026-12-18

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: an application built with Google's Agent Development Kit for Go (google.golang.org/adk/v2 2.0.0 to before 2.11.0, or google.golang.org/adk 0.1.0 to before 1.12.0) that stores artifacts with the gcsartifact Cloud Storage service in a bucket shared by several apps, users or sessions, where a caller can influence an app name, user ID or session ID that contains a slash. No deployment, organisation or model is identified.

**Outside boundary:** This is a maintainer repository advisory; no CVE, reproduction run, exploitation or victim is stated. The advisory says the ADK REST server's artifact routes do not accept a slash inside a path segment and that filenames have not been a vector since v0.4.0. Buckets given to a single tenant, other artifact backends and the ADK for Python file artifact service (a separate record) are not covered. The fixed releases were not independently tested.

## Observation

GHSA-v8g9-9ph5-xcxr (published 2026-12-18, severity high, CWE-639 and CWE-706) states that ADK for Go's Cloud Storage artifact service stored each artifact version under one object name made by joining app name, user ID, session ID, filename and version with slashes, without escaping any field. The advisory's table shows three different owners that all resolve to one object, for example app travelbot/sales with user john and app travelbot with user sales/john. A caller who controls one of these IDs on a shared bucket can list, read, add versions to and delete another owner's artifacts. In v0.1.0 to v0.3.0 a filename containing a slash could also move the boundaries. The advisory names the paths by which such IDs arrive: values an application passes to the runner or service, run requests whose JSON body carries the user or session ID, Agent Engine deployments whose app name can be a resource name, and Pub/Sub triggers whose user ID is a subscription name. Versions 2.11.0 and 1.12.0 (both released 2026-12-18) escape the fields. Objects already stored under old names that contain a slash stay exposed until they are copied to escaped names and the service is switched to the new constructor.

### Observed or reported sequence

1. Several apps, users or sessions share one Cloud Storage bucket through ADK for Go's gcsartifact service.
2. A caller who controls an app name, user ID or session ID supplies a value containing a slash, for example in the JSON body of a run request, so that the joined object name or listing prefix equals another owner's.
3. The service lists, returns, adds versions to or deletes the other owner's artifacts, which an agent can also load into a model's context.

### Controls reported as holding

- None observed. The advisory states that filename validation since v0.4.0 and the REST server's artifact routes already refused slashes in those positions, and it offers workarounds (reject slashes in IDs, or give each tenant its own bucket); none of these, nor the 2.11.0 and 1.12.0 fixes, was independently tested.

## Related records

- Related record: [google-adk-file-artifact-service-cross-app-namespace-cve-2026-115522](../google-adk-file-artifact-service-cross-app-namespace-cve-2026-115522/README.md)
- Related record: [mem0-session-scope-delimiter-collision-cross-tenant-history-cve-2026-116575](../mem0-session-scope-delimiter-collision-cross-tenant-history-cve-2026-116575/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Advisory. The google/adk-go repository advisory GHSA-v8g9-9ph5-xcxr (published 2026-12-18, severity high, no CVE listed) states that the Cloud Storage artifact service in ADK for Go joined the app name, user ID, session ID, filename and version with a slash and escaped none of them. A slash inside an ID moves the field boundaries, so different owners can share one object name, or one owner's listing prefix can cover another's objects. On a bucket shared by several apps, users or sessions, a caller who controls one of these IDs could list, read, add versions to and delete another owner's artifacts. The case is in scope because the artifact service holds files that agents save and that ADK's load_artifacts tool brings into a model's context, and the defect opens them to a principal who does not own them. The boundary is routed to Cn-1 (data boundaries between apps, users and sessions), as a candidate only. No exact case for this artifact service was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (SecureFlow SF-0051 and the matching brief describe agent workflows in the ADK for Python repository, not this service); that search is a dated negative, not universal absence. The candidate route admits only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with no published reproduction or observed run does not meet that gate, and under the library's scoring rule this evidence carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.3–6.9** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. App name, user ID and session ID were joined into storage object names without escaping, although filename validation and the REST artifact routes already refused slashes. [Source](https://github.com/google/adk-go/security/advisories/GHSA-v8g9-9ph5-xcxr): Impact section, first paragraphs and the paragraph after the object-name table
- **Reach:** Account or added item. The caller must control an app name, user ID or session ID on a shared bucket, and the advisory's severity vector is network with low privileges. [Source](https://github.com/google/adk-go/security/advisories/GHSA-v8g9-9ph5-xcxr): Impact section, paragraph before the object-name table; Severity (CVSS) field
- **Impact:** Data or action. The maintainers state that such a caller can list, read, add versions to and delete another owner's stored artifacts. [Source](https://github.com/google/adk-go/security/advisories/GHSA-v8g9-9ph5-xcxr): Impact section, paragraph before the object-name table
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [google/adk-go repository security advisory GHSA-v8g9-9ph5-xcxr — GCS artifact service object names are ambiguous across apps, users and sessions (published 2026-12-18)](https://github.com/google/adk-go/security/advisories/GHSA-v8g9-9ph5-xcxr)
- [google/adk-go release v2.11.0 — Security section, gcsartifact entry (2026-12-18)](https://github.com/google/adk-go/releases/tag/v2.11.0)
- [google/adk-go release v1.12.0 — Security section, gcsartifact entry (2026-12-18)](https://github.com/google/adk-go/releases/tag/v1.12.0)
- [google/adk-go v2.10.0 source — tool/loadartifactstool/load_artifacts_tool.go (load_artifacts tool)](https://github.com/google/adk-go/blob/v2.10.0/tool/loadartifactstool/load_artifacts_tool.go)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
