# UNMAPPED REQUIREMENTS REGISTER — Phase 3 Remediation (Closed)

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**Repository:** D:\AURIVO  
**Branch:** master  
**Phase:** 3 Remediation  
**Date:** 2026-12-13  
**Status:** Closed (documentation reconciliation)

---

## 1. Purpose

This register records the individual functional requirements that were previously unmapped in ARCH-19 and the final reconciliation decision for each.

## 2. Source-Verified Baseline

- Source-verified individual FR headings (`## FR-...`) in Phase 2 FR docs: **98**
- Previously unmapped in remediation baseline: **36** (counted from source-verified list; earlier note said 35 due to arithmetic error)
- Unmapped after reconciliation: **0**

## 3. Final Mapping Decisions

| FR-ID | Requirement | Priority | Final REQ-ID | Decision | Notes |
|---|---|---:|---|---|---|
| FR-AUTH-009 | Device registration and multiple devices | P1 | REQ-088 | New REQ | Fixed collision with REQ-008 (one-time alarm). |
| FR-AUTH-012 | Compromised account handling | P2 | REQ-053 | New REQ | Distinct from password/account recovery (REQ-004). |
| FR-WAKE-006 | Custom name pronunciation | P2 | REQ-054 | New REQ | Distinct personalization capability. |
| FR-WAKE-007 | Voice selection | P2 | REQ-055 | New REQ | Distinct personalization capability. |
| FR-WAKE-008 | Gradual volume | P2 | REQ-056 | New REQ | Distinct alarm behavior. |
| FR-WAKE-009 | Multiple alarm tones | P2 | REQ-057 | New REQ | Distinct alarm behavior. |
| FR-WAKE-011 | Snooze configuration | P1 | REQ-058 | New REQ | Distinct from escalation/reminders. |
| FR-WAKE-016 | Alarm history | P2 | REQ-059 | New REQ | Distinct history/audit view. |
| FR-WAKE-021 | Weekend and holiday schedules | P2 | REQ-060 | New REQ | Distinct schedule rule set. |
| FR-WAKE-022 | Temporary alarm overrides | P2 | REQ-061 | New REQ | Distinct override behavior. |
| FR-FAMILY-002 | Household invitation | P0 | REQ-089 | New REQ | Separated from REQ-022 (creation) to avoid combining unrelated requirements. |
| FR-FAMILY-005 | Multiple household membership | P2 | REQ-062 | New REQ | Distinct membership model. |
| FR-FAMILY-007 | Guardian delegation | P2 | REQ-063 | New REQ | Distinct scoped delegation. |
| FR-FAMILY-009 | Member removal | P1 | REQ-090 | New REQ | Separated from overloaded mapping. |
| FR-FAMILY-010 | Household closure and ownership recovery | P2 | REQ-064 | New REQ | Distinct lifecycle/recovery case. |
| FR-FAMILY-011 | Shared family calendar | P1 | REQ-091 | New REQ | Fixed collision with REQ-011 (smart wake-up window). |
| FR-FAMILY-012 | Shared responsibilities | P1 | REQ-065 | New REQ | Distinct from calendar. |
| FR-FAMILY-016 | Household time-zone settings | P1 | REQ-092 | New REQ | Fixed collision with REQ-017 (reliability diagnostics). |
| FR-DAILY-003 | Exercise and gym sessions | P2 | REQ-066 | New REQ | Distinct routine type. |
| FR-DAILY-006 | Shopping reminders | P2 | REQ-067 | New REQ | Distinct reminder/list type. |
| FR-DAILY-007 | Household tasks and responsibilities | P2 | REQ-068 | New REQ | Distinct household task scope. |
| FR-DAILY-008 | Personal priorities and deadlines | P1 | REQ-069 | New REQ | Distinct priority/deadline behavior. |
| FR-DAILY-009 | Focus sessions | P2 | REQ-070 | New REQ | Distinct session mode. |
| FR-DAILY-010 | Sleep routines | P1 | REQ-071 | New REQ | Distinct routine with health-adjacent consent considerations. |
| FR-DAILY-011 | Habit tracking | P2 | REQ-072 | New REQ | Distinct tracking capability. |
| FR-DAILY-013 | Recurring tasks | P1 | REQ-073 | New REQ | Distinct recurrence model. |
| FR-SCHOOL-002 | Academic year and class | P1 | REQ-074 | New REQ | Distinct school-profile metadata/lifecycle. |
| FR-SCHOOL-005 | Subjects, homework, and examinations | P1 | REQ-075 | New REQ | Distinct academic tracking. |
| FR-SCHOOL-006 | Sports activities and school events | P1 | REQ-076 | New REQ | Distinct event/activity tracking. |
| FR-SCHOOL-007 | Uniform, lunch, and school bag preparation | P1 | REQ-077 | New REQ | Distinct preparation checklist domain. |
| FR-SCHOOL-008 | Transport arrangements | P2 | REQ-078 | New REQ | Distinct transport coordination. |
| FR-SCHOOL-009 | Holiday schedules and special-day reminders | P1 | REQ-079 | New REQ | Distinct calendar/reminder domain. |
| FR-INTEL-004 | Conflict detection | P2 | REQ-080 | New REQ | Distinct from schedule creation. |
| FR-INTEL-005 | Explainable suggestions | P0 | REQ-081 | New REQ | Distinct safety/transparency requirement. |
| FR-INTEL-006 | Confirmation before consequential changes | P0 | REQ-038 | Existing REQ | Mapped to existing REQ-038 (already defined). |
| FR-PATTERN-002 | Observed vs inferred separation | P0 | REQ-082 | New REQ | Distinct safety/privacy rule. |
| FR-PATTERN-004 | Incorrect inference correction | P1 | REQ-083 | New REQ | Distinct user-correction flow. |
| FR-NOTIFY-002 | Quiet hours and Do Not Disturb | P1 | REQ-084 | New REQ | Distinct notification preference behavior. |
| FR-NOTIFY-003 | Duplicate prevention | P1 | REQ-085 | New REQ | Distinct dedupe behavior. |
| FR-SYNC-003 | Multi-device and household synchronisation | P1 | REQ-086 | New REQ | Broader than alarm-only coordination (REQ-020). |
| FR-SYNC-005 | Offline queues and recovery | P1 | REQ-087 | New REQ | Distinct queue/recovery behavior. |

## 4. Result

- All previously unmapped FRs now have a documented mapping decision.
- Existing REQ-001..REQ-052 preserved.
- New REQ IDs created only where justified (or existing REQ reused where truly equivalent: FR-INTEL-006 -> REQ-038).
- No FR left unexplained.
