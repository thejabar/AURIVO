# ARCH-14 — Notification Architecture

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**Work Package:** WP-3.14 — Notification Architecture  
**Version:** 1.0 (Phase 3 baseline)  
**Status:** Draft — PROPOSED  
**Related:** FR-NOTIFY-001 to FR-NOTIFY-003, FR-WAKE-010 (voice reminders), FR-WAKE-015 (emergency fallback)  
**Date:** 2026-12-13

---

## 1. Purpose

Define the notification architecture for AURIVO Life Manager. Notifications must support alarms, routines, family coordination, school management, and emergency workflows. Push notifications are never a dependency for core alarms.

---

## 2. Notification Categories

| Category | Description | Priority | Delivery | Offline Capable | User Configurable |
|----------|-------------|----------|----------|-----------------|-------------------|
| Alarm notifications | Alarm ringing, snooze, acknowledgement | Critical | Local notification | Yes | Yes (sound, vibration) |
| Voice reminders | Spoken reminders (TTS) | High | Local notification + TTS | Yes | Yes |
| Routine reminders | Task preparation, routine steps | High | Local notification | Yes | Yes |
| Family notifications | Family readiness, child status | High | Local + optional sync | Yes (local state) | Yes |
| School reminders | Homework, exams, sports, special days | High | Local notification | Yes | Yes |
| Preparation reminders | Previous-evening preparation items | High | Local notification + TTS | Yes | Yes |
| Escalation notifications | Missed alarm escalation | Critical | Local notification | Yes | Yes |
| Emergency fallback | Emergency contact notification | Critical | Local + push (if online) | Yes (local) | Yes |
| Permission warnings | Exact-alarm revocation, battery saver | High | Local notification | Yes | Yes |
| Synchronisation warnings | Sync conflicts, sync failures | Medium | Local notification | Yes | Yes |
| Security notifications | Account recovery, new device login | High | Local + push | Yes (local) | Yes |
| Account notifications | Account deletion, subscription | Medium | Local + push | Yes (local) | Yes |

---

## 3. Notification Delivery Architecture

### 3.1 Local Notification Delivery (Primary)

All core notifications are delivered locally via the operating system:

| Platform | Mechanism | Offline Capable | Background Capable |
|----------|-----------|-----------------|-------------------|
| Android | NotificationManager + NotificationChannel | Yes | Yes (alarm-specific) |
| iOS | UNUserNotificationCenter | Yes | Yes (alarm-specific via AlarmKit) |

### 3.2 Push Notification Delivery (Optional, Cloud Only)

Push notifications are used only for optional cloud features:

| Use Case | Mechanism | Offline Capable | Required For Core Alarms |
|----------|-----------|-----------------|-------------------------|
| Family cross-device notifications | FCM (Android) / APNs (iOS) | No | No |
| Emergency contact alerts | FCM / APNs | No (fallback to SMS if configured) | No |
| Security alerts | FCM / APNs | No | No |
| Marketing/promotional | FCM / APNs | No | No |

**Rule:** Push notifications are never a dependency for core alarm functionality (NFR-REL-006).

---

## 4. Notification Channels (Android)

| Channel ID | Name | Importance | Sound | Vibration | Lights | Bypass DND |
|------------|------|------------|-------|-----------|----------|------------|
| alarm_critical | Critical Alarms | High | Yes | Yes | Yes | Yes (user option) |
| alarm_regular | Regular Alarms | High | Yes | Yes | Yes | No |
| voice_reminder | Voice Reminders | High | Yes | Yes | Yes | No |
| routine_reminder | Routine Reminders | Default | Yes | Yes | Yes | No |
| family_notification | Family Notifications | Default | Yes | Yes | No | No |
| school_reminder | School Reminders | High | Yes | Yes | Yes | No |
| escalation_notification | Escalation Alerts | High | Yes | Yes | Yes | Yes (user option) |
| emergency_notification | Emergency Alerts | High | Yes | Yes | Yes | Yes |
| permission_warning | Permission Warnings | Default | Yes | Yes | No | No |
| sync_warning | Sync Warnings | Low | No | No | No | No |
| security_notification | Security Notifications | High | Yes | Yes | Yes | No |
| account_notification | Account Notifications | Default | Yes | Yes | No | No |

---

## 5. iOS Notification Categories

| Category ID | Name | Sound | Badge | Alert Style | Critical Alert |
|-------------|------|-------|-------|-------------|----------------|
| alarm_critical | Critical Alarms | Yes | Yes | Alert | Yes (user option) |
| alarm_regular | Regular Alarms | Yes | Yes | Alert | No |
| voice_reminder | Voice Reminders | Yes | Yes | Alert | No |
| routine_reminder | Routine Reminders | Yes | Yes | Alert | No |
| family_notification | Family Notifications | Yes | Yes | Banner | No |
| school_reminder | School Reminders | Yes | Yes | Alert | No |
| escalation_notification | Escalation Alerts | Yes | Yes | Alert | Yes (user option) |
| emergency_notification | Emergency Alerts | Yes | Yes | Alert | Yes |
| permission_warning | Permission Warnings | Yes | Yes | Banner | No |
| sync_warning | Sync Warnings | No | No | Banner | No |
| security_notification | Security Notifications | Yes | Yes | Alert | No |
| account_notification | Account Notifications | Yes | Yes | Banner | No |

**UNVERIFIED:** iOS critical alert entitlement and behaviour require verification in macOS/Xcode (RSK-016, B-001).

---

## 6. Notification Behaviour by Scenario

| Scenario | Trigger | Delivery | Offline Capable | User Action |
|----------|---------|----------|-----------------|-------------|
| Alarm rings | Alarm scheduled time | Local notification + sound + TTS | Yes | Acknowledge / Snooze |
| Voice reminder | Scheduled reminder time | Local notification + TTS | Yes | Dismiss / Act on reminder |
| Routine step due | Scheduled routine time | Local notification | Yes | Complete / Skip |
| Family member status change | Family member state change | Local notification + sync | Yes (local state) | View readiness dashboard |
| Homework due | Homework due date | Local notification | Yes | Mark complete |
| Exam tomorrow | Examination date - 1 day | Local notification + TTS | Yes | Acknowledge |
| Preparation item due | Previous evening | Local notification + TTS | Yes | Confirm prepared |
| Alarm missed | Escalation window expired | Local notification + escalation | Yes | Acknowledge / Emergency contact |
| Permission revoked | canScheduleExactAlarms() false | Local notification | Yes | Restore permission |
| Sync conflict | Sync detects conflict | Local notification | Yes | Resolve conflict |
| Emergency override | Parent triggers override | Local notification + push | Yes (local) | Acknowledge / Act |
| New device login | Security detection | Local notification + push | Yes (local) | Review / Revoke |

---

## 7. Quiet Hours and Do Not Disturb

| Category | Bypasses Quiet Hours | Bypasses DND | User Configurable |
|----------|---------------------|--------------|-------------------|
| Critical alarms | Yes (default) | Yes (user option) | Yes |
| Voice reminders | No | No | Yes |
| Routine reminders | No | No | Yes |
| Family notifications | No | No | Yes |
| School reminders | No | No | Yes |
| Preparation reminders | No | No | Yes |
| Escalation notifications | Yes (default) | Yes (user option) | Yes |
| Emergency fallback | Yes (default) | Yes (default) | Yes |
| Permission warnings | No | No | Yes |
| Sync warnings | No | No | Yes |
| Security notifications | Yes | Yes | No |
| Account notifications | No | No | Yes |

---

## 8. Duplicate Prevention

| Aspect | Specification |
|--------|--------------|
| Duplicate detection | Same event ID across devices/categories |
| Resolution | One notification delivered; others suppressed |
| User notification | User informed when duplicate prevented |
| Sync reconciliation | Conflicts resolved on reconnection |

---

## 9. Notification Failure Handling

| Failure | Detection | User Impact | Recovery |
|---------|-----------|-------------|----------|
| Notification channel blocked | NotificationManager.areNotificationsEnabled() | Alarms may not be heard | Guide user to enable |
| DND active | NotificationManager.isNotificationPolicyAccessGranted() | Alarm may be silenced | Offer bypass option |
| Push token invalid | FCM/APNs error | Cloud notifications unavailable | Re-register token on next launch |
| Notification quota exceeded | OS rate limiting | Some notifications delayed | Prioritise critical notifications |
| Audio output blocked | AudioManager.isStreamMuted() | Alarm may not be heard | Offer vibration/visual fallback |

---

## 10. Accessibility

| Requirement | Implementation |
|-------------|---------------|
| Non-audio alarm alternative | Vibration pattern, visual flashing, device flashlight |
| Notification content accessible | Screen reader labels; simple language |
| Notification actions accessible | Large touch targets; voice commands |
| Notification timing accessible | Configurable reminder lead times |
| RTL notification layout | Urdu/Arabic RTL support |

---

## 11. Acceptance Criteria

| Test ID | Criterion |
|---------|-----------|
| AT-NOTIFY-001 | Users can configure each notification category |
| AT-NOTIFY-002 | App respects notification configuration |
| AT-NOTIFY-003 | Emergency notifications always delivered |
| AT-NOTIFY-004 | Denied notifications fall back to in-app indicators |
| AT-NOTIFY-005 | Critical alarms bypass quiet hours (user option) |
| AT-NOTIFY-006 | Non-critical notifications deferred during quiet hours |
| AT-NOTIFY-007 | Duplicate notifications prevented across devices |
| AT-NOTIFY-008 | Sync conflicts resolved |
| AT-NOTIFY-009 | Critical alarm has non-audio alternative |
| AT-NOTIFY-010 | Notification configuration accessible via screen reader |

---

## 12. Risks

| Risk ID | Risk | Mitigation |
|---------|------|------------|
| RSK-001 | Alarm reliability compromised by notification restrictions | Native alarm engines; document per-device limitations; alarm reliability diagnostics |
| RSK-017 | Android USE_EXACT_ALARM upcoming Google Play policy | Monitor policy changes; fallback to SCHEDULE_EXACT_ALARM |

---

## 12. Open Questions

| OQ ID | Question |
|-------|----------|
| OQ-017 | iOS AlarmKit availability — critical alert entitlement and behaviour |

---
