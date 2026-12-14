# ADR-008: Alarm and Routine Engine Architecture

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**ADR ID:** ADR-008  
**Title:** Alarm and Routine Engine Architecture  
**Status:** PROPOSED  
**Date:** 2026-12-13  
**Owner:** Platform Architecture Lead — Android/iOS  

---

## Context

AURIVO requires a deterministic alarm and routine engine where alarms are triggered by the native OS, never by AI. The engine uses a 13-state alarm state model where delivered/acknowledged/completed are distinct events.

## Problem

Define the alarm and routine engine architecture that guarantees deterministic alarm scheduling, clear state transitions, and honest documentation of alarm reliability limitations.

## Requirements Affected

- FR-WAKE-001 through FR-WAKE-024 (all alarm requirements)
- NFR-REL-001 through NFR-REL-006 (alarm reliability)
- FR-DAILY-001 through FR-DAILY-013 (personal routines)
- PRODUCT_VISION.md (alarms never depend on AI)

## Options Considered

| Option | Description |
|--------|-------------|
| Option A | Native OS alarm engines with shared 13-state model (SELECTED) |
| Option B | Application-level alarm scheduling | Rejected — cannot guarantee reliability across reboot/power-off |
| Option C | Cloud-synced alarm scheduling | Rejected — violates offline-first principle |

## Chosen Decision

**Option A: Native OS alarm engines with shared 13-state alarm state model**

Android AlarmManager (exact alarms) and iOS AlarmKit (UNVERIFIED — B-001) handle critical scheduling. A shared 13-state model (SCHEDULED → DELIVERED → ACKNOWLEDGED → USER_CONFIRMED_AWAKE → ROUTINE_STARTED → TASK_COMPLETED → READY_TO_LEAVE → DEPARTURE_CONFIRMED → MISSED → CANCELLED → INTERRUPTED → RECOVERY_REQUIRED) tracks alarm state deterministically.

## Consequences

### Positive
- Alarms triggered by native OS, never by AI model (NFR-REL-006)
- Clear state transitions with timestamps
- Honest documentation of alarm reliability limitations
- Reboot recovery via BOOT_COMPLETED (Android) / app relaunch (iOS)

### Negative
- iOS AlarmKit behaviour UNVERIFIED (B-001)
- Alarms cleared on device power-off (Android) / no execution while off (iOS)
- Exact-alarm permission revocable on Android (cancels all exact alarms)

## Security Implications

- Alarm data encrypted at rest
- Alarm state persisted locally
- Permission revocation detected and reported to user

## Privacy Implications

- Alarm data is personal; encrypted at rest
- Alarm state shared with family members only with consent
- No alarm data transmitted to cloud without consent

## Operational Implications

- Recovery coordinator handles reboot, permission revocation, time-zone changes
- Reliability diagnostics document permission status, battery saver, DND
- Missed-alarm detection triggers escalation and emergency fallback

## Rejected Alternatives

- **Option B (application-level alarm scheduling):** Rejected because it cannot guarantee reliability across reboot/power-off.
- **Option C (cloud-synced alarm scheduling):** Rejected because it violates the offline-first principle.

## Evidence and References

- ARCH-08-ALARM-ROUTINE-ENGINE.md (full alarm engine architecture)
- ALARM_STATE_MODEL.md (13-state alarm state model)
- FR-WAKE-001 through FR-WAKE-024 (alarm requirements)
- NFR-REL-001 through NFR-REL-006 (alarm reliability requirements)

## Open Questions

- OQ-004: Android exact-alarm permissions — which OEMs impose additional background restrictions?
- OQ-005: What cannot be guaranteed when powered off/restricted/deprived of permissions?
- OQ-017: iOS AlarmKit availability — which iOS versions and device models?

## Revisit Conditions

- Revisit when iOS AlarmKit is verified (B-001)
- Revisit when OEM-specific background restrictions are documented

---

**Approver:** Product Owner  
**Approval Status:** PENDING