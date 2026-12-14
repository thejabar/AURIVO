# ALARM RELIABILITY REVIEW

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**Work Package:** WP-3R.8 — Alarm Reliability Architecture Review  
**Version:** 1.0  
**Status:** Draft — Phase 3 Remediation  
**Date:** 2026-12-13  
**Related:** FR-WAKE-001 through FR-WAKE-024, ARCH-03-ANDROID-ARCHITECTURE.md, ARCH-04-IOS-ARCHITECTURE.md, ARCH-08-ALARM-ROUTINE-ENGINE.md, ALARM_STATE_MODEL.md, NFR-REL-001 through NFR-REL-006, DECISION_LOG DN-003  

---

## 1. Purpose

Review the alarm reliability architecture to ensure that critical alarms are delivered reliably, that failures are detected and diagnosed, and that users are never misled about alarm reliability.

---

## 2. Alarm Reliability Architecture Overview

The AURIVO alarm engine uses native OS alarm APIs (Android AlarmManager / iOS AlarmKit) with a deterministic 13-state alarm state machine. Alarms are triggered by the OS, never by AI. The architecture prioritises exact-alarm permissions, reboot recovery, and alarm reliability diagnostics.

---

## 3. Failure Mode Analysis

| Failure Mode | Detection | User Impact | Recovery | Guarantee? |
|--------------|-----------|-------------|----------|------------|
| Exact-alarm permission revoked | `canScheduleExactAlarms()` check (Android) / authorisation check (iOS) | All exact alarms cancelled; app stopped | Guide user to restore permission; reschedule after restoration | **No** — until permission restored |
| Device reboot | `BOOT_COMPLETED` broadcast (Android) / app relaunch (iOS) | All alarms cleared by OS | Reschedule all active alarms from local storage | **No** — alarms lost until reboot recovery |
| Device power-off | Not detectable | Nothing executes while off | Recovery on next boot | **No** — nothing can fire while powered off |
| Battery saver / Doze mode | `PowerManager` checks (Android) | Inexact alarms deferred; exact alarms may be rate-limited | Prefer exact alarms; guide user to battery optimisation exemption | **No** — inexact alarms deferred |
| Do Not Disturb active | `NotificationManager` / `UNUserNotificationCenter` | Alarms may be silenced | User-configurable bypass for critical alarms | **No** — depends on DND settings |
| App process termination | Process death detected on restart | In-memory state lost; alarms persist in OS | State restored from local storage on restart | **No** — alarms may fire without app context |
| Time-zone change | `ACTION_TIMEZONE_CHANGED` (Android) / `NSSystemTimeZoneDidChangeNotification` (iOS) | Alarms may fire at wrong local time | User chooses home vs local time conversion | **No** — until user configures |
| DST transition | Zone-aware recurrence computation | Alarms may fire one hour early/late | Adjust per time-zone rules | **No** — depends on zone database freshness |
| Missed delivery | Escalation window expired without acknowledgement | User may have overslept | Escalation reminders → emergency fallback | **No** — escalation itself relies on delivery |

---

## 4. Alarm Reliability Guarantees — What CAN and CANNOT Be Guaranteed

### Can Be Guaranteed (with conditions)

| Guarantee | Condition | Verification |
|-----------|-----------|--------------|
| Exact-alarm scheduling | `SCHEDULE_EXACT_ALARM` permission granted (Android) / AlarmKit authorised (iOS) | Verified via `canScheduleExactAlarms()` / authorisation status |
| Alarm state persistence | Local encrypted storage | Verified via Room/SwiftData persistence |
| Alarm state transitions | Deterministic 13-state machine | Verified via state transition tests |
| Reboot recovery | `BOOT_COMPLETED` received (Android) / app relaunch (iOS) | Verified via reboot tests |
| Missed-alarm detection | Escalation window expired without acknowledgement | Verified via missed-alarm tests |

### Cannot Be Guaranteed

| Limitation | Reason | Mitigation |
|------------|--------|------------|
| Alarm delivery while device powered off | No code executes while device is off | Honest documentation; recovery on next boot |
| Exact-alarm delivery under battery saver | Battery saver may defer/prevent exact alarms | Diagnostics + user guidance to exempt app |
| Alarm delivery when app process terminated | OS may terminate app process | State restored from local storage on restart |
| iOS AlarmKit background behaviour | iOS background execution restrictions | Honest documentation; local notification fallback |
| Alarm delivery across all OEMs | OEM-specific background restrictions | Document per-OEM limitations honestly |

---

## 5. Alarm Reliability Diagnostics

The alarm reliability diagnostics system (FR-WAKE-018) monitors:

| Diagnostic | Detection Method | User Action |
|------------|-----------------|-------------|
| Exact-alarm permission status | `canScheduleExactAlarms()` (Android) / authorisation status (iOS) | Guide user to Settings > Special app access > Alarm & reminders |
| Battery saver status | `PowerManager.isDeviceIdleMode()` (Android) | Suggest battery optimisation exemption |
| DND status | `NotificationManager.isNotificationPolicyAccessGranted()` (Android) | Offer DND bypass for critical alarms |
| OEM restrictions | Device model detection | Document known OEM limitations honestly |
| Last successful alarm delivery | Last acknowledged alarm timestamp | Show user last successful delivery time |
| Missed alarm count | Escalation window expired without acknowledgement | Show missed alarm count; trigger escalation |

---

## 6. Alarm State Machine Compliance

The alarm engine implements the 13-state model from ALARM_STATE_MODEL.md:

| State | Transition Condition | Verification |
|-------|---------------------|--------------|
| SCHEDULED | Alarm scheduled via native OS | AT-WAKE-001 |
| DELIVERED | OS delivers alarm notification | AT-WAKE-002 |
| ACKNOWLEDGED | User taps acknowledge/dismiss | AT-WAKE-006 |
| USER_CONFIRMED_AWAKE | User explicitly confirms awake | FR-WAKE-012 |
| ROUTINE_STARTED | User begins routine | FR-WAKE-012 |
| TASK_COMPLETED | All preparation tasks confirmed | FR-WAKE-012 |
| READY_TO_LEAVE | User confirms ready to leave | FR-WAKE-012 |
| DEPARTURE_CONFIRMED | User confirms departure | FR-WAKE-012 |
| MISSED | Escalation window expired without acknowledgement | FR-WAKE-017 |
| CANCELLED | User cancels before delivery | FR-WAKE-001 |
| INTERRUPTED | Alarm delivery interrupted | FR-WAKE-014 |
| RECOVERY_REQUIRED | Permission revoked / device restricted | FR-WAKE-024 |

**Critical Rule:** Phone movement does NOT trigger any state transition. A dismissed alarm is NOT proof that a routine is complete.

---

## 7. Testing Requirements

| Test ID | Requirement | Test Method | Status |
|---------|-------------|-------------|--------|
| AT-WAKE-001 | One-time alarm fires at scheduled time | Schedule alarm; verify delivery at time | PASS (design) |
| AT-WAKE-003 | Multiple alarms fire independently | Schedule multiple alarms; verify each fires | PASS (design) |
| AT-WAKE-009 | Permission revocation detected | Revoke exact-alarm permission; verify detection within 5 min | PROPOSED |
| AT-WAKE-010 | Time-zone handling correct | Change time zone; verify alarm adjustment | PROPOSED |
| AT-WAKE-012 | Permission restoration triggers reschedule | Restore permission; verify alarms rescheduled | PROPOSED |
| AT-WAKE-013 | Emergency fallback after missed escalation | Miss escalation; verify emergency contact notified | PROPOSED |
| AT-WAKE-018 | Alarm reliability diagnostics | Check permission status, battery saver, DND | PROPOSED |

**Note:** All Android alarm reliability tests are design-verified. Actual device testing required for verification (B-007 — test procedures not yet executed).

---

## 7. Open Questions

| OQ ID | Question |
|-------|----------|
| OQ-004 | Android exact-alarm permissions — which OEMs impose additional background restrictions? |
| OQ-005 | What cannot be guaranteed when powered off, restricted, or deprived of permissions? |
| OQ-017 | iOS AlarmKit availability — which iOS versions and device models? |
| OQ-021 | Android USE_EXACT_ALARM upcoming Google Play policy impact |

---

## 8. Conclusion

The alarm reliability architecture is sound at the design level:
- Native OS alarm engines handle critical scheduling
- 13-state alarm state model provides deterministic state tracking
- Reliability diagnostics detect permission revocation, battery saver, DND
- Reboot recovery reschedules all active alarms
- Honest documentation of alarm reliability limitations

**Critical gaps remaining:**
1. iOS AlarmKit not verified (B-001) — iOS alarm reliability cannot be claimed
2. OEM-specific background restrictions not documented (OQ-004)
3. Performance baselines not established (B-008) — cannot verify delivery timing targets
4. Test procedures not yet executed (B-007) — all alarm reliability tests are design-verified only

**The architecture is sound but cannot be declared implementation-ready for iOS until B-001 is resolved.**

---
