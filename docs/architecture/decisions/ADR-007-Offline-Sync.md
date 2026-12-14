# ADR-007: Offline-First Synchronisation Architecture

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**ADR ID:** ADR-007  
**Title:** Offline-First Synchronisation Architecture  
**Status:** PROPOSED  
**Date:** 2026-12-13  
**Owner:** Data Architect  

---

## Context

AURIVO requires an offline-first synchronisation architecture where core functions work without internet and cloud synchronisation is optional.

## Problem

Define how data is stored locally, synchronised across devices, and reconciled when conflicts occur, while ensuring core alarm functionality never depends on cloud connectivity.

## Requirements Affected

- FR-SYNC-001 through FR-SYNC-005 (synchronisation requirements)
- NFR-REL-005 (offline operation)
- NFR-REL-006 (AI-independent alarms)
- OFFLINE_BEHAVIOUR_SPECIFICATION.md

## Options Considered

| Option | Description |
|--------|-------------|
| Option A | Local-first with optional cloud sync (SELECTED) |
| Option B | Cloud-first with local cache | Rejected — violates offline-first principle |
| Option C | Peer-to-peer sync | Rejected — over-engineered for family-scale data |

## Chosen Decision

**Option A: Local-first with optional cloud synchronisation**

All data written locally first; synchronisation is optional and never required for core alarm functionality. Changes queued locally when offline; synchronised when connectivity returns.

## Consequences

### Positive
- Core alarms work without internet
- App functions normally when offline
- Sync conflicts resolved per data type policies
- User control over sync (enable/disable)

### Negative
- Sync conflicts require user resolution for critical data
- Cloud sync adds complexity to data model
- iOS background sync limitations (UNVERIFIED — B-001)

## Security Implications

- All sync data encrypted in transit (TLS 1.2+)
- All data encrypted at rest (AES-256)
- Household isolation enforced at sync level
- Child data never synced without explicit parent consent

## Privacy Implications

- Consent required before any data syncs to cloud
- Users can disable sync at any time
- Disabling sync triggers cloud data deletion request
- Audit logs track all sync events

## Operational Implications

- Sync conflict resolution UI required
- Retry with exponential backoff for failed syncs
- Offline changes queued persistently

## Rejected Alternatives

- **Option B (cloud-first):** Rejected because it violates the offline-first principle — core alarms must work without internet.
- **Option C (peer-to-peer):** Rejected because it is over-engineered for family-scale data and adds complexity without clear benefit.

## Evidence and References

- ARCH-07-OFFLINE-SYNC.md (full offline sync architecture)
- OFFLINE_BEHAVIOUR_SPECIFICATION.md (offline/online behaviour matrix)
- DN-003 (native Kotlin + Swift, offline-first)
- DN-005 (AI stack — local inference, optional cloud AI)

## Open Questions

- OQ-003: Encrypted optional cloud sync — sync protocol and conflict resolution strategy

## Revisit Conditions

- Revisit when cloud sync protocol is selected (OQ-003)
- Revisit when iOS background sync behaviour is verified (B-001)

---

**Approver:** Product Owner  
**Approval Status:** PENDING