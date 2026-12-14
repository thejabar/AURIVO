# ADR-012: Security Architecture

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**ADR ID:** ADR-012  
**Title:** Security Architecture  
**Status:** PROPOSED  
**Date:** 2026-12-13  
**Owner:** Security Architect  

---

## Context

AURIVO requires a comprehensive security architecture including encryption, key management, session security, household isolation, child-data protection, and a STRIDE threat model.

## Problem

Define the security architecture that protects personal data, child data, and alarm integrity while supporting offline-first operation.

## Requirements Affected

- NFR-SEC-001 through NFR-SEC-006 (security requirements)
- FR-FAMILY-008 (role-based access control)
- FR-FAMILY-003 (child profiles)
- FR-AUTH-001 through FR-AUTH-012 (authentication and account management)

## Options Considered

| Option | Description |
|--------|-------------|
| Option A | Defence-in-depth with encryption at rest/in transit, secure key storage, session management, household isolation, STRIDE threat model | SELECTED |
| Option B | Perimeter security only | Rejected — insufficient for mobile app with local data |
| Option C | Cloud-first security | Rejected — violates offline-first principle |

## Chosen Decision

**Option A: Defence-in-depth with encryption at rest/in transit, secure key storage, session management, household isolation, STRIDE threat model**

## Consequences

### Positive
- Comprehensive security coverage across all layers
- Child data protected with enhanced measures
- Alarm integrity maintained through deterministic scheduling
- Cloud sync optional and encrypted

### Negative
- Increased implementation complexity
- Key management adds operational overhead
- Threat model requires ongoing maintenance

## Security Implications

- All personal data encrypted at rest (AES-256)
- All network traffic encrypted (TLS 1.2+)
- Keys stored in platform secure store (Keystore/Keychain)
- Sessions time-bound and encrypted
- Household isolation enforced
- Model integrity verified before loading

## Privacy Implications

- Child data requires parent/guardian consent
- Behaviour observations stored locally, not transmitted without consent
- Consent management for all data collection
- Data deletion on user request

## Operational Implications

- Key rotation procedures required
- Threat model requires periodic review
- Security testing included in CI/CD
- Incident response procedures required

## Rejected Alternatives

- **Option B (perimeter security):** Rejected because mobile apps store data locally; perimeter security does not protect data on the device.
- **Option C (cloud-first):** Rejected because it violates the offline-first principle.

## Evidence and References

- ARCH-12-SECURITY-ARCHITECTURE.md (full security architecture)
- NFR-SEC-001 through NFR-SEC-006 (security requirements)
- FR-FAMILY-008 (role-based access control)
- FR-FAMILY-003 (child profiles)

## Open Questions

- OQ-029: Threat model document — STRIDE threat model

## Revisit Conditions

- Revisit when threat model is reviewed by security specialist
- Revisit when new threat vectors are identified

---

**Approver:** Product Owner  
**Approval Status:** PENDING