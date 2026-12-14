# IOS_ALARMKIT_VERIFICATION.md

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**Work Package:** WP-3.4 — iOS Architecture  
**Blocker:** B-001 (iOS AlarmKit verification — RSK-016)  
**Version:** 1.0 (Phase 3 baseline)  
**Status:** UNVERIFIED  
**Date:** 2026-12-13

---

## 1. Purpose

Define the verification checklist for iOS AlarmKit. This checklist must be completed in an actual supported macOS/Xcode environment before iOS alarm behaviour can be considered verified.

**CRITICAL:** Apple developer documentation was inaccessible during Phase 1 research (all attempted URLs returned 404/transport errors). No iOS-specific API signatures, entitlements, device support, or behaviour limits have been verified.

---

## 2. Verification Checklist

| # | Check Item | Required Evidence | Status | Notes |
|---|-----------|-------------------|--------|-------|
| 1 | Supported Xcode version | Xcode version number | UNVERIFIED | |
| 2 | Supported macOS version | macOS version number | UNVERIFIED | |
| 3 | Supported iOS version | iOS version number | UNVERIFIED | |
| 4 | Required SDK | iOS SDK version | UNVERIFIED | |
| 5 | Required entitlements | Entitlement identifiers | UNVERIFIED | |
| 6 | Required capabilities | App Store Connect capabilities | UNVERIFIED | |
| 7 | User authorisation | Authorisation flow; NSAlarmKitUsageDescription | UNVERIFIED | |
| 8 | Scheduling and cancellation | API calls; behaviour | UNVERIFIED | |
| 9 | Repeating alarms | API support; behaviour | UNVERIFIED | |
| 10 | Alarm presentation | Sound, vibration, banner, alert | UNVERIFIED | |
| 11 | Audio behaviour | TTS, tone, volume control | UNVERIFIED | |
| 12 | Background behaviour | App in background; device locked | UNVERIFIED | |
| 13 | Device restart behaviour | Alarms after reboot | UNVERIFIED | |
| 14 | Permission revocation | Detection; behaviour | UNVERIFIED | |
| 15 | App Store restrictions | Review guidelines; rejection reasons | UNVERIFIED | |
| 16 | Accessibility | VoiceOver; switch control; reduced motion | UNVERIFIED | |
| 17 | Testing and simulator limitations | Simulator vs device differences | UNVERIFIED | |

---

## 3. Abstraction Strategy

Until AlarmKit is verified, the iOS alarm architecture uses a platform abstraction:

```
AlarmKitAdapter (protocol)
    → AlarmKitImplementation (when verified)
    → MockAlarmKitImplementation (for development/testing)
    → FallbackNotificationImplementation (when AlarmKit unavailable)
```

This allows the domain alarm model to remain unchanged regardless of AlarmKit verification outcome.

---

## 4. Do Not Claim

The following must NOT be claimed as verified until tested on actual macOS/Xcode:

- AlarmKit API signatures
- Entitlement requirements
- Device model support
- iOS version support
- Permission behaviour
- Scheduling and cancellation limits
- Alarm presentation behaviour
- Audio behaviour
- Background execution behaviour
- Device restart behaviour
- Permission revocation behaviour
- App Store eligibility
- Accessibility compliance
- Simulator vs device behaviour

---

## 5. Dependencies

| Dependency | Status | Owner |
|------------|--------|-------|
| Access to macOS with Xcode | Not available (Windows workstation) | Product owner / infrastructure |
| Apple Developer account | Not configured | Product owner |
| Physical iOS devices for testing | Not available | Product owner / QA |
| Apple documentation access | Failed (404/transport errors) | Retry with alternative sources |

---

## 6. Closure Criteria

B-001 (iOS AlarmKit verification) is closed when:

1. All 17 checklist items have evidence from actual macOS/Xcode testing
2. AlarmKit implementation is integrated into ARCH-04
3. iOS alarm behaviour is documented with verified limitations
4. The abstraction layer is validated against real behaviour
5. Test cases for iOS alarm behaviour are defined in ARCH-16

---
