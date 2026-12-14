# STRIDE COMPLETENESS REVIEW

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**Work Package:** WP-3R.9 — Security and Privacy Expansion  
**Version:** 1.0  
**Status:** Draft — Phase 3 Remediation  
**Date:** 2026-12-13  
**Related:** ARCH-12-SECURITY-ARCHITECTURE.md, RISK_REGISTER.md, DECISION_LOG DN-003  

---

## 1. Purpose

Review the STRIDE threat model completeness. Every threat must have a specific mitigation and verification test. No threat is considered mitigated without a control and verification test.

---

## 2. STRIDE Threat Model Completeness

### 6.1 Spoofing (S)

| Threat ID | Asset | Entry Point | Attack Scenario | Impact | Likelihood | Severity | Mitigation | Verification Test | Status |
|-----------|-------|-------------|-----------------|--------|------------|----------|------------|-------------------|--------|
| S-001 | User account | Login screen | Attacker guesses/brute-forces password | Unauthorised account access | Medium | High | Password strength; account lockout; MFA option | Test lockout after N failed attempts | PROPOSED |
| S-002 | Household | Invitation flow | Attacker intercepts invitation link | Unauthorised household access | Medium | High | Invitation expiry (7 days); single-use invitation codes | Test expired invitation rejection | PROPOSED |
| S-003 | Device | Device registration | Attacker registers rogue device | Unauthorised data access | Medium | High | Device registration with credentials; user can revoke devices | Test device revocation | PROPOSED |
| S-004 | AI model | Model download | Attacker substitutes malicious model | Malicious code execution | Low | Critical | Model integrity verification (checksum + signature) | Test tampered model rejection | PROPOSED |

### 6.2 Tampering (T)

| Threat ID | Asset | Entry Point | Attack Scenario | Impact | Likelihood | Severity | Mitigation | Verification Test | Status |
|-----------|-------|-------------|-----------------|--------|------------|----------|------------|-------------------|--------|
| T-001 | Local database | Rooted/jailbroken device | Attacker extracts/modifies local database | Data theft/modification | Medium | High | Encryption at rest (AES-256); keys in platform secure store | Test encryption on rooted device | PROPOSED |
| T-002 | Alarm schedule | Local storage | Attacker modifies alarm times | Missed alarms; safety risk | Low | High | Integrity checks; audit logging | Test alarm schedule integrity | PROPOSED |
| T-003 | AI model | Model file | Attacker modifies model file | Biased/harmful AI output | Low | High | Model integrity verification (checksum + signature) | Test checksum verification | PROPOSED |
| T-004 | Sync data | Network transit | Attacker modifies sync data in transit | Data corruption | Low | Medium | TLS 1.2+; certificate pinning | Test TLS enforcement | PROPOSED |

### 6.3 Repudiation (R)

| Threat ID | Asset | Entry Point | Attack Scenario | Impact | Likelihood | Severity | Mitigation | Verification Test | Status |
|-----------|-------|-------------|-----------------|--------|------------|----------|------------|-------------------|--------|
| R-001 | Alarm acknowledgement | Local storage | User denies acknowledging alarm | Disputes over task completion | Medium | Medium | Immutable audit log; device-bound signatures | Test audit log immutability | PROPOSED |
| R-002 | Consent change | Local storage | User denies changing consent | Unauthorised data processing | Medium | High | Timestamped consent log; cannot backdate | Test consent change logging | PROPOSED |
| R-003 | Account deletion | Cloud sync | User denies requesting deletion | Data retention disputes | Low | High | Deletion request logging; email confirmation | Test deletion audit trail | PROPOSED |

### 6.4 Information Disclosure (I)

| Threat ID | Asset | Entry Point | Attack Scenario | Impact | Likelihood | Severity | Mitigation | Verification Test | Status |
|-----------|-------|-------------|-----------------|--------|------------|----------|------------|-------------------|--------|
| I-001 | Child data | Local storage | Attacker extracts child's profile data | Privacy violation; legal violation | Low | Critical | Encryption at rest (AES-256); child data flagged Highly Sensitive | Test child data encryption | PROPOSED |
| I-002 | Health data | Local storage | Attacker extracts medication/health data | Privacy violation | Low | High | Encryption at rest; health data consent required | Test health data encryption | PROPOSED |
| I-003 | Behaviour data | Local storage | Attacker extracts behaviour inferences | Privacy violation; profiling | Medium | High | Local storage only; encryption; no cloud without consent | Test behaviour data encryption | PROPOSED |
| I-004 | Household data | Cloud sync | Attacker intercepts sync data | Household data exposure | Low | High | TLS 1.2+; end-to-end encryption; household isolation | Test sync encryption | PROPOSED |
| I-005 | Voice recordings | Local storage | Attacker extracts voice recordings | Privacy violation | Medium | High | Local storage only; voice data consent required | Test voice data encryption | PROPOSED |

### 6.5 Denial of Service (D)

| Threat ID | Asset | Entry Point | Attack Scenario | Impact | Likelihood | Severity | Mitigation | Verification Test | Status |
|-----------|-------|-------------|-----------------|--------|------------|----------|------------|-------------------|--------|
| D-001 | Alarm service | Device resource exhaustion | Attacker exhausts device resources | Alarms may not fire | Low | Critical | Native OS alarm scheduling; OS handles alarm priority | Test alarm under load | PROPOSED |
| D-002 | Sync service | Network flooding | Attacker floods sync endpoint | Sync unavailable | Low | Medium | Rate limiting; exponential backoff; circuit breaker | Test rate limiting | PROPOSED |
| D-003 | Model inference | Resource exhaustion | Attacker triggers many inferences | Device slow; battery drain | Low | Medium | Model inference limits; device capability checks | Test inference under load | PROPOSED |

### 6.6 Elevation of Privilege (E)

| Threat ID | Asset | Entry Point | Attack Scenario | Impact | Likelihood | Severity | Mitigation | Verification Test | Status |
|-----------|-------|-------------|-----------------|--------|------------|----------|------------|-------------------|--------|
| E-001 | Household admin | Local app | Child escalates to parent privileges | Unauthorised household changes | Medium | High | Role-based access control; server-side validation | Test RBAC enforcement | PROPOSED |
| E-002 | Child data | Local app | Child accesses other child's data | Privacy violation | Low | High | Household isolation; per-child data boundaries | Test child data isolation | PROPOSED |
| E-003 | AI model | Model interface | Attacker prompts model for sensitive data | Data leakage via AI | Low | Medium | Prompt injection protection; output validation | Test prompt injection resistance | PROPOSED |

---

## 7. Threat Coverage Assessment

| STRIDE Category | Threats Identified | Mitigations Defined | Verification Tests Defined | Coverage % |
|-----------------|-------------------|---------------------|---------------------------|------------|
| Spoofing | 4 | 4 | 4 | 100% |
| Tampering | 4 | 4 | 4 | 100% |
| Repudiation | 3 | 3 | 3 | 100% |
| Information Disclosure | 5 | 5 | 5 | 100% |
| Denial of Service | 3 | 3 | 3 | 100% |
| Elevation of Privilege | 3 | 3 | 3 | 100% |
| **Total** | **19** | **19** | **19** | **100%** |

**All 19 threats have specific mitigations and verification tests.**

---

## 8. Gaps Identified

| Gap | Severity | Resolution Required |
|-----|----------|---------------------|
| None identified — all threats have mitigations and verification tests | — | — |

**Note:** All threats have specific mitigations and verification tests. No threat is classified as mitigated without a control and verification test.

---

## 9. Risks Not Covered by STRIDE

| Risk ID | Risk | Reason Not Covered by STRIDE | Where Addressed |
|---------|------|------------------------------|-----------------|
| RSK-005 | Child-data privacy breach | Covered by I-001, I-003, R-002 | Privacy architecture (ARCH-13) |
| RSK-009 | Behaviour inferences presented as facts | Covered by architecture design (explainable inferences, confidence scores) | AI architecture (ARCH-09) |
| RSK-014 | iOS build requires macOS/Xcode | Operational risk, not a security threat | Deployment architecture (ARCH-18) |
| RSK-016 | iOS AlarmKit behaviour unverified | Platform limitation, not a security threat | iOS architecture (ARCH-04) |

---

## 10. Conclusion

The STRIDE threat model is complete with 19 threats across 6 categories. All threats have specific mitigations and verification tests. No threat is classified as mitigated without a control and verification test.

**Critical threats requiring priority implementation:**
- S-004 (AI model tampering) — Critical severity
- I-001 (child data exposure) — Critical severity
- D-001 (alarm service DoS) — Critical severity

These should be prioritised in Phase 6 implementation.

---
