# ARCH-18 — Deployment and Environment Architecture

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**Work Package:** WP-3.18 — Deployment and Environment Architecture  
**Version:** 1.0 (Phase 3 baseline)  
**Status:** Draft — PROPOSED  
**Related:** NFR-MAIN-003, DECISION_LOG DN-004 (D: drive restriction), RSK-014 (iOS build limitation)  
**Date:** 2026-12-13

---

## 1. Purpose

Define the deployment and environment architecture for AURIVO Life Manager. All project-controlled files, SDKs, caches, and build outputs must remain on the D: drive (DN-004).

---

## 2. Environment Overview

| Environment | Purpose | Location | Network Access | Data |
|-------------|---------|----------|----------------|------|
| Development | Developer coding, unit testing | Local machine (D:\AURIVO) | Optional | Synthetic/test data |
| Local testing | Manual testing, integration | Local machine (D:\AURIVO) | Optional | Synthetic/test data |
| CI | Automated builds, tests | CI server (D:\AURIVO\cache) | Optional | Synthetic/test data |
| QA | QA testing, regression | Staging servers | Required | Anonymised test data |
| Staging | Pre-release validation | Staging servers | Required | Anonymised production data |
| Production | Live application | App stores, backend servers | Required | Real user data |

---

## 3. Android Build Environment

| Component | Specification | Location |
|-----------|--------------|----------|
| JDK | Java 17 or 21 (per AGP requirements) | D:\AURIVO\sdk\java\ |
| Android SDK | Command-line tools, platform-tools, platforms, build-tools | D:\AURIVO\sdk\android\ |
| Gradle | Gradle wrapper + distribution | D:\AURIVO\sdk\other\gradle\ |
| Gradle cache | Dependency cache | D:\AURIVO\cache\gradle\ |
| Build output | APK/AAB files | D:\AURIVO\builds\android\ |
| AVD images | Android emulator images | D:\AURIVO\android\avd\ |
| Test results | Unit, integration, UI test results | D:\AURIVO\android\test-results\ |

### 3.1 Android Build Flow

```
1. Developer writes Kotlin code (D:\AURIVO\src\android\)
2. Gradle builds debug APK (D:\AURIVO\builds\android\debug\)
3. CI runs unit tests + integration tests (D:\AURIVO\cache\gradle\)
4. QA installs debug APK on physical devices
5. Release build signed with release keystore
6. Release APK/AAB published to Google Play
```

---

## 4. iOS Build Environment

**CRITICAL LIMITATION:** iOS builds require macOS and Xcode. The development workstation runs Windows and cannot produce native iOS builds.

| Component | Specification | Location |
|-----------|--------------|----------|
| Xcode | Latest stable Xcode | Remote Mac / CI |
| iOS SDK | Included with Xcode | Remote Mac / CI |
| Swift | Included with Xcode | Remote Mac / CI |
| CocoaPods / SPM | Dependency manager | Remote Mac / CI |
| Build output | IPA files | Remote Mac / CI \ D:\AURIVO\builds\ios\ |
| Code signing | Apple Developer account | Remote Mac / CI |
| TestFlight | Beta distribution | Apple App Store Connect |

### 4.1 iOS Build Strategy (Remote Mac/CI)

| Approach | Description | Pros | Cons |
|----------|-------------|------|------|
| Remote Mac (SSH) | Build on remote Mac via SSH | Direct control | Requires Mac hardware; network latency |
| CI/CD (GitHub Actions macOS) | Build on GitHub macOS runners | Managed infrastructure; parallel builds | Runner minutes cost; limited control |
| CI/CD (Azure DevOps macOS) | Build on Azure macOS agents | Enterprise integration | Cost; setup complexity |
| CI/CD (Bitrise macOS) | Build on Bitrise macOS stacks | Mobile-focused CI | Cost; vendor lock-in |

**Recommendation:** Evaluate GitHub Actions macOS runners or Azure DevOps macOS agents for iOS CI. Maintain a remote Mac as fallback for debugging iOS-specific issues.

**Rule:** Do not claim iOS build verification from a Windows-only environment (RSK-014).

---

## 5. Backend Deployment Architecture (Optional Cloud)

| Component | Specification | Location |
|-----------|--------------|----------|
| Backend API | Optional encrypted sync backend | Cloud provider (optional) |
| Database | Optional cloud database | Cloud provider (optional) |
| Authentication | Optional auth service | Cloud provider (optional) |
| Push notification | Optional FCM/APNs integration | Cloud provider (optional) |
| Model distribution | Optional model catalogue | Cloud provider (optional) |
| Secrets management | Optional secrets service | Cloud provider (optional) |

**Rule:** Core application functions without cloud backend (offline-first principle).

---

## 6. Secrets Management

| Secret Type | Storage Location | Access Control |
|-------------|-----------------|----------------|
| API keys | Not embedded in code; platform secure store | Runtime retrieval |
| Signing keys | Encrypted keystore; CI secret store | CI-only access |
| Provisioning profiles | Apple Developer account; CI secret store | CI-only access |
| Database credentials | Cloud secret manager (if cloud backend) | Service-only access |
| Encryption keys | Platform secure store (Keystore/Keychain) | App-only access |

**Rule:** No API keys or secrets embedded in source code (OPENCode working rules).

---

## 7. Release Versioning

| Version Component | Format | Example |
|-------------------|--------|---------|
| Major version | Integer | 1 |
| Minor version | Integer | 0 |
| Patch version | Integer | 0 |
| Build number | Integer (CI increment) | 42 |
| Version string | Major.Minor.Patch (Build) | 1.0.0 (42) |

### 7.1 Versioning Rules

- Major: Breaking changes (rare)
- Minor: New features (each release)
- Patch: Bug fixes (each release)
- Build: Auto-incremented by CI for every build

---

## 8. Rollback Architecture

| Scenario | Rollback Mechanism | User Impact |
|----------|-------------------|-------------|
| App crash on launch | Previous version available in app store | Users can downgrade manually |
| Critical bug | Previous version submitted to app store | Update available; users must install |
| Model quality degradation | Model rollback (ARCH-15) | Automatic; user notified |
| Sync corruption | Local data preserved; cloud sync disabled | User notified; manual resolution |
| Security vulnerability | Emergency app update | Forced update (if supported by store) |

---

## 9. Disaster Recovery

| Scenario | Recovery Procedure | RTO (Target) |
|----------|-------------------|-------------|
| Build server failure | Rebuild from source on alternative CI | 4 hours |
| Code repository loss | Git repository mirrored; developer machines have copies | 1 hour |
| Signing key loss | New signing key; app update with new package name | 24 hours |
| Cloud backend failure | Local-first app continues; sync disabled | 0 hours (local-first) |
| Model catalogue loss | Local models remain; no new downloads | 0 hours (local-first) |

---

## 10. D: Drive Compliance

| Project-Controlled Item | Location | D: Drive Compliant |
|------------------------|----------|-------------------|
| Source code | D:\AURIVO\src\ | Yes |
| Build outputs | D:\AURIVO\builds\ | Yes |
| SDKs | D:\AURIVO\sdk\ | Yes |
| Caches | D:\AURIVO\cache\ | Yes |
| Temporary files | D:\AURIVO\tmp\ | Yes |
| Logs | D:\AURIVO\logs\ | Yes |
| Model files | D:\AURIVO\models\ | Yes |
| Environments | D:\AURIVO\environments\ | Yes |
| Releases | D:\AURIVO\releases\ | Yes |
| Scripts | D:\AURIVO\scripts\ | Yes |
| Tools | D:\AURIVO\tools\ | Yes |

**Pre-existing tools on C: (reused, not relocated):**
- Node.js: C:\Program Files\nodejs\
- Git: C:\Program Files\Git\
- .NET SDK: C:\Program Files\dotnet\

**Reason:** System tools; relocating would break system integration.

---

## 11. Acceptance Criteria

| Test ID | Criterion |
|---------|-----------|
| AT-DEP-001 | Android debug build succeeds on D:\AURIVO |
| AT-DEP-002 | Android release build signed and verifiable |
| AT-DEP-003 | iOS build strategy documented (remote Mac/CI) |
| AT-DEP-004 | No project-controlled files on C: |
| AT-DEP-005 | Release versioning consistent across platforms |
| AT-DEP-006 | Rollback procedure documented and testable |
| AT-DEP-007 | Secrets not embedded in source code |

---

## 12. Risks

| Risk ID | Risk | Mitigation |
|---------|------|------------|
| RSK-014 | iOS build requires macOS/Xcode — not available on Windows | Remote Mac/CI strategy; do not claim iOS compatibility without macOS verification |
| RSK-023 | Test procedures and device matrix not defined | Create test procedures; define device test matrix |

---

## 12. Open Questions

| OQ ID | Question |
|-------|----------|
| OQ-019 | iOS build strategy — remote Mac / CI configuration |

---
