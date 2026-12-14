# Architecture Documentation Index

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**Phase:** 3 — Detailed System Architecture / Remediation  
**Repository:** D:\AURIVO  
**Branch:** master  
**Phase 2 commit:** 481e632de5b2263a5f7d24efde4ea6869f268057  
**Status:** Phase 3 documentation reconciled; external blockers remain open; commit not authorized  
**Date:** 2026-12-13

---

## Core Architecture Documents (ARCH-01..ARCH-20)

| ID | Document | Status | Description |
|----|----------|--------|-------------|
| ARCH-01 | `ARCH-01-SYSTEM-CONTEXT.md` | PROPOSED | System context, actors, trust boundaries, data flows |
| ARCH-02 | `ARCH-02-HIGH-LEVEL-ARCHITECTURE.md` | PROPOSED | Logical architecture, component/dependency model |
| ARCH-03 | `ARCH-03-ANDROID-ARCHITECTURE.md` | PROPOSED | Native Kotlin architecture; alarm subsystem |
| ARCH-04 | `ARCH-04-IOS-ARCHITECTURE.md` | PROPOSED | Native Swift architecture; AlarmKit abstraction (UNVERIFIED) |
| ARCH-05 | `ARCH-05-SHARED-CONTRACTS.md` | PROPOSED | Shared contracts; versioned JSON schemas |
| ARCH-06 | `ARCH-06-DATA-ARCHITECTURE.md` | PROPOSED | Entities, ERD, retention, encryption, migration |
| ARCH-07 | `ARCH-07-OFFLINE-SYNC.md` | PROPOSED | Local-first sync, conflict policies, offline queue |
| ARCH-08 | `ARCH-08-ALARM-ROUTINE-ENGINE.md` | PROPOSED | Alarm/routine state machine and failure handling |
| ARCH-09 | `ARCH-09-AI-ARCHITECTURE.md` | PROPOSED | AI stack, safety rules, confirmation boundaries |
| ARCH-10 | `ARCH-10-LANGUAGE-VOICE.md` | PROPOSED | EN/UR/AR support levels; RTL; voice/language plan |
| ARCH-11 | `ARCH-11-BACKEND-CLOUD.md` | PROPOSED | Optional cloud layer and API boundaries |
| ARCH-12 | `ARCH-12-SECURITY-ARCHITECTURE.md` | PROPOSED | STRIDE threat model and controls |
| ARCH-13 | `ARCH-13-PRIVACY-COMPLIANCE.md` | PROPOSED | Consent, minimisation, DPIA framework |
| ARCH-14 | `ARCH-14-NOTIFICATIONS.md` | PROPOSED | Notification categories/channels/DND rules |
| ARCH-15 | `ARCH-15-MODEL-LIFECYCLE.md` | PROPOSED | Model distribution/update/rollback lifecycle |
| ARCH-16 | `ARCH-16-TEST-ARCHITECTURE.md` | PROPOSED | Test pyramid, device matrix, acceptance strategy |
| ARCH-17 | `ARCH-17-OBSERVABILITY.md` | PROPOSED | Privacy-preserving diagnostics and retention |
| ARCH-18 | `ARCH-18-DEPLOYMENT-ENVIRONMENTS.md` | PROPOSED | Dev/CI/QA/staging/production boundaries |
| ARCH-19 | `ARCH-19-ARCHITECTURE-TRACEABILITY.md` | PROPOSED | Complete FR/REQ traceability (source-verified 98 FRs) |
| ARCH-20 | `ARCH-20-ARCHITECTURE-RISK-REGISTER.md` | PROPOSED | Architecture risk register |

## Supporting Documents

| Document | Status | Description |
|---|---|---|
| `ARCHITECTURE_DECISION_REGISTER.md` | PROPOSED | ADR register and decision status |
| `ARCHITECTURE_ASSUMPTIONS.md` | PROPOSED | Assumptions and verification status |
| `ARCHITECTURE_GLOSSARY.md` | PROPOSED | Glossary |
| `IOS_ALARMKIT_VERIFICATION.md` | UNVERIFIED | iOS AlarmKit verification checklist (macOS/Xcode required) |
| `ARCHITECTURE_QUALITY_REVIEW.md` | PROPOSED | Architecture quality review |
| `PHASE_3_EXIT_REPORT.md` | BLOCKED | Phase 3 exit gate report |

## ADR Records (`decisions/`)

- `ADR-001-System-Context.md` ... `ADR-018-Deployment-Environments.md` (18 files, all PROPOSED)

## Remediation Artifacts (`remediation/`)

| Document | Purpose |
|---|---|
| `REMEDIATION_BASELINE.md` | Remediation baseline |
| `REQUIREMENT_RECONCILIATION.md` | Source-verified FR reconciliation (98 FRs) |
| `REQUIREMENT_COVERAGE_REPORT.md` | Coverage summary (98/98 FRs mapped) |
| `UNMAPPED_REQUIREMENTS.md` | Unmapped-to-mapped closure record |
| `ARCHITECTURE_CONSISTENCY_REPORT.md` | Documentation consistency checks |
| `PHASE_3_FINAL_TRACEABILITY_REPORT.md` | Final traceability closure report |
| `PHASE_3_FINAL_INDEPENDENT_AUDIT.md` | Final independent audit |
| `PHASE_3_REMEDIATION_EXIT_REPORT.md` | Remediation exit report |
| `PHASE_3_COMMIT_READINESS.md` | Commit readiness (owner review required) |
| `ALARM_RELIABILITY_REVIEW.md` | Alarm reliability review |
| `STRIDE_COMPLETENESS_REPORT.md` | STRIDE completeness review |
| `PRIVACY_ARCHITECTURE_REVIEW.md` | Privacy architecture review |
| `PERFORMANCE_BENCHMARK_PLAN.md` | Benchmark plan (no results invented) |
| `DETAILED_TEST_PROCEDURES.md` | Detailed test procedures |
| `DEVICE_COMPATIBILITY_MATRIX.md` | Device compatibility matrix |
| `OFFLINE_RECOVERY_AUDIT.md` | Offline recovery audit |
| `ACCESSIBILITY_LOCALISATION_AUDIT.md` | Accessibility/localisation audit |

## Reproducible File Count (current workspace)

- Core architecture docs (`ARCH-*.md`): 20
- Supporting architecture docs (non-ARCH, non-folder): 6 (`ARCHITECTURE_ASSUMPTIONS.md`, `ARCHITECTURE_DECISION_REGISTER.md`, `ARCHITECTURE_GLOSSARY.md`, `ARCHITECTURE_QUALITY_REVIEW.md`, `IOS_ALARMKIT_VERIFICATION.md`, `PHASE_3_EXIT_REPORT.md`, `README.md` = 7 files including README)
- ADR files (`decisions/`): 18
- Remediation files (`remediation/`): 17
- **Total files under `docs/architecture/` (excluding folders): 62**

> Note: Earlier chat text mentioned "68 files" — that count was not reproducible from the repository state and should not be used. The counts above are derived from the actual workspace.

## External Blockers (Remain Open)

- B-001 iOS AlarmKit verification (macOS/Xcode required)
- B-002 Urdu language support path verification
- B-003 Arabic quality benchmarking
- B-004 GCC/Pakistan legal consent-age verification

## Constraints Honored

- No SDK installation
- No model downloads
- No git commits
- No D:\UBOS modification
- D: drive only
- Documentation-only remediation

## Exit Gate Status

**Traceability:** 98/98 source-verified individual FRs mapped (documentation).  
**Phase 3 gate:** BLOCKED by external blockers (B-001..B-004).  
**Commit:** Not authorized.
