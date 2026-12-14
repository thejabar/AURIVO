# ADR-017: Observability and Diagnostics Architecture

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**ADR ID:** ADR-017  
**Title:** Observability and Diagnostics Architecture  
**Status:** PROPOSED  
**Date:** 2026-12-13  
**Owner:** Operations Architect  

---

## Context

AURIVO requires privacy-preserving observability and diagnostics for alarm reliability, synchronisation, and AI functions without collecting unnecessary personal data.

## Problem
Define the observability architecture including diagnostic data categories, user consent, temporary storage, and user-submitted reports.

## Requirements Affected

- FR-WAKE-018 (alarm reliability diagnostics)
- NFR-MAIN-003 (documentation alignment)
- FR-SYNC-005 (offline queues and recovery)

## Options Considered

| Option | Description |
|--------|-------------|
| Option A | Privacy-preserving diagnostics with user consent (SELECTED) |
| Option B | Cloud-first telemetry | Rejected — violates offline-first and privacy principles |
| Option C | No diagnostics | Rejected — users need alarm reliability diagnostics |

## Chosen Decision

**Option A: Privacy-preserving diagnostics with user consent**

Diagnostic data stored locally, encrypted at rest. User-submitted reports require explicit consent. No personal, child, health, voice, or location data in diagnostics.

## Consequences

### Positive
- Privacy-preserving by design
- Users control diagnostic data sharing
- Alarm reliability diagnostics available offline
- Crash reports queued for later upload

### Negative
- Diagnostic data limited (no personal data for debugging)
- User-submitted reports require explicit consent
- Cloud diagnostics optional

## Security Implications

- Diagnostic data encrypted at rest
- No personal data in diagnostic reports
- User consent required for diagnostic sharing
- Crash reports do not contain sensitive data

## Privacy Implications

- No personal, child, health, voice, or location data in diagnostics
- User consent required for diagnostic sharing
- Diagnostic data retained for 30 days, then deleted

## Operational Implications

- Diagnostic data stored locally
- User-submitted reports transmitted securely (TLS 1.2+)
- Crash reports queued for later upload

## Rejected Alternatives

- **Option B (cloud-first telemetry):** Rejected because it violates privacy principles and offline-first operation.
- **Option C (no diagnostics):** Rejected because users need alarm reliability diagnostics.

## Evidence and References

- ARCH-17-OBSERVABILITY.md (full observability architecture)
- FR-WAKE-018 (alarm reliability diagnostics)
- ERROR_AND_RECOVERY_SPECIFICATION.md (failure and recovery procedures)

## Open Questions

- None specific — observability architecture is straightforward

## Revisit Conditions

- Revisit when diagnostic data categories are expanded
- Revisit when crash reporting is integrated

---

**Approver:** Product Owner  
**Approval Status:** PENDING