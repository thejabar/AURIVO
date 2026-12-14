# ADR-003: Android Native Architecture

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**ADR ID:** ADR-003  
**Title:** Android Native Architecture  
**Status:** PROPOSED  
**Date:** 2026-12-13  
**Owner:** Platform Architecture Lead — Android  

---

## Context

AURIVO requires a native Android implementation using Kotlin. The architecture must prioritise alarm reliability (Android AlarmManager exact alarms), offline-first operation, and integration with platform services (Health Connect, Activity Recognition, notifications).

## Problem

Define the Android architecture that satisfies DN-003 (native Kotlin) while meeting alarm reliability requirements (NFR-REL-001 to NFR-REL-006) and offline-first principles.

## Requirements Affected

- FR-WAKE-001 through FR-WAKE-024 (alarm requirements)
- NFR-REL-001 through NFR-REL-006 (alarm reliability)
- FR-DAILY-001 through FR-DAILY-013 (personal routines)
- FR-SYNC-001 through FR-SYNC-005 (synchronisation)

## Options Considered

| Option | Description |
|--------|-------------|
| Option A | Native Kotlin with Jetpack Compose, Room, WorkManager, AlarmManager (selected) |
| Option B | Flutter with native alarm modules |
| Option C | React Native with native alarm modules |

## Evaluation Criteria

| Criterion | Weight |
|-----------|--------|
| Alarm reliability (exact alarms, reboot recovery, permission handling) | Critical |
| Offline-first operation | High |
| Native platform integration | High |
| Development complexity | Medium |
| Team skill fit | Medium |

## Chosen Decision

**Option A: Native Kotlin with Jetpack Compose, Room, WorkManager, AlarmManager**

Native Kotlin with Jetpack Compose for UI, Room for local persistence, WorkManager for deferrable background work, AlarmManager for exact alarms, and Health Connect for health data.

## Consequences

### Positive
- Direct access to Android AlarmManager exact alarms (verified platform capability)
- Direct access to Health Connect for sleep/health data
- Direct access to Android Keystore for secure key storage
- Full control over alarm scheduling, reboot recovery, permission handling

### Negative
- iOS requires separate Swift implementation (code duplication)
- iOS build requires macOS/Xcode (RSK-014)

## Security Implications

- Android Keystore for encryption key storage
- EncryptedSharedPreferences for small sensitive values
- Room database encrypted with SQLCipher or platform cipher delegate
- Biometric authentication via androidx.biometric

## Privacy Implications

- Child data encrypted at rest
- Behaviour observations stored locally, not transmitted without consent
- Health Connect data accessed only with user permission

## Operational Implications

- Gradle build system on D:\AURIVO\sdk\android\
- Java JDK required on D:\AURIVO\sdk\java\
- Android SDK command-line tools on D:\AURIVO\sdk\android\

## Rejected Alternatives

- **Option B (Flutter):** Rejected because platform channel abstraction adds failure points to alarm scheduling (DN-003)
- **Option C (React Native):** Rejected because JS bridge adds failure points to alarm scheduling and tensor copying for AI inference

## Evidence and References

- ANDROID_PLATFORM.md (verified Android documentation, developer.android.com, 2026-12-13)
- DN-003 (native Kotlin + iOS Swift)
- ARCH-03-ANDROID-ARCHITECTURE.md (full architecture)

## Open Questions

- OQ-004: Android exact-alarm permissions — which OEMs impose additional background restrictions?
- OQ-017: Android USE_EXACT_ALARM (API 33+) upcoming Google Play policy impact

## Revisit Conditions

- Revisit when OEM-specific background restrictions are documented
- Revisit when Google Play policy on USE_EXACT_ALARM is clarified

---

**Approver:** Product Owner  
**Approval Status:** PENDING