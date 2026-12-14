# REMEDIATION BASELINE — Phase 3 Architecture Remediation

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**Repository:** D:\AURIVO  
**Branch:** master  
**Phase:** 3 Remediation  
**Date:** 2026-12-13  
**Status:** Active

---

## 1. Repository State

| Check | Value |
|-------|-------|
| Repository path | D:\AURIVO |
| Current branch | master |
| HEAD commit | 481e632de5b2263a5f7d24efde4ea6869f268057 |
| HEAD message | spec: complete Phase 2 product specification |
| Working tree status | Has uncommitted changes (docs/architecture/) |
| Phase 2 commit | 481e632de5b2263a5f7d24efde4ea6869f268057 — PRESENT |
| Phase 1 commit | 0d822a6research: complete Phase 1 comprehensive product and technology research — PRESENT |

---

## 2. Existing Phase 3 Architecture Documents (28 files)

| # | File | Status |
|---|------|--------|
| 1 | docs/architecture/ARCH-01-SYSTEM-CONTEXT.md | Present |
| 2 | docs/architecture/ARCH-02-HIGH-LEVEL-ARCHITECTURE.md | Present |
| 3 | docs/architecture/ARCH-03-ANDROID-ARCHITECTURE.md | Present |
| 4 | docs/architecture/ARCH-04-IOS-ARCHITECTURE.md | Present |
| 5 | docs/architecture/ARCH-05-SHARED-CONTRACTS.md | Present |
| 6 | docs/architecture/ARCH-06-DATA-ARCHITECTURE.md | Present |
| 7 | docs/architecture/ARCH-07-OFFLINE-SYNC.md | Present |
| 8 | docs/architecture/ARCH-08-ALARM-ROUTINE-ENGINE.md | Present |
| 9 | docs/architecture/ARCH-09-AI-ARCHITECTURE.md | Present |
| 10 | docs/architecture/ARCH-10-LANGUAGE-VOICE.md | **MISSING** |
| 11 | docs/architecture/ARCH-11-BACKEND-CLOUD.md | **MISSING** |
| 12 | docs/architecture/ARCH-12-SECURITY-ARCHITECTURE.md | Present |
| 13 | docs/architecture/ARCH-13-PRIVACY-COMPLIANCE.md | Present |
| 14 | docs/architecture/ARCH-14-NOTIFICATIONS.md | Present |
| 15 | docs/architecture/ARCH-15-MODEL-LIFECYCLE.md | Present |
| 16 | docs/architecture/ARCH-16-TEST-ARCHITECTURE.md | Present |
| 17 | docs/architecture/ARCH-17-OBSERVABILITY.md | Present |
| 18 | docs/architecture/ARCH-18-DEPLOYMENT-ENVIRONMENTS.md | Present |
| 19 | docs/architecture/ARCH-19-ARCHITECTURE-TRACEABILITY.md | Present |
| 20 | docs/architecture/ARCH-20-ARCHITECTURE-RISK-REGISTER.md | Present |
| 21 | docs/architecture/ARCHITECTURE_ASSUMPTIONS.md | Present |
| 22 | docs/architecture/ARCHITECTURE_DECISION_REGISTER.md | Present |
| 23 | docs/architecture/ARCHITECTURE_GLOSSARY.md | Present |
| 24 | docs/architecture/ARCHITECTURE_QUALITY_REVIEW.md | Present |
| 25 | docs/architecture/IOS_ALARMKIT_VERIFICATION.md | Present |
| 26 | docs/architecture/PHASE_3_EXIT_REPORT.md | Present |
| 27 | docs/architecture/README.md | Present |

**Missing:** ARCH-10, ARCH-11  
**Missing directory:** docs/architecture/decisions/ (18 individual ADR records)  
**Missing directory:** docs/architecture/remediation/ (remediation reports)

---

## 3. Existing Phase 2 Functional Requirements (99 individual FR requirements)

| Module | Prefix | Range | Count |
|--------|--------|-------|-------|
| FR-AUTH | FR-AUTH | 001-012 | 12 |
| FR-WAKE | FR-WAKE | 001-024 | 24 |
| FR-FAMILY | FR-FAMILY | 001-016 | 16 |
| FR-DAILY | FR-DAILY | 001-013 | 13 |
| FR-SCHOOL | FR-SCHOOL | 001-010 | 10 |
| FR-INTEL | FR-INTEL | 001-007 | 7 |
| FR-PATTERN | FR-PATTERN | 001-005 | 5 |
| FR-VOICE | FR-VOICE | 001-003 | 3 |
| FR-NOTIFY | FR-NOTIFY | 001-003 | 3 |
| FR-SYNC | FR-SYNC | 001-005 | 5 |
| **Total** | | | **99** |

---

## 4. Existing Non-Functional Requirements

| File | Count | Status |
|------|-------|--------|
| docs/07-non-functional-requirements/NFR-REQUIREMENTS.md | 22 NFRs | Present |

---

## 5. Existing Approved Decisions

| ID | Decision | Status |
|----|----------|--------|
| DN-001 | Brand naming | APPROVED |
| DN-002 | Visual identity | APPROVED |
| DN-003 | Native Kotlin + Native Swift | APPROVED |
| DN-004 | D: drive infrastructure | APPROVED |
| DN-005 | AI stack selection | APPROVED |

---

## 6. Existing Phase 2 Blockers (8 — BLOCKED)

| ID | Concern | Status |
|----|---------|--------|
| B-001 | iOS AlarmKit verification | UNVERIFIED |
| B-002 | Urdu language — no model supports Urdu | UNVERIFIED |
| B-003 | Arabic quality — vendor-claimed, unverified | UNVERIFIED |
| B-004 | Legal consent ages for GCC/Pakistan | UNVERIFIED |
| B-005 | Threat model — not yet created | Open |
| B-006 | Model update/rollback — not defined | Open |
| B-007 | Test procedures and device matrix — not created | Open |
| B-008 | Performance baselines — not established | Open |

---

## 7. Existing Open Questions

| ID | Question | Status |
|----|----------|--------|
| OQ-001 | Native vs Flutter vs React Native vs KMP | RESOLVED (DN-003) |
| OQ-002 | Share business logic between Android and iOS | RESOLVED (DN-003) |
| OQ-003 | Encrypted optional cloud sync protocol | OPEN |
| OQ-004 | Android exact-alarm OEM restrictions | OPEN |
| OQ-005 | What cannot be guaranteed when powered off/restricted | OPEN |
| OQ-006 | — | OPEN |
| OQ-007 | Commercially usable models for Urdu/Arabic | PARTIALLY RESOLVED |
| OQ-008 | Model selection for low-end/mid/flagship | RESOLVED (DN-005) |
| OQ-009 | Secure model download and integrity verification | OPEN |
| OQ-010 | Launch markets and child-protection laws | PARTIALLY RESOLVED |
| OQ-011 | Consent required for children's data and behaviour learning | OPEN |
| OQ-012 | Trademark availability for "AURIVO" | OPEN |
| OQ-013 | Domain name availability | OPEN |
| OQ-014 | App store name availability | OPEN |
| OQ-015 | Social-handle availability | OPEN |
| OQ-016 | Pricing model | OPEN |
| OQ-017 | iOS AlarmKit availability | OPEN |
| OQ-018 | iOS on-device STT/TTS Urdu/Arabic | OPEN |
| OQ-019 | iOS build strategy — remote Mac/CI | OPEN |
| OQ-020 | Team skills — Kotlin + Swift | OPEN |
| OQ-021 | Android USE_EXACT_ALARM Google Play policy | OPEN |
| OQ-022 | Urdu offline — model identification/fine-tuning | OPEN |
| OQ-023 | Arabic — native-speaker benchmarks | OPEN |
| OQ-024 | LiteRT licence terms | OPEN |
| OQ-025 | OHF-Voice/piper1-gpl licence and activity | OPEN |
| OQ-026 | RAM/latency/battery benchmarks on devices | OPEN |
| OQ-027 | Model update and rollback procedures | OPEN |
| OQ-028 | RAM threshold for 7B model eligibility | OPEN |
| OQ-029 | Threat model document | OPEN |

---

## 8. Known Inconsistencies and Gaps

| # | Issue | Source | Severity |
|---|-------|--------|----------|
| 1 | Traceability matrix maps 52 consolidated REQs but Phase 2 has 99 individual FRs | ARCH-19 | High |
| 2 | ARCH-10 (Language and Voice Architecture) missing | Missing file | Critical |
| 3 | ARCH-11 (Backend and Cloud Architecture) missing | Missing file | Critical |
| 4 | 18 individual ADR records missing | Missing directory | Critical |
| 5 | Performance baselines not established | QUALITY_REVIEW | High |
| 6 | Detailed test procedures missing | QUALITY_REVIEW | High |
| 7 | Model lifecycle not fully specified | QUALITY_REVIEW | High |
| 8 | TRACEABILITY gaps: requirements without full component/entity/test mapping | ARCH-19 | High |

---

## 9. Remediation Scope

| Stage | Description | Status |
|-------|-------------|--------|
| Stage 1 | Repository baseline and preservation | IN PROGRESS |
| Stage 2 | Full FR and NFR extraction | PENDING |
| Stage 3 | Requirements reconciliation and traceability correction | PENDING |
| Stage 4 | Create ARCH-10 Language and Voice Architecture | PENDING |
| Stage 5 | Create ARCH-11 Backend and Cloud Architecture | PENDING |
| Stage 6 | Create all 18 individual ADR records | PENDING |
| Stage 7 | Validate data architecture and contracts | PENDING |
| Stage 8 | Validate alarm and routine architecture | PENDING |
| Stage 9 | Expand security and privacy architecture | PENDING |
| Stage 10 | Create detailed performance and test procedures | PENDING |
| Stage 11 | Expand device compatibility and offline recovery | PENDING |
| Stage 12 | Review model lifecycle and accessibility | PENDING |
| Stage 13 | Reconcile risks, blockers and decisions | PENDING |
| Stage 14 | Validate all documents and diagrams | PENDING |
| Stage 15 | Conduct independent A–Z review | PENDING |
| Stage 16 | Produce remediation and commit-readiness reports | PENDING |

---

## 10. Baseline Audit Commands

```powershell
# Verify repository state
git -C D:\AURIVO status --short
git -C D:\AURIVO log --oneline -3
git -C D:\AURIVO branch --show-current

# Count functional requirements
Get-ChildItem -Path D:\AURIVO\docs\06-functional-requirements -Filter "FR-*.md" | Measure-Object

# Count architecture documents
Get-ChildItem -Path D:\AURIVO\docs\architecture -Filter "ARCH-*.md" | Measure-Object
```

---

## 11. Remediation Constraints

| Constraint | Requirement |
|------------|-------------|
| No Git commits | Changes must remain uncommitted until owner authorisation |
| No Phase 4 work | Remediation is Phase 3 only |
| No SDK installation | No development tools may be installed |
| No model downloads | No AI model weights may be downloaded |
| No D:\UBOS modification | UBOS project must remain untouched |
| D: drive only | All changes under D:\AURIVO |
| No feature implementation | Documentation and specification only |
| Preserve existing work | No existing files may be deleted or overwritten without recording impact |

---

## 12. Baseline Sign-Off

| Item | Status |
|------|--------|
| Repository path verified | D:\AURIVO |
| Branch verified | master |
| HEAD verified | 481e632 |
| Working tree inspected | Uncommitted Phase 3 docs present |
| Phase 2 commit verified | 481e632 present |
| Phase 1 commit verified | 0d822a6 present |
| Existing architecture docs catalogued | 28 files present |
| Missing documents identified | ARCH-10, ARCH-11 missing |
| Missing ADR records identified | 18 individual ADRs missing |
| Missing directories identified | docs/architecture/decisions/, docs/architecture/remediation/ |

---

## Next Stage: Stage 2 — Full FR and NFR Extraction

Proceed to extract all 99 individual functional requirements and 22 non-functional requirements from the source documents.