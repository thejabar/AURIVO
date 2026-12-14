# ARCH-16 — Test Architecture

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**Work Package:** WP-3.16 — Test Architecture  
**Version:** 1.0 (Phase 3 baseline)  
**Status:** Draft — PROPOSED  
**Related:** TEST_STRATEGY.md, ACCEPTANCE_CRITERIA.md, NFR-REQUIREMENTS.md, QUALITY_REVIEW.md QA-025/QA-026/QA-027/QA-028  
**Date:** 2026-12-13

---

## 1. Purpose

Define the test architecture for AURIVO Life Manager. Every claimed capability must have corresponding acceptance evidence (PRODUCT_VISION.md governing principle #10).

---

## 2. Test Pyramid

| Layer | Purpose | Tools (Android) | Tools (iOS) | Automation |
|-------|---------|-----------------|-------------|------------|
| Unit | Test individual functions/classes | JUnit, Kotlin Test | XCTest | Yes |
| Integration | Test component interactions | JUnit, Mockito | XCTest, OHHTTPStubs | Yes |
| Contract | Test API contracts | Spring Cloud Contract, manual | manual | Yes |
| UI | Test user interfaces | Espresso, Compose Test | XCTest, XCUITest | Yes |
| E2E | Test complete workflows | Espresso, UI Automator | XCTest, XCUITest | Yes |
| Alarm | Test alarm scheduling/delivery | Espresso + AlarmManager | XCTest + UserNotifications | Partial (manual on device) |
| Background | Test background execution | WorkManager testing | XCTest background | Partial |
| Reboot | Test reboot recovery | Physical device + automation | Physical device + automation | Partial |
| Battery | Test battery consumption | Battery Historian | Xcode Energy | Partial |
| AI | Test AI quality/latency | Python test harness | Python test harness | Yes |
| Language | Test Urdu/Arabic quality | Native-speaker evaluation | Native-speaker evaluation | No (manual) |
| Accessibility | Test accessibility | Accessibility Scanner | Xcode Accessibility Inspector | Partial |
| Security | Test security controls | OWASP ZAP, manual | manual | Partial |
| Privacy | Test privacy controls | manual | manual | Partial |

---

## 3. Test Types by Requirement

| Requirement Type | Test Types | Example Tests |
|-----------------|-----------|---------------|
| Alarm scheduling | Unit, integration, device | AT-WAKE-001: one-time alarm fires |
| Alarm delivery | Device, manual | AT-WAKE-002: alarm delivered at correct time |
| Alarm acknowledgement | UI, device | AT-WAKE-006: acknowledgement is distinct state |
| Reboot recovery | Device, manual | AT-NFR-003: alarms rescheduled after reboot |
| Offline operation | Device, offline mode | AT-OFF-001: alarm works offline |
| AI quality | Unit, manual (native speaker) | AT-INTEL-001: intent recognition accuracy |
| Urdu/Arabic quality | Manual (native speaker) | AT-VOICE-003: language support verified |
| Accessibility | UI, manual | AT-ACC-001: screen reader compatible |
| Security | Unit, integration, manual | AT-SEC-001: encryption at rest |
| Privacy | Unit, integration, manual | AT-PRIV-001: consent management |
| Synchronisation | Integration, device | AT-SYNC-002: changes sync on reconnection |

---

## 4. Proposed Device Matrix

| Tier | Android Devices | iOS Devices | RAM | OS Version | Purpose |
|------|----------------|-------------|-----|------------|---------|
| Low-end | Entry-level Android (Go edition) | iPhone SE (2nd/3rd gen) | 2–3 GB | Android 12+, iOS 16+ | Minimum viable device |
| Mid-range | Popular mid-range (e.g., Pixel 6a, Samsung A5x) | iPhone 12/13 | 4–6 GB | Android 12+, iOS 16+ | Representative user device |
| Flagship | Flagship (e.g., Pixel 8, Samsung S24) | iPhone 14/15/16 | 8+ GB | Android 14+, iOS 17+ | Premium device |

**Note:** Specific device models to be selected based on market availability in target regions (Pakistan, Saudi Arabia, Bahrain, UAE, UK, EU, US).

---

## 5. Test Environments

| Environment | Purpose | Network | Devices |
|-------------|---------|---------|---------|
| Developer local | Unit, integration tests | Optional | Emulator/simulator |
| CI | Automated tests on PR | Optional | Emulator/simulator |
| QA | Manual testing, regression | Optional | Physical devices |
| Staging | Pre-release testing | Required | Physical devices |
| Production | Release acceptance | Required | Physical devices |

---

## 6. Test Data Management

| Data Type | Source | Retention | Anonymisation |
|-----------|--------|-----------|---------------|
| Test alarms | Synthetic | Test duration | Not applicable |
| Test user profiles | Synthetic | Test duration | Not applicable |
| Test child profiles | Synthetic | Test duration | Not applicable |
| Production-like data | Anonymised production | Test duration | Yes (PII removed) |
| Model test files | Synthetic small models | Test duration | Not applicable |

---

## 7. Alarm Reliability Testing

### 7.1 Test Conditions

| Condition | Test | Expected Behaviour |
|-----------|------|-------------------|
| Normal operation | Schedule alarm; verify delivery | Alarm fires at scheduled time |
| Doze mode | Schedule alarm; enable Doze; verify delivery | Exact alarm fires; inexact deferred |
| Battery saver | Schedule alarm; enable battery saver; verify delivery | Exact alarm fires; warning shown |
| DND | Schedule alarm; enable DND; verify delivery | Alarm behaviour per user DND settings |
| Permission revoked | Revoke exact-alarm; verify detection | Guidance shown; alarms may not fire |
| Reboot | Schedule alarm; reboot device; verify reschedule | Alarms rescheduled after reboot |
| Time-zone change | Change time-zone; verify alarm adjustment | User offered home vs local conversion |
| DST transition | Schedule across DST; verify timing | Alarm adjusts per DST rules |
| Process termination | Kill app process; verify alarm still fires | OS delivers alarm independently |
| App update | Update app; verify alarms persist | Alarms persist after update |

### 7.2 Measurement

| Metric | Method | Target |
|--------|--------|--------|
| Delivery accuracy | Actual fire time vs scheduled time | Within 1 minute (95% of alarms) |
| Miss rate | Missed alarms / total alarms | < 1% |
| Recovery time | Time from reboot to reschedule | < 30 seconds |
| Permission detection time | Time from revocation to user guidance | < 5 minutes |

---

## 8. AI Quality Testing

| Test Type | Method | Metrics | Target |
|-----------|--------|---------|--------|
| Intent recognition | Native-speaker test set | Accuracy | > 85% (English) |
| STT accuracy | Native-speaker audio | WER | < 15% (English) |
| TTS quality | Native-speaker MOS | MOS score | > 3.5/5 (English) |
| Urdu STT | Native-speaker audio | WER | To be benchmarked |
| Arabic STT | Native-speaker audio | WER | To be benchmarked |
| Model latency | Time-to-first-token | Seconds | < 2 seconds (mid-range) |
| Model memory | Peak RAM usage | MB | < 2 GB (low-end) |

**Note:** Urdu/Arabic targets to be established after benchmarking (OQ-026).

---

## 9. Test Automation Strategy

| Test Type | Automation Level | Reason |
|-----------|-----------------|--------|
| Unit | High | Fast, reliable, cheap |
| Integration | High | Fast, reliable |
| Contract | Medium | API contracts stable |
| UI | Medium | Some flakiness; worth automating critical paths |
| E2E | Low | Slow, flaky; critical paths only |
| Alarm | Low | Requires physical device; OS timing |
| Battery | Low | Requires physical device; long duration |
| AI quality | Medium | Automated with test sets; native-speaker review |
| Language | Low | Requires native speakers; manual |
| Accessibility | Medium | Automated scanning + manual review |
| Security | Medium | Automated scanning + manual review |
| Privacy | Low | Requires manual review of data flows |

---

## 10. Evidence Requirements

Every test must produce:
1. **Test procedure** — steps to execute
2. **Test environment** — device, OS version, configuration
3. **Test result** — PASS/FAIL/BLOCKED/NOT TESTED/NOT APPLICABLE
4. **Evidence artifacts** — logs, screenshots, measurements
5. **Date executed** — when the test was run
6. **Executed by** — who ran the test

**Rule:** No test result may be fabricated (PRODUCT_VISION.md governing principle #9).

---

## 11. Open Questions

| OQ ID | Question |
|-------|----------|
| OQ-026 | Measure actual RAM/latency/battery of chosen stack on representative devices |
| OQ-027 | Model update and rollback procedures |
| OQ-028 | RAM threshold for 7B model eligibility |

---
