# ADR-018: Deployment and Environment Architecture

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**ADR ID:** ADR-018  
**Title:** Deployment and Environment Architecture  
**Status:** PROPOSED  
**Date:** 2026-12-13  
**Owner:** DevOps Architect  

---

## Context

AURIVO requires deployment environments for Android and iOS builds, with D: drive compliance for all project-controlled files. iOS builds require macOS/Xcode which is not available on the Windows workstation.

## Problem
Define the deployment architecture including development, CI, QA, staging, and production environments, with iOS build strategy.

## Requirements Affected

- NFR-MAIN-003 (documentation alignment)
- DN-004 (D: drive infrastructure)
- RSK-014 (iOS build requires macOS/Xcode)

## Options Considered

| Option | Description |
|--------|-------------|
| Option A | D: drive development with remote Mac/CI for iOS (SELECTED) |
| Option B | Cloud-only build infrastructure | Rejected — violates D: drive policy |
| Option C | Local Windows build for iOS | Rejected — iOS requires macOS/Xcode |

## Chosen Decision

**Option A: D: drive development with remote Mac/CI for iOS**

All project-controlled files on D:\AURIVO. Android builds on Windows workstation. iOS builds via remote Mac/CI strategy.

## Consequences

### Positive
- All project-controlled files on D:\AURIVO (DN-004 compliance)
- Android development possible on Windows workstation
- iOS builds via remote Mac/CI
- Pre-existing tools (Node.js, Git, .NET) reused from C:\ (system tools)

### Negative
- iOS builds require remote Mac/CI infrastructure
- iOS builds cannot be verified on Windows workstation
- iOS compatibility cannot be claimed without macOS verification

## Security Implications

- Secrets stored in environment variables, not in code
- Signing keys stored securely
- Build artefacts on D:\AURIVO\builds\

## Privacy Implications

- No personal data in build artefacts
- Build logs do not contain user data
- Test data is synthetic

## Operational Implications

- CI/CD pipeline for Android builds
- Remote Mac/CI strategy for iOS builds
- Release versioning (Major.Minor.Patch.Build)
- Rollback procedures documented

## Rejected Alternatives

- **Option B (cloud-only build):** Rejected because it violates D: drive policy (DN-004).
- **Option C (local Windows iOS build):** Rejected because iOS requires macOS/Xcode.

## Evidence and References

- ARCH-18-DEPLOYMENT-ENVIRONMENTS.md (full deployment architecture)
- DECISION_LOG.md — DN-004 (D: drive infrastructure)
- RISK_REGISTER.md — RSK-014 (iOS build requires macOS/Xcode)

## Open Questions

- OQ-019: iOS build strategy — remote Mac/CI configuration

## Revisit Conditions

- Revisit when remote Mac/CI infrastructure is configured
- Revisit when iOS build is verified on macOS

---

**Approver:** Product Owner  
**Approval Status:** PENDING