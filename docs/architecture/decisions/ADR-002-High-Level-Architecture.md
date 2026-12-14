# ADR-002: High-Level Layered Architecture

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**ADR ID:** ADR-002  
**Title:** High-Level Layered Architecture  
**Status:** PROPOSED  
**Date:** 2026-12-13  
**Owner:** Principal Software Architect  

---

## Context

AURIVO requires a modular architecture that separates concerns across presentation, business logic, alarm scheduling, family management, personal routines, AI intelligence, local persistence, synchronisation, security, and observability. The architecture must support native Android (Kotlin) and native iOS (Swift) implementations with shared business logic and data contracts.

## Problem

Without a defined layered architecture, the two native codebases (Kotlin/Swift) could diverge significantly, leading to inconsistent behaviour, duplicated logic, and difficulty maintaining alarm reliability across platforms.

## Requirements Affected

- All FR-* requirements (functional requirements define layer responsibilities)
- NFR-REL-001 through NFR-REL-006 (alarm reliability defines layer boundaries)
- NFR-SEC-001 through NFR-SEC-006 (security defines cross-cutting layer)
- NFR-ACC-001 through NFR-ACC-006 (accessibility defines presentation layer)
- DN-003 (native Kotlin + Swift with shared business logic)

## Options Considered

| Option | Description |
|--------|-------------|
| Option A | 16-layer architecture with strict dependency direction (higher layers call lower layers only) |
| Option B | 3-tier architecture (presentation, business, data) |
| Option C | Microservices architecture (backend services for each domain) |

## Evaluation Criteria

| Criterion | Weight |
|-----------|--------|
| Supports offline-first operation | High |
| Alarm engine isolation from AI/network | Critical |
| Shared business logic across platforms | High |
| Clear dependency direction | High |
| Testability | Medium |
| Implementation complexity | Medium |

## Chosen Decision

**Option A: 16-layer architecture with strict dependency direction**

Layers (highest to lowest):
1. Presentation (UI)
2. Application Orchestration
3. Domain Services
4. Scheduling/Alarm Engine
5. Family/Household
6. Personal Routine
7. School/Child
8. Intelligence/Recommendation
9. Local AI Runtime
10. Voice/Language
11. Notification
12. Local Persistence
13. Synchronisation (optional)
14. Backend Services (optional)
15. Security/Privacy (cross-cutting)
16. Observability/Diagnostics (cross-cutting)

Dependency rule: A layer may only call layers below it. Layer 4 (Alarm Engine) is isolated from AI, network, and cloud layers.

## Consequences

### Positive
- Alarm engine is isolated from AI and network (NFR-REL-006)
- Clear dependency direction prevents circular dependencies
- Shared business logic can be implemented identically on both platforms
- Offline-first is structurally enforced (Layer 4 does not depend on Layer 13/14)

### Negative
- Increased layer count adds abstraction overhead
- Some layers may be thin on one platform (e.g., iOS AlarmKit is UNVERIFIED)

## Security Implications

- Layer 15 (Security/Privacy) is cross-cutting and enforces RBAC, consent, encryption
- Layer 4 (Alarm Engine) does not depend on Layer 15 for alarm triggering (native OS handles it)
- Cloud layer (Layer 14) is optional and never required for alarms

## Privacy Implications

- Layer 15 enforces consent management and data minimisation
- Layer 5 (Family/Household) enforces household isolation
- Layer 9 (Local AI) processes data on-device only

## Operational Implications

- CI/CD pipeline builds both Android and iOS variants
- iOS build requires macOS/Xcode (RSK-014)
- Remote Mac/CI strategy required

## Rejected Alternatives

- **Option B (3-tier):** Rejected because it does not provide sufficient separation for alarm reliability, AI isolation, and offline-first guarantees.
- **Option C (microservices):** Rejected because it is over-engineered for family-scale data and increases operational complexity.

## Evidence and References

- DECISION_LOG.md — DN-003 (native Kotlin + Swift)
- ARCH-01-SYSTEM-CONTEXT.md — system context diagram
- ARCH-03-ANDROID-ARCHITECTURE.md — Android implementation details
- ARCH-04-IOS-ARCHITECTURE.md — iOS implementation details

## Open Questions

- OQ-003: Encrypted optional cloud sync — sync protocol and conflict resolution strategy

## Revisit Conditions

- Revisit when cloud sync protocol is selected (OQ-003)
- Revisit when iOS AlarmKit is verified (B-001)

---

**Approver:** Product Owner  
**Approval Status:** PENDING