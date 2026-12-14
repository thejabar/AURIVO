# ADR-009: AI and Intelligence Architecture

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**ADR ID:** ADR-009  
**Title:** AI and Intelligence Architecture  
**Status:** PROPOSED  
**Date:** 2026-12-13  
**Owner:** AI/ML Architect  

---

## Context

AURIVO requires an AI architecture that is provider-independent, offline-first, and ensures AI never compromises alarm reliability or user autonomy.

## Problem

Define the AI architecture including language models, speech recognition, text-to-speech, behaviour intelligence, and safety constraints.

## Requirements Affected

- FR-INTEL-001 through FR-INTEL-007 (AI assistant requirements)
- FR-PATTERN-001 through FR-PATTERN-005 (behaviour intelligence)
- FR-VOICE-001 through FR-VOICE-003 (voice requirements)
- DN-005 (AI stack selection)
- NFR-REL-006 (AI-independent alarms)

## Options Considered

| Option | Description |
|--------|-------------|
| Option A | Provider-independent offline AI with Qwen2.5 + llama.cpp + whisper.cpp + Kokoro-82M (SELECTED) |
| Option B | Cloud AI-first architecture | Rejected — violates offline-first principle |
| Option D | Single large model for all languages | Rejected — Urdu not supported by any evaluated model |

## Chosen Decision

**Option A: Provider-independent offline AI with Qwen2.5 + llama.cpp + whisper.cpp + Kokoro-82M**

Qwen2.5 (0.5B low / 1.5B mid / 7B flagship) for language model; llama.cpp for inference; whisper.cpp for STT; Kokoro-82M for TTS. All permissive licences (Apache 2.0/MIT). All inference runs on-device.

## Consequences

### Positive
- Core functions work without AI or cloud
- Permissive licences minimise commercial risk
- Single toolchain (llama.cpp GGUF) for Android and iOS
- Model selection by device capability (low/mid/flagship)

### Negative
- Urdu not supported by any evaluated model (B-002)
- Arabic vendor-claimed but unverified (B-003)
- Model sizes significant on low-end devices (RSK-004)
- Model update/rollback procedures not yet defined (B-006)

## Security Implications

- Model integrity verification before loading (checksum/signature)
- Model files stored in app-private storage, encrypted at rest
- No AI functions access the network
- AI output never directly changes critical alarm states

## Privacy Implications

- All inference runs on-device
- Behaviour observations stored locally
- Cloud AI optional and consent-gated
- No voice recordings stored without consent

## Operational Implications

- Model download and integrity verification required before use
- Model update/rollback procedures defined (ARCH-15)
- Quantised model sizes: Qwen2.5-0.5B (~0.25GB), Qwen2.5-1.5B (~0.78GB), Qwen2.5-7B (~3.8GB)
- RAM requirements: low-end devices use 0.5B model, mid-range 1.5B, flagship 7B

## Rejected Alternatives

- **Option B (cloud AI-first):** Rejected because it violates the offline-first principle — core functions must work without internet.
- **Option D (single large model):** Rejected because Urdu is not supported by any evaluated model, and large models exceed low-end device RAM.

## Evidence and References

- ARCH-09-AI-ARCHITECTURE.md (full AI architecture)
- AI_MODEL_SELECTION_RECOMMENDATION.md (model evaluation)
- DN-005 (AI stack selection)
- DN-005 verification requirements (model licence, commercial-use, hardware compatibility)

## Open Questions

- OQ-022: Urdu offline — identify permissively-licensed Urdu model or budget fine-tuning
- OQ-023: Arabic — run native-speaker benchmarks before shipping
- OQ-026: RAM/latency/battery benchmarks on representative devices
- OQ-027: Model update and rollback procedures
- OQ-028: RAM threshold for 7B model eligibility

## Revisit Conditions

- Revisit when Urdu/Arabic language benchmarks are complete (B-002/B-003)
- Revisit when model update/rollback procedures are implemented (B-006)
- Revisit when performance benchmarks are executed (OQ-026)

---

**Approver:** Product Owner  
**Approval Status:** PENDING