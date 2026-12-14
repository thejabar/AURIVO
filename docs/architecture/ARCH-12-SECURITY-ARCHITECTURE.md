# ARCH-12 — Security Architecture and STRIDE Threat Model

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**Work Package:** WP-3.12 — Security Architecture  
**Version:** 1.0 (Phase 3 baseline)  
**Status:** Draft — PROPOSED  
**Related:** NFR-SEC-001 to NFR-SEC-006, FR-SEC-*, DECISION_LOG DN-003, QUALITY_REVIEW QA-009/QA-011/QA-012  
**Date:** 2026-12-13

---

## 1. Purpose

Define the security architecture for AURIVO Life Manager, including a formal STRIDE threat model. All security controls must be verifiable; no threat is considered mitigated without a control and verification test.

---

## 2. Security Principles

| Principle | Description | Source |
|-----------|-------------|--------|
| Encryption at rest | All personal data encrypted locally | NFR-SEC-001 |
| Encryption in transit | All network traffic encrypted (TLS 1.2+) | NFR-SEC-002 |
| Secure key storage | Keys in platform secure store (Keystore/Keychain) | NFR-SEC-003 |
| Session security | Time-bound, encrypted sessions | NFR-SEC-004 |
| Household isolation | One household's data not accessible to another | NFR-SEC-005 |
| Secure model loading | Integrity-verified before execution | NFR-SEC-006 |
| Least privilege | Minimum access required for each role | FR-FAMILY-008 |
| Child-data protection | Enhanced protections for children's data | FR-FAMILY-003, NFR-PRIV-002 |
| Audit logging | Security-relevant actions logged | FR-FAMILY-003, MASTER_SPECIFICATION §6 |
| No secrets in code | No API keys or secrets embedded | OPENCode working rules |

---

## 3. Trust Boundaries

| Boundary | Description | Controls |
|----------|-------------|----------|
| Device boundary | App runs on user's device; local data encrypted | Encryption at rest, secure key storage |
| Application boundary | App code separates trusted/untrusted code | Code signing, JNI isolation |
| Household boundary | One household's data isolated from another | RBAC, household isolation |
| User boundary | One user's personal data isolated from another user | Authentication, session security |
| Child boundary | Child data requires guardian authorisation | Consent management, role-limited access |
| Cloud boundary | Optional cloud sync crosses trust boundary | TLS 1.2+, encryption, authentication |
| Model boundary | AI models run in sandboxed context | Native crash isolation, input validation |
| AI boundary | AI output never directly changes critical state | Deterministic validation, user confirmation |

---

## 4. STRIDE Threat Model

### 4.1 Spoofing

| Threat ID | Asset | Entry Point | Attack Scenario | Impact | Likelihood | Severity | Existing Control | Proposed Mitigation | Residual Risk | Verification Test | Status |
|-----------|-------|-------------|-----------------|--------|------------|----------|------------------|-------------------|---------------|-------------------|--------|
| S-001 | User account | Login screen | Attacker guesses/brute-forces password | Unauthorised account access | Medium | High | Password strength requirements; account lockout | Add rate limiting; MFA option | Low | Test lockout after N failed attempts | PROPOSED |
| S-002 | Household | Invitation flow | Attacker intercepts invitation link | Unauthorised household access | Medium | High | Invitation expiry (7 days) | Single-use invitation codes; email verification | Low | Test expired invitation rejection | PROPOSED |
| S-003 | Device | Device registration | Attacker registers rogue device | Unauthorised data access | Medium | High | Device registration with user credentials | Device verification; user can revoke devices | Low | Test device revocation | PROPOSED |
| S-004 | AI model | Model download | Attacker substitutes malicious model | Malicious code execution | Low | Critical | Model integrity verification (planned) | Cryptographic signature verification | Low | Test tampered model rejection | PROPOSED |

### 4.2 Tampering

| Threat ID | Asset | Entry Point | Attack Scenario | Impact | Likelihood | Severity | Existing Control | Proposed Mitigation | Residual Risk | Verification Test | Status |
|-----------|-------|-------------|-----------------|--------|------------|----------|------------------|-------------------|---------------|-------------------|--------|
| T-001 | Local database | Rooted/jailbroken device | Attacker extracts/modifies local database | Data theft/modification | Medium | High | Encryption at rest (planned) | AES-256-GCM; keys in platform secure store | Low | Test encryption on rooted device | PROPOSED |
| T-002 | Alarm schedule | Local storage | Attacker modifies alarm times | Missed alarms; safety risk | Low | High | Local storage (planned) | Integrity checks; audit logging | Medium | Test alarm schedule integrity | PROPOSED |
| T-003 | AI model | Model file | Attacker modifies model file | Biased/harmful AI output | Low | High | Model integrity verification (planned) | Checksum + signature verification | Low | Test checksum verification | PROPOSED |
| T-004 | Sync data | Network transit | Attacker modifies sync data in transit | Data corruption | Low | Medium | TLS 1.2+ (planned) | Certificate pinning; end-to-end encryption | Low | Test TLS enforcement | PROPOSED |

### 4.3 Repudiation

| Threat ID | Asset | Entry Point | Attack Scenario | Impact | Likelihood | Severity | Existing Control | Proposed Mitigation | Residual Risk | Verification Test | Status |
|-----------|-------|-------------|-----------------|--------|------------|----------|------------------|-------------------|---------------|-------------------|--------|
| R-001 | Alarm acknowledgement | Local storage | User denies acknowledging alarm | Disputes over task completion | Medium | Medium | Acknowledgement timestamps (planned) | Immutable audit log; device-bound signatures | Low | Test audit log immutability | PROPOSED |
| R-002 | Consent change | Local storage | User denies changing consent | Unauthorised data processing | Medium | High | Consent records (planned) | Timestamped consent log; cannot backdate | Low | Test consent change logging | PROPOSED |
| R-003 | Account deletion | Cloud sync | User denies requesting deletion | Data retention disputes | Low | High | Deletion request logging (planned) | Email confirmation; audit trail | Low | Test deletion audit trail | PROPOSED |

### 4.4 Information Disclosure

| Threat ID | Asset | Entry Point | Attack Scenario | Impact | Likelihood | Severity | Existing Control | Proposed Mitigation | Residual Risk | Verification Test | Status |
|-----------|-------|-------------|-----------------|--------|------------|----------|------------------|-------------------|---------------|-------------------|--------|
| I-001 | Child data | Local storage | Attacker extracts child's profile data | Privacy violation; legal violation | Low | Critical | Encryption at rest (planned) | AES-256; child data flagged as Highly Sensitive | Low | Test child data encryption | PROPOSED |
| I-002 | Health data | Local storage | Attacker extracts medication/health data | Privacy violation | Low | High | Encryption at rest (planned) | AES-256; health data consent required | Low | Test health data encryption | PROPOSED |
| I-003 | Behaviour data | Local storage | Attacker extracts behaviour inferences | Privacy violation; profiling | Medium | High | Local storage only (planned) | Encryption; no cloud without consent | Low | Test behaviour data encryption | PROPOSED |
| I-004 | Household data | Cloud sync | Attacker intercepts sync data | Household data exposure | Low | High | TLS 1.2+ (planned) | End-to-end encryption; household isolation | Low | Test sync encryption | PROPOSED |
| I-005 | Voice recordings | Local storage | Attacker extracts voice recordings | Privacy violation | Medium | High | Local storage only (planned) | Encryption; voice data consent required | Low | Test voice data encryption | PROPOSED |

### 4.5 Denial of Service

| Threat ID | Asset | Entry Point | Attack Scenario | Impact | Likelihood | Severity | Existing Control | Proposed Mitigation | Residual Risk | Verification Test | Status |
|-----------|-------|-------------|-----------------|--------|------------|----------|------------------|-------------------|---------------|-------------------|--------|
| D-001 | Alarm service | Device resource exhaustion | Attacker exhausts device resources | Alarms may not fire | Low | Critical | Native OS alarm scheduling | OS handles alarm priority; app cannot control | Medium | Test alarm under load | PROPOSED |
| D-002 | Sync service | Network flooding | Attacker floods sync endpoint | Sync unavailable | Low | Medium | Rate limiting (planned) | Exponential backoff; circuit breaker | Low | Test rate limiting | PROPOSED |
| D-003 | Model inference | Resource exhaustion | Attacker triggers many inferences | Device slow; battery drain | Low | Medium | Model inference limits (planned) | Inference rate limiting; device capability checks | Low | Test inference under load | PROPOSED |

### 4.6 Elevation of Privilege

| Threat ID | Asset | Entry Point | Attack Scenario | Impact | Likelihood | Severity | Existing Control | Proposed Mitigation | Residual Risk | Verification Test | Status |
|-----------|-------|-------------|-----------------|--------|------------|----------|------------------|-------------------|---------------|-------------------|--------|
| E-001 | Household admin | Local app | Child escalates to parent privileges | Unauthorised household changes | Medium | High | Role-based access control (planned) | Server-side validation; client cannot elevate | Low | Test RBAC enforcement | PROPOSED |
| E-002 | Child data | Local app | Child accesses other child's data | Privacy violation | Low | High | Household isolation (planned) | Per-child data boundaries; no cross-child access | Low | Test child data isolation | PROPOSED |
| E-003 | AI model | Model interface | Attacker prompts model for sensitive data | Data leakage via AI | Low | Medium | Prompt injection protection (planned) | Output validation; input sanitisation | Low | Test prompt injection resistance | PROPOSED |

---

## 5. Security Controls

| Control | Description | Implementation | Verification Test |
|---------|-------------|----------------|-------------------|
| Encryption at rest | AES-256-GCM for all personal data | Platform secure store + SQLCipher | Test on rooted device; verify plaintext not accessible |
| Encryption in transit | TLS 1.2+ for all network traffic | Certificate pinning | Test with proxy; verify no cleartext |
| Secure key storage | Android Keystore / iOS Keychain | Platform APIs | Test key extraction on rooted device |
| Session management | Time-bound, encrypted sessions | Encrypted session tokens | Test session expiry; logout destruction |
| Device revocation | Revoke device access | Device registry; revocation list | Test revoked device cannot access |
| Account recovery | Email-verified recovery | Rate-limited; email confirmation | Test recovery flow; rate limiting |
| Model integrity | Checksum + signature verification | SHA-256; cryptographic signature | Test tampered model rejection |
| Input validation | All external input validated | Schema validation; sanitisation | Test invalid input rejection |
| Output validation | AI output validated before execution | Schema validation; type checking | Test invalid AI output rejection |
| Audit logging | Security actions logged | Immutable append-only log | Test log immutability |

---

## 6. Security Requirements Mapping

| Security Requirement | Threats Addressed | Controls | Verification Test |
|---------------------|-------------------|----------|-------------------|
| NFR-SEC-001 Encryption at rest | I-001, I-002, I-003, T-001 | AES-256-GCM; platform secure store | AT-SEC-001 |
| NFR-SEC-002 Encryption in transit | I-004, T-004 | TLS 1.2+; certificate pinning | AT-SEC-002 |
| NFR-SEC-003 Secure key storage | I-001, I-002, T-001 | Keystore/Keychain | AT-SEC-003 |
| NFR-SEC-004 Session security | S-001, R-001 | Time-bound sessions; logout destruction | AT-SEC-004 |
| NFR-SEC-005 Household isolation | E-001, E-002, I-004 | RBAC; per-household boundaries | AT-NFR-007 |
| NFR-SEC-006 Secure model loading | S-004, T-003 | Checksum + signature verification | AT-SEC-006 |

---

## 7. Open Questions

| OQ ID | Question |
|-------|----------|
| OQ-009 | Secure model download and integrity verification mechanism |
| OQ-029 | Threat model document — STRIDE or similar |

---

## 8. Risks

| Risk ID | Risk | Mitigation |
|---------|------|------------|
| RSK-020 | Threat model not yet created — security architecture underspecified | Create STRIDE threat model (this document) |

---
