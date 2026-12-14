# ADR-004: iOS Native Architecture

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**ADR ID:** ADR-004  
**Title:** iOS Native Architecture  
**Status:** PROPOSED (AlarmKit items UNVERIFIED — B-001)  
**Date:** 2026-12-13  
**Owner:** Platform Architecture Lead — iOS  

---

## Context

AURIVO requires a native iOS implementation using Swift. The architecture must prioritise alarm reliability while acknowledging that iOS AlarmKit behaviour is unverified (B-001) until tested in a macOS/Xcode environment.

## Problem

Define the iOS architecture that satisfies DN-003 (native Swift) while acknowledging that iOS AlarmKit behaviour is unverified until verified in macOS/Xcode.

## Requirements Affected

- FR-WAKE-001 through FR-WAKE-024 (alarm requirements)
- NFR-REL-001 through NFR-REL-006 (alarm reliability)
- FR-DAILY-001 through FR-DAILY-013 (personal routines)

## Options Considered

| Option | Description |
|--------|-------------|
| Option A | Native Swift with SwiftUI, SwiftData/Core Data, AlarmKit (weak-linked), UserNotifications | PROPOSED |
| Option B | Flutter with native alarm modules | Rejected |
| Option C | React Native with native alarm modules | Rejected |

## Evaluation Criteria

| Criterion | Weight |
|-----------|--------|
| Alarm reliability (native OS alarm scheduling) | Critical |
| Offline-first operation | High |
| Native platform integration | High |
| Development complexity | Medium |
| Team skill fit | Medium |

## Chosen Decision

**Option A: Native Swift with SwiftUI, SwiftData/Core Data, AlarmKit (weak-linked), UserNotifications**

Native Swift with SwiftUI for UI, SwiftData/Core Data for local persistence, AlarmKit (weak-linked, iOS 26+) for alarms, UserNotifications for notifications, HealthKit for health data.

## Consequences

### Positive
- Direct access to iOS AlarmKit (when available on iOS 26+)
- Direct access to HealthKit for sleep/health data
- Direct access to Keychain for secure key storage
- Full control over alarm scheduling within iOS constraints

### Negative
- iOS AlarmKit behaviour is UNVERIFIED (B-001) until macOS/Xcode testing
- iOS build requires macOS/Xcode (RSK-014)
- AlarmKit only available on iOS 26+; older devices use UNCalendarNotificationTrigger fallback

## Security Implications

- iOS Keychain for encryption key storage
- LocalAuthentication for biometric authentication
- Encrypted local storage via file protection classes

## Privacy Implications

- HealthKit data accessed only with user permission
- Core Motion data accessed only with user permission
- Location data accessed only with user permission

## Operational Implications

- Xcode required on macOS for iOS builds
- Remote Mac/CI strategy required (RSK-014)
- iOS build cannot be verified on Windows workstation

## Rejected Alternatives

- **Option B (Flutter):** Rejected because platform channel abstraction adds failure points to alarm scheduling (DN-003)
- **Option C (React Native):** Rejected because JS bridge adds failure points to alarm scheduling

## Evidence and References

- IOS_PLATFORM.md (verified iOS documentation, developer.apple.com, 2026-12-13)
- DN-003 (native Kotlin + iOS Swift)
- ARCH-04-IOS-ARCHITECTURE.md (full architecture)
- IOS_ALARMKIT_VERIFICATION.md (17-item verification checklist)

## Open Questions

- OQ-017: iOS AlarmKit availability — which iOS versions and device models support it?
- OQ-018: iOS on-device STT/TTS language coverage for Urdu and Arabic
- OQ-019: iOS build strategy — remote Mac/CI configuration

## Revisit Conditions

- Revisit when iOS AlarmKit is verified in macOS/Xcode environment (B-001)
- Revisit when Urdu/Arabic language benchmarks are complete (B-002, B-003)

---

**Approver:** Product Owner  
**Approval Status:** PENDING (AlarmKit items BLOCKED by B-001)