# ADR-010: Language and Voice Architecture

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**ADR ID:** ADR-010  
**Title:** Language and Voice Architecture  
**Status:** PROPOSED  
**Date:** 2026-12-13  
**Owner:** AI/ML Architect  

---

## Context

AURIVO requires speech recognition (STT), text-to-speech (TTS), and language support for English, Urdu, and Arabic, with RTL layout support.

## Problem

Define the language and voice architecture including supported languages, TTS/STT engines, language pack management, and quality verification requirements.

## Requirements Affected

- FR-VOICE-001 through FR-VOICE-003 (voice requirements)
- FR-INTEL-001 through FR-INTEL-007 (AI assistant requirements)
- NFR-ACC-006 (accessibility — simple language, RTL)
- DN-005 (AI stack: whisper.cpp, Kokoro-82M)

## Options Considered

| Option | Description |
|--------|-------------|
| Option A | whisper.cpp (STT) + Kokoro-82M (TTS) + per-user language preferences | SELECTED |
| Option B | Cloud-based speech services | Rejected — violates offline-first principle |
| Option D | Single language (English only) | Rejected — product requires Urdu and Arabic support |

## Chosen Decision

**Option A: whisper.cpp (STT) + Kokoro-82M (TTS) + per-user language preferences**

whisper.cpp for offline speech recognition, Kokoro-82M for offline text-to-speech, per-user language and voice preferences, RTL layout support for Urdu/Arabic.

## Consequences

### Positive
- All inference runs on-device
- whisper.cpp supports multilingual Whisper base (98 languages)
- Kokoro-82M is small (82M parameters) and permissive licence (Apache 2.0)
- RTL layout support for Urdu/Arabic interfaces

### Negative
- Urdu not supported by any evaluated model (B-002)
- Arabic vendor-claimed but unverified (B-003)
- Kokoro-82M does not list Urdu or Arabic in supported languages
- Model sizes significant on low-end devices

## Security Implications

- Microphone permission required for STT
- Audio recordings not stored without consent
- TTS output generated locally, not transmitted

## Privacy Implications

- Voice processing occurs on-device
- No voice recordings stored without explicit consent
- Language preferences stored locally

## Operational Implications

- Model download and integrity verification required before use
- Language pack management (download, update, rollback)
- Urdu/Arabic language support not production-ready until benchmarked

## Rejected Alternatives

- **Option B (cloud AI):** Rejected because it violates the offline-first principle.
- **Option D (English only):** Rejected because product requires Urdu and Arabic support.

## Evidence and References

- ARCH-09-AI-ARCHITECTURE.md (AI architecture)
- ARCH-10-LANGUAGE-VOICE.md (full language and voice architecture)
- SPEECH_TECHNOLOGY_EVALUATION.md (STT/TTS evaluation)
- AI_MODEL_SELECTION_RECOMMENDATION.md (model selection)

## Open Questions

- OQ-022: Urdu offline — identify permissively-licensed Urdu model or budget fine-tuning
- OQ-023: Arabic — run native-speaker benchmarks before shipping

## Revisit Conditions

- Revisit when Urdu/Arabic language benchmarks are complete (B-002/B-003)

---

**Approver:** Product Owner  
**Approval Status:** PENDING