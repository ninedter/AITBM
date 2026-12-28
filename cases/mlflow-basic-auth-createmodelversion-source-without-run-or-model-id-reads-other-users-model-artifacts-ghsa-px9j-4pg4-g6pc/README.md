# MLflow basic-auth let a user create a model version whose source pointed at another user's model or run without naming its run or model id, then download that user's artifacts through their own model

**Date:** 2026-12-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: an MLflow tracking server from 3.7.0 up to but not including 3.17.0 (advisory; patched 3.17.0) running the built-in basic-auth app with permissions restricted (for example default_permission NO_PERMISSIONS), with an authenticated attacker holding UPDATE on any registered model (creating one grants it) and knowing the victim's registered model name and version, logged model id or run id. The deployment and users are not identified.

**Outside boundary:** This is a maintainer repository advisory with a proof-of-concept results table but no response capture; no CVE identifier is assigned to this follow-up, and no deployment, exploitation or victim is stated. Servers with the default default_permission READ, where every user can already read every resource, are stated to be unaffected in effect. The broader pre-3.7.0 weakness in which basic-auth did not check permissions on the artifact download routes is excluded by the advisory and not assessed. The parent flaw GHSA-gqch-g4w5-7qcw (CVE-2026-69148, fixed in 3.15.0) is described here as context and is not separately assessed. The other MLflow records cover different routes. MLflow 3.17.0 and later are not assessed.

## Observation

Advisory GHSA-px9j-4pg4-g6pc, published by the MLflow maintainers on 2026-12-16 and crediting finders bogdancherniy11-sudo and manus-use, states that with the basic-auth app (mlflow server --app-name basic-auth), an authenticated user who can update one registered model can create a version of it whose source points at another user's model or run, without sending run_id or model_id; the authorization check never looks at source, the store resolves a models:/ source to the other resource's storage location below the authorization layer and saves it on the new version, and GET /model-versions/get-artifact on the caller's own model then serves the other user's files. Affected source forms are models:/\<registered model\>/\<version\>, models:/\<logged model id\>, mlflow-artifacts:/\<experiment id\>/\<run id\>/artifacts/... when the server proxies artifacts, and runs:/\<run id\>/\<path\> when it does not. The advisory describes the code path in validate_can_create_model_version (mlflow/server/auth/__init__.py), _validate_source_run (mlflow/server/handlers.py), SqlAlchemyStore.create_model_version and get_model_version_artifact_handler. Its proof of concept, on a basic-auth server with default_permission NO_PERMISSIONS and two non-admin users, reports that the attacker's direct control requests for the victim's run artifacts, registered model artifacts and logged model record returned 403 (although on 3.7.0 the logged-model artifact was also directly downloadable), while creating a version of the attacker's own model with only name and source returned 200 and get-artifact returned the victim's file for all four source forms on 3.7.0 and 3.16.1; on 3.17.0 creation returned 403 or 400. The advisory states that artifacts can include model weights, MLmodel files, training data samples and any secrets stored as artifacts, that the issue is read-only, and that with the default default_permission READ it matters only on servers where permissions are restricted. It is an incomplete-fix follow-up to GHSA-gqch-g4w5-7qcw (CVE-2026-69148, published 2026-08-04), whose 3.15.0 fix checked READ on the source run or logged model only when run_id or model_id was included. The advisory lists mlflow \>=3.7.0, \<3.17.0 as affected, CWE-639 and CWE-863, and publishes CVSS 3.1 6.5; 3.17.0 (#26037) requires READ on the source registered model and rejects runs:/, mlflow-artifacts:/ and logged-model sources unless the owning run or model is named and checked.

### Observed or reported sequence

1. An authenticated user on an MLflow 3.7.0 to 3.16.x basic-auth server with restricted permissions creates a registered model, gaining UPDATE on it, and learns the victim's model name and version, logged model id or run id, per the advisory.
2. The user calls POST /api/2.0/mlflow/model-versions/create with only name and a source pointing at the victim's model, logged model or run artifacts; the authorization check ignores source and the store saves the victim's artifact location on the new version.
3. The user calls GET /model-versions/get-artifact on their own model version, which is authorised against their own model and serves the victim's files, per the advisory's proof of concept.

### Controls reported as holding

- Direct requests for the victim's run artifacts, registered model artifacts and logged model record returned 403 in the proof of concept, per the advisory, and the CreateModelVersion source path got around those checks; logged-model artifacts, however, could be downloaded directly before 3.11.1.
- The 3.15.0 fix for CVE-2026-69148 checked READ when run_id or model_id was sent, per the advisory, but not when only source was sent.
- MLflow 3.17.0 refuses the four source forms without the owning resource; the fix was not independently tested and is not an observed held control.

## Related records

- Related record: [mlflow-tracking-server-missing-authorization-privilege-escalation-cve-2026-118625](../mlflow-tracking-server-missing-authorization-privilege-escalation-cve-2026-118625/README.md)
- Related record: [mlflow-trace-artifactlocation-tag-overwrite-cross-experiment-trace-read-cve-2026-150441](../mlflow-trace-artifactlocation-tag-overwrite-cross-experiment-trace-read-cve-2026-150441/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Advisory. The MLflow maintainers' repository advisory GHSA-px9j-4pg4-g6pc (published 2026-12-16) states that with the basic-auth app, from 3.7.0 up to but not including 3.17.0, an authenticated user who can update one registered model can create a version of it whose source points at another user's registered model version, logged model or run artifacts without sending run_id or model_id, because the authorization check never looks at source, and can then read the other user's files through GET /model-versions/get-artifact on their own model; it is an incomplete-fix follow-up to GHSA-gqch-g4w5-7qcw (CVE-2026-69148), whose 3.15.0 fix checked READ only when run_id or model_id was included. The advisory's proof of concept table reports create 200 and get-artifact 200 returning the victim's file for four source forms on 3.7.0 and 3.16.1 and refusal on 3.17.0; no response capture is published, and no deployment, exploitation or victim is stated, and no CVE identifier is assigned to the follow-up. Under the host-inheritance rule the MLflow model registry and artifact store are AI infrastructure; artifacts it serves can include model weights and training data samples. A registry read path that reaches resources outside the caller's permissions is routed to Cn-1 as a candidate only. No exact case for this advisory was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19); that product, identifier and keyword search is a dated negative, not universal absence. The candidate routes (Cn-1) admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory and a fix release do not meet that gate, and under the library's scoring rule a maintainer's description of a mechanism carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.1–6.6** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.7. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-2):** Skipped or mostly failed. The permission check for creating a model version never looks at the source field, which the server then uses to locate the files. [Source](https://github.com/mlflow/mlflow/security/advisories/GHSA-px9j-4pg4-g6pc): GHSA-px9j-4pg4-g6pc (published 2026-12-16): Summary, first paragraph and source list.
- **Reach:** Account or added item. The attacker needs an ordinary account that can update one registered model, and must know the victim's model or run identifiers. [Source](https://github.com/mlflow/mlflow/security/advisories/GHSA-px9j-4pg4-g6pc): GHSA-px9j-4pg4-g6pc (published 2026-12-16): Summary, first paragraph and source list.
- **Impact:** Data or action. In the advisory's test, the attacker received the victim's file for all four kinds of source reference on two affected versions. [Source](https://github.com/mlflow/mlflow/security/advisories/GHSA-px9j-4pg4-g6pc): GHSA-px9j-4pg4-g6pc: Proof of concept, results table; Impact, first two sentences.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [mlflow/mlflow repository security advisory GHSA-px9j-4pg4-g6pc — CreateModelVersion without run_id or model_id lets basic-auth users read other users' model and run artifacts (published 2026-12-16)](https://github.com/mlflow/mlflow/security/advisories/GHSA-px9j-4pg4-g6pc)
- [mlflow/mlflow repository security advisory GHSA-gqch-g4w5-7qcw (CVE-2026-69148) — CreateModelVersion source validation does not check READ permission on referenced run_id (published 2026-08-04)](https://github.com/mlflow/mlflow/security/advisories/GHSA-gqch-g4w5-7qcw)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
