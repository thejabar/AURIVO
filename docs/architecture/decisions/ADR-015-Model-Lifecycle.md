# ADR-015: Model Distribution and Lifecycle

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**ADR ID:** ADR-015  
**Title:** Model Distribution and Lifecycle  
**Status:** PROPOSED  
**Date:** 2026-12-13  
**Owner:** AI/ML Architect  

---

## Context

AURIVO requires a model distribution and lifecycle architecture for offline AI models (Qwen2.5, whisper.cpp, Kokoro-82M) including download, verification, installation, activation, rollback, and removal.

## Problem

Define how AI models are distributed, verified, installed, updated, and rolled back while maintaining offline-first operation and security.

## Requirements Affected

- FR-504 (model integrity verification)
- DN-005 (AI stack: Qwen2.5 + llama.cpp + whisper.cpp + Kokoro-82M)
- NFR-SEC-006 (secure model loading)

## Options Considered

| Option | Description |
|--------|-------------|
| Option A | Model catalogue with checksum verification, signature verification, staged rollout, rollback (SELECTED) |
| Option B | Manual model management | Rejected — too complex for users |
| Option C | Cloud-first model delivery | Rejected — violates offline-first principle |

## Chosen Decision

**Option A: Model catalogue with checksum verification, signature verification, staged rollout, rollback**

Models distributed via catalogued manifest with SHA-256 checksums and cryptographic signatures. Staged rollout (canary → beta → general). Rollback to previous version on failure.

## Consequences

### Positive
- Model integrity verified before loading
- Users can rollback if model causes issues
- Model sizes managed per device tier
- Download verification prevents tampered models

### Negative
- Model download adds complexity
- Model sizes significant on low-end devices
- Rollback procedures not yet tested (B-006)

## Security Implications

- Checksum verification before loading
- Cryptographic signature verification for model authenticity
- Model files stored in app-private storage
- No unsigned models loaded

## Privacy Implications

- Model downloads tracked (which model, when)
- No personal data sent with model downloads
- Model usage statistics optional and consent-gated

## Operational Implications

- Model catalogue maintained (model versions, checksums, signatures)
- Staged rollout process (canary → beta → general)
- Rollback procedures tested
- Deprecated models removed from catalogue

## Rejected Alternatives

- **Option B (manual model management):** Rejected because it places too much burden on users and lacks integrity verification.
- **Option C (cloud-first model delivery):** Rejected because it violates the offline-first principle — models must be downloadable and usable offline.

## Evidence and References

- ARCH-15-MODEL-LIFECYCLE.md (full model lifecycle architecture)
- DN-005 (AI stack selection)
- AI_MODEL_SELECTION_RECOMMENDATION.md (model evaluation)

## Open Questions

- OQ-009: Secure model download and integrity verification mechanism
- OQ-027: Model update and rollback procedures
- OQ-028: RAM threshold for 7B model eligibility

## Revisit Conditions

- Revisit when model update/rollback procedures are tested (B-006)
- Revisit when model licences are verified by legal counsel

---

**Approver:** Product Owner  
**Approval Status:** PENDING