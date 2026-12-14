# ARCH-08 — Alarm and Routine Engine Architecture

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**Module:** Aurivo Wake  
**Work Package:** WP-3.8 — Alarm and Routine Engine Architecture  
**Version:** 1.0 (Phase 3 baseline)  
**Status:** Draft — PROPOSED  
**Related:** FR-WAKE-001 to FR-WAKE-024, ALARM_STATE_MODEL.md, NFR-REL-001 to NFR-REL-006, DECISION_LOG DN-003  
**Date:** 2026-12-13

---

## 1. Purpose

Define the alarm and routine engine architecture using the approved Phase 2 13-state alarm state model. The engine must be deterministic — AI never triggers or modifies critical alarms without deterministic validation and user confirmation.

---

## 2. Core Principles

| Principle | Description | Source |
|-----------|-------------|--------|
| Deterministic scheduling | Alarms scheduled by application logic, not AI | PRODUCT_VISION.md |
| OS-triggered delivery | Alarms delivered by native OS, not application process | DN-003 |
| Three-event model | Delivered, acknowledged, completed are distinct events | PRODUCT_VISION.md |
| No AI on critical path | AI never triggers or modifies critical alarms | NFR-REL-006 |
| State persistence | Alarm states survive reboot and process termination | FR-WAKE-014 |
| Honest limitations | Never claim guaranteed delivery under all conditions | NFR-REL-002 |

---

## 3. Alarm Subsystem Components

### 3.1 Component Responsibilities

| Component | Responsibility | Platform Implementation |
|-----------|---------------|------------------------|
| Alarm Repository | CRUD operations for alarm definitions; local persistence | Room (Android), SwiftData/Core Data (iOS) |
| Alarm Scheduler | Validates, validates permissions, delegates to OS adapter | Kotlin (Android), Swift (iOS) |
| OS Alarm Adapter | Calls native OS APIs (AlarmManager / AlarmKit) | Kotlin/JNI (Android), Swift/ObjC (iOS) |
| Alarm Receiver | Receives OS alarm broadcast/notification | BroadcastReceiver (Android), UNUserNotificationCenter delegate (iOS) |
| Alarm Execution Service | Presents alarm UI, plays tone/TTS, handles user interaction | Foreground service (Android), UNNotificationResponse (iOS) |
| Alarm Event Processor | Processes state transitions; records timestamps | Kotlin/Swift domain layer |
| Recovery Coordinator | Handles reboot, permission revocation, battery saver detection | Kotlin/Swift domain layer |

### 3.2 Component Dependencies

```
Alarm Repository ← Alarm Scheduler → OS Alarm Adapter → Native OS
                                    ↓
                            Alarm Receiver → Alarm Execution Service
                                    ↓
                            Alarm Event Processor ← Recovery Coordinator
```

No circular dependencies. The Alarm Scheduler depends on Alarm Repository and OS Alarm Adapter. The OS Alarm Adapter depends only on native OS APIs.

---

## 4. Alarm State Machine (13 States)

Defined in ALARM_STATE_MODEL.md. Summary:

```
SCHEDULED → DELIVERED → ACKNOWLEDGED → USER_CONFIRMED_AWAKE → ROUTINE_STARTED → TASK_COMPLETED → READY_TO_LEAVE → DEPARTURE_CONFIRMED
                  ↳ SNOOZED → DELIVERED (repeat)
                  ↳ MISSED → ESCALATION → DELIVERED (repeat)
                  ↳ CANCELLED / INTERRUPTED → RECOVERY_REQUIRED
```

### 4.1 State Transition Rules

| From | To | Trigger | Actor |
|------|----|---------|-------|
| SCHEDULED | DELIVERED | OS fires alarm | OS |
| SCHEDULED | CANCELLED | User cancels before delivery | User |
| DELIVERED | ACKNOWLEDGED | User taps acknowledge/dismiss | User |
| DELIVERED | SNOOZED | User taps snooze | User |
| DELIVERED | MISSED | Escalation window expires without acknowledgement | System |
| DELIVERED | INTERRUPTED | Delivery interrupted (call, low battery) | System |
| SNOOZED | DELIVERED | Snooze duration expires | System/OS |
| SNOOZED | MISSED | Max snooze count reached | System |
| ACKNOWLEDGED | USER_CONFIRMED_AWAKE | User explicitly confirms awake | User |
| USER_CONFIRMED_AWAKE | ROUTINE_STARTED | User starts routine | User |
| ROUTINE_STARTED | TASK_COMPLETED | All prep tasks confirmed complete | User |
| TASK_COMPLETED | READY_TO_LEAVE | User confirms ready to leave | User |
| READY_TO_LEAVE | DEPARTURE_CONFIRMED | User confirms departure | User |
| MISSED | DELIVERED | Escalation reminder fires | System |
| INTERRUPTED | DELIVERED | Recovery and retry | System |
| RECOVERY_REQUIRED | SCHEDULED | Permission restored; alarm rescheduled | System |
| Any | RECOVERY_REQUIRED | Permission revoked; device restricted | System |

### 4.2 Invalid Transitions

- DELIVERED → USER_CONFIRMED_AWAKE (must go through ACKNOWLEDGED)
- ACKNOWLEDGED → ROUTINE_STARTED (must go through USER_CONFIRMED_AWAKE)
- SCHEDULED → MISSED (must be DELIVERED first)
- Any state → SCHEDULED (except RECOVERY_REQUIRED with permission restored)
- Phone movement → any state transition (phone movement alone never triggers state change)

---

## 5. Event Processing

### 5.1 Event Definitions

| Event ID | Event Type | Source | Payload |
|----------|-----------|--------|---------|
| ALARM_SCHEDULED | alarm.scheduled | Alarm Scheduler | alarm_id, scheduled_time, time_zone |
| ALARM_DELIVERED | alarm.delivered | OS Alarm Adapter | alarm_id, occurrence_id, delivered_at |
| ALARM_ACKNOWLEDGED | alarm.acknowledged | Alarm Execution Service | occurrence_id, acknowledged_at, method |
| ALARM_SNOOZED | alarm.snoozed | Alarm Execution Service | occurrence_id, snooze_duration, snooze_count |
| ALARM_MISSED | alarm.missed | Alarm Event Processor | occurrence_id, missed_at, reason |
| ALARM_ESCALATED | alarm.escalated | Alarm Event Processor | occurrence_id, escalation_level, contacts_notified |
| USER_CONFIRMED_AWAKE | routine.awake_confirmed | Alarm Execution Service | occurrence_id, confirmed_at |
| ROUTINE_STARTED | routine.started | Alarm Execution Service | occurrence_id, started_at |
| TASK_COMPLETED | routine.task_completed | Alarm Execution Service | occurrence_id, task_id, completed_at |
| READY_TO_LEAVE | routine.ready_to_leave | Alarm Execution Service | occurrence_id, ready_at |
| DEPARTURE_CONFIRMED | routine.departure_confirmed | Alarm Execution Service or location | occurrence_id, departed_at |
| PERMISSION_REVOKED | alarm.recovery_required | Recovery Coordinator | alarm_id, permission_type |
| PERMISSION_RESTORED | alarm.recovery_resolved | Recovery Coordinator | alarm_id |

### 5.2 Event Persistence

All events are:
- Recorded with monotonic timestamps
- Persisted to local encrypted database
- Synced optionally (if cloud sync enabled)
- Replayed on application restart to reconstruct state

### 5.3 Duplicate Event Handling

- Duplicate event IDs are deduplicated
- Out-of-order events are reordered by timestamp
- Stale events (older than current state) are ignored with audit log

---

## 6. Platform-Specific Alarm Handling

### 6.1 Android

| Scenario | Handling |
|----------|----------|
| Exact-alarm permission granted | Schedule via setExactAndAllowWhileIdle/setAlarmClock |
| Exact-alarm permission revoked | Detect via canScheduleExactAlarms(); show guidance; reschedule after restoration |
| Device reboot | Receive BOOT_COMPLETED; reschedule all SCHEDULED/DELIVERED alarms |
| Battery saver / Doze | Detect; warn user; exact alarms still fire but may be delayed |
| App update | Alarms persist (stored in local database; reschedule on first launch) |
| Time-zone change | Detect; offer home vs local time conversion |
| DST transition | Apply local DST rules automatically |
| Process termination | Alarm state persisted; restored on next launch |
| OEM restrictions | Document known limitations; reliability diagnostics (FR-WAKE-018) |

### 6.2 iOS

| Scenario | Handling | Status |
|----------|----------|--------|
| AlarmKit authorisation granted | Schedule via AlarmKit | UNVERIFIED |
| AlarmKit authorisation denied | Show guidance; cannot schedule alarms | UNVERIFIED |
| Device reboot | Reschedule on next launch | UNVERIFIED |
| Background execution | Time-limited; system-scheduled | UNVERIFIED |
| Permission revocation | Detect; show guidance | UNVERIFIED |

**UNVERIFIED:** iOS AlarmKit behaviour requires verification in macOS/Xcode environment (RSK-016, B-001). Do not invent API signatures, entitlements, or behaviour limits.

---

## 7. JNI Integration Boundary (Android only)

For native AI libraries (llama.cpp, whisper.cpp):

| Aspect | Specification |
|--------|--------------|
| ABI compatibility | armeabi-v7a, arm64-v8a, x86_64 |
| Native library packaging | AAR with .so files; loaded via System.loadLibrary |
| Memory ownership | Java/Kotlin owns ByteBuffer; native owns model context; explicit free |
| Threading | Native calls on worker threads; results via callback to main thread |
| Cancellation | Atomic flag checked periodically; native checks cancellation |
| Lifecycle | Model loaded on first use; unloaded on app destroy or low memory |
| Error propagation | Native errors → Java exceptions via JNI ThrowNew |
| Native crash isolation | Native crashes caught; app degrades gracefully (no app crash) |
| Model loading/unloading | Explicit load/unload; reference counting for shared models |
| Version compatibility | Model version stored; incompatible versions rejected |

**Do not implement JNI in Phase 3.** This is a design specification only.

---

## 8. Failure Handling

| Failure | Detection | User Impact | Recovery |
|---------|-----------|-------------|----------|
| Exact-alarm permission revoked | canScheduleExactAlarms() false | Alarms may not fire | Guide user to restore; reschedule |
| Device reboot | BOOT_COMPLETED received | Alarms cleared by OS | Reschedule all pending alarms |
| App update | First launch after update | Alarms may be in unknown state | Reschedule from local database |
| Time-zone change | System broadcast | Alarms may fire at wrong local time | Offer conversion |
| DST transition | System time change | Alarms may be off by one hour | Apply DST rules automatically |
| Battery saver | PowerManager.isDeviceIdleMode() | Alarms may be delayed | Warn user; suggest exemption |
| Process termination | App restart | In-memory state lost | Restore from persisted state |
| Missed alarm | Escalation window expired | User may have overslept | Escalation reminder; emergency fallback |
| OS alarm not delivered | Delivery timeout | User unaware of alarm | Missed-alarm detection; diagnostics |

---

## 9. What Must NOT Happen

| Prohibited Behaviour | Reason |
|---------------------|--------|
| AI model triggers critical alarm | Governing principle: no AI on critical path |
| Phone movement = user awake | Surveillance risk; false positives |
| Dismissed alarm = routine complete | Acknowledgement ≠ completion |
| Silent alarm failure without diagnostics | Users must know when alarms are at risk |
| Cloud dependency for alarm delivery | Offline-first principle |
| Automatic state transition without user action | Assumptions presented as facts |

---

## 10. Acceptance Criteria

| Test ID | Criterion |
|---------|-----------|
| AT-WAKE-001 | One-time alarm fires at scheduled time via OS |
| AT-WAKE-006 | Acknowledgement is distinct state from delivery |
| AT-WAKE-007 | States survive reboot and process termination |
| AT-WAKE-008 | Missed alarm detected after escalation window |
| AT-WAKE-009 | Permission revocation detected; guidance shown |
| AT-WAKE-010 | Time-zone changes handled correctly |
| AT-WAKE-012 | Permission restoration triggers rescheduling |
| AT-WAKE-013 | Emergency fallback after missed escalation |
| AT-WAKE-014 | Escalation uses increased volume |
| AT-STATE-004 | Phone movement does not trigger state transition |
| AT-STATE-008 | Acknowledgement ≠ awake confirmation |

---

## 11. Risks

| Risk ID | Risk | Mitigation |
|---------|------|------------|
| RSK-001 | Alarm reliability compromised by OEM background restrictions | Native alarm engines; document per-device limitations; alarm reliability diagnostics |
| RSK-007 | AI unavailability causes missed critical alarm | Deterministic scheduler independent of AI; alarm never depends on model |
| RSK-017 | Android USE_EXACT_ALARM upcoming Google Play policy | Monitor policy changes; fallback to SCHEDULE_EXACT_ALARM |

---

## 12. Open Questions

| OQ ID | Question |
|-------|----------|
| OQ-004 | Android exact-alarm permissions — which OEMs impose additional background restrictions? |
| OQ-005 | What cannot be guaranteed when a device is powered off, restricted or deprived of permissions? |
| OQ-021 | Android USE_EXACT_ALARM (API 33+) upcoming Google Play policy impact |

---
