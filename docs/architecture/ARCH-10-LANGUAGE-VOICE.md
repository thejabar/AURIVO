# ARCH-10 — Language and Voice Architecture

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**Module:** Aurivo Intelligence, Aurivo Local AI, Aurivo Daily, Aurivo Wake  
**Work Package:** WP-3R.3 — Language and Voice Architecture  
**Version:** 1.0 (Phase 3 baseline)  
**Status:** Draft — PROPOSED  
**Related:** FR-VOICE-001 to FR-VOICE-003, FR-INTEL-001, FR-WAKE-005, FR-WAKE-010, DN-005, NFR-ACC-006  
**Date:** 2026-12-13  

---

## 1. Purpose

Define the language and voice architecture for AURIVO Life Manager. The architecture must support English, Urdu, and Arabic for spoken reminders, voice commands, and UI text, with right-to-left (RTL) layout support for Urdu and Arabic. Language quality must be verified before production release — no language is assumed supported without evidence.

---

## 2. Scope

### In scope
- Language detection and preference management
- English, Urdu, Arabic support levels (interface, TTS, STT, intent recognition)
- RTL and LTR layout management
- Mixed-language input handling (Urdu-English, Arabic-English code-switching)
- Name pronunciation dictionaries
- Offline speech recognition (whisper.cpp) and text-to-speech (Kokoro-82M)
- Language pack download and management
- Per-user voice and language preferences
- Accessibility considerations for multilingual users

### Out of scope
- Additional languages beyond English, Urdu, Arabic (Phase 8+)
- Cloud-based speech services (optional cloud AI, out of scope for core)
- Real-time translation between languages

---

## 3. Language Support Levels

| Language | Interface | Text Generation | Intent Recognition | Speech Recognition (STT) | Speech Synthesis (TTS) | Name Pronunciation | Mixed-Language | Production Ready |
|----------|-----------|-----------------|-------------------|-------------------------|----------------------|-------------------|----------------|------------------|
| English | Supported | Supported | Supported | Supported | Supported | Supported | Supported | **YES** |
| Urdu | Supported (RTL) | Not verified | Not verified | Not supported | Not supported | Not verified | Not verified | **NO** (B-002) |
| Arabic | Supported (RTL) | Vendor-claimed | Vendor-claimed | Vendor-claimed | Not listed (Kokoro) | Not verified | Not verified | **NO** (B-003) |

**Rule:** A language is production-ready only after native-speaker benchmarking passes WER (speech recognition) and MOS/conversational quality (text generation) tests.

---

## 4. Language Detection Architecture

### 4.1 Explicit Language Selection

Users select their preferred language during onboarding and can change it at any time in settings. The selected language is stored as a user preference (BCP-47 tag: `en`, `ur`, `ar`).

### 4.2 Automatic Language Detection

The app may attempt to detect the device's system language as a default suggestion, but:
- Automatic detection is never applied without user confirmation
- Users can override detected language at any time
- Detected language is never stored without explicit user consent

### 4.3 Language Fallback Chain

| Primary Language | Fallback 1 | Fallback 2 | Final Fallback |
|------------------|------------|------------|----------------|
| Urdu (ur) | English (en) | — | English |
| Arabic (ar) | English (en) | — | English |
| English (en) | — | — | English |

If a user selects Urdu but Urdu TTS is not available, the app falls back to English TTS with a visible notification: "Urdu voice not available. Using English."

---

## 5. Speech Recognition (STT) Architecture

### 5.1 STT Engine: whisper.cpp

| Attribute | Value |
|-----------|-------|
| Engine | whisper.cpp (MIT licence) |
| Model format | GGUF quantisations |
| Android integration | JNI binding |
| iOS integration | Objective-C++ binding |
| Offline capability | Yes — fully offline |
| Languages | Multilingual Whisper base (98 languages) |
| Urdu support | Not explicitly listed — UNVERIFIED |
| Arabic support | Included in Whisper base training — quality UNVERIFIED |
| English support | Strong — verified |

### 5.2 STT Audio Pipeline

```
Microphone input → Audio preprocessing → whisper.cpp inference → Text output → Intent recognition
```

### 5.3 STT Quality Requirements

| Metric | English | Urdu | Arabic |
|--------|---------|------|--------|
| Word Error Rate (WER) | < 15% | To be benchmarked | To be benchmarked |
| Real-time factor | < 0.5 | To be benchmarked | To be benchmarked |
| Offline capability | Yes | Yes (model available) | Yes (model available) |
| Production ready | Yes | **NO** (B-002) | **NO** (B-003) |

---

## 6. Text-to-Speech (TTS) Architecture

### 6.1 TTS Engine: Kokoro-82M

| Attribute | Value |
|-----------|-------|
| Engine | Kokoro-82M (Apache 2.0) |
| Model size | 82M parameters |
| Output format | 24 kHz audio |
| Offline capability | Yes — fully offline |
| Languages | EN, ES, FR, HI, IT, JA, PT, ZH |
| Urdu support | **NOT LISTED** |
| Arabic support | **NOT LISTED** |
| English support | Strong — verified |

### 6.2 TTS Audio Pipeline

```
Text input → Kokoro-82M inference → Audio output → Device speaker
```

### 6.3 TTS Quality Requirements

| Metric | English | Urdu | Arabic |
|--------|---------|------|--------|
| MOS score | > 3.5/5 | Not benchmarked | Not benchmarked |
| Intelligibility | High | Not benchmarked | Not benchmarked |
| Offline capability | Yes | No (model not available) | No (model not listed) |
| Production ready | Yes | **NO** (B-002) | **NO** (B-003) |

---

## 7. Per-User Voice and Language Preferences

| Preference | Type | Default | Storage |
|------------|------|---------|---------|
| Display language | BCP-47 tag | `en` | Local storage |
| TTS language | BCP-47 tag | `en` | Local storage |
| STT language | BCP-47 tag | `en` | Local storage |
| Voice ID | String | Default female | Local storage |
| Speaking speed | Float (0.5–2.0) | 1.0 | Local storage |
| Speaking tone | String | Neutral | Local storage |
| Custom pronunciation | Dictionary | Empty | Local storage |

Users can override TTS language independently from display language (e.g., English UI with Urdu TTS, though Urdu TTS is not yet available).

---

## 8. Name Pronunciation Dictionary

| Field | Type | Description |
|-------|------|-------------|
| User ID | UUID | Reference to user |
| Name | String | The name to pronounce |
| Pronunciation | String | Phonetic transcription or audio reference |
| Language | BCP-47 tag | Language of the pronunciation |
| Created by | UUID | User who created the pronunciation |
| Last modified | Timestamp | Last modification time |

Users can record or select pronunciations for their own name and family members' names. Pronunciations are used in spoken alarms and reminders.

---

## 9. RTL and LTR Layout Management

| Language | Direction | Layout Mode |
|----------|-----------|-------------|
| English | LTR | Left-to-right |
| Urdu | RTL | Right-to-left |
| Arabic | RTL | Right-to-left |

### 9.1 RTL Implementation Rules

- All UI layouts must support automatic RTL mirroring when Urdu or Arabic is selected
- Text alignment must follow the language direction
- Numeric digits may use locale-specific digits (Arabic-Indic digits for Arabic)
- Icons with directional meaning (back arrows, progress bars) must be mirrored in RTL
- Images containing text must have RTL alternatives or remain unchanged with clear labeling

### 9.2 Mixed-Language Support

| Scenario | Behavior |
|----------|----------|
| Urdu text with English words | Render Urdu as RTL, English segments as LTR within the Urdu context |
| Arabic text with English words | Render Arabic as RTL, English segments as LTR within the Arabic context |
| English text with Urdu/Arabic words | Render English as LTR, Urdu/Arabic segments as RTL within the English context |

The UI must not break or truncate when displaying mixed-language text.

---

## 10. Language Pack Management

| Aspect | Specification |
|--------|---------------|
| Pack format | JSON + model files (GGUF for STT/TTS) |
| Distribution | Optional download from app store or bundled |
| Integrity verification | Checksum verification before installation |
| Update mechanism | Check for updates on app launch (if online) |
| Rollback | Revert to previous language pack if update fails |
| Storage | App-private storage, encrypted |
| Size budget | < 50 MB per language pack (including models) |

---

## 11. Acceptance Criteria

| Test ID | Criterion |
|---------|-----------|
| AT-VOICE-001 | STT works offline for English |
| AT-VOICE-002 | TTS works offline for English |
| AT-VOICE-003 | English fully supported (interface, TTS, STT, intent) |
| AT-VOICE-004 | Urdu marked as experimental/not production-ready |
| AT-VOICE-005 | Arabic marked as experimental/not production-ready |
| AT-VOICE-006 | RTL layout applies when Urdu or Arabic selected |
| AT-VOICE-007 | Language switch takes effect without app restart |
| AT-VOICE-008 | Fallback to English when selected language TTS unavailable |
| AT-VOICE-009 | Name pronunciation used in spoken alarms |
| AT-VOICE-010 | Mixed-language text renders correctly (RTL segments within LTR) |

---

## 12. Risks

| Risk ID | Risk | Mitigation |
|---------|------|------------|
| RSK-002 | Brand/trademark conflict for "AURIVO" | Trademark search before production |
| RSK-003 | No commercially usable model with good Urdu/Arabic quality | Benchmark actual quality; treat as stretch goal |
| RSK-018 | No model quality benchmarks | Run native-speaker benchmarks before shipping |

---

## 13. Open Questions

| OQ ID | Question |
|-------|----------|
| OQ-022 | Urdu offline — identify permissively-licensed Urdu LLM/STT/TTS or budget fine-tuning |
| OQ-023 | Arabic — run native-speaker WER and conversational-quality benchmarks |

---
