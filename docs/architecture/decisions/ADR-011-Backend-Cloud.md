# ADR-011: Backend and Cloud Architecture

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**ADR ID:** ADR-011  
**Title:** Backend and Cloud Architecture  
**Status:** PROPOSED  
**Date:** 2026-12-13  
**Owner:** Backend Architect  

---

## Context

AURIVO requires an optional cloud backend for synchronisation, optional cloud AI, and account services. The cloud must never be a dependency for core alarm functionality.

## Problem

Define the backend architecture that supports optional cloud synchronisation while maintaining offline-first operation and alarm reliability.

## Requirements Affected

- FR-SYNC-001 through FR-SYNC-005 (synchronisation requirements)
- NFR-REL-006 (AI-independent alarms)
- FR-AUTH-007 (data export), FR-AUTH-006 (account deletion)

## Options Considered

| Option | Description |
|--------|-------------|
| Option A | Modular monolith (SELECTED) |
| Option B | Microservices | Rejected — over-engineered for family-scale data |

## Chosen Decision

**Option A: Modular monolith**

Single deployable service with clear module boundaries: auth service, household service, sync service, notification service, optional cloud AI service.

## Consequences

### Positive
- Simpler deployment and operations
- Easier data consistency
- Lower operational complexity
- Suitable for family-scale data

### Negative
- Single point of failure (mitigated by multi-AZ deployment)
- Less independent scaling than microservices

## Security Implications

- TLS 1.2+ for all network traffic
- Encryption at rest for cloud-stored data
- Authentication tokens in secure key storage
- Household isolation enforced at API level

## Privacy Implications

- Cloud sync consent-gated
- Child data never synced without explicit parent consent
- Account deletion removes cloud data
- Data export available to users

## Operational Implications

- CI/CD pipeline for backend deployment
- Secrets management for API keys
- Monitoring and alerting for cloud service
- Multi-AZ deployment for availability

## Rejected Alternatives

- **Option B (microservices):** Rejected because AURIVO's synchronisation volumes are modest (family-scale data). Microservices add operational complexity without compensating benefit.

## Evidence and References

- ARCH-11-BACKEND-CLOUD.md (full backend architecture)
- FR-SYNC-001 through FR-SYNC-005 (synchronisation requirements)
- OFFLINE_BEHAVIOUR_SPECIFICATION.md (offline/online behaviour matrix)

## Open Questions

- OQ-003: Encrypted optional cloud sync — sync protocol and conflict resolution strategy

## Revisit Conditions

- Revisit when cloud sync protocol is selected (OQ-003)

---

**Approver:** Product Owner  
**Approval Status:** PENDING