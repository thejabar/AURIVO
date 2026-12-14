# ARCH-20 — Architecture Risk Register

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**Work Package:** WP-3.21 — Architecture Risk Register  
**Version:** 1.0 (Phase 3 baseline)  
**Status:** Active — Phase 3 in progress  
**Date:** 2026-12-13

---

## ID Scheme

Architecture risks use IDs in the form `ARCH-RSK-###`. Phase 1/2 risks (RSK-###) are carried forward unchanged.

---

## Carried-Forward Risks (Phase 1 & 2)

| ID | Risk | Likelihood | Impact | Status | Source |
|----|------|------------|--------|--------|--------|
| RSK-001 | Alarm reliability compromised by OEM background restrictions | High | Critical | Open | Phase 0 |
| RSK-002 | Brand/trademark conflict for "AURIVO" | Medium | High | Open | Phase 0 |
| RSK-003 | No commercially usable model with good Urdu/Arabic quality | Medium | High | Open | Phase 1 |
| RSK-004 | Large model forced onto low-end devices | Medium | High | Open | Phase 1 |
| RSK-005 | Child-data privacy breach or non-compliance | Low | Critical | Open | Phase 0 |
| RSK-006 | Cross-platform framework sacrifices alarm reliability | High | Critical | Open | Phase 0 |
| RSK-007 | AI unavailability causes missed critical alarm | Low | Critical | Open | Phase 1 |
| RSK-008 | Family sync conflicts and data loss | Medium | High | Open | Phase 0 |
| RSK-009 | Behaviour inferences presented as facts | Medium | High | Open | Phase 0 |
| RSK-010 | Missing Java/Android SDK blocks Android build | High | High | Open | Phase 0 |
| RSK-011 | Environment variable conflict (AURIVO/UBOS) | Medium | High | Open | Phase 0 |
| RSK-012 | Pre-existing tools on C: cannot be relocated | Low | Medium | Open | Phase 0 |
| RSK-013 | pip cache on C: drive | Medium | Medium | Open | Phase 0 |
| RSK-014 | iOS build requires macOS/Xcode — not on Windows | High | Critical | Open | Phase 0 |
| RSK-015 | Urdu offline not supported by any model | High | Critical | Open | Phase 1 |
| RSK-016 | iOS AlarmKit behaviour unverified | High | Critical | Open | Phase 1 |
| RSK-017 | Android USE_EXACT_ALARM upcoming Google Play policy | Medium | High | Open | Phase 1 |
| RSK-018 | No model quality benchmarks run | Medium | High | Open | Phase 1 |
| RSK-019 | Piper TTS repository archived | Medium | Medium | Open | Phase 1 |

---

## New Architecture-Specific Risks

| ID | Risk | Likelihood | Impact | Mitigation | Status |
|----|------|------------|--------|-----------|--------|
| ARCH-RSK-001 | Shared contract format (Protobuf/JSON) not agreed; causes rework | Medium | High | ADR-005 documents comparison; owner decision required | Open |
| ARCH-RSK-002 | Local database divergence between Room (Android) and SwiftData/Core Data (iOS) | Medium | High | ADR-006 defines entity mapping; contract testing | Open |
| ARCH-RSK-003 | JNI boundary complexity causes native crashes | Medium | High | JNI boundary specification; native crash isolation | Open |
| ARCH-RSK-004 | Offline-first sync conflict resolution not defined for all data types | Medium | High | ARCH-07 defines conflict policies by data type | Open |
| ARCH-RSK-005 | Model distribution integrity verification not implemented | Medium | High | ARCH-15 defines checksum + signature verification | Open |
| ARCH-RSK-006 | Test device matrix not defined; testing inconsistent | Medium | High | ARCH-16 proposes device matrix; owner approval needed | Open |
| ARCH-RSK-007 | Performance baselines not established; cannot verify targets | Medium | High | ARCH-16 defines benchmark plan; execution pending | Open |
| ARCH-RSK-008 | iOS AlarmKit abstraction may need significant rework after verification | High | Critical | Abstraction layer designed for substitution; verification pending | Open |
| ARCH-RSK-009 | AI model update degrades quality; no rollback mechanism | Medium | High | ARCH-15 defines rollback procedures; not yet implemented | Open |
| ARCH-RSK-010 | Observability data accidentally contains personal information | Medium | High | ARCH-17 defines data categorisation; review required | Open |
| ARCH-RSK-011 | Deployment pipeline not defined for iOS (Windows workstation limitation) | High | Critical | ARCH-18 defines remote Mac/CI strategy; not yet implemented | Open |

---

## Risk Severity Matrix

| Likelihood \ Impact | Low | Medium | High | Critical |
|---------------------|-----|--------|------|----------|
| Low | Low | Low | Medium | Medium |
| Medium | Low | Medium | High | High |
| High | Medium | High | Critical | Critical |

---

## Risk Treatment

| Treatment | When Applied | Examples |
|-----------|--------------|----------|
| Mitigate | Reduce likelihood or impact | ARCH-RSK-001: ADR-005 comparison document |
| Transfer | Shift to third party | N/A (no third-party dependencies for core) |
| Accept | Acknowledge and monitor | ARCH-RSK-002: monitored during implementation |
| Avoid | Eliminate the risk | RSK-006: native alarm engines instead of cross-platform |
| Monitor | Watch for changes | RSK-017: monitor Google Play policy |

---

## Open Questions Affecting Risk

| OQ ID | Related Risk | Question |
|-------|--------------|----------|
| OQ-003 | ARCH-RSK-004 | Encrypted optional cloud sync — sync protocol and conflict resolution |
| OQ-017 | ARCH-RSK-008 | iOS AlarmKit availability — macOS/Xcode verification |
| OQ-018 | ARCH-RSK-008 | iOS on-device STT/TTS Urdu/Arabic coverage |
| OQ-019 | ARCH-RSK-011 | iOS build strategy — remote Mac/CI |
| OQ-022 | RSK-003, RSK-015 | Urdu offline — model path |
| OQ-023 | RSK-003, RSK-015 | Arabic quality — benchmarks |
| OQ-026 | ARCH-RSK-007 | Performance benchmarks on representative devices |
| OQ-027 | ARCH-RSK-009 | Model update and rollback procedures |

---
