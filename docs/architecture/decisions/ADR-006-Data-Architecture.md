# ADR-006: Data Architecture

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**ADR ID:** ADR-006  
**Title:** Data Architecture  
**Status:** PROPOSED  
**Date:** 2026-12-13  
**Owner:** Data Architect  

---

## Context

AURIVO requires a complete logical data model covering users, households, alarms, schedules, routines, tasks, school management, behaviour intelligence, AI, consent, synchronisation, audit, and data deletion.

## Problem

Define the complete logical data model starting from the 18 Phase 2 entities, expanded to cover all functional areas, with clear data ownership, household isolation, encryption, retention, and deletion policies.

## Requirements Affected

- All FR-* requirements (data entities define feature data models)
- NFR-SEC-001 (encryption at rest)
- NFR-PRIV-001 through NFR-PRIV-005 (privacy requirements)
- FR-SYNC-001 through FR-SYNC-005 (synchronisation data model)

## Options Considered

| Option | Description |
|--------|-------------|
| Option A | 36-entity logical data model with Room (Android) / SwiftData/Core Data (iOS) | SELECTED |
| Option B | Single unified entity model across platforms | Rejected — platform-specific persistence differences |
| Option C | Cloud-first data model | Rejected — violates offline-first principle |

## Chosen Decision

**Option A: 36-entity logical data model with Room (Android) / SwiftData/Core Data (iOS)**

36 entities covering users, households, memberships, child profiles, devices, alarms, schedules, routines, tasks, school timetables, calendar events, voice preferences, language packs, behaviour observations, behaviour summaries, AI suggestions, acknowledgements, completion records, notifications, consent records, synchronisation records, audit logs, data export requests, deletion requests, model registry, model installations.

## Consequences

### Positive
- Complete data coverage of all functional requirements
- Clear household isolation (every household-scoped entity carries household_id)
- Clear data classification (Public/Internal/Sensitive/Highly Sensitive)
- Clear retention and deletion policies
- Cross-platform consistency via shared schema DDL

### Negative
- 36 entities is a substantial data model requiring careful migration discipline
- iOS persistence (SwiftData/Core Data) behaviour is UNVERIFIED until macOS/Xcode testing

## Security Implications

- All personal data encrypted at rest (AES-256)
- Keys stored in platform secure store (Keystore/Keychain)
- Household isolation enforced at query level
- Child data flagged as Highly Sensitive

## Privacy Implications

- Child data requires parent/guardian consent
- Behaviour observations require explicit consent
- Health data requires explicit consent
- Data retention policies defined per entity type
- Account deletion cascades to related data

## Operational Implications

- Schema migrations require coordinated client updates
- Contract registry maintained for version compatibility
- Backup and restore strategy defined per entity type

## Rejected Alternatives

- **Option B (single unified entity model):** Rejected because platform-specific persistence differences (Room vs SwiftData/Core Data) require platform-specific implementations.
- **Option C (cloud-first):** Rejected because it violates the offline-first principle.

## Evidence and References

- ARCH-06-DATA-ARCHITECTURE.md (full data architecture)
- DATA_REQUIREMENTS.md (18 Phase 2 entities, sensitivity, retention, encryption)
- ARCH-05-SHARED-CONTRACTS.md (shared contracts map 1:1 to logical entities)

## Open Questions

- OQ-024: LiteRT licence terms (Apache-2.0 heritage expected, not confirmed)

## Revisit Conditions

- Revisit when iOS persistence behaviour (SwiftData migration, CloudKit) is verified in macOS/Xcode
- Revisit when legal consent ages for GCC/Pakistan markets are confirmed by counsel

---

**Approver:** Product Owner  
**Approval Status:** PENDING