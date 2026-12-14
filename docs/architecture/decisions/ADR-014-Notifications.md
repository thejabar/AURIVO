# ADR-014: Notification Architecture

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**ADR ID:** ADR-014  
**Title:** Notification Architecture  
**Status:** PROPOSED  
**Date:** 2026-12-13  
**Owner:** Platform Architect  

---

## Context

AURIVO requires a notification architecture that supports alarms, reminders, family coordination, school management, and emergency workflows. Push notifications must never be a dependency for core alarms.

## Problem

Define the notification architecture including categories, delivery mechanisms, quiet hours, Do Not Disturb handling, and duplicate prevention.

## Requirements Affected

- FR-NOTIFY-001 through FR-NOTIFY-003 (notification requirements)
- FR-WAKE-010 (voice reminders), FR-WAKE-015 (emergency fallback)
- NFR-REL-002 (alarm delivery reliability)

## Options Considered

| Option | Description |
|--------|-------------|
| Option A | Local notifications primary + optional cloud push (SELECTED) |
| Option B | Cloud push notifications primary | Rejected — violates offline-first principle |
| Option C | No notifications | Rejected — users need reminders |

## Chosen Decision

**Option A: Local notifications primary + optional cloud push**

Local notifications via Android NotificationManager and iOS UserNotifications for all alarm and reminder delivery. Cloud push (FCM/APNs) optional for family synchronisation and emergency contacts.

## Consequences

### Positive
- Alarms and reminders work without internet
- Push notifications optional for cross-device coordination
- Quiet hours and DND handled per platform
- Duplicate prevention across devices

### Negative
- iOS background notification behaviour UNVERIFIED (B-001)
- Push notifications require app store configuration (Apple/Google)

## Security Implications

- Notification content limited per user preference
- Child data not in notification content without consent
- Emergency contact notifications require consent

## Privacy Implications

- Notification content may contain personal data (alarm times, task names)
- Notification content encrypted at rest on device
- Push notification content minimal (no sensitive data in payload)

## Operational Implications

- FCM (Android) and APNs (iOS) configuration required
- Notification channels/channels configured per category
- Quiet hours and DND handling per platform

## Rejected Alternatives

- **Option B (cloud push primary):** Rejected because it violates the offline-first principle — alarms must work without internet.

## Evidence and References

- ARCH-14-NOTIFICATIONS.md (full notification architecture)
- FR-NOTIFY-001 through FR-NOTIFY-003 (notification requirements)
- NFR-REL-002 (alarm delivery reliability)

## Open Questions

- OQ-017: iOS AlarmKit availability — iOS notification background behaviour

## Revisit Conditions

- Revisit when iOS AlarmKit is verified (B-001)
- Revisit when push notification requirements are finalised

---

**Approver:** Product Owner  
**Approval Status:** PENDING