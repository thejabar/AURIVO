# ARCH-04 — iOS Architecture

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**Module:** Platform — iOS (Aurivo Wake, Aurivo Local AI, Aurivo Daily, Aurivo Patterns)  
**Document ID:** ARCH-04  
**Version:** 1.0 (Phase 3 draft — architecture design only)  
**Status:** PROPOSED overall; iOS AlarmKit items BLOCKED (B-001) until verified in macOS/Xcode environment  
**Owner:** Platform Architecture Lead — iOS  
**Phase:** 3 (Architecture Design Only — NO implementation, NO SDK installs, NO model downloads, NO Git commits)  
**Date:** 2026-12-13  
**Repository:** D:\AURIVO (branch: master)  
**Related decisions:** DN-003 (APPROVED — Native Kotlin + Native Swift), DN-005 (APPROVED — AI stack), DN-004 (APPROVED — dev infrastructure)

---

## Document control (WP-3.28)

| Field | Value |
|-------|-------|
| **Purpose** | Define the native iOS architecture for AURIVO: Swift, SwiftUI, Swift concurrency, persistence, alarm architecture with AlarmKit behind a swappable platform abstraction, background execution restrictions, HealthKit/Core Motion/Core Location, security (Keychain, LocalAuthentication), model runtime options, and on-device TTS. |
| **Scope** | iOS application layer only. Covers alarm reliability design, all platform integrations, version compatibility, and an explicit AlarmKit verification checklist. Does NOT cover Android (see ARCH-03), shared business logic contracts, or UI design details. |
| **Status** | PROPOSED overall. iOS-specific items dependent on AlarmKit behaviour are BLOCKED (B-001) or UNVERIFIED until evidence from an actual macOS/Xcode environment. Individual findings marked VERIFIED (developer.apple.com, accessed 2026-12-13, per IOS_PLATFORM.md), ASSUMED (engineering inference), or UNVERIFIED/BLOCKED. No platform capability is invented. |
| **Version** | 1.0 |
| **Owner** | Platform Architecture Lead — iOS |
| **Related requirements** | FR-WAKE-001 through FR-WAKE-024; NFR-REL-001–006; NFR-PERF-001–005; NFR-RES-001–003; NFR-SEC-001–006; NFR-PRIV-001–005; NFR-ACC-001–006 |
| **Related decisions** | DN-003 (native Swift iOS; iOS AlarmKit side UNVERIFIED — condition 2 of DN-003 owner approval), DN-005 (AI stack), DN-004 |
| **Related documents** | IOS_PLATFORM.md (verified platform facts), ALARM_STATE_MODEL.md, FR-WAKE-INTELLIGENT-ALARMS.md, PERMISSION_MATRIX.md, NFR-REQUIREMENTS.md, RISK_REGISTER.md (B-001, RSK-014, RSK-016), DN003_RECOMMENDATION.md, PHASE2_EXIT_GATE.md |
| **Assumptions** | Listed in §8. Deployment target, weak-linking of AlarmKit, and background-alarm behaviour are assumptions pending B-001 verification. |
| **Dependencies** | Xcode (macOS — not available on Windows workstation, RSK-014), iOS SDK, Swift, SwiftUI, SwiftData/Core Data, UserNotifications, BackgroundTasks, AlarmKit (iOS 26+, UNVERIFIED availability on device models), HealthKit, Core Motion, Keychain, LocalAuthentication, llama.cpp/whisper.cpp/TTS bindings (not downloaded) |
| **Risks** | B-001 (iOS AlarmKit verification — BLOCKED), RSK-014 (iOS build requires macOS/Xcode), RSK-016 (iOS AlarmKit behaviour unverified), RSK-001 (alarm reliability), RSK-015/RSK-023 (Urdu/Arabic STT/TTS) |
| **Acceptance criteria** | §22 |
| **References** | §23 |
| **Change history** | §24 |

---

## 1. Purpose

This document specifies the **native iOS architecture** for AURIVO Life Manager under approved decision DN-003 (Native Kotlin + Native Swift, UI not shared). It is a Phase 3 architecture-design document: it defines modules, responsibilities, contracts, data flow, and failure handling, but contains no implementation code, installs no SDKs (Xcode is not available on the Windows workstation — RSK-014), and downloads no models.

The iOS alarm design is governed by blocker **B-001** (iOS AlarmKit verification — BLOCKED): iOS AlarmKit availability, background alarm behaviour, and on-device STT/TTS language coverage (Urdu/Arabic) are **UNVERIFIED** and must be confirmed in a macOS/Xcode environment before any iOS alarm behaviour is claimed. Until then, the architecture uses a **platform abstraction** (`AlarmEngine` protocol) so an AlarmKit implementation can be substituted without changing the domain alarm model. **Local notifications are explicitly NOT equivalent to a native alarm** and are never presented as such.

---

## 2. Scope

**In scope:**
- Swift, SwiftUI, Swift concurrency (async/await, Actors)
- Persistence: SwiftData or Core Data; SQLite where justified
- Alarm subsystem: `AlarmEngine` platform abstraction, AlarmKit implementation (placeholder, UNVERIFIED), UserNotifications fallback, BackgroundTasks, repository, event processor, recovery coordinator
- Background execution restrictions (30 s app refresh, system-scheduled tasks, no guaranteed background wake)
- HealthKit, Core Motion, Core Location (optional, consent-controlled)
- Keychain, LocalAuthentication, encryption at rest
- Model runtime options: llama.cpp, whisper.cpp, Core ML suitability (UNVERIFIED), on-device TTS (language coverage UNVERIFIED for Urdu/Arabic)
- App lifecycle, background execution restrictions
- AlarmKit verification checklist (§21)

**Out of scope:**
- Android architecture (ARCH-03)
- Shared cross-platform business logic/core contracts
- UI design, screen layouts, design system
- Cloud sync protocol (OQ-003, open)
- Threat model (B-005, open)
- Any implementation code, SDK installation, model download, Xcode project creation, or Git commit

---

## 3. Version and status

- **Document version:** 1.0 (Phase 3 draft)
- **Document status:** PROPOSED — prepared as Phase 3 input. Ratification blocked until Phase 2 exit gate resolved and B-001 verified.
- **Swift:** Swift 6 concurrency mode (strict concurrency) — ASSUMED; to be confirmed by team capability (OQ-020)
- **SwiftUI:** latest stable at implementation time
- **Deployment target:** iOS 18 (ASSUMED — to be confirmed; AlarmKit requires iOS 26+, so AlarmKit would be weakly-linked and available only on iOS 26+ devices)
- **SwiftData:** iOS 17+; Core Data fallback for any lower deployment target — decision deferred

---

## 4. Related requirements

| Requirement | Relevance to this document |
|-------------|---------------------------|
| FR-WAKE-001/002 | One-time and repeating alarms via native OS alarm mechanism (AlarmKit where available) |
| FR-WAKE-004 | Smart wake-up windows (optional motion/health data) |
| FR-WAKE-005/006/007 | Personalised spoken alarms, name pronunciation, voice selection (TTS) |
| FR-WAKE-008 | Gradual volume (audio output via AVAudioPlayer/AVPlayer or TTS engine) |
| FR-WAKE-011–013 | Snooze, acknowledgement, escalation |
| FR-WAKE-014 | Persistent alarm states (local store) |
| FR-WAKE-015 | Emergency fallback notification |
| FR-WAKE-017 | Missed-alarm detection |
| FR-WAKE-018 | Alarm reliability diagnostics |
| FR-WAKE-019/020 | Time-zone and DST handling, travel-aware schedules |
| FR-WAKE-023 | Multi-device alarm coordination |
| FR-WAKE-024 | Permission monitoring and recovery guidance |
| NFR-REL-001–006 | Alarm reliability, reboot recovery, permission revocation, offline operation, AI-independent alarms |
| NFR-ACC-004 | Non-audio alarm alternatives (vibration/visual) |
| NFR-SEC-001/003 | Keychain, encryption at rest |

---

## 5. Related decisions

| Decision | Content | Status |
|----------|---------|--------|
| DN-003 | Native Kotlin (Android) + Native Swift (iOS); shared business logic and data contracts where practical; UI not shared | APPROVED (iOS AlarmKit conditions UNVERIFIED — owner approval condition 2) |
| DN-005 | Qwen2.5 (0.5B/1.5B/7B) + llama.cpp + whisper.cpp + Kokoro-82M | APPROVED (language coverage UNVERIFIED) |
| DN-004 | All AURIVO-controlled files on D: drive | APPROVED |

---

## 6. Assumptions

| # | Assumption | Type | Basis |
|---|------------|------|-------|
| A-01 | Deployment target iOS 18; AlarmKit (iOS 26+) weakly-linked, available only on iOS 26+ devices; older devices use UNCalendarNotificationTrigger fallback | ASSUMED | To be confirmed against device market data; B-001 |
| A-02 | `AlarmEngine` protocol abstraction allows AlarmKit substitution without changing the domain alarm model | PROPOSED | Architecture decision required by B-001 |
| A-03 | Local notifications (UNCalendarNotificationTrigger) are an acceptable degraded fallback on iOS < 26, with honest communication that they are NOT equivalent to a native alarm | PROPOSED | IOS_PLATFORM.md: notification delivery not guaranteed (M4) |
| A-04 | Background task execution is time-limited (≤30 s for BGAppRefreshTask) and system-scheduled; no app-controlled exact background wake on iOS < 26 | VERIFIED | IOS_PLATFORM.md (M6, M7) |
| A-05 | No iOS mechanism is documented as surviving device power-off | VERIFIED | IOS_PLATFORM.md §9 |
| A-06 | Keychain + LocalAuthentication are sufficient for key storage and app re-authentication | ASSUMED | Standard Apple platform capability |

---

## 7. Dependencies

| Dependency | Role | Status |
|------------|------|--------|
| Xcode + macOS SDK | iOS build | Not available on Windows workstation (RSK-014); remote Mac/CI strategy required |
| iOS SDK | Build platform | Not installed |
| Swift + Swift concurrency | Application language and async model | Not installed |
| SwiftUI | UI toolkit | Not installed |
| SwiftData (iOS 17+) / Core Data | Local structured persistence | Not installed |
| SQLite (via SQLite.swift or similar) | Where justified (e.g., full-text search over alarm history) | Not installed |
| UserNotifications | Local/remote notifications | Not installed |
| BackgroundTasks | BGAppRefreshTask / BGProcessingTask | Not installed |
| AlarmKit | Native alarm engine (iOS 26+) | UNVERIFIED — BLOCKED by B-001 |
| HealthKit | Health/fitness data | Not installed |
| Core Motion | Motion/activity | Not installed |
| Core Location | Optional time-zone/travel detection | Not installed |
| Keychain | Key/secret storage | Not installed |
| LocalAuthentication | Biometric app unlock | Not installed |
| CryptoKit / CommonCrypto | Encryption at rest support | Not installed |
| llama.cpp (SPM / Objective-C++ wrapper) | Offline LLM inference | Not downloaded; on-device behaviour UNVERIFIED |
| whisper.cpp (SPM) | Offline STT | Not downloaded; Urdu/Arabic coverage UNVERIFIED |
| TTS (AVSpeechSynthesizer or native engine) | Spoken alarms/reminders | Urdu/Arabic language coverage UNVERIFIED |

---

## 8. Risks

| Risk | Impact | Mitigation in this architecture |
|------|--------|---------------------------------|
| B-001: iOS AlarmKit behaviour unverified (Apple docs inaccessible; needs macOS/Xcode) | Critical | Platform abstraction (`AlarmEngine`) keeps domain model independent of AlarmKit; explicit verification checklist (§21); no behavioural claims until verified |
| RSK-014: iOS build requires macOS/Xcode, not on Windows workstation | Critical | Remote Mac / CI build strategy; do not claim iOS compatibility without actual macOS build verification |
| RSK-016: iOS AlarmKit availability/background behaviour/STT-TTS language coverage unverified | Critical | All AlarmKit-dependent design marked UNVERIFIED/BLOCKED; fallback to local notifications with honest degradation |
| RSK-001: Alarm reliability compromised by background restrictions | Critical | No guaranteed delivery claim; diagnostics + user guidance; fallback notifications |
| RSK-015/RSK-023: Urdu offline unsupported; Arabic vendor-claimed, unverified | Critical | TTS/STT language coverage marked UNVERIFIED; English-only path certain; Urdu/Arabic deferred or cloud fallback |

---

## 9. Platform baseline

### 9.1 Verified facts (developer.apple.com, accessed 2026-12-13; per IOS_PLATFORM.md)

| Topic | Verified finding |
|-------|------------------|
| AlarmKit availability | iOS 26.0.0+, iPadOS 26.0+, macCatalyst 26.0+ only. Not available on earlier iOS (M1). |
| AlarmKit capabilities | One-time alarms, repeating alarms (weekly via `Locale.Weekday`), timers/countdown with snooze; schedule/pause/resume/cancel via `AlarmManager`; presentation states `Alert`/`Countdown`/`Paused`; alert overrides Focus and silent mode; forwards to paired Apple Watch; widget extension expected for countdown presentation or system may dismiss alarms (M1, M2). |
| AlarmKit authorization | `AlarmManager.requestAuthorization()` returns `AuthorizationState`; `NSAlarmKitUsageDescription` Info.plist key required (missing/empty → cannot schedule); `authorizationState` readable; `authorizationUpdates` observable; denied authorization → alarm not scheduled and does not alert (M2, M3). |
| Alarm state observation | `alarmUpdates` async stream, including updates while app not running (M2). |
| UserNotifications | Local and remote notifications; delivery attempted timely but **not guaranteed** (M4). Authorization via `UNUserNotificationCenter.requestAuthorization(options:)`; statuses `.authorized`/`.provisional`/`.denied`/`.notDetermined` via `getNotificationSettings()`; provisional auth delivers quietly (M5). |
| BackgroundTasks | iOS 13+; `BGAppRefreshTask` up to 30 s; `BGProcessingTask` system-chosen time; system decides launch time, can terminate app; background pushes (`content-available`) rate-limited >3/hour (M6, M7). |
| `beginBackgroundTask` | Limited time to finish work on backgrounding; expiration handler required; app terminated if not ended (M7). |
| HealthKit | iOS 8+; `HKHealthStore`; user permission read/write; `HKCategoryTypeIdentifier.sleepAnalysis` exists (M9, M10). |
| Core Motion | Per-device availability must be checked (`CMMotionManager`); `NSMotionUsageDescription` required or service access crashes (M8). |
| Power-off | No app code executes while device powered off (IOS_PLATFORM.md §9). |

### 9.2 UNVERIFIED / BLOCKED (B-001) — must not be claimed

The following are **BLOCKED** pending B-001 verification in a macOS/Xcode environment. This document does not assert them:

- AlarmKit availability on specific iOS versions and device models beyond the iOS 26.0+ availability metadata
- AlarmKit API signatures and exact entitlement requirements beyond `NSAlarmKitUsageDescription`
- Alarm scheduling/cancellation limits
- Alarm presentation and audio behaviour on device (override of Focus/silent in practice)
- Background alarm behaviour (alarms while app suspended/terminated)
- Device restart behaviour for alarms
- AlarmKit permission revocation behaviour
- App Store restrictions for AlarmKit apps
- Accessibility behaviour of AlarmKit alarms
- Simulator limitations for AlarmKit
- On-device STT/TTS language coverage for Urdu and Arabic (Speech framework / AVSpeechSynthesizer)

---

## 10. Target versions and compatibility

| iOS version | Support approach |
|-------------|------------------|
| iOS 18 (deployment target, ASSUMED) | Full app support; alarms via local notifications fallback |
| iOS 26.0+ | AlarmKit available — weakly-linked, used via `AlarmEngine` abstraction (UNVERIFIED behaviour) |
| iOS < 26 | No AlarmKit; `UNCalendarNotificationTrigger` fallback; honest degradation notice (not equivalent to native alarm) |

**Compatibility rule:** AlarmKit symbols are weakly linked; availability checked at runtime (`#available(iOS 26, *)`). The domain alarm model never references AlarmKit types.

---

## 11. Technology stack

| Layer | Technology | Status |
|-------|-----------|--------|
| Language | Swift (Swift 6 strict concurrency, Actors) | PROPOSED |
| UI | SwiftUI | PROPOSED |
| DI | Manual / SwiftUI `@EnvironmentObject` or observation | ASSUMED |
| Persistence | SwiftData (iOS 17+) or Core Data | ASSUMED (decision deferred) |
| SQLite | Where justified (e.g., full-text search over alarm history) | ASSUMED |
| Notifications | UserNotifications framework | PROPOSED |
| Background | BackgroundTasks framework | PROPOSED |
| Alarms | AlarmKit (iOS 26+, weakly linked) behind `AlarmEngine` protocol | UNVERIFIED / BLOCKED (B-001) |
| Fallback alarms | `UNCalendarNotificationTrigger` | PROPOSED (degraded; not equivalent) |
| Health data | HealthKit | PROPOSED |
| Motion | Core Motion | PROPOSED |
| Location | Core Location (optional, consent-controlled) | PROPOSED |
| Keys/secrets | Keychain | PROPOSED |
| Biometrics | LocalAuthentication | PROPOSED |
| Crypto | CryptoKit / CommonCrypto | PROPOSED |
| Offline LLM | llama.cpp via SPM / Objective-C++ wrapper | UNVERIFIED (on-device behaviour) |
| Offline STT | whisper.cpp via SPM | UNVERIFIED (Urdu/Arabic coverage) |
| TTS | `AVSpeechSynthesizer` (system) or bundled engine | UNVERIFIED (Urdu/Arabic coverage) |

---

## 12. Layered architecture

### 12.1 Presentation layer (SwiftUI)

- Views are SwiftUI `View` structs with `NavigationStack`/`NavigationPath`.
- UI state held in `@MainActor` observables (ViewModel equivalents); Swift concurrency `async/await` for async work; Actors for shared mutable state (e.g., alarm event processor).
- RTL support for Urdu/Arabic (`UIView.userInterfaceLayoutDirection`, SwiftUI environment `.environment(\\layoutDirection, .rightToLeft)`) — NFR-ACC-006.
- Accessibility: VoiceOver labels, Dynamic Type, reduced motion — NFR-ACC-001 to 003.
- No business logic in views.

### 12.2 Domain layer

- Pure Swift, no Apple framework imports beyond Foundation where unavoidable.
- Use cases: `ScheduleAlarmUseCase`, `CancelAlarmUseCase`, `SnoozeAlarmUseCase`, `CheckAlarmAuthorizationUseCase`, `RecoverAlarmsUseCase`, `EvaluateMissedAlarmsUseCase`.
- Domain models: `Alarm`, `AlarmInstance`, `AlarmState` (the 13 states from ALARM_STATE_MODEL.md), `TimeZonePolicy`.
- State machine deterministic, independent of OS and AI.

### 12.3 Data layer

- **SwiftData** (iOS 17+) or **Core Data**: alarms, per-occurrence states, transition history with timestamps (FR-WAKE-014). Encrypted at rest via file protection + Keychain-wrapped key (NFR-SEC-001/003).
- **UserDefaults / App Storage**: non-sensitive preferences (tone, voice, language).
- **Keychain**: sensitive tokens/keys only.
- **SQLite** (via a Swift wrapper): only where justified, e.g., full-text search over alarm history (NFR-RES-003 storage discipline).
- Repository interfaces in domain; implementations map between domain models and persistence models.

### 12.4 Platform/OS adapters

Thin wrappers over Apple frameworks:
- `AlarmEngine` protocol (domain-facing alarm platform interface; implementations: `AlarmKitAlarmEngine` UNVERIFIED placeholder, `UserNotificationAlarmEngine` fallback)
- `UserNotificationsAdapter` — authorization, scheduling, delivery, settings
- `BackgroundTasksAdapter` — `BGTaskScheduler` registration
- `HealthKitAdapter` — `HKHealthStore`, availability, per-type authorization
- `CoreMotionAdapter` — availability checks, motion access
- `KeychainAdapter` — key/secret CRUD
- `BiometricAdapter` — `LAContext` evaluation
- `LocaleAdapter` — time-zone change observation (`NSSystemTimeZoneDidChangeNotification`)

---

## 13. Alarm subsystem (critical)

**No component claims guaranteed alarm delivery under all device conditions** (§13.11). On iOS, before iOS 26 there is no documented native exact-alarm API; local notifications are best-effort (delivery not guaranteed — M4).

### 13.1 Responsibility separation (platform-abstracted)

| Component | Responsibility | Touches OS APIs? | Persists state? |
|-----------|---------------|------------------|-----------------|
| **Alarm repository** | Domain CRUD; single source of truth; emits state changes | No | Yes (SwiftData/Core Data) |
| **Alarm scheduler** | Translates domain alarm → platform alarm request via `AlarmEngine`; decides AlarmKit vs fallback | No (delegates to adapter) | No |
| **AlarmEngine (protocol)** | Platform abstraction: `schedule(alarm:)`, `cancel(alarm:)`, `authorizationStatus()`, `requestAuthorization()` | Yes (behind protocol) | No |
| **AlarmKitAlarmEngine** (UNVERIFIED placeholder) | AlarmKit-backed implementation, iOS 26+ only | Yes | No |
| **UserNotificationAlarmEngine** | `UNCalendarNotificationTrigger`-based fallback | Yes | No |
| **Alarm receiver** | `UNUserNotificationCenterDelegate` callbacks (didReceive response); app-launch-from-notification handling | Yes | No |
| **Alarm event processor** | Runs the 13-state machine on delivery/dismiss/snooze events; dedupes; timestamps | No | Yes |
| **Recovery coordinator** | Background-refresh reschedule, time-zone change, app upgrade, launch-time reconciliation | No (delegates) | Yes |

**Rule:** The scheduler depends only on the `AlarmEngine` protocol. The domain alarm model contains no AlarmKit or UserNotifications types. Swapping the AlarmKit implementation for another native alarm mechanism requires no domain-model change (required by B-001).

### 13.2 Alarm protocol (design contract — signatures NOT invented)

The protocol below is an **illustrative design boundary only**. Actual AlarmKit method names, signatures, entitlements, and limits are UNVERIFIED and must not be implemented until B-001 is resolved. No code is committed to this contract.

```
protocol AlarmEngine {
    /// Request alarm authorization. Result: granted / denied / notDetermined.
    func requestAuthorization() async -> AlarmAuthorizationStatus
    /// Current authorization status.
    var authorizationStatus: AlarmAuthorizationStatus { get async }
    /// Schedule an alarm. Returns platform-specific alarm reference or error.
    func schedule(alarm: ScheduledAlarmRequest) async -> AlarmSchedulingResult
    /// Cancel a scheduled alarm by domain alarm ID.
    func cancel(alarmId: AlarmID) async
    /// Observe alarm state updates (including updates while app not running).
    var alarmUpdates: AsyncStream<AlarmUpdate> { get }
}
```

- `AlarmAuthorizationStatus`, `ScheduledAlarmRequest`, `AlarmSchedulingResult`, `AlarmUpdate` are **domain value types** — no Apple types leak into the domain layer.
- The concrete `AlarmKitAlarmEngine` maps these to AlarmKit types internally (mapping code UNVERIFIED, written after B-001).

### 13.3 Alarm repository

- `getAlarms() async -> [Alarm]`
- `save(_:)`, `delete(id:)`, `setEnabled(id:enabled:)`
- `recordTransition(instanceId:from:to:at:reason:)`
- Publisher/stream of state changes for SwiftUI (`AsyncStream` or `@Published`)

All transitions persisted with timestamps; survive app restart (local store); optionally sync across devices (FR-WAKE-023, OQ-003 open).

### 13.4 Alarm scheduler

1. Receives domain `Alarm`; checks `AlarmEngine.authorizationStatus()`.
2. If not authorized → returns `notAuthorized`; UI guides user to Settings (no scheduling attempted).
3. If authorized → delegates to `AlarmEngine.schedule(alarm:)` (AlarmKit on iOS 26+, or `UNCalendarNotificationTrigger` fallback on older iOS).
4. Stores trigger as wall-clock time + `TimeZone` identifier (not raw UTC only) so time-zone moves are explicit (FR-WAKE-019/020).
5. Repeating alarms: store recurrence (weekday mask + time + zone); compute next occurrence per zone rules.
6. Returns result (`scheduled` / `degradedFallback` / `notAuthorized`) so UI communicates the guarantee level honestly.

### 13.5 AlarmKit implementation (UNVERIFIED — placeholder only)

- Weakly linked; invoked only `#available(iOS 26, *)`.
- Maps domain request to AlarmKit scheduling; observes `alarmUpdates` stream.
- **Nothing about AlarmKit scheduling limits, presentation, audio behaviour, background behaviour, restart behaviour, or revocation is asserted in this document** (B-001). All such behaviour is UNVERIFIED.

### 13.6 UserNotifications fallback (NOT equivalent to native alarm)

- `UNCalendarNotificationTrigger` (calendar-based) for time-based alarms on iOS < 26 and as degraded fallback.
- **Explicitly NOT equivalent to a native alarm:** delivery is best-effort and not guaranteed (M4); does not override Focus/silent in the same way a native alarm would (UNVERIFIED whether AlarmKit does so reliably — B-001); no snooze/pause/resume semantics from the OS (must be rebuilt in-app).
- UI must label fallback alarms as "notification-based reminder — delivery not guaranteed" so users are never misled (FR-WAKE-018 diagnostics).

### 13.7 BackgroundTasks

- `BGAppRefreshTask` (≤30 s) and `BGProcessingTask` (system-chosen time) used only for: alarm-state reconciliation, lightweight sync, maintenance — **never** for guaranteed alarm delivery.
- Cannot demand a specific time; system may not run the task (M6, M7). Not an alarm substitute.

### 13.8 Alarm event processor

Runs the deterministic 13-state machine (ALARM_STATE_MODEL.md):

- `SCHEDULED → DELIVERED` on delivery event (notification response or AlarmKit alert update).
- `DELIVERED → ACKNOWLEDGED` / `SNOOZED` on user action; `SNOOZED → DELIVERED` after snooze; `SNOOZED → MISSED` after max count.
- `DELIVERED → MISSED` after escalation window without acknowledgement (FR-WAKE-017).
- Duplicate delivery protection: idempotency key per `(alarmId, occurrenceId, scheduledDate, fireDate)`; repeated deliveries of same key within dedup window ignored.
- Late delivery recorded; if beyond escalation window without acknowledgement → `MISSED` (reason: delayed delivery).
- All transitions persisted with timestamps.

### 13.9 Recovery coordinator

| Trigger | Detection | Recovery action |
|---------|-----------|-----------------|
| App launch | `application(_:didFinishLaunchingWithOptions:)` / Scene lifecycle | Reconcile persisted alarms vs platform schedule; reschedule missing active alarms |
| Background refresh | `BGAppRefreshTask` | Lightweight reschedule check (≤30 s; not guaranteed to run) |
| Time-zone change | `NSSystemTimeZoneDidChangeNotification` | Recompute trigger instants per home/local policy; reschedule |
| Authorization change | `AlarmEngine.authorizationStatus` / `authorizationUpdates` | On denied → `RECOVERY_REQUIRED`; on granted → reschedule |
| DST / manual time change | Zone-aware evaluation + system notifications | Adjust or clarify ambiguous times |
| Device restart | App relaunch after reboot | No documented alarm persistence across reboot (§9.1); reschedule from local store on launch; honest: nothing runs while off |

**No guarantee:** iOS has no documented alarm persistence across device restart equivalent to Android's `RECEIVE_BOOT_COMPLETED` (IOS_PLATFORM.md §9). Recovery happens on next app launch, not automatically at reboot.

### 13.10 Failure-mode handling

| Situation | Detection | App behaviour | Guarantee? |
|-----------|-----------|---------------|------------|
| AlarmKit authorization denied | `authorizationStatus == .denied` | No scheduling; guidance to Settings; fallback notifications only if notification auth granted | **No** |
| iOS < 26 (no AlarmKit) | `#available(iOS 26, *)` false | `UNCalendarNotificationTrigger` fallback; degradation notice | **No** — delivery not guaranteed (M4) |
| Background/suspended at fire time | OS-dependent (UNVERIFIED — B-001) | Delegate to platform; event processor reconciles on next launch | **UNVERIFIED** |
| Device restart | App relaunch | Reschedule from local store; states restored | **No** — nothing documented as surviving restart |
| Time-zone change | `NSSystemTimeZoneDidChangeNotification` | Recompute per policy; user clarifies ambiguous times | Best-effort |
| DST transition | Zone rules evaluation | Shift/clarify per zone rules | Depends on zone database |
| Duplicate delivery | Idempotency key | Ignore repeats within dedup window | Prevents double-alert |
| Missed delivery | Escalation timeout | `MISSED` → escalation → emergency fallback | Escalation itself relies on delivery |
| Process termination | System terminates app | State restored from store on next launch | **No** guarantee during termination |

**Explicit statement:** AURIVO does not guarantee alarm delivery on iOS under all conditions. Before iOS 26 there is no native exact-alarm API; even on iOS 26+, AlarmKit behaviour (background, restart, revocation) is UNVERIFIED (B-001). Local notifications are best-effort and not a native-alarm equivalent. Users are informed of the actual guarantee level for every alarm (FR-WAKE-018).

---

## 14. Persistence (SwiftData vs Core Data vs SQLite)

| Option | Availability | Fit | Decision |
|--------|--------------|-----|----------|
| SwiftData | iOS 17+ | Modern, Swift-native, good for alarm graphs | ASSUMED primary if deployment target ≥17 |
| Core Data | iOS 8+ | Mature; required if deployment target < 17 | ASSUMED fallback |
| SQLite (wrapped) | All iOS versions | Justified only where full-text search or shared schema with Android is needed | ASSUMED secondary (alarm history search) |

**Encryption at rest (NFR-SEC-001/003):** file protection (`CompleteUntilFirstUserAuthentication` or `Complete`) + Keychain-wrapped encryption key for the store. Key never in plaintext (UserDefaults/plist).

**Alarm state persistence:** all 13 states with timestamps survive app restart; sync optional (FR-WAKE-023, OQ-003 open).

---

## 15. Background execution restrictions

| Mechanism | Limit | AURIVO use |
|-----------|-------|------------|
| `BGAppRefreshTask` | Up to 30 s; system-chosen time; may not run | Alarm-state reconciliation, lightweight checks only |
| `BGProcessingTask` | System-chosen (e.g., overnight charging); minutes | Maintenance, model integrity checks |
| `beginBackgroundTask(expirationHandler:)` | Limited time; app terminated if handler not called | Finishing urgent work on backgrounding |
| Background push (`content-available`) | Up to 30 s; >3/hr rate-limited | Optional cloud-triggered sync (not for alarms) |
| Arbitrary background execution | Not permitted; system suspends/terminates | Not used |

Consequence: **alarms cannot be guaranteed to fire while the app is suspended or terminated on iOS** before platform verification (B-001). The architecture accepts this and communicates it honestly rather than inventing a background-wake mechanism.

---

## 16. Sensors and health

| Framework | Purpose | Consent | Status |
|-----------|---------|---------|--------|
| HealthKit | Sleep analysis (`HKCategoryTypeIdentifier.sleepAnalysis`), steps, heart rate for smart wake/behaviour (optional) | User permission via `HKHealthStore`; revocable anytime | PROPOSED (iOS 8+) |
| Core Motion | Motion/activity for behaviour learning (optional) | `NSMotionUsageDescription`; per-device availability check | PROPOSED |
| Core Location | Optional automatic time-zone/travel detection | `NSLocationWhenInUseUsageDescription` / `Always` (consent-controlled); manual fallback | PROPOSED |

All sensor/health features are optional and consent-controlled; denial → graceful degradation (PERMISSION_MATRIX.md).

---

## 17. Security

### 17.1 Keychain (NFR-SEC-001/003)
- Encryption keys and sensitive tokens stored in Keychain (accessible only when device unlocked, where appropriate).
- Never stored in UserDefaults, plist, or plaintext.

### 17.2 LocalAuthentication
- `LAContext` biometric evaluation (Face ID / Touch ID / opt-in) for app unlock and re-authentication before sensitive operations (child health data, alarm-critical settings).
- Fallback to device passcode; biometric unavailable → passcode-only path.

### 17.3 Encryption at rest
- Local store file-protection class + Keychain-wrapped key.
- Downloaded AI models integrity-verified (checksum/signature) before loading (NFR-SEC-006 — model lifecycle open, B-006).

### 17.4 Encryption in transit (NFR-SEC-002)
- TLS 1.2+ for any optional cloud traffic; certificate validation; no cleartext personal data.

---

## 18. Model runtime options (UNVERIFIED on-device behaviour)

| Component | Option | Notes |
|-----------|--------|-------|
| LLM inference | llama.cpp via SPM / Objective-C++ C binding | Cross-platform with Android; GGUF quantisations; memory/latency on-device UNVERIFIED |
| STT | whisper.cpp via SPM | Core ML ANE offload claimed by project (UNVERIFIED for AURIVO); Arabic/Urdu quality UNVERIFIED |
| Core ML suitability | Core ML / ANE | UNVERIFIED — suitability for llama.cpp/whisper.cpp models not confirmed; may be considered for iOS-only acceleration |
| TTS | `AVSpeechSynthesizer` (system voices) | On-device; language/voice coverage for Urdu/Arabic UNVERIFIED; Kokoro-82M bundled option UNVERIFIED on iOS |

No model files are downloaded in this phase. All language-quality claims for Urdu/Arabic are UNVERIFIED (B-003/B-002, RSK-015/RSK-023).

---

## 19. App lifecycle

| State | Behaviour |
|-------|-----------|
| Foreground | Full UI; alarm event processor active |
| Background | Limited time (`beginBackgroundTask`); system may suspend/terminate at any time; work must be resumable (M7) |
| Suspended | No code execution; alarms/notifications handled by OS |
| Terminated (not running) | Relaunched by user or by notification response; state restored from local store |
| Device restart | No documented automatic alarm restoration; reschedule from store on next launch |

Alarms never depend on the AI model (NFR-REL-006); model crashes do not affect alarm delivery.

---

## 20. Non-audio alarm alternatives (NFR-ACC-004)

Critical alarms offer vibration and visual alternatives to audio. On iOS: notification sound + haptics + alert UI; flashlight/camera-torch control is not a public notification API — any visual flashing must use standard notification alert behaviour; custom flashing requires careful review (UNVERIFIED — do not claim torch-based alerting).

---

## 21. AlarmKit verification checklist (CRITICAL — B-001)

This checklist must be completed in an actual macOS/Xcode environment before any iOS AlarmKit behaviour is claimed or implemented. Until every row is resolved, the `AlarmKitAlarmEngine` remains an **unverified placeholder** behind the `AlarmEngine` protocol, and the domain model never depends on AlarmKit.

| # | Checklist item | Required evidence | Source to verify | Status |
|---|----------------|-------------------|------------------|--------|
| V-01 | Xcode version | Installed Xcode version supports target iOS SDK | Xcode → About Xcode | UNVERIFIED (no macOS available — RSK-014) |
| V-02 | macOS version | Host macOS version supports the Xcode/SDK combination | `sw_vers` | UNVERIFIED |
| V-03 | iOS version support | Minimum iOS version on which AlarmKit runs; deployment target decision | AlarmKit availability docs | UNVERIFIED / BLOCKED (B-001) |
| V-04 | Required SDK | iOS SDK containing AlarmKit framework | Xcode SDK list | UNVERIFIED |
| V-05 | Entitlements | All entitlements required for AlarmKit (beyond `NSAlarmKitUsageDescription`) | Xcode Signing & Capabilities; AlarmKit docs | UNVERIFIED |
| V-06 | Capabilities | Required Xcode capabilities (background modes, etc.) | Xcode project settings | UNVERIFIED |
| V-07 | User authorisation | `requestAuthorization()` behaviour; `NSAlarmKitUsageDescription` requirement; prompt timing; settings deep-link | AlarmKit docs + device test | UNVERIFIED / BLOCKED (B-001) |
| V-08 | Scheduling / cancellation | AlarmKit schedule/cancel API; limits (number of alarms, cadence); repeating alarm support | AlarmKit docs + device test | UNVERIFIED / BLOCKED (B-001) |
| V-09 | Repeating alarms | Weekly cadence behaviour; DST handling by AlarmKit | Device test across DST boundary | UNVERIFIED |
| V-10 | Alarm presentation | Alert/Countdown/Paused states; full-screen behaviour; override of Focus/silent in practice | Device test | UNVERIFIED / BLOCKED (B-001) |
| V-11 | Audio behaviour | Alarm sound playback; mute switch interaction; volume behaviour | Device test | UNVERIFIED / BLOCKED (B-001) |
| V-12 | Background behaviour | Alarms while app suspended/terminated; background launch | Device test | UNVERIFIED / BLOCKED (B-001) |
| V-13 | Device restart | Alarm persistence/behaviour after device reboot | Device test | UNVERIFIED / BLOCKED (B-001) |
| V-14 | Permission revocation | Behaviour when alarm authorization revoked; re-grant flow | Device test | UNVERIFIED / BLOCKED (B-001) |
| V-15 | App Store restrictions | Any App Store review constraints for AlarmKit apps | App Store Review Guidelines | UNVERIFIED |
| V-16 | Accessibility | VoiceOver, Dynamic Type, reduced motion for alarm UI | Device test | UNVERIFIED |
| V-17 | Testing / simulator limitations | AlarmKit support in simulator; differences vs device | Simulator test | UNVERIFIED |

**Decision gate:** Until V-03 through V-14 are verified, the iOS build ships `UserNotificationAlarmEngine` only, with an explicit UI notice that alarm delivery is notification-based and not guaranteed. AlarmKit integration is deferred to post-verification.

---

## 22. Acceptance criteria

| ID | Criterion |
|----|-----------|
| ARCH-AC-01 | Domain alarm model (`Alarm`, `AlarmInstance`, 13-state machine) contains no Apple framework types; depends only on the `AlarmEngine` protocol. |
| ARCH-AC-02 | `AlarmEngine` protocol allows AlarmKit implementation substitution without changing any domain model or use case (B-001 requirement). |
| ARCH-AC-03 | No AlarmKit API signature, entitlement, device-support, permission, scheduling-limit, presentation, audio, background, restart, revocation, App Store, accessibility, or simulator claim appears in this document unless marked VERIFIED from developer.apple.com (2026-12-13). |
| ARCH-AC-04 | All AlarmKit behavioural items are marked UNVERIFIED/BLOCKED (B-001) and listed in the verification checklist (§21). |
| ARCH-AC-05 | Local notifications (`UNCalendarNotificationTrigger`) are explicitly labelled as NOT equivalent to a native alarm; UI communicates degraded guarantee on iOS < 26. |
| ARCH-AC-06 | Background tasks are used only for reconciliation/maintenance (≤30 s, system-scheduled); never for guaranteed alarm delivery. |
| ARCH-AC-07 | Authorization-denied path: no scheduling attempted; user guided to Settings; fallback notifications only with separate notification authorization. |
| ARCH-AC-08 | Time-zone change, DST, manual time change handled by recovery coordinator with user-facing policy where ambiguous. |
| ARCH-AC-09 | Duplicate delivery prevented via idempotency key per `(alarmId, occurrenceId, scheduledDate, fireDate)`. |
| ARCH-AC-10 | All persistence encrypted at rest (Keychain-wrapped key + file protection). |
| ARCH-AC-11 | No claim of guaranteed alarm delivery under all iOS conditions; every failure mode lists conditional or no guarantee. |
| ARCH-AC-12 | Model runtime options (llama.cpp, whisper.cpp, Core ML, TTS) marked UNVERIFIED for on-device behaviour and Urdu/Arabic coverage. |

---

## 23. References

1. IOS_PLATFORM.md — `D:\AURIVO\docs\09-mobile-platform-architecture\IOS_PLATFORM.md` (verified iOS facts, developer.apple.com, 2026-12-13)
2. ALARM_STATE_MODEL.md — `D:\AURIVO\docs\06-functional-requirements\ALARM_STATE_MODEL.md`
3. FR-WAKE-INTELLIGENT-ALARMS.md — `D:\AURIVO\docs\06-functional-requirements\FR-WAKE-INTELLIGENT-ALARMS.md`
4. PERMISSION_MATRIX.md — `D:\AURIVO\docs\06-functional-requirements\PERMISSION_MATRIX.md`
5. NFR-REQUIREMENTS.md — `D:\AURIVO\docs\07-non-functional-requirements\NFR-REQUIREMENTS.md`
6. DECISION_LOG.md — DN-003, DN-004, DN-005
7. PHASE2_EXIT_GATE.md — blocker B-001
8. RISK_REGISTER.md — B-001, RSK-014, RSK-016, RSK-001
9. AI_MODEL_SELECTION_RECOMMENDATION.md — llama.cpp / whisper.cpp / Kokoro-82M stack
10. SPEECH_TECHNOLOGY_EVALUATION.md — STT/TTS evaluation (Urdu/Arabic unverified)
11. developer.apple.com — AlarmKit, UserNotifications, BackgroundTasks, HealthKit, Core Motion, LocalAuthentication (accessed 2026-12-13; doc-based findings only, behaviour not verified per B-001)

---

## 24. Change history

| Version | Date | Author | Change |
|---------|------|--------|--------|
| 1.0 | 2026-12-13 | Platform Architecture Lead — iOS | Initial Phase 3 draft. Architecture design only; no implementation. AlarmKit items BLOCKED (B-001) pending macOS/Xcode verification. Status PROPOSED pending Phase 2 exit gate resolution. |

---

**End of ARCH-04 — iOS Architecture.** This document is a design specification only. No code, SDKs, models, Xcode projects, or commits are associated with it. iOS AlarmKit behaviour claims are blocked by B-001 until verified in an actual macOS/Xcode environment.