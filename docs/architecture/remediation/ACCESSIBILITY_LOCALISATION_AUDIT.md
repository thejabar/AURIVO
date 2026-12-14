# ACCESSIBILITY AND LOCALISATION AUDIT

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**Work Package:** WP-3R.16 — Accessibility and Localisation Review  
**Version:** 1.0  
**Status:** Draft — Phase 3 Remediation  
**Date:** 2026-12-13  
**Related:** FR-VOICE-003 (language support), FR-ACC-001 through FR-ACC-006 (accessibility requirements), ARCH-10-LANGUAGE-VOICE.md  

---

## 1. Purpose

Audit the accessibility and localisation architecture for AURIVO Life Manager. Verify that screen readers, large text, high contrast, reduced motion, voice interaction, simple language, RTL layouts, and date/time localisation are properly specified.

---

## 2. Accessibility Audit

| Requirement | Specification | Status | Evidence | Gap |
|-------------|---------------|--------|----------|-----|
| Screen readers | All screens navigable with TalkBack/VoiceOver; all interactive elements labeled | PROPOSED | ARCH-17-OBSERVABILITY.md; SCREEN_REGISTER.md | Not yet tested |
| Large text | All text scales with system large text settings | PROPOSED | SCREEN_REGISTER.md | Not yet tested |
| High contrast | All UI usable in high contrast mode | PROPOSED | SCREEN_REGISTER.md | Not yet tested |
| Reduced motion | Animations disabled/reduced when reduced motion enabled | PROPOSED | SCREEN_REGISTER.md | Not yet tested |
| Clear touch targets | Minimum 44x44 dp touch targets | PROPOSED | SCREEN_REGISTER.md | Not yet tested |
| Hearing accessibility | Critical alarms have vibration + visual alternatives | PROPOSED | ARCH-14-NOTIFICATIONS.md | Not yet tested |
| Voice interaction | Voice commands for core functions; spoken reminders | PROPOSED | FR-VOICE-001; FR-VOICE-002 | Not yet tested |
| Simple language | Simple language used throughout UI | PROPOSED | ARCH-10-LANGUAGE-VOICE.md | Not yet tested |
| Cognitive accessibility | Simple workflows; clear error messages; undo capability | PROPOSED | SCREEN_REGISTER.md | Not yet tested |

**Accessibility Gap:** Contrast ratios and minimum touch target sizes not specified (AQA-034).

---

## 3. Localisation Audit

| Language | Interface | Text Generation | Intent Recognition | Speech Recognition | Speech Synthesis | Name Pronunciation | RTL Layout | Production Ready |
|----------|-----------|-----------------|-------------------|-------------------|----------------|-------------------|------------|------------------|
| English | Supported | Supported | Supported | Supported | Supported | Supported | LTR | **YES** |
| Urdu | Supported (RTL) | Not verified | Not verified | Not supported | Not supported | Not verified | RTL | **NO** (B-002) |
| Arabic | Supported (RTL) | Vendor-claimed | Vendor-claimed | Vendor-claimed | Not listed (Kokoro) | Not verified | RTL | **NO** (B-003) |

**Critical Gap:** Urdu and Arabic are not production-ready. Urdu has no model support; Arabic is vendor-claimed but unverified.

---

## 4. Language Pack Management

| Aspect | Specification | Status |
|--------|---------------|--------|
| Pack format | JSON + model files (GGUF) | PROPOSED |
| Distribution | Optional download from app store or bundled | PROPOSED |
| Integrity verification | SHA-256 checksum before installation | PROPOSED |
| Update mechanism | Check for updates on app launch (if online) | PROPOSED |
| Rollback | Revert to previous language pack if update fails | PROPOSED |
| Storage | App-private storage, encrypted | PROPOSED |
| Size budget | < 50 MB per language pack (including models) | PROPOSED |

---

## 5. Mixed-Language Support

| Scenario | Behavior | Status |
|----------|----------|--------|
| Urdu text with English words | Urdu rendered RTL; English segments LTR within Urdu context | PROPOSED |
| Arabic text with English words | Arabic rendered RTL; English segments LTR within Arabic context | PROPOSED |
| English text with Urdu/Arabic words | English rendered LTR; Urdu/Arabic segments RTL within English context | PROPOSED |
| Urdu-English code-switching in speech | Not supported (Urdu STT not available) | **NOT IMPLEMENTED** (B-002) |
| Arabic-English code-switching in speech | Not supported (Arabic STT unverified) | **NOT IMPLEMENTED** (B-003) |

---

## 6. Date and Time Localisation

| Aspect | English (en) | Urdu (ur) | Arabic (ar) |
|--------|-------------|-----------|-------------|
| Date format | MM/DD/YYYY | DD/MM/YYYY | DD/MM/YYYY |
| Time format | 12-hour AM/PM | 12-hour | 12-hour |
| First day of week | Sunday | Saturday | Saturday |
| Number system | Western Arabic | Eastern Arabic (optional) | Eastern Arabic (optional) |
| Calendar | Gregorian | Gregorian (Hijri optional) | Gregorian (Hijri optional) |

**Note:** Urdu and Arabic date/time localisation not tested with native speakers (B-002/B-003).

---

## 7. Accessibility Gaps

| Gap | Severity | Resolution Required |
|-----|----------|---------------------|
| Contrast ratios not specified | Medium | Define WCAG AA contrast ratios (4.5:1 normal text, 3:1 large text) |
| Minimum touch target sizes not specified | Medium | Define minimum touch targets (44x44 dp) |
| RTL testing not performed | Medium | Test RTL layouts with Urdu/Arabic content |
| Voice command testing in Urdu/Arabic | Critical | Not supported (no STT models) |
| Screen reader testing with Urdu/Arabic | Critical | Not supported (no TTS voices) |

---

## 8. Conclusion

The accessibility and localisation architecture is well-specified for English. Urdu and Arabic support is NOT production-ready:
- Urdu: No STT model; no TTS voice; RTL layout specified but not tested
- Arabic: No TTS voice listed in Kokoro-82M; STT vendor-claimed but unverified; RTL layout specified but not tested

**B-002 and B-003 remain open until native-speaker benchmarking is completed.**

---
