# DEVICE COMPATIBILITY MATRIX

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**Work Package:** WP-3R.13 — Device Compatibility Matrix  
**Version:** 1.0  
**Status:** Draft — Phase 3 Remediation  
**Date:** 2026-12-13  
**Related:** ARCH-16-TEST-ARCHITECTURE.md, NFR-RES-001 through NFR-RES-003, NFR-PERF-001 through NFR-PERF-005  

---

## 1. Purpose

Define the device compatibility matrix for AURIVO Life Manager. This matrix defines which devices are supported for testing and which are target deployment devices.

**Important:** Device compatibility listed here is PROPOSED until tested on actual devices. No device compatibility is claimed without testing evidence.

---

## 2. Device Test Matrix

### 2.1 Android Devices

| Tier | Device Model | RAM | Storage | OS Version | Architecture | Status | Testing Status |
|------|-------------|-----|---------|------------|--------------|--------|----------------|
| Low-end | Samsung Galaxy A04e | 3 GB | 32 GB | Android 12 | ARM64 | Proposed | NOT TESTED |
| Low-end | Nokia G21 | 3 GB | 64 GB | Android 12 | ARM64 | Proposed | NOT TESTED |
| Mid-range | Samsung Galaxy A54 | 6 GB | 128 GB | Android 13 | ARM64 | Proposed | NOT TESTED |
| Mid-range | Google Pixel 6a | 6 GB | 128 GB | Android 13 | ARM64 | Proposed | NOT TESTED |
| Flagship | Samsung Galaxy S24 | 8 GB | 256 GB | Android 14 | ARM64 | Proposed | NOT TESTED |
| Flagship | Google Pixel 8 | 8 GB | 128 GB | Android 14 | ARM64 | Proposed | NOT TESTED |

### 2.2 iOS Devices

| Tier | Device Model | RAM | Storage | OS Version | Architecture | Status | Testing Status |
|------|-------------|-----|---------|------------|--------------|--------|----------------|
| Low-end | iPhone SE (3rd gen) | 4 GB | 64 GB | iOS 16 | ARM64 | Proposed | NOT TESTED |
| Mid-range | iPhone 12 | 4 GB | 128 GB | iOS 16 | ARM64 | Proposed | NOT TESTED |
| Mid-range | iPhone 13 | 4 GB | 128 GB | iOS 16 | ARM64 | Proposed | NOT TESTED |
| Flagship | iPhone 14 | 6 GB | 256 GB | iOS 17 | ARM64 | Proposed | NOT TESTED |
| Flagship | iPhone 15 | 6 GB | 256 GB | iOS 17 | ARM64 | Proposed | NOT TESTED |

---

## 3. OEM-Specific Considerations (Android)

| OEM | Known Behavior | Testing Required |
|-----|---------------|------------------|
| Samsung | One UI background restrictions; Samsung Knox | Exact-alarm permission behavior; battery optimization exemptions |
| Google Pixel | Stock Android behavior; reliable exact alarms | Baseline behavior; Doze mode behavior |
| Xiaomi | MIUI aggressive background killing | Alarm reliability; permission revocation behavior |
| OnePlus | OxygenOS background restrictions | Alarm reliability; permission revocation behavior |
| OPPO | ColorOS aggressive background killing | Alarm reliability; permission revocation behavior |
| vivo | Funtouch OS aggressive background killing | Alarm reliability; permission revocation behavior |

---

## 4. iOS Version Considerations

| iOS Version | AlarmKit Availability | UNUserNotificationCenter | Background Execution | Status |
|-------------|----------------------|-------------------------|----------------------|--------|
| iOS 16 | Not available | Supported | Limited background execution | Proposed for testing |
| iOS 17 | Not available | Supported | Limited background execution | Proposed for testing |
| iOS 18 | Not available (alarmKit starts iOS 26) | Supported | Limited background execution | Proposed for testing |
| iOS 26+ | Available (UNVERIFIED) | Supported | Limited background execution | Proposed for testing (B-001) |

**Note:** AlarmKit is only available on iOS 26+. Devices running iOS 16-17 must use UNCalendarNotificationTrigger fallback with honest degradation notice.

---

## 5. Device Capability Requirements

| Capability | Minimum Requirement | Recommended | Notes |
|------------|--------------------|-------------|-------|
| RAM | 2 GB | 4 GB | Low-end devices may struggle with AI models |
| Storage | 32 GB | 64 GB | Model downloads require storage |
| CPU | ARM64 | ARM64 | 32-bit ARM not supported |
| Android Version | Android 12 (API 31) | Android 14 | Exact-alarm permissions require API 31+ |
| iOS Version | iOS 16 | iOS 17 | AlarmKit requires iOS 26+ |
| Screen Size | 5 inches | 6 inches | Child interface usability |
| Network | Wi-Fi or 4G LTE | Wi-Fi or 5G | Cloud sync optional; core functions offline |

---

## 6. OEM-Specific Testing Requirements

| OEM | Test Focus | Status |
|-----|-----------|--------|
| Samsung | Background restrictions; Knox security; exact-alarm behavior | NOT TESTED |
| Google Pixel | Stock Android behavior; Doze mode behavior | NOT TESTED |
| Xiaomi | MIUI background restrictions; alarm reliability | NOT TESTED |
| OnePlus | OxygenOS background restrictions | NOT TESTED |
| OPPO | ColorOS background killing | NOT TESTED |
| vivo | Funtouch OS background killing | NOT TESTED |

---

## 7. Device Testing Priorities

| Priority | Device | Reason |
|----------|--------|--------|
| P0 | Samsung Galaxy A54 (mid-range Android) | Most common mid-range device; Samsung OEM restrictions |
| P0 | Google Pixel 6a (mid-range Android) | Stock Android baseline behavior |
| P0 | iPhone 13 (mid-range iOS) | Most common mid-range iOS device |
| P0 | Samsung Galaxy S24 (flagship Android) | Flagship Android behavior |
| P0 | iPhone 14 (flagship iOS) | Flagship iOS behavior |
| P1 | Samsung Galaxy A04e (low-end Android) | Low-end device behavior; RAM constraints |
| P1 | iPhone SE (3rd gen) (low-end iOS) | Low-end iOS device behavior |
| P2 | Xiaomi, OnePlus, OPPO, vivo | OEM-specific background restrictions |

---

## 8. Untestable Scenarios

| Scenario | Reason | Mitigation |
|----------|--------|------------|
| iOS AlarmKit on iOS < 26 | Not available on iOS < 26 | UNCALENDARNOTIFICATIONTRIGGER fallback |
| iOS AlarmKit behavior | Requires macOS/Xcode (RSK-014) | Document limitations honestly |
| Android OEM-specific restrictions | Requires physical OEM devices | Document known limitations honestly |
| Battery saver behavior | Varies by OEM and Android version | Test on representative devices |

---
