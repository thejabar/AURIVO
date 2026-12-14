# DETAILED TEST PROCEDURES

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**Work Package:** WP-3R.12 — Detailed Test Procedures  
**Version:** 1.0  
**Status:** Draft — Phase 3 Remediation  
**Date:** 2026-12-13  
**Related:** ARCH-16-TEST-ARCHITECTURE.md, ACCEPTANCE_CRITERIA.md, FR-* documents  

---

## 1. Purpose

Define detailed test procedures for AURIVO Life Manager. Every test procedure includes test ID, requirement ID, preconditions, test environment, test data, steps, expected result, evidence required, and pass/fail criteria.

**Rule:** No test may be marked as PASS unless it has been actually executed. All tests in this document are PROPOSED until executed.

---

## 2. Authentication Tests (FR-AUTH)

### AT-AUTH-001: Individual Registration

| Field | Value |
|-------|-------|
| Test ID | AT-AUTH-001 |
| Requirement ID | FR-AUTH-001 |
| Preconditions | App installed; device has network or offline capability; user has not already registered |
| Test Environment | Android device (API 31+), iOS device (iOS 16+) |
| Test Data | Valid email, password meeting strength requirements |
| Steps | 1. Launch app for first time. 2. Select "Individual account". 3. Provide email and password. 4. Verify account created locally. 5. Restart app. 6. Verify account persists. |
| Expected Result | Account created offline; account persists after app restart |
| Evidence Required | Screenshot of account creation; confirmation of account persistence after restart |
| Pass/Fail Criteria | PASS if account created offline and persists after restart; FAIL otherwise |
| Automation Suitability | Automated |
| Risk Priority | P0 |

### AT-AUTH-002: Invalid Email Rejection

| Field | Value |
|-------|-------|
| Test ID | AT-AUTH-002 |
| Requirement ID | FR-AUTH-001 |
| Preconditions | App installed; registration screen displayed |
| Test Environment | Any device |
| Test Data | Invalid email formats (e.g., "not-an-email", "@example.com", "user@") |
| Steps | 1. Launch app. 2. Select "Individual account". 3. Enter invalid email. 4. Attempt registration. |
| Expected Result | Inline error displayed; registration blocked |
| Evidence Required | Screenshot of error message |
| Pass/Fail Criteria | PASS if invalid email rejected with clear error; FAIL otherwise |
| Automation Suitability | Automated |
| Risk Priority | P0 |

### AT-AUTH-003: Duplicate Email Handling

| Field | Value |
|-------|-------|
| Test ID | AT-AUTH-003 |
| Requirement ID | FR-AUTH-001 |
| Preconditions | Existing registered account; app installed |
| Test Environment | Any device |
| Test Data | Email address already registered |
| Steps | 1. Launch app. 2. Select "Individual account". 3. Enter already-registered email. 4. Attempt registration. |
| Expected Result | "Sign in instead" link offered; registration blocked |
| Evidence Required | Screenshot of "Sign in instead" option |
| Pass/Fail Criteria | PASS if duplicate email triggers sign-in option; FAIL otherwise |
| Automation Suitability | Automated |
| Risk Priority | P0 |

### AT-AUTH-004: Password Recovery

| Field | Value |
|-------|-------|
| Test ID | AT-AUTH-003 |
| Requirement ID | FR-AUTH-005 |
| Preconditions | Registered account with verified email; app installed |
| Test Environment | Any device with network access |
| Test Data | Registered email address |
| Steps | 1. Launch app. 2. Select "Forgot password". 3. Enter registered email. 4. Verify reset link sent. 5. Click reset link. 6. Set new password. 7. Sign in with new password. |
| Expected Result | Reset link sent; new password accepted; sessions invalidated |
| Evidence Required | Screenshot of reset confirmation; confirmation of sign-in with new password |
| Pass/Fail Criteria | PASS if reset link sent and new password works; FAIL otherwise |
| Automation Suitability | Semi-automated (requires email access) |
| Risk Priority | P1 |

### AT-AUTH-006: Account Deletion

| Field | Value |
|-------|-------|
| Test ID | AT-AUTH-006 |
| Requirement ID | FR-AUTH-006 |
| Preconditions | Registered account with data; user authenticated |
| Test Environment | Any device |
| Test Data | Test account with test data |
| Steps | 1. Sign in. 2. Navigate to settings. 3. Select "Delete account". 4. Confirm with password. 5. Review data deletion summary. 6. Confirm deletion. 7. Verify account deleted. |
| Expected Result | Account deleted; confirmation email sent; local data removed |
| Evidence Required | Screenshot of deletion confirmation; confirmation email |
| Pass/Fail Criteria | PASS if account deleted and data removed; FAIL otherwise |
| Automation Suitability | Semi-automated |
| Risk Priority | P0 |

---

## 7. Alarm Reliability Tests (FR-WAKE)

### AT-WAKE-001: One-Time Alarm Scheduling

| Field | Value |
|-------|-------|
| Test ID | AT-WAKE-001 |
| Requirement ID | FR-WAKE-001 |
| Preconditions | App installed; exact-alarm permission granted (Android) / AlarmKit authorized (iOS) |
| Test Environment | Physical Android device (API 31+) or iOS device |
| Test Data | Future date/time (5 minutes from test time) |
| Steps | 1. Open alarm screen. 2. Select "Add alarm". 3. Select "One-time". 4. Pick date/time (5 minutes from now). 5. Save alarm. 6. Wait for alarm to fire. 7. Verify alarm delivered. |
| Expected Result | Alarm fires at scheduled time; state transitions SCHEDULED → DELIVERED |
| Evidence Required | Screenshot of alarm scheduled; screenshot of alarm delivered |
| Pass/Fail Criteria | PASS if alarm fires at scheduled time; FAIL otherwise |
| Automation Suitability | Semi-automated (requires time passage) |
| Risk Priority | P0 |

### AT-WAKE-002: Repeating Alarm

| Field | Value |
|-------|-------|
| Test ID | AT-WAKE-002 |
| Requirement ID | FR-WAKE-002 |
| Preconditions | App installed; exact-alarm permission granted |
| Test Environment | Physical Android device (API 31+) or iOS device |
| Test Data | Repeating alarm (weekdays 7:00 AM) |
| Steps | 1. Open alarm screen. 2. Select "Repeating". 3. Select weekdays (Mon-Fri). 4. Pick time (7:00 AM). 5. Save alarm. 6. Verify alarm fires on each weekday. |
| Expected Result | Repeating alarm fires on each selected day; each occurrence has independent state |
| Evidence Required | Screenshot of repeating alarm configuration; screenshot of alarm fired on each day |
| Pass/Fail Criteria | PASS if repeating alarm fires on each selected day; FAIL otherwise |
| Automation Suitability | Semi-automated (requires multiple days) |
| Risk Priority | P0 |

### AT-WAKE-009: Permission Revocation Detection

| Field | Value |
|-------|-------|
| Test ID | AT-WAKE-009 |
| Requirement ID | FR-WAKE-024 |
| Preconditions | App installed; exact-alarm permission granted |
| Test Environment | Android device (API 31+) |
| Test Data | Active alarm scheduled |
| Steps | 1. Schedule an alarm. 2. Revoke exact-alarm permission in device settings. 3. Wait for app to detect revocation (within 5 minutes). 4. Verify guidance displayed. 5. Restore permission. 6. Verify alarms rescheduled. |
| Expected Result | Permission revocation detected within 5 minutes; guidance displayed; alarms rescheduled after restoration |
| Evidence Required | Screenshot of permission revocation detection; screenshot of guidance; screenshot of alarms rescheduled |
| Pass/Fail Criteria | PASS if revocation detected within 5 minutes and alarms rescheduled after restoration; FAIL otherwise |
| Automation Suitability | Semi-automated |
| Risk Priority | P0 |

### AT-WAKE-010: Time-Zone Handling

| Field | Value |
|-------|-------|
| Test ID | AT-WAKE-010 |
| Requirement ID | FR-WAKE-019 |
| Preconditions | App installed; alarm scheduled |
| Test Environment | Any device |
| Test Data | Alarm scheduled in home time-zone; different time-zone selected |
| Steps | 1. Schedule alarm in home time-zone. 2. Change device time-zone. 3. Verify app offers home vs local time choice. 4. Select option. 5. Verify alarm adjusted accordingly. |
| Expected Result | Time-zone change detected; user offered home vs local time choice; alarm adjusted correctly |
| Evidence Required | Screenshot of time-zone change prompt; screenshot of adjusted alarm |
| Pass/Fail Criteria | PASS if time-zone change handled correctly; FAIL otherwise |
| Automation Suitability | Semi-automated |
| Risk Priority | P0 |

---

## 8. Family Readiness Tests (FR-FAMILY)

### AT-FAMILY-001: Household Creation

| Field | Value |
|-------|-------|
| Test ID | AT-FAMILY-001 |
| Requirement ID | FR-FAMILY-001 |
| Preconditions | User authenticated; not already in household |
| Test Environment | Any device |
| Test Data | Household name |
| Steps | 1. Select "Create household". 2. Provide household name. 3. Confirm creation. 4. Verify household created. 5. Verify user is household administrator. |
| Expected Result | Household created; user is administrator; household persists |
| Evidence Required | Screenshot of household created; confirmation of administrator role |
| Pass/Fail Criteria | PASS if household created and user is administrator; FAIL otherwise |
| Automation Suitability | Automated |
| Risk Priority | P0 |

### AT-FAMILY-003: Child Profile Creation

| Field | Value |
|-------|-------|
| Test ID | AT-FAMILY-003 |
| Requirement ID | FR-FAMILY-003 |
| Preconditions | Household exists; user is parent/administrator |
| Test Environment | Any device |
| Test Data | Child name, DOB, school, class/grade |
| Steps | 1. Select "Add child". 2. Provide child's name, DOB, school, class/grade. 3. Optionally add photo. 4. Confirm creation. 5. Verify child profile created. |
| Expected Result | Child profile created with name, DOB, school, class/grade; age-appropriate interface applied |
| Evidence Required | Screenshot of child profile created |
| Pass/Fail Criteria | PASS if child profile created with all fields; FAIL otherwise |
| Automation Suitability | Automated |
| Risk Priority | P0 |

---

## 9. Offline Tests (FR-SYNC)

### AT-OFF-001: Alarm Set Offline

| Field | Value |
|-------|-------|
| Test ID | AT-OFF-001 |
| Requirement ID | FR-SYNC-001 |
| Preconditions | App installed; device offline |
| Test Environment | Device in airplane mode |
| Test Data | Alarm scheduled for future time |
| Steps | 1. Enable airplane mode. 2. Open alarm screen. 3. Create alarm for future time. 4. Verify alarm scheduled locally. 5. Disable airplane mode. 6. Verify alarm synced. |
| Expected Result | Alarm scheduled offline; sync queued; sync completed on reconnection |
| Evidence Required | Screenshot of alarm scheduled offline; screenshot of sync completed |
| Pass/Fail Criteria | PASS if alarm scheduled offline and synced on reconnection; FAIL otherwise |
| Automation Suitability | Automated |
| Risk Priority | P0 |

### AT-OFF-002: Spoken Reminder Offline

| Field | Value |
|-------|-------|
| Test ID | AT-OFF-002 |
| Requirement ID | FR-SYNC-001 |
| Preconditions | App installed; offline TTS model installed; device offline |
| Test Environment | Device in airplane mode |
| Test Data | Voice reminder with future time |
| Steps | 1. Enable airplane mode. 2. Create voice reminder for future time. 3. Wait for reminder time. 4. Verify spoken reminder played. |
| Expected Result | Spoken reminder played offline using local TTS |
| Evidence Required | Screenshot of voice reminder scheduled; confirmation of spoken reminder played |
| Pass/Fail Criteria | PASS if spoken reminder played offline; FAIL otherwise |
| Automation Suitability | Semi-automated (requires audio verification) |
| Risk Priority | P0 |

---

## 10. Accessibility Tests (FR-ACC)

### AT-ACC-001: Screen Reader Support

| Field | Value |
|-------|-------|
| Test ID | AT-ACC-001 |
| Requirement ID | NFR-ACC-001 |
| Preconditions | App installed; screen reader enabled |
| Test Environment | Device with TalkBack (Android) or VoiceOver (iOS) enabled |
| Test Data | Main screens (alarm list, home dashboard, settings) |
| Steps | 1. Enable screen reader. 2. Navigate through main screens. 3. Verify all elements labeled. 4. Verify all interactive elements reachable. |
| Expected Result | All screens navigable with screen reader; all interactive elements labeled |
| Evidence Required | Screenshot/video of screen reader navigation |
| Pass/Fail Criteria | PASS if all screens navigable and all elements labeled; FAIL otherwise |
| Automation Suitability | Manual |
| Risk Priority | P0 |

---

## 11. Test Execution Template

| Field | Value |
|-------|-------|
| Test ID | [Test ID] |
| Requirement ID | [Requirement ID] |
| Test Date | [Date] |
| Tester | [Name] |
| Test Environment | [Device, OS version, configuration] |
| Test Result | PASS / FAIL / BLOCKED / NOT TESTED |
| Evidence | [Link to screenshots/logs] |
| Notes | [Observations] |

---

## 12. Test Execution Guidelines

1. **No test may be marked PASS unless actually executed.**
2. **All tests must have evidence (screenshots, logs, measurements).**
3. **Failed tests must have defect reports.**
4. **Tests must be executed on physical devices, not just emulators.**
5. **Alarm reliability tests require physical devices; simulator testing is insufficient.**
6. **Accessibility tests require actual screen reader software.**
7. **Offline tests require airplane mode or network disconnection.**

---
