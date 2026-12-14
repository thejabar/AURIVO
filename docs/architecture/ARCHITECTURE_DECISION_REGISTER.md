# ARCHITECTURE DECISION REGISTER

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**Phase:** 3 — Detailed System Architecture  
**Repository:** D:\AURIVO  
**Branch:** master  
**Phase 2 commit:** 481e632de5b2263a5f7d24efde4ea6869f268057  
**Status:** Active — Phase 3 in progress  
**Date:** 2026-12-13

---

## ID Scheme

Architecture decisions use IDs in the form `ADR-###`. Each ADR contains:
- Decision title
- Status (PROPOSED / APPROVED / REJECTED / SUPERSEDED / BLOCKED)
- Context
- Problem
- Requirements affected
- Options considered
- Evaluation criteria
- Chosen direction
- Consequences
- Security implications
- Privacy implications
- Operational implications
- Rejected alternatives
- Evidence and references
- Open questions
- Revisit conditions

**Rule:** Do not mark a proposal as APPROVED. Only the product owner can approve decisions.

---

## Approved Decisions (Carried Forward)

| ID | Decision | Status | Source |
|----|----------|--------|--------|
| DN-001 | Brand: AURIVO / Aurivo Life Manager | APPROVED | DECISION_LOG.md |
| DN-002 | Visual identity: deep navy upside-down V symbol, AURIVO wordmark | APPROVED | DECISION_LOG.md |
| DN-003 | Native Kotlin (Android) + Native Swift (iOS), shared business logic and data contracts (UI not shared) | APPROVED | DECISION_LOG.md |
| DN-005 | AI stack: Qwen2.5 (0.5B/1.5B/7B) + llama.cpp + whisper.cpp + Kokoro-82M | APPROVED | DECISION_LOG.md |
| DN-004 | D: drive only for project-controlled files | APPROVED | DECISION_LOG.md |

---

## Proposed Decisions (Phase 3 — Pending Owner Approval)

| ID | Decision Title | Status | Related Requirements | Related DN |
|----|--------------|--------|---------------------|------------|
| ADR-001 | System context and external system boundaries | PROPOSED | All | DN-003 |
| ADR-002 | High-level layered architecture | PROPOSED | All | DN-003 |
| ADR-003 | Android native architecture (Kotlin, Jetpack Compose, Room, WorkManager, AlarmManager) | PROPOSED | FR-WAKE-* | DN-003 |
| ADR-004 | iOS native architecture (Swift, SwiftUI, SwiftData/Core Data, AlarmKit) | PROPOSED | FR-WAKE-* | DN-003 |
| ADR-005 | Shared contract format selection (Protobuf / JSON / SQLite) | PROPOSED | All | DN-003 |
| ADR-006 | Logical data model (18+ entities) | PROPOSED | All | DN-003 |
| ADR-007 | Offline-first synchronisation architecture | PROPOSED | FR-SYNC-* | DN-003, DN-005 |
| ADR-008 | Alarm and routine engine (13-state state machine) | PROPOSED | FR-WAKE-* | DN-003 |
| ADR-009 | AI architecture (provider-independent, local-first) | PROPOSED | FR-INTEL-*, FR-PATTERN-* | DN-005 |
| ADR-010 | Language and voice architecture (EN/UR/AR, RTL) | PROPOSED | FR-VOICE-* | DN-005 |
| ADR-011 | Backend and cloud architecture (optional encrypted sync) | PROPOSED | FR-SYNC-* | DN-003 |
| ADR-012 | Security architecture and STRIDE threat model | PROPOSED | FR-SEC-* | DN-003 |
| ADR-013 | Privacy and regulatory architecture (7 markets) | PROPOSED | FR-PRIV-* | DN-001 |
| ADR-014 | Notification architecture | PROPOSED | FR-NOTIFY-* | DN-003 |
| ADR-015 | Model distribution and lifecycle | PROPOSED | FR-504 | DN-005 |
| ADR-016 | Test architecture | PROPOSED | All tests | DN-003 |
| ADR-017 | Observability and diagnostics architecture | PROPOSED | All | DN-003 |
| ADR-018 | Deployment and environment architecture | PROPOSED | All | DN-003, DN-004 |

---

## Decision Log Template

Each ADR must follow this template:

```
## ADR-###: [Title]

**Status:** PROPOSED | APPROVED | REJECTED | SUPERSEDED | BLOCKED  
**Date:** YYYY-MM-DD  
**Owner:** [Role]

### Context
[Background and situation]

### Problem
[Specific problem to solve]

### Requirements Affected
[REQ IDs, FR IDs]

### Options Considered
[Option A, Option B, Option C with brief description]

### Evaluation Criteria
[Criterion 1, Criterion 2, ...]

### Chosen Direction
[Selected option]

### Consequences
[Positive and negative consequences]

### Security Implications
[Security considerations]

### Privacy Implications
[Privacy considerations, child-data impact]

### Operational Implications
[Deployment, maintenance, monitoring impact]

### Rejected Alternatives
[Alternative 1 — reason for rejection]
[Alternative 2 — reason for rejection]

### Evidence and References
[Source URLs, access dates, confidence]

### Open Questions
[OQ references]

### Revisit Conditions
[Conditions under which this decision should be revisited]

---

```

---

## ADRs Pending Creation

The following ADRs need to be created as part of Phase 3:

| ADR ID | Document | Status |
|--------|----------|--------|
| ADR-001 | ARCH-01-SYSTEM-CONTEXT.md | PROPOSED |
| ADR-002 | ARCH-02-HIGH-LEVEL-ARCHITECTURE.md | PROPOSED |
| ADR-003 | ARCH-03-ANDROID-ARCHITECTURE.md | PROPOSED |
| ADR-004 | ARCH-04-IOS-ARCHITECTURE.md | PROPOSED |
| ADR-005 | ARCH-05-SHARED-CONTRACTS.md | PROPOSED |
| ADR-006 | ARCH-06-DATA-ARCHITECTURE.md | PROPOSED |
| ADR-007 | ARCH-07-OFFLINE-SYNC.md | PROPOSED |
| ADR-008 | ARCH-08-ALARM-ROUTINE-ENGINE.md | PROPOSED |
| ADR-009 | ARCH-09-AI-ARCHITECTURE.md | PROPOSED |
| ADR-010 | ARCH-10-LANGUAGE-VOICE.md | PROPOSED |
| ADR-011 | ARCH-11-BACKEND-CLOUD.md | PROPOSED |
| ADR-012 | ARCH-12-SECURITY-ARCHITECTURE.md | PROPOSED |
| ADR-013 | ARCH-13-PRIVACY-COMPLIANCE.md | PROPOSED |
| ADR-014 | ARCH-14-NOTIFICATIONS.md | PROPOSED |
| ADR-015 | ARCH-15-MODEL-LIFECYCLE.md | PROPOSED |
| ADR-016 | ARCH-16-TEST-ARCHITECTURE.md | PROPOSED |
| ADR-017 | ARCH-17-OBSERVABILITY.md | PROPOSED |
| ADR-018 | ARCH-18-DEPLOYMENT-ENVIRONMENTS.md | PROPOSED |

---

## Decision Change Control

No ADR may be marked APPROVED by OpenCode. Only the product owner can approve decisions. Any proposed change to DN-001, DN-002, DN-003, or DN-005 requires formal decision change presentation for approval.

---
