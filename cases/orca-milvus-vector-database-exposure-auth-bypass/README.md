# Vector Databases Are Not Just Vectors: Orca Vector-Database Exposure Findings

**Date:** 2026-08-05

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** No deployment assessed.

**Outside boundary:** All deployment-specific scoring inputs. The cited source is retained as research context; this record assigns no AIDEFEND control mappings.

## Observation

Orca reported exposed vector databases containing sensitive data. The exposure findings describe infrastructure risk, not one confirmed intrusion into an identified AI workload.

## Scoring disposition

Orca documents exposed vector stores but identifies no bounded AI workload consuming a specific exposed store, so no deployment can be assessed.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Several products. The report covers a population of exposed vector databases and describes no single product's failure on its own.

## Sources

- [AIDEFEND in Action — Vector Databases Are Not Just Vectors: Orca Exposure Findings and Milvus Authentication Failures](https://aidefendlabs.com/en/aia/2026-08/005-orca-milvus-vector-database-exposure-auth-bypass.html)
- [Primary source — The AI Data You Forgot to Lock: How Exposed Vector Databases Put Organizations at Risk](https://orca.security/resources/blog/vector-database-security-risks/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
