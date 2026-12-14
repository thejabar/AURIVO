# ARCHITECTURE GLOSSARY

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**Phase:** 3 — Detailed System Architecture  
**Repository:** D:\AURIVO  
**Status:** Active — Phase 3 in progress  
**Date:** 2026-12-13

---

## Purpose

Define consistent terminology used across all architecture documents. This glossary ensures all engineering teams use the same language for concepts, components, and states.

---

## Product and Brand Terms

| Term | Definition | Source |
|------|-----------|--------|
| AURIVO | Brand name | DN-001 |
| Aurivo Life Manager | Full product name | DN-001 |
| Wake Smarter. Live Organised. | Product tagline | DN-001 |
| Aurivo Intelligence | AI assistant and orchestration module | DN-001 |
| Aurivo Family | Household and family management module | DN-001 |
| Aurivo Daily | Personal schedules, habits and routines module | DN-001 |
| Aurivo Wake | Intelligent alarm engine module | DN-001 |
| Aurivo Patterns | Behaviour and routine intelligence module | DN-001 |
| Aurivo Local AI | Offline AI and on-device inference module | DN-001 |

**Note:** Module names are internal organisational concepts, not separate applications (DN-001).

---

## Alarm States (Aurivo Wake)

| State | ID | Definition | Entered From | Triggered By |
|-------|----|-----------|--------------|--------------|
| SCHEDULED | WAKE-STATE-001 | Alarm is set in native OS, awaiting delivery | — | User scheduling, system rescheduling |
| DELIVERED | WAKE-STATE-002 | Alarm notification fired by OS and presented to user | SCHEDULED | OS alarm service |
| ACKNOWLEDGED | WAKE-STATE-003 | User explicitly tapped dismiss/snooze/acknowledge | DELIVERED | User action |
| SNOOZED | WAKE-STATE-004 | User tapped snooze; alarm will re-fire after duration | DELIVERED | User action |
| USER_CONFIRMED_AWAKE | WAKE-STATE-005 | User explicitly confirmed being awake | ACKNOWLEDGED | User confirmation |
| ROUTINE_STARTED | WAKE-STATE-006 | User began morning routine | USER_CONFIRMED_AWAKE | User action |
| TASK_COMPLETED | WAKE-STATE-007 | All preparation tasks confirmed complete | ROUTINE_STARTED | User confirmation |
| READY_TO_LEAVE | WAKE-STATE-008 | User confirmed ready to depart | TASK_COMPLETED | User confirmation |
| DEPARTURE_CONFIRMED | WAKE-STATE-009 | User/family has departed | READY_TO_LEAVE | User confirmation or location trigger |
| MISSED | WAKE-STATE-010 | Alarm not acknowledged within escalation window | DELIVERED, SNOOZED | System timeout |
| CANCELLED | WAKE-STATE-011 | User cancelled alarm before delivery | SCHEDULED | User action |
| INTERRUPTED | WAKE-STATE-012 | Alarm delivery interrupted (call, low battery, etc.) | DELIVERED | System event |
| RECOVERY_REQUIRED | WAKE-STATE-013 | Alarm cannot be delivered (permission revoked, etc.) | Any | System detection |

**Critical rule:** States are not interchangeable. DELIVERED ≠ ACKNOWLEDGED ≠ USER_CONFIRMED_AWAKE. Phone movement does not automatically trigger any state transition.

---

## AI and Behaviour Terms

| Term | Definition | Source |
|------|-----------|--------|
| Observed event | A directly recorded fact (e.g., "alarm acknowledged at 07:15") | FR-PATTERN-002 |
| Inferred behaviour | A conclusion drawn from observed data (e.g., "user likely awake at 07:15, confidence: medium") | FR-PATTERN-002 |
| Confidence score | Numeric score (0–100) indicating inference reliability | FR-PATTERN-003 |
| Behaviour observation | Raw data point collected with user consent | FR-PATTERN-001 |
| Behaviour profile | Aggregated learned patterns for a user | FR-PATTERN-001 |
| AI suggestion | AI-generated recommendation requiring user confirmation | FR-INTEL-005 |
| Deterministic scheduler | Non-AI scheduling logic for alarms and tasks | PRODUCT_VISION.md |
| Offline-first | Core functions work without internet; cloud is optional | PRODUCT_VISION.md |

---

## Data Classification Terms

| Level | Definition | Examples |
|-------|-----------|----------|
| Public | Non-sensitive, no privacy impact | App version, UI settings |
| Internal | Personal but not highly sensitive | Name, language preference, alarm labels |
| Sensitive | Personal data requiring consent | Email, phone, location, voice recordings |
| Highly Sensitive | Child data, health data, behaviour inferences | Child name/DOB/photo, medication, sleep patterns |

---

## Household and Family Terms

| Term | Definition | Source |
|------|-----------|--------|
| Household | A group of users with shared schedules, responsibilities, and readiness tracking | FR-FAMILY-001 |
| Household administrator | User with full household management rights | FR-FAMILY-006 |
| Parent | Household member with parent role; can manage child profiles and permissions | FR-FAMILY-006 |
| Child profile | Profile for a school-going child with age-appropriate interface | FR-FAMILY-003 |
| Guardian | Delegated adult with scoped permissions for specific children or tasks | FR-FAMILY-007 |
| Caregiver | Delegated guardian for elderly or dependent users | FR-FAMILY-007 |
| Household isolation | Prevents one household's data from being accessible to another | FR-SEC-005 |
| Role-based access control | Permissions determined by role (parent, child, guardian, caregiver) | FR-FAMILY-008 |

---

## Technical Terms

| Term | Definition | Source |
|------|-----------|--------|
| Exact alarm | Android alarm scheduled with setExact/setExactAndAllowWhileIdle/setAlarmClock | developer.android.com |
| SCHEDULE_EXACT_ALARM | Android permission (API 31+) for exact alarms; user-grantable/revocable | developer.android.com |
| USE_EXACT_ALARM | Android permission (API 33+) auto-granted but Play-policy-limited | developer.android.com |
| AlarmKit | iOS framework for alarm scheduling and delivery | Apple (UNVERIFIED) |
| Health Connect | Android platform for health data sharing | Android docs |
| HealthKit | iOS framework for health data sharing | Apple docs (UNVERIFIED) |
| llama.cpp | C/C++ LLM inference engine (MIT licence) | GitHub repo |
| whisper.cpp | C/C++ port of OpenAI Whisper for STT (MIT licence) | GitHub repo |
| Kokoro-82M | 82M parameter TTS model (Apache 2.0) | GitHub repo |
| GGUF | Quantised model file format used by llama.cpp | llama.cpp docs |
| JNI | Java Native Interface for Android native library calls | Android docs |
| Keychain | iOS secure key storage | Apple docs |
| Keystore | Android secure key storage | Android docs |
| STRIDE | Threat modelling methodology (Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege) | Microsoft |

---

## Status Values

| Value | Definition |
|-------|-----------|
| VERIFIED | Confirmed by evidence or testing |
| PROPOSED | Suggested but not yet decided |
| ASSUMED | Believed true but not verified |
| UNVERIFIED | Cannot be confirmed with available evidence |
| BLOCKED | Cannot proceed until dependency resolved |
| DEFERRED | Postponed to future phase |

---

## Acronyms

| Acronym | Definition |
|---------|-----------|
| API | Application Programming Interface |
| JWT | JSON Web Token |
| OEM | Original Equipment Manufacturer (device maker) |
| RBAC | Role-Based Access Control |
| SDK | Software Development Kit |
| SQL | Structured Query Language |
| TLS | Transport Layer Security |
| UI | User Interface |
| UX | User Experience |
| DPIA | Data Protection Impact Assessment |
| GDPR | General Data Protection Regulation (EU) |
| COPPA | Children's Online Privacy Protection Act (US) |
| PII | Personally Identifiable Information |

---
