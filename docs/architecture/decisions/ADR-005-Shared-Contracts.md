# ADR-005: Shared Contract Architecture

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**ADR ID:** ADR-005  
**Title:** Shared Contract Architecture  
**Status:** PROPOSED  
**Date:** 2026-12-13  
**Owner:** Data & Integration Architect  

---

## Context

AURIVO requires shared data contracts between native Kotlin (Android) and native Swift (iOS) codebases. The contracts define the data model exchanged between platforms for synchronisation, API contracts, and local database schema.

## Problem

Select the canonical shared contract format(s) that support offline-first operation, debuggability, and cross-platform compatibility without introducing unnecessary complexity.

## Requirements Affected

- All FR-* requirements (data contracts define feature data models)
- FR-SYNC-001 through FR-SYNC-005 (synchronisation requires shared contracts)
- DN-003 (native Kotlin + Swift, shared business logic and data contracts)

## Options Considered

| Option | Description | Decision |
|--------|-------------|----------|
| Option A | Protobuf (binary, schema-driven) | Rejected — over-engineered, binary obscures debugging, protoc toolchain complexity |
| Option B | Versioned JSON (text, self-describing) | **SELECTED** — native JSON on both platforms, no codegen, human-readable |
| Option C | SQLite schema contract (shared DDL) | Selected for local database consistency |
| Option D | OpenAPI (HTTP REST) | Selected for optional cloud API surface |
| Option E | Event contracts (JSON event envelopes) | Selected for synchronisation events/outbox |

## Evaluation Criteria

| Criterion | Weight |
|-----------|--------|
| Cross-platform support (Kotlin + Swift) | High |
| Human readability / debuggability | High |
| Schema evolution (backward/forward compat) | High |
| Build complexity | Medium |
| Offline-first suitability | High |
| AURIVO relevance (modest sync volume, debuggability) | High |

## Chosen Decision

**Versioned JSON as canonical shared contract format**, supplemented by:
- SQLite schema contract (shared DDL) for local database consistency
- OpenAPI for optional cloud API surface
- JSON event contracts for synchronisation events/outbox
- Protobuf explicitly NOT selected as primary format

## Consequences

### Positive
- No code generation toolchain required
- Human-readable for debugging child/sensitive data
- Native JSON support on both platforms
- Explicit schema_version for compatibility

### Negative
- JSON is more verbose than binary formats (negligible for family-scale data)
- No built-in schema enforcement at wire level (mitigated by explicit versioning)

## Security Implications

- Contract fields classified by privacy sensitivity (Public/Internal/Sensitive/Highly Sensitive)
- Child data contracts marked Highly Sensitive
- Encryption at rest applied to all personal data

## Privacy Implications

- Contract fields include consent records and permission grants
- Child data contracts require explicit parental consent
- Data minimisation: only necessary fields included in contracts

## Operational Implications

- Contract registry maintained as JSON file
- Schema changes require coordinated client updates
- MAJOR version bumps require client app update

## Rejected Alternatives

- **Protobuf:** Rejected because AURIVO's synchronisation volumes are modest; binary format reduces debuggability of child/sensitive data; protoc toolchain adds build complexity without compensating benefit.

## Evidence and References

- ARCH-05-SHARED-CONTRACTS.md (full contract specifications)
- DN-003 (native Kotlin + Swift, shared data contracts)
- DATA_REQUIREMENTS.md (18 Phase 2 entities)

## Open Questions

- OQ-003: Encrypted optional cloud sync — sync protocol and conflict resolution strategy

## Revisit Conditions

- Revisit when cloud sync protocol is selected (OQ-003)
- Revisit if synchronisation volumes grow significantly

---

**Approver:** Product Owner  
**Approval Status:** PENDING