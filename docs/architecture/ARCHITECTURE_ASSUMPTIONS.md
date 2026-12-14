# ARCHITECTURE ASSUMPTIONS

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**Phase:** 3 — Detailed System Architecture  
**Repository:** D:\AURIVO  
**Status:** Active — Phase 3 in progress  
**Date:** 2026-12-13

---

## Purpose

Document all architectural assumptions made during Phase 3. Assumptions are explicitly distinguished from verified facts. No assumption may be treated as evidence of capability.

---

## Assumption Register

| ID | Assumption | Type | Evidence Basis | Confidence | Risk if False | Resolution Required |
|----|-----------|------|----------------|------------|---------------|---------------------|
| A-001 | Android AlarmManager exact alarms (SCHEDULE_EXACT_ALARM, API 31+) are available on all target Android devices | Platform | Verified: developer.android.com (2026-12-13) | High | Alarms may not fire on some devices | Test on representative OEM devices |
| A-002 | Android USE_EXACT_ALARM (API 33+) remains auto-granted with no policy changes | Platform | Verified: developer.android.com (2026-12-13) | Medium | Google Play policy may restrict use | Monitor policy changes (RSK-017) |
| A-003 | iOS AlarmKit is available on supported iOS versions and device models | Platform | UNVERIFIED — Apple docs inaccessible during research | Low | iOS alarms may not work as designed | Verify in macOS/Xcode (RSK-016, B-001) |
| A-004 | iOS background execution permits alarm delivery when app is not running | Platform | UNVERIFIED — Apple docs inaccessible | Low | iOS alarms may not fire in background | Verify in macOS/Xcode (B-001) |
| A-005 | iOS on-device STT/TTS supports Urdu and Arabic | Platform | UNVERIFIED — vendor claims only | Low | Urdu/Arabic voice may not work offline | Benchmark on-device (B-003, OQ-018) |
| A-006 | Qwen2.5 models (0.5B/1.5B/7B) are commercially usable under Apache 2.0 | Licence | Verified: Hugging Face model cards (2026-12-13) | High | Commercial restrictions may apply | Verify licence before distribution (DN-005) |
| A-007 | llama.cpp supports Android and iOS inference with GGUF quantisations | Platform | Verified: GitHub repo (2026-12-13) | High | JNI/bridge complexity may increase | Test on representative devices |
| A-008 | whisper.cpp supports offline STT on Android and iOS | Platform | Verified: GitHub repo (2026-12-13) | High | STT may not work offline on all devices | Test on representative devices |
| A-009 | Kokoro-82M supports offline TTS on Android and iOS | Platform | Verified: GitHub repo (2026-12-13) | Medium | TTS may not work on all devices | Test on representative devices (B-003) |
| A-010 | Urdu offline speech recognition and synthesis is achievable with permissive-licence models | Capability | UNVERIFIED — no evaluated model lists Urdu | Critical | Urdu offline may not be feasible | Define Urdu path (B-002, OQ-022) |
| A-011 | Arabic offline speech recognition and synthesis quality is sufficient for production | Capability | UNVERIFIED — vendor-claimed only | Low | Arabic offline may not meet quality bar | Benchmark before shipping (B-003, OQ-023) |
| A-012 | Cloud synchronisation is optional and never required for core alarm functionality | Architecture | Verified: PRODUCT_VISION.md, MASTER_SPECIFICATION.md | High | Core alarms may fail without cloud | Design verified in offline tests |
| A-013 | AI model inference never triggers critical alarms | Architecture | Verified: PRODUCT_VISION.md governing principle | High | AI failure could cause missed alarms | Deterministic scheduler independent of AI |
| A-014 | Two native codebases (Kotlin/Swift) can share business logic via data contracts | Architecture | ASSUMED — not yet implemented | Medium | Duplication may be required | Validate in Phase 3 contracts (ADR-005) |
| A-015 | Room (Android) and SwiftData/Core Data (iOS) provide equivalent local persistence | Platform | ASSUMED — not yet implemented | Medium | Data model may diverge between platforms | Validate in data architecture (ADR-006) |
| A-016 | Model files (GGUF/ONNX) can be bundled within app package size limits | Deployment | ASSUMED — not yet tested | Low | App size may exceed store limits | Define model distribution (ADR-015) |
| A-017 | Remote Mac/CI infrastructure is available for iOS builds | Deployment | ASSUMED — not yet arranged | High | iOS builds cannot be produced on Windows | Document remote Mac strategy (ADR-018) |
| A-018 | Digital age of consent varies by market (13–16 under GDPR, varies elsewhere) | Legal | UNVERIFIED for GCC/Pakistan markets | Critical | Child data may be collected without valid consent | Engage legal counsel (B-004, OQ-010/OQ-011) |
| A-019 | STRIDE threat model covers all relevant attack vectors | Security | ASSUMED — threat model not yet created | High | Security gaps may exist | Create STRIDE threat model (B-005, ADR-012) |
| A-020 | Model integrity verification (checksum/signature) prevents tampered model execution | Security | ASSUMED — not yet implemented | Medium | Tampered models could execute | Define verification mechanism (ADR-015) |

---

## Assumptions Requiring Evidence

| ID | Assumption | Required Evidence | Source | Target Date |
|----|-----------|-------------------|--------|-------------|
| A-003 | iOS AlarmKit availability | macOS/Xcode verification | Apple developer docs, actual testing | Before Phase 5 |
| A-004 | iOS background alarm behaviour | macOS/Xcode verification | Apple developer docs, actual testing | Before Phase 5 |
| A-005 | iOS on-device STT/TTS Urdu/Arabic | On-device benchmarking | whisper.cpp, Kokoro-82M testing | Before Phase 8 |
| A-010 | Urdu offline feasibility | Model evaluation, native-speaker testing | Permissive-licence Urdu model search | Before Phase 8 |
| A-011 | Arabic offline quality | Native-speaker WER/MOS benchmarks | whisper.cpp, Kokoro-82M testing | Before Phase 8 |
| A-017 | iOS build infrastructure | Remote Mac/CI setup | CI configuration testing | Before Phase 6 |
| A-018 | Legal consent ages | Legal counsel review | Qualified data-protection counsel | Before Phase 6 |

---

## Assumptions vs Verified Facts

| Category | Verified Facts | Assumptions | Unverified |
|----------|---------------|-------------|------------|
| Android alarms | SCHEDULE_EXACT_ALARM revocable; alarms cleared on reboot; SpeechRecognizer network-backed | OEM-specific restrictions; Doze behaviour details | — |
| iOS alarms | — | AlarmKit availability; background execution; STT/TTS languages | AlarmKit API details; entitlements; device support |
| AI models | Qwen2.5 Apache 2.0; llama.cpp Android/iOS; whisper.cpp offline; Kokoro-82M offline | Model sizes; RAM requirements; latency; battery | Urdu support; Arabic quality; performance benchmarks |
| Legal | GDPR Art. 8 (EU 13–16); COPPA (US <13); UK Age-Appropriate Design Code | GCC/Pakistan consent ages; retention periods | Bahrain/Saudi/UAE/Pakistan specifics |

---
