# ARCH-17 — Observability and Diagnostics

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**Work Package:** WP-3.17 — Observability and Diagnostics  
**Version:** 1.0 (Phase 3 baseline)  
**Status:** Draft — PROPOSED  
**Related:** NFR-MAIN-003, FR-WAKE-018 (reliability diagnostics), FR-WAKE-024 (permission monitoring)  
**Date:** 2026-12-13

---

## 1. Purpose

Define privacy-preserving observability and diagnostics for AURIVO Life Manager. Diagnostics must help users and support diagnose alarm reliability and sync issues without collecting unnecessary personal data.

---

## 2. Observability Principles

| Principle | Description |
|-----------|-------------|
| Privacy-preserving | No personal, child, health, voice, or location data in diagnostics |
| User-controlled | Users control what diagnostic data is shared |
| Transparent | Users can see what diagnostic data is collected |
| Actionable | Diagnostics help resolve alarm reliability and sync issues |
| Local-first | Diagnostic data stored locally first; sharing optional |

---

## 3. Diagnostic Data Categories

| Category | Data Collected | Personal? | Retention | User Consent |
|----------|---------------|-----------|-----------|--------------|
| Alarm scheduling status | Alarm ID, scheduled time, OS permission status | No | 30 days | Yes (implicit) |
| Alarm delivery status | Alarm ID, delivered timestamp, state | No | 30 days | Yes (implicit) |
| Permission status | Permission type, granted/revoked, timestamp | No | 30 days | Yes (implicit) |
| OS restrictions | Battery saver, DND, Doze status | No | 30 days | Yes (implicit) |
| Model loading | Model ID, version, load success/failure | No | 30 days | Yes (implicit) |
| AI failures | Model ID, error type, timestamp | No | 30 days | Yes (implicit) |
| Synchronisation failures | Sync type, error type, timestamp | No | 30 days | Yes (implicit) |
| Storage problems | Available space, threshold breaches | No | 30 days | Yes (implicit) |
| Notification failures | Notification type, error type, timestamp | No | 30 days | Yes (implicit) |
| Crash diagnostics | Crash type, stack trace (no user data) | No | 30 days | Yes (implicit) |

**Rule:** No personal data, child data, health data, voice recordings, or location data in diagnostics.

---

## 4. Diagnostic Data Flow

```
1. Diagnostic event occurs (alarm delivered, permission revoked, etc.)
2. Event recorded locally with timestamp and non-personal metadata
3. Event stored in local diagnostic store (encrypted)
4. User can view diagnostics in settings
5. User can choose to share diagnostics with support (explicit consent)
6. Shared diagnostics transmitted securely (TLS 1.2+)
7. Support diagnoses issue and provides guidance
```

---

## 5. User-Facing Diagnostics

### 5.1 Reliability Diagnostics Screen

| Section | Information Shown | Action Available |
|---------|-----------------|------------------|
| Alarm permission | Exact-alarm permission status | Grant permission |
| Battery saver | Battery saver active status | Add exemption |
| DND status | DND active status | Offer bypass |
| Last alarm delivery | Last alarm delivered time, state | View alarm history |
| Missed alarms | Count of missed alarms (last 7 days) | View details |
| Sync status | Last sync time, pending changes | Retry sync |
| Model status | AI model version, load status | Reinstall model |
| Storage status | Available space, usage | Free space |

---

## 6. User-Submitted Reports

| Aspect | Specification |
|--------|--------------|
| Trigger | User taps "Report issue" in settings |
| Content | User description + selected diagnostic categories |
| Attachment | Optional logs (sanitised) |
| Transmission | TLS 1.2+ to support endpoint |
| Consent | Explicit user consent before submission |
| Retention | Support ticket retention per policy |
| Anonymisation | Personal data redacted before storage |

---

## 7. Observability API (Internal)

| Endpoint | Purpose | Authentication |
|----------|---------|----------------|
| GET /diagnostics/alarms | Query alarm scheduling/delivery status | User session |
| GET /diagnostics/permissions | Query permission status | User session |
| GET /diagnostics/sync | Query synchronisation status | User session |
| GET /diagnostics/models | Query model load status | User session |
| POST /diagnostics/reports | Submit user-submitted report | User session + consent |

**Note:** Cloud diagnostics API is optional; local diagnostics always available.

---

## 8. Retention and Deletion

| Data Type | Retention Period | Deletion Trigger |
|-----------|-----------------|-----------------|
| Diagnostic events | 30 days | Automatic deletion |
| User-submitted reports | Support ticket retention | User request or policy |
| Crash reports | 30 days | Automatic deletion |

---

## 9. Acceptance Criteria

| Test ID | Criterion |
|---------|-----------|
| AT-OBS-001 | Diagnostic data does not contain personal information |
| AT-OBS-002 | User can view alarm reliability diagnostics |
| AT-OBS-003 | User can choose to share diagnostics |
| AT-OBS-004 | Diagnostic data retained only for specified period |
| AT-OBS-005 | User-submitted reports require explicit consent |

---

## 10. Risks

| Risk ID | Risk | Mitigation |
|---------|------|------------|
| RSK-005 | Child-data privacy breach | No child data in diagnostics; strict categorisation |

---
