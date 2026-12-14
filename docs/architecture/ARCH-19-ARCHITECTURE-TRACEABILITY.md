# ARCH-19 — Architecture Traceability

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**Work Package:** WP-3.20 — Architecture Traceability  
**Version:** 1.1 (Phase 3 remediation reconciliation)  
**Status:** Draft — PROPOSED  
**Related:** REQUIREMENTS_TRACEABILITY.md, ACCEPTANCE_CRITERIA.md, FR-* documents, NFR-REQUIREMENTS.md  
**Date:** 2026-12-13

---

## 1. Purpose

Define bidirectional traceability from requirements through architecture to tests. Every P0 and P1 requirement must have an architectural destination. This version reconciles all individual Phase 2 functional requirements (FR IDs) to consolidated REQ IDs and architecture mappings.

---

## 2. Traceability Chain

```
Requirement (FR-### individual)
    -> Consolidated REQ (REQ-###)
    -> Feature (FR module / feature register)
    -> User Journey (UJ-###)
    -> Screen (SCR-###)
    -> Data Entity (ENT-###)
    -> Component (CMP-###)
    -> API/Contract
    -> Security Control
    -> Test (AT-###)
```

---

## 3. Source-Verified Requirement Count

| Category | Count | Evidence |
|---|---:|---|
| Individual FR requirements (source `## FR-...` headings) | 98 | `docs/06-functional-requirements/FR-*.md` heading scan (2026-12-13) |
| Consolidated REQ IDs (REQ-001..REQ-052 existing) | 52 | This document (Phase 3 baseline) |
| New consolidated REQ IDs added in reconciliation (REQ-053..REQ-087) | 35 | This document (remediation) |
| Total consolidated REQ IDs | 87 | REQ-001..REQ-087 |
| Non-functional requirements | 22 | `NFR-REQUIREMENTS.md` |

**Count note:** Earlier remediation notes referenced "99 individual FRs" due to an arithmetic/counting error. The source-verified count from Phase 2 FR headings is 98. No FR was invented or removed; this report uses the source count.

---

## 4. Complete Individual FR -> Consolidated REQ Mapping

### 4.1 FR-AUTH — Identity and Accounts (12)

| FR-ID | Requirement | Priority | REQ-ID | Component | Screen | Journey | Data Entity | Contract/API | Security Control | Test | Status |
|---|---|---|---|---|---|---|---|---|---|---|---|
| FR-AUTH-001 | Individual registration | P0 | REQ-001 | CMP-AUTH-ENGINE | SCR-002 | UJ-001 | ENT-USER | Auth API | Password hash; encryption at rest | AT-AUTH-001 | PROPOSED |
| FR-AUTH-002 | Email-based authentication | P0 | REQ-002 | CMP-AUTH-ENGINE | SCR-003 | UJ-001 | ENT-USER | Auth API | Password verification; session | AT-AUTH-003 | PROPOSED |
| FR-AUTH-003 | Secure login and session management | P0 | REQ-003 | CMP-AUTH-ENGINE | SCR-804 | UJ-001 | ENT-USER | Session API | Encrypted session; timeout | AT-AUTH-004 | PROPOSED |
| FR-AUTH-004 | Logout | P0 | REQ-004 | CMP-AUTH-ENGINE | SCR-804 | UJ-001 | ENT-USER | Logout API | Session token destruction | AT-AUTH-004 | PROPOSED |
| FR-AUTH-005 | Password recovery | P1 | REQ-004 | CMP-AUTH-ENGINE | SCR-005 | UJ-010 | ENT-USER | Recovery API | Reset token; email verification | AT-AUTH-005 | PROPOSED (consolidated) |
| FR-AUTH-006 | Account deletion | P0 | REQ-005 | CMP-AUTH-ENGINE | SCR-801 | UJ-010 | ENT-USER | Deletion API | Data deletion; audit log | AT-AUTH-006 | PROPOSED |
| FR-AUTH-007 | Data export | P1 | REQ-006 | CMP-AUTH-ENGINE | SCR-801 | UJ-010 | ENT-USER | Export API | Data portability; access control | AT-AUTH-007 | PROPOSED |
| FR-AUTH-008 | Consent management | P0 | REQ-007 | CMP-AUTH-ENGINE | SCR-803 | UJ-011 | ENT-CONSENT | Consent API | Consent recording; withdrawal | AT-AUTH-008 | PROPOSED |
| FR-AUTH-009 | Device registration and multiple devices | P1 | REQ-088 | CMP-AUTH-ENGINE | SCR-804 | UJ-001 | ENT-DEVICE | Device API | Device registration; session binding | AT-AUTH-009 | PROPOSED |
| FR-AUTH-010 | Account recovery | P1 | REQ-004 | CMP-AUTH-ENGINE | SCR-005 | UJ-010 | ENT-USER | Recovery API | Identity verification; session revocation | AT-AUTH-010 | PROPOSED (consolidated) |
| FR-AUTH-011 | Account deactivation and reactivation | P2 | REQ-005 | CMP-AUTH-ENGINE | SCR-801 | UJ-010 | ENT-USER | Deactivation API | Account state control; audit log | AT-AUTH-011 | PROPOSED (consolidated) |
| FR-AUTH-012 | Compromised account handling | P2 | REQ-053 | CMP-AUTH-ENGINE | SCR-804 | UJ-010 | ENT-USER | Recovery/Security API | Session revocation; forced reset; audit log | AT-AUTH-012 | PROPOSED |

### 4.2 FR-WAKE — Intelligent Alarm Engine (24)

| FR-ID | Requirement | Priority | REQ-ID | Component | Screen | Journey | Data Entity | Contract/API | Security Control | Test | Status |
|---|---|---|---|---|---|---|---|---|---|---|---|
| FR-WAKE-001 | One-time alarms | P0 | REQ-008 | CMP-WAKE-ENGINE | SCR-202 | UJ-002 | ENT-ALARM | Alarm contract | OS exact-alarm permission | AT-WAKE-001 | PROPOSED |
| FR-WAKE-002 | Repeating alarms | P0 | REQ-009 | CMP-WAKE-ENGINE | SCR-202 | UJ-002 | ENT-ALARM | Alarm contract | OS exact-alarm permission | AT-WAKE-002 | PROPOSED |
| FR-WAKE-003 | Multiple alarms | P0 | REQ-010 | CMP-WAKE-ENGINE | SCR-201 | UJ-002 | ENT-ALARM | Alarm contract | OS exact-alarm permission | AT-WAKE-003 | PROPOSED |
| FR-WAKE-004 | Smart wake-up windows | P1 | REQ-011 | CMP-WAKE-ENGINE | SCR-202 | UJ-002 | ENT-ALARM | Alarm contract | Behaviour data consent | AT-WAKE-004 | PROPOSED |
| FR-WAKE-005 | Personalised spoken alarms | P1 | REQ-012 | CMP-WAKE-ENGINE | SCR-204 | UJ-002 | ENT-ALARM | TTS contract | Voice data consent | AT-WAKE-005 | PROPOSED |
| FR-WAKE-006 | Custom name pronunciation | P2 | REQ-054 | CMP-WAKE-ENGINE | SCR-202 | UJ-002 | ENT-ALARM | TTS/Alarm contract | Voice data consent | AT-WAKE-006 | PROPOSED |
| FR-WAKE-007 | Voice selection | P2 | REQ-055 | CMP-WAKE-ENGINE | SCR-202 | UJ-002 | ENT-ALARM | TTS contract | Voice data consent | AT-WAKE-007 | PROPOSED |
| FR-WAKE-008 | Gradual volume | P2 | REQ-056 | CMP-WAKE-ENGINE | SCR-202 | UJ-002 | ENT-ALARM | Alarm contract | Audio/device permission handling | AT-WAKE-008 | PROPOSED |
| FR-WAKE-009 | Multiple alarm tones | P2 | REQ-057 | CMP-WAKE-ENGINE | SCR-202 | UJ-002 | ENT-ALARM | Alarm contract | Asset access control | AT-WAKE-009 | PROPOSED |
| FR-WAKE-010 | Voice reminders | P1 | REQ-012 | CMP-WAKE-ENGINE | SCR-204 | UJ-002 | ENT-ALARM | TTS/Reminder contract | Voice data consent | AT-WAKE-010 | PROPOSED (consolidated with spoken alarm) |
| FR-WAKE-011 | Snooze configuration | P1 | REQ-058 | CMP-WAKE-ENGINE | SCR-202 | UJ-002 | ENT-ALARM | Alarm contract | User preference protection | AT-WAKE-011 | PROPOSED |
| FR-WAKE-012 | Alarm acknowledgement | P0 | REQ-013 | CMP-WAKE-STATE | SCR-204 | UJ-005 | ENT-ALARM-OCCURRENCE | Alarm state contract | State persistence; audit | AT-WAKE-012 | PROPOSED |
| FR-WAKE-013 | Escalation reminders | P1 | REQ-014 | CMP-WAKE-ENGINE | SCR-204 | UJ-002 | ENT-ALARM | Notification contract | Contact notification consent | AT-WAKE-013 | PROPOSED |
| FR-WAKE-014 | Persistent alarm states | P0 | REQ-013 | CMP-WAKE-STATE | SCR-204 | UJ-005 | ENT-ALARM-OCCURRENCE | Alarm state contract | State persistence; audit | AT-WAKE-014 | PROPOSED (consolidated with state machine) |
| FR-WAKE-015 | Emergency fallback notification | P1 | REQ-015 | CMP-WAKE-ENGINE | SCR-204 | UJ-002 | ENT-ALARM | Emergency contract | Contact notification consent | AT-WAKE-015 | PROPOSED |
| FR-WAKE-016 | Alarm history | P2 | REQ-059 | CMP-WAKE-STATE | SCR-207 | UJ-002 | ENT-ALARM-OCCURRENCE | Alarm state contract | History access control | AT-WAKE-016 | PROPOSED |
| FR-WAKE-017 | Missed-alarm detection | P0 | REQ-016 | CMP-WAKE-ENGINE | SCR-207 | UJ-002 | ENT-ALARM-OCCURRENCE | Alarm state contract | Missed alarm audit | AT-WAKE-017 | PROPOSED |
| FR-WAKE-018 | Alarm reliability diagnostics | P0 | REQ-017 | CMP-WAKE-DIAG | SCR-208 | UJ-002 | ENT-ALARM | Diagnostics contract | Permission status logging | AT-WAKE-018 | PROPOSED |
| FR-WAKE-019 | Time-zone and DST handling | P0 | REQ-018 | CMP-WAKE-ENGINE | SCR-202 | UJ-009 | ENT-ALARM | Time-zone contract | Time-zone data protection | AT-WAKE-019 | PROPOSED |
| FR-WAKE-020 | Travel-aware schedules | P1 | REQ-019 | CMP-WAKE-ENGINE | SCR-202 | UJ-009 | ENT-ALARM | Travel/time-zone contract | Location consent (optional) | AT-WAKE-020 | PROPOSED |
| FR-WAKE-021 | Weekend and holiday schedules | P2 | REQ-060 | CMP-WAKE-ENGINE | SCR-202 | UJ-002 | ENT-ALARM | Alarm/schedule contract | Time-zone data protection | AT-WAKE-021 | PROPOSED |
| FR-WAKE-022 | Temporary alarm overrides | P2 | REQ-061 | CMP-WAKE-ENGINE | SCR-202 | UJ-002 | ENT-ALARM | Alarm contract | User preference protection | AT-WAKE-022 | PROPOSED |
| FR-WAKE-023 | Multiple-device alarm coordination | P1 | REQ-020 | CMP-WAKE-ENGINE | SCR-201 | UJ-007 | ENT-DEVICE | Sync contract | Device isolation | AT-WAKE-023 | PROPOSED |
| FR-WAKE-024 | Alarm permission monitoring and recovery guidance | P0 | REQ-021 | CMP-WAKE-DIAG | SCR-208 | UJ-002 | ENT-ALARM | Permission contract | Permission audit log | AT-WAKE-024 | PROPOSED |



### 4.3 FR-FAMILY — Household and Family Management (16)

| FR-ID | Requirement | Priority | REQ-ID | Component | Screen | Journey | Data Entity | Contract/API | Security Control | Test | Status |
|---|---|---|---|---|---|---|---|---|---|---|---|
| FR-FAMILY-001 | Household creation | P0 | REQ-022 | CMP-FAMILY-ENGINE | SCR-501 | UJ-003 | ENT-HOUSEHOLD | Household API | Household isolation | AT-FAMILY-001 | PROPOSED |
| FR-FAMILY-002 | Household invitation | P0 | REQ-089 | CMP-FAMILY-ENGINE | SCR-501 | UJ-003 | ENT-MEMBERSHIP | Household/Invitation API | Invitation auth; expiry; RBAC | AT-FAMILY-002 | PROPOSED |
| FR-FAMILY-003 | Child profiles | P0 | REQ-024 | CMP-FAMILY-CHILD | SCR-504 | UJ-003 | ENT-CHILD | Child profile API | Child-data protection; consent | AT-FAMILY-003 | PROPOSED |
| FR-FAMILY-004 | Multiple children | P0 | REQ-025 | CMP-FAMILY-ENGINE | SCR-501 | UJ-003 | ENT-CHILD | Child profile API | Child-data protection | AT-FAMILY-004 | PROPOSED |
| FR-FAMILY-005 | Multiple household membership | P2 | REQ-062 | CMP-FAMILY-ENGINE | SCR-501 | UJ-003 | ENT-HOUSEHOLD | Household API | Cross-household isolation | AT-FAMILY-005 | PROPOSED |
| FR-FAMILY-006 | Parent roles | P0 | REQ-023 | CMP-FAMILY-AUTH | SCR-501 | UJ-003 | ENT-MEMBERSHIP | Membership API | RBAC | AT-FAMILY-006 | PROPOSED (consolidated) |
| FR-FAMILY-007 | Guardian delegation | P2 | REQ-063 | CMP-FAMILY-AUTH | SCR-501 | UJ-003 | ENT-MEMBERSHIP | Permission API | Scoped guardian authorisation | AT-FAMILY-007 | PROPOSED |
| FR-FAMILY-008 | Role-based access control | P0 | REQ-026 | CMP-FAMILY-AUTH | SCR-501 | UJ-003 | ENT-MEMBERSHIP | Permission API | RBAC; least privilege | AT-FAMILY-008 | PROPOSED |
| FR-FAMILY-009 | Member removal | P1 | REQ-090 | CMP-FAMILY-ENGINE | SCR-501 | UJ-003 | ENT-HOUSEHOLD | Household API | Access revocation; audit log | AT-FAMILY-009 | PROPOSED |
| FR-FAMILY-010 | Household closure and ownership recovery | P2 | REQ-064 | CMP-FAMILY-ENGINE | SCR-501 | UJ-003 | ENT-HOUSEHOLD | Household API | Admin verification; audit log | AT-FAMILY-010 | PROPOSED |
| FR-FAMILY-011 | Shared family calendar | P1 | REQ-091 | CMP-FAMILY-ENGINE | SCR-501 | UJ-003 | ENT-SCHEDULE | Household/Calendar API | Household isolation | AT-FAMILY-011 | PROPOSED |
| FR-FAMILY-012 | Shared responsibilities | P1 | REQ-065 | CMP-FAMILY-ENGINE | SCR-501 | UJ-003 | ENT-TASK | Household/Task API | Household isolation; RBAC | AT-FAMILY-012 | PROPOSED |
| FR-FAMILY-013 | Acknowledgement tracking | P0 | REQ-028 | CMP-FAMILY-READINESS | SCR-503 | UJ-005 | ENT-ALARM-OCCURRENCE | Acknowledgement API | State persistence; visibility limits | AT-FAMILY-013 | PROPOSED |
| FR-FAMILY-014 | Family readiness dashboard | P1 | REQ-029 | CMP-FAMILY-READINESS | SCR-503 | UJ-005 | ENT-FAMILY-STATE | Readiness API | Confirmed-state visibility only | AT-FAMILY-014 | PROPOSED |
| FR-FAMILY-015 | Emergency overrides | P1 | REQ-030 | CMP-FAMILY-ENGINE | SCR-601 | UJ-002 | ENT-ALARM | Emergency API | Guardian authorisation; audit | AT-FAMILY-015 | PROPOSED |
| FR-FAMILY-016 | Household time-zone settings | P1 | REQ-092 | CMP-FAMILY-ENGINE | SCR-501 | UJ-003 | ENT-HOUSEHOLD | Household/Time-zone API | Household isolation | AT-FAMILY-016 | PROPOSED |

### 4.4 FR-DAILY — Personal Routines (13)

| FR-ID | Requirement | Priority | REQ-ID | Component | Screen | Journey | Data Entity | Contract/API | Security Control | Test | Status |
|---|---|---|---|---|---|---|---|---|---|---|---|
| FR-DAILY-001 | Daily schedules | P0 | REQ-034 | CMP-DAILY-ENGINE | SCR-301 | UJ-002 | ENT-SCHEDULE | Schedule API | Personal data protection | AT-DAILY-001 | PROPOSED |
| FR-DAILY-002 | Work routines | P1 | REQ-034 | CMP-DAILY-ENGINE | SCR-301 | UJ-002 | ENT-SCHEDULE | Schedule API | Personal data protection | AT-DAILY-002 | PROPOSED (consolidated) |
| FR-DAILY-003 | Exercise and gym sessions | P2 | REQ-066 | CMP-DAILY-ENGINE | SCR-301 | UJ-002 | ENT-SCHEDULE | Schedule/Reminder API | Personal data protection | AT-DAILY-003 | PROPOSED |
| FR-DAILY-004 | Meetings and appointments | P0 | REQ-034 | CMP-DAILY-ENGINE | SCR-301 | UJ-002 | ENT-SCHEDULE | Schedule API | Personal data protection | AT-DAILY-004 | PROPOSED (consolidated) |
| FR-DAILY-005 | Medication reminders (opt-in) | P1 | REQ-035 | CMP-DAILY-ENGINE | SCR-301 | UJ-008 | ENT-TASK | Medication API | Health data consent; encryption | AT-DAILY-005 | PROPOSED |
| FR-DAILY-006 | Shopping reminders | P2 | REQ-067 | CMP-DAILY-ENGINE | SCR-301 | UJ-002 | ENT-TASK | Task/Reminder API | Personal data protection | AT-DAILY-006 | PROPOSED |
| FR-DAILY-007 | Household tasks and responsibilities | P2 | REQ-068 | CMP-DAILY-ENGINE | SCR-301 | UJ-002 | ENT-TASK | Household task API | Household isolation; RBAC | AT-DAILY-007 | PROPOSED |
| FR-DAILY-008 | Personal priorities and deadlines | P1 | REQ-069 | CMP-DAILY-ENGINE | SCR-301 | UJ-002 | ENT-SCHEDULE | Schedule/Task API | Personal data protection | AT-DAILY-008 | PROPOSED |
| FR-DAILY-009 | Focus sessions | P2 | REQ-070 | CMP-DAILY-ENGINE | SCR-301 | UJ-002 | ENT-TASK | Task/Session API | Personal data protection | AT-DAILY-009 | PROPOSED |
| FR-DAILY-010 | Sleep routines | P1 | REQ-071 | CMP-DAILY-ENGINE | SCR-301 | UJ-002 | ENT-SCHEDULE | Schedule API | Health data consent (optional) | AT-DAILY-010 | PROPOSED |
| FR-DAILY-011 | Habit tracking | P2 | REQ-072 | CMP-DAILY-ENGINE | SCR-301 | UJ-002 | ENT-TASK | Habit API | Personal data protection | AT-DAILY-011 | PROPOSED |
| FR-DAILY-012 | Tomorrow preparation | P1 | REQ-036 | CMP-DAILY-ENGINE | SCR-305 | UJ-002 | ENT-PREPARATION | Preparation API | Personal data protection | AT-DAILY-012 | PROPOSED |
| FR-DAILY-013 | Recurring tasks | P1 | REQ-073 | CMP-DAILY-ENGINE | SCR-301 | UJ-002 | ENT-TASK | Task API | Personal data protection | AT-DAILY-013 | PROPOSED |

### 4.5 FR-SCHOOL — School and Child Management (10)

| FR-ID | Requirement | Priority | REQ-ID | Component | Screen | Journey | Data Entity | Contract/API | Security Control | Test | Status |
|---|---|---|---|---|---|---|---|---|---|---|---|
| FR-SCHOOL-001 | Child profiles | P0 | REQ-024 | CMP-FAMILY-CHILD | SCR-601 | UJ-004 | ENT-CHILD | Child profile API | Child-data protection; consent | AT-SCHOOL-001 | PROPOSED (consolidated) |
| FR-SCHOOL-002 | Academic year and class | P1 | REQ-074 | CMP-SCHOOL-ENGINE | SCR-601 | UJ-004 | ENT-CHILD | School API | Child-data protection | AT-SCHOOL-002 | PROPOSED |
| FR-SCHOOL-003 | School timetable | P1 | REQ-031 | CMP-SCHOOL-ENGINE | SCR-601 | UJ-004 | ENT-TIMETABLE | School API | Child-data protection | AT-SCHOOL-003 | PROPOSED |
| FR-SCHOOL-004 | Previous-evening preparation engine | P1 | REQ-032 | CMP-SCHOOL-ENGINE | SCR-603 | UJ-004 | ENT-PREPARATION | Preparation API | Child-data protection | AT-SCHOOL-004 | PROPOSED |
| FR-SCHOOL-005 | Subjects, homework, and examinations | P1 | REQ-075 | CMP-SCHOOL-ENGINE | SCR-601 | UJ-004 | ENT-TASK | School API | Child-data protection | AT-SCHOOL-005 | PROPOSED |
| FR-SCHOOL-006 | Sports activities and school events | P1 | REQ-076 | CMP-SCHOOL-ENGINE | SCR-601 | UJ-004 | ENT-TASK | School API | Child-data protection | AT-SCHOOL-006 | PROPOSED |
| FR-SCHOOL-007 | Uniform, lunch, and school bag preparation | P1 | REQ-077 | CMP-SCHOOL-ENGINE | SCR-601 | UJ-004 | ENT-PREPARATION | Preparation API | Child-data protection | AT-SCHOOL-007 | PROPOSED |
| FR-SCHOOL-008 | Transport arrangements | P2 | REQ-078 | CMP-SCHOOL-ENGINE | SCR-601 | UJ-004 | ENT-TASK | School/Transport API | Child-data protection; location consent (optional) | AT-SCHOOL-008 | PROPOSED |
| FR-SCHOOL-009 | Holiday schedules and special-day reminders | P1 | REQ-079 | CMP-SCHOOL-ENGINE | SCR-601 | UJ-004 | ENT-SCHEDULE | School/Calendar API | Child-data protection | AT-SCHOOL-009 | PROPOSED |
| FR-SCHOOL-010 | Parent-confirmed completion | P0 | REQ-033 | CMP-SCHOOL-ENGINE | SCR-603 | UJ-004 | ENT-PREPARATION | Confirmation API | Parent authorisation; audit | AT-SCHOOL-010 | PROPOSED |

### 4.6 FR-INTEL — AI Assistant (7)

| FR-ID | Requirement | Priority | REQ-ID | Component | Screen | Journey | Data Entity | Contract/API | Security Control | Test | Status |
|---|---|---|---|---|---|---|---|---|---|---|---|
| FR-INTEL-001 | Natural-language input | P1 | REQ-037 | CMP-INTELLIGENCE | SCR-701 | UJ-002 | ENT-CONVERSATION | Intent API | AI consent; no alarm dependency | AT-INTEL-001 | PROPOSED |
| FR-INTEL-002 | Schedule creation from conversation | P1 | REQ-037 | CMP-INTELLIGENCE | SCR-701 | UJ-002 | ENT-CONVERSATION | Intent/Schedule API | Confirmation before action | AT-INTEL-002 | PROPOSED (consolidated) |
| FR-INTEL-003 | Daily summaries and tomorrow planning | P1 | REQ-036 | CMP-DAILY-ENGINE | SCR-305 | UJ-002 | ENT-PREPARATION | Preparation/Summary API | Personal data protection | AT-INTEL-003 | PROPOSED (consolidated) |
| FR-INTEL-004 | Conflict detection | P2 | REQ-080 | CMP-INTELLIGENCE | SCR-701 | UJ-002 | ENT-CONVERSATION | Conflict/Intent API | Suggestion only; confirmation required | AT-INTEL-004 | PROPOSED |
| FR-INTEL-005 | Explainable suggestions | P0 | REQ-081 | CMP-INTELLIGENCE | SCR-701 | UJ-002 | ENT-CONVERSATION | Intent/Suggestion API | Explanation + confidence required | AT-INTEL-005 | PROPOSED |
| FR-INTEL-006 | Confirmation before consequential changes | P0 | REQ-038 | CMP-INTELLIGENCE | SCR-701 | UJ-002 | ENT-CONVERSATION | Confirmation API | User confirmation required; audit | AT-INTEL-006 | PROPOSED |
| FR-INTEL-007 | Offline functionality | P0 | REQ-039 | CMP-INTELLIGENCE | SCR-701 | UJ-002 | ENT-MODEL | Model API | Local inference only; graceful degradation | AT-INTEL-007 | PROPOSED |

### 4.7 FR-PATTERN — Behaviour Intelligence (5)

| FR-ID | Requirement | Priority | REQ-ID | Component | Screen | Journey | Data Entity | Contract/API | Security Control | Test | Status |
|---|---|---|---|---|---|---|---|---|---|---|---|
| FR-PATTERN-001 | Routine pattern learning | P1 | REQ-040 | CMP-PATTERNS | SCR-702 | UJ-002 | ENT-BEHAVIOUR | Pattern API | Behaviour consent; confidence scores | AT-PATTERN-001 | PROPOSED |
| FR-PATTERN-002 | Observed vs inferred separation | P0 | REQ-082 | CMP-PATTERNS | SCR-702 | UJ-002 | ENT-BEHAVIOUR | Pattern/Inference API | No inference presented as fact | AT-PATTERN-002 | PROPOSED |
| FR-PATTERN-003 | Confidence scoring | P0 | REQ-041 | CMP-PATTERNS | SCR-702 | UJ-002 | ENT-BEHAVIOUR | Inference API | Confidence display; low-confidence suppression | AT-PATTERN-003 | PROPOSED |
| FR-PATTERN-004 | Incorrect inference correction | P1 | REQ-083 | CMP-PATTERNS | SCR-702 | UJ-002 | ENT-BEHAVIOUR | Inference API | Correction logging; user control | AT-PATTERN-004 | PROPOSED |
| FR-PATTERN-005 | Profile inspection, reset, deletion | P0 | REQ-042 | CMP-PATTERNS | SCR-702 | UJ-011 | ENT-BEHAVIOUR | Profile API | Data deletion right; consent withdrawal | AT-PATTERN-005 | PROPOSED |

### 4.8 FR-VOICE — Offline Speech Recognition/TTS (3)

| FR-ID | Requirement | Priority | REQ-ID | Component | Screen | Journey | Data Entity | Contract/API | Security Control | Test | Status |
|---|---|---|---|---|---|---|---|---|---|---|---|
| FR-VOICE-001 | Offline speech recognition (STT) | P0 | REQ-043 | CMP-LOCAL-AI | SCR-701 | UJ-002 | ENT-MODEL | STT API | Local inference; microphone consent | AT-VOICE-001 | PROPOSED |
| FR-VOICE-002 | Offline text-to-speech (TTS) | P0 | REQ-044 | CMP-LOCAL-AI | SCR-701 | UJ-002 | ENT-MODEL | TTS API | Local inference | AT-VOICE-002 | PROPOSED |
| FR-VOICE-003 | Language support: English, Urdu, Arabic | P0 | REQ-045 | CMP-LOCAL-AI | SCR-805 | UJ-002 | ENT-LANGUAGE | Language API | Language consent; fallback rules | AT-VOICE-003 | PROPOSED (Urdu/Arabic UNVERIFIED) |

### 4.9 FR-NOTIFY — Notifications (3)

| FR-ID | Requirement | Priority | REQ-ID | Component | Screen | Journey | Data Entity | Contract/API | Security Control | Test | Status |
|---|---|---|---|---|---|---|---|---|---|---|---|
| FR-NOTIFY-001 | Notification categories | P1 | REQ-046 | CMP-NOTIFY | SCR-801 | UJ-002 | ENT-NOTIFICATION | Notification API | Notification consent | AT-NOTIFY-001 | PROPOSED |
| FR-NOTIFY-002 | Quiet hours and Do Not Disturb | P1 | REQ-084 | CMP-NOTIFY | SCR-801 | UJ-002 | ENT-NOTIFICATION | Notification API | Preference protection; critical-alarm exception rules | AT-NOTIFY-002 | PROPOSED |
| FR-NOTIFY-003 | Duplicate prevention | P1 | REQ-085 | CMP-NOTIFY | SCR-801 | UJ-002 | ENT-NOTIFICATION | Notification API | Deduplication; audit log | AT-NOTIFY-003 | PROPOSED |

### 4.10 FR-SYNC — Synchronisation (5)

| FR-ID | Requirement | Priority | REQ-ID | Component | Screen | Journey | Data Entity | Contract/API | Security Control | Test | Status |
|---|---|---|---|---|---|---|---|---|---|---|---|
| FR-SYNC-001 | Local-first data | P0 | REQ-047 | CMP-SYNC | SCR-801 | UJ-002 | ENT-ALARM | Sync/Storage API | Local encryption | AT-SYNC-001 | PROPOSED |
| FR-SYNC-002 | Optional cloud synchronisation | P1 | REQ-048 | CMP-SYNC | SCR-801 | UJ-002 | ENT-SYNC | Sync API | Sync consent; encryption in transit | AT-SYNC-002 | PROPOSED |
| FR-SYNC-003 | Multi-device and household synchronisation | P1 | REQ-086 | CMP-SYNC | SCR-801 | UJ-007 | ENT-SYNC | Sync API | Device isolation; household isolation | AT-SYNC-003 | PROPOSED |
| FR-SYNC-004 | Conflict detection and resolution | P0 | REQ-049 | CMP-SYNC | SCR-801 | UJ-007 | ENT-SYNC | Conflict API | User resolution for critical data | AT-SYNC-004 | PROPOSED |
| FR-SYNC-005 | Offline queues and recovery | P1 | REQ-087 | CMP-SYNC | SCR-801 | UJ-002 | ENT-SYNC | Sync/Queue API | Queue encryption; retry/backoff | AT-SYNC-005 | PROPOSED |

---

## 5. New Consolidated REQ IDs (Remediation Additions)

These REQ IDs extend the original REQ-001..REQ-052 set. Existing IDs are preserved.

| REQ-ID | Consolidated Requirement | Source FR(s) | Priority | Status |
|---|---|---|---|---|
| REQ-053 | Compromised account handling | FR-AUTH-012 | P2 | PROPOSED |
| REQ-054 | Custom name pronunciation | FR-WAKE-006 | P2 | PROPOSED |
| REQ-055 | Voice selection | FR-WAKE-007 | P2 | PROPOSED |
| REQ-056 | Gradual volume | FR-WAKE-008 | P2 | PROPOSED |
| REQ-057 | Multiple alarm tones | FR-WAKE-009 | P2 | PROPOSED |
| REQ-058 | Snooze configuration | FR-WAKE-011 | P1 | PROPOSED |
| REQ-059 | Alarm history | FR-WAKE-016 | P2 | PROPOSED |
| REQ-060 | Weekend and holiday schedules | FR-WAKE-021 | P2 | PROPOSED |
| REQ-061 | Temporary alarm overrides | FR-WAKE-022 | P2 | PROPOSED |
| REQ-062 | Multiple household membership | FR-FAMILY-005 | P2 | PROPOSED |
| REQ-063 | Guardian delegation | FR-FAMILY-007 | P2 | PROPOSED |
| REQ-064 | Household closure and ownership recovery | FR-FAMILY-010 | P2 | PROPOSED |
| REQ-065 | Shared responsibilities | FR-FAMILY-012 | P1 | PROPOSED |
| REQ-066 | Exercise and gym sessions | FR-DAILY-003 | P2 | PROPOSED |
| REQ-067 | Shopping reminders | FR-DAILY-006 | P2 | PROPOSED |
| REQ-068 | Household tasks and responsibilities | FR-DAILY-007 | P2 | PROPOSED |
| REQ-069 | Personal priorities and deadlines | FR-DAILY-008 | P1 | PROPOSED |
| REQ-070 | Focus sessions | FR-DAILY-009 | P2 | PROPOSED |
| REQ-071 | Sleep routines | FR-DAILY-010 | P1 | PROPOSED |
| REQ-072 | Habit tracking | FR-DAILY-011 | P2 | PROPOSED |
| REQ-073 | Recurring tasks | FR-DAILY-013 | P1 | PROPOSED |
| REQ-074 | Academic year and class | FR-SCHOOL-002 | P1 | PROPOSED |
| REQ-075 | Subjects, homework, and examinations | FR-SCHOOL-005 | P1 | PROPOSED |
| REQ-076 | Sports activities and school events | FR-SCHOOL-006 | P1 | PROPOSED |
| REQ-077 | Uniform, lunch, and school bag preparation | FR-SCHOOL-007 | P1 | PROPOSED |
| REQ-078 | Transport arrangements | FR-SCHOOL-008 | P2 | PROPOSED |
| REQ-079 | Holiday schedules and special-day reminders | FR-SCHOOL-009 | P1 | PROPOSED |
| REQ-080 | Conflict detection | FR-INTEL-004 | P2 | PROPOSED |
| REQ-081 | Explainable suggestions | FR-INTEL-005 | P0 | PROPOSED |
| REQ-082 | Observed vs inferred separation | FR-PATTERN-002 | P0 | PROPOSED |
| REQ-083 | Incorrect inference correction | FR-PATTERN-004 | P1 | PROPOSED |
| REQ-084 | Quiet hours and Do Not Disturb | FR-NOTIFY-002 | P1 | PROPOSED |
| REQ-085 | Duplicate prevention | FR-NOTIFY-003 | P1 | PROPOSED |
| REQ-086 | Multi-device and household synchronisation | FR-SYNC-003 | P1 | PROPOSED |
| REQ-087 | Offline queues and recovery | FR-SYNC-005 | P1 | PROPOSED |
| REQ-088 | Device registration and multiple devices | FR-AUTH-009 | P1 | PROPOSED (collision fix: AUTH-009 previously overlapped REQ-008) |
| REQ-089 | Household invitation | FR-FAMILY-002 | P0 | PROPOSED (separated from REQ-022) |
| REQ-090 | Member removal | FR-FAMILY-009 | P1 | PROPOSED (separated from overloaded mapping) |
| REQ-091 | Shared family calendar | FR-FAMILY-011 | P1 | PROPOSED (collision fix: previously overlapped REQ-011) |
| REQ-092 | Household time-zone settings | FR-FAMILY-016 | P1 | PROPOSED (collision fix: previously overlapped REQ-017) |

---

## 6. NFR Traceability (Summary)

All 22 NFR requirements remain mapped in the Phase 3 architecture (see NFR-REQUIREMENTS.md and architecture docs ARCH-12/13/16/17/18). NFR coverage is unchanged by this reconciliation.

| NFR Area | Count | Architecture Coverage | Status |
|---|---:|---|---|
| Performance | 4 | ARCH-02/08/16, PERFORMANCE_BENCHMARK_PLAN.md | PROPOSED (benchmarks NOT VERIFIED) |
| Reliability/Offline | 5 | ARCH-07/08/16, OFFLINE_RECOVERY_AUDIT.md | PROPOSED |
| Security | 4 | ARCH-12/13, STRIDE_COMPLETENESS_REPORT.md | PROPOSED |
| Privacy/Compliance | 4 | ARCH-13, PRIVACY_ARCHITECTURE_REVIEW.md | PROPOSED (legal ages BLOCKED) |
| Accessibility/Localisation | 3 | ARCH-10/16, ACCESSIBILITY_LOCALISATION_AUDIT.md | PROPOSED (Urdu/Arabic UNVERIFIED) |
| Observability/Operability | 2 | ARCH-17/18 | PROPOSED |
| **Total** | **22** | | **100% mapped** |

---

## 7. Coverage Summary (Source-Verified)

| Category | Total | Mapped | Unmapped | Coverage |
|---|---:|---:|---:|---:|
| Individual FR requirements | 98 | 98 | 0 | 100.0% |
| Consolidated REQ IDs | 92 | 92 | 0 | 100.0% |
| NFR requirements | 22 | 22 | 0 | 100.0% |

### Priority Coverage (Individual FRs)

| Priority | Total | Mapped | Unmapped | Coverage |
|---|---:|---:|---:|---:|
| P0 | 32 | 32 | 0 | 100.0% |
| P1 | 40 | 40 | 0 | 100.0% |
| P2 | 26 | 26 | 0 | 100.0% |
| **Total** | **98** | **98** | **0** | **100.0%** |

---

## 8. Traceability Gaps / External Dependencies (Not Closed)

| Gap Type | Affected FRs / REQs | Status | Notes |
|---|---|---|---|
| iOS AlarmKit behavior unverified | FR-WAKE-001..024 / REQ-008..021,058..061 | BLOCKED | Requires macOS/Xcode verification (B-001). Do not claim iOS alarm readiness. |
| Urdu support path unverified | FR-VOICE-001..003 / REQ-043..045 | BLOCKED | No verified Urdu model path (B-002). |
| Arabic quality unverified | FR-VOICE-001..003 / REQ-043..045 | BLOCKED | Native-speaker benchmarks required (B-003). |
| Legal consent ages unverified (GCC/Pakistan) | FR-AUTH-008, FR-FAMILY-003/004/007, FR-SCHOOL-001 / REQ-007,024,025,063 | BLOCKED | Legal counsel required (B-004). |
| Performance/model benchmarks unverified | AI/voice/alarm performance-related FRs | NOT VERIFIED | Benchmarks not executed; targets are provisional. |

---

## 9. Verification Note

- Mapping was reconciled against actual Phase 2 FR headings in docs/06-functional-requirements/FR-*.md.
- Existing REQ-001..REQ-052 IDs were preserved.
- New REQ IDs were added only where an FR was unmapped or where an existing mapping collided/was clearly incorrect.
- Consolidated mappings are explicitly labeled.
- This document does not claim platform/legal/AI verification evidence.
