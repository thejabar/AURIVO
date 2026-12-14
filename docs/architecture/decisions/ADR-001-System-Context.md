# ADR-001: System Context and External System Boundaries

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**ADR ID:** ADR-001  
**Title:** System Context and External System Boundaries  
**Status:** PROPOSED  
**Date:** 2026-12-13  
**Owner:** Principal Software Architect  

---

## Context

AURIVO Life Manager is a mobile application for Android and iOS that provides intelligent alarms, personal routines, family coordination, school management, and offline AI assistance. The system must define its boundaries with external systems, actors, and platforms.

## Problem

The system context must be clearly defined to establish:
- What is inside the AURIVO system boundary
- What external systems interact with AURIVO
- What trust boundaries exist
- What data flows cross those boundaries

Without a clear system context, architecture decisions cannot be consistently made across Android, iOS, and shared components.

## Requirements Affected

- All FR-* requirements (functional requirements define system behaviour)
- NFR-SEC-001 through NFR-SEC-006 (security requirements define trust boundaries)
- NFR-PRIV-001 through NFR-PRIV-005 (privacy requirements define data boundaries)
- NFR-REL-001 through NFR-REL-006 (reliability requirements define alarm boundaries)

## Options Considered

| Option | Description |
|--------|-------------|
| Option A | Define system context with six internal modules (Aurivo Wake, Intelligence, Family, Daily, Patterns, Local AI) as container boundaries |
| Option B | Define system context with flat application boundary (no internal module boundaries) |
| Option C | Define system context with cloud service as primary boundary (cloud-first architecture) |

## Evaluation Criteria

| Criterion | Weight |
|-----------|--------|
| Alignment with DN-003 (native Android + native Swift) | High |
| Support for offline-first operation | High |
| Clear trust boundaries for security and privacy | High |
| Clarity of external dependencies | Medium |
| Alignment with product vision | High |

## Chosen Decision

**Option A: Six internal modules as container boundaries**

The system context defines six internal modules (Aurivo Wake, Aurivo Intelligence, Aurivo Family, Aurivo Daily, Aurivo Patterns, Aurivo Local AI) as container boundaries within a single mobile application. External systems include Android OS, iOS OS, optional cloud backend, and app stores. Trust boundaries are defined at device, application, household, cloud, and AI model levels.

## Consequences

### Positive
- Clear separation of concerns between modules
- Explicit trust boundaries for security and privacy analysis
- Native platform integration is explicit (Android AlarmManager, iOS AlarmKit)
- Offline-first is explicit (core modules work without cloud)

### Negative
- None significant

## Security Implications

- Trust boundaries define where encryption and authentication are required
- Cloud boundary requires TLS 1.2+ and encryption at rest
- Device boundary requires secure key storage (Keystore/Keychain)

## Privacy Implications

- Household boundary enforces household isolation (NFR-SEC-005)
- Child boundary requires guardian authorisation (FR-FAMILY-003)
- Cloud boundary requires consent-gated synchronisation (FR-AUTH-008)

## Operational Implications

- CI/CD pipeline must build both Android and iOS variants
- iOS build requires macOS/Xcode (RSK-014)
- Remote Mac/CI strategy required for iOS releases

## Rejected Alternatives

- **Option B (flat application boundary):** Rejected because it does not provide clear module boundaries for security and privacy analysis.
- **Option C (cloud-first):** Rejected because it violates the offline-first principle (PRODUCT_VISION.md).

## Evidence and References

- DECISION_LOG.md — DN-003 (native Kotlin + Swift)
- MASTER_SPECIFICATION.md — §1 (brand), §2 (governing principles), §3 (modules)
- PRODUCT_VISION.md — vision, target users, core capabilities
- docs/09-mobile-platform-architecture/ANDROID_PLATFORM.md
- docs/09-mobile-platform-architecture/IOS_PLATFORM.md

## Open Questions

- OQ-017: iOS AlarmKit availability — which iOS versions and device models support it?
- OQ-018: iOS on-device STT/TTS language coverage for Urdu and Arabic

## Revisit Conditions

- Revisit when iOS AlarmKit is verified in macOS/Xcode environment (B-001)
- Revisit when Urdu/Arabic language benchmarks are complete (B-002, B-003)
- Revisit when cloud sync protocol is selected (OQ-003)

---

**Approver:** Product Owner  
**Approval Status:** PENDING (DN-003 already approved; this ADR elaborates DN-003)