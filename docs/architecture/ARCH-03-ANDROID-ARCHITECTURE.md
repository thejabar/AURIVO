# ARCH-03 — Android Architecture

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**Module:** Platform — Android (Aurivo Wake, Aurivo Local AI, Aurivo Daily, Aurivo Patterns)  
**Document ID:** ARCH-03  
**Version:** 1.0 (Phase 3 draft — architecture design only)  
**Status:** PROPOSED (design only, no implementation; ratification pending Phase 2 exit gate resolution)  
**Owner:** Platform Architecture Lead — Android  
**Phase:** 3 (Architecture Design Only — NO implementation, NO SDK installs, NO model downloads, NO Git commits)  
**Date:** 2026-12-13  
**Repository:** D:\AURIVO (branch: master)  
**Related decisions:** DN-003 (APPROVED — Native Kotlin + Native Swift), DN-005 (APPROVED — AI stack), DN-004 (APPROVED — dev infrastructure)

---

## Document control (WP-3.28)

| Field | Value |
|-------|-------|
| **Purpose** | Define the native Android architecture for AURIVO: Kotlin, Jetpack Compose, architecture components, alarm subsystem, persistence, background execution, notifications, Health Connect, security, and the JNI boundary to llama.cpp / whisper.cpp / TTS. |
| **Scope** | Android application layer only. Covers alarm reliability design, all platform integrations, version compatibility, and the JNI integration boundary. Does NOT cover iOS (see ARCH-04), shared business logic contracts (see shared-core design, TBD), or UI design details. |
| **Status** | PROPOSED overall. Individual findings are marked VERIFIED (official Android documentation, developer.android.com, accessed 2026-12-13), ASSUMED (engineering inference), or UNVERIFIED (not confirmed). No platform capability is invented. |
| **Version** | 1.0 |
| **Owner** | Platform Architecture Lead — Android |
| **Related requirements** | FR-WAKE-001 through FR-WAKE-024; NFR-REL-001–006; NFR-PERF-001–005; NFR-RES-001–003; NFR-SEC-001–006; NFR-PRIV-001–005; NFR-ACC-001–006 |
| **Related decisions** | DN-003 (native Kotlin Android), DN-005 (llama.cpp / whisper.cpp / Kokoro-82M AI stack), DN-004 (D: drive SDK layout) |
| **Related documents** | ANDROID_PLATFORM.md (verified platform facts), ALARM_STATE_MODEL.md (13-state machine), PERMISSION_MATRIX.md, NFR-REQUIREMENTS.md, RISK_REGISTER.md (RSK-001, RSK-006, RSK-011, RSK-016, RSK-017), DN003_RECOMMENDATION.md |
| **Assumptions** | Listed in §8. OEM restrictions, battery-saver impact on exact alarms, and background-process killing are engineering assumptions, not documented Android facts. |
| **Dependencies** | Android SDK (compileSdk 36 / Android 16 target), Jetpack libraries (Compose, Room, DataStore, WorkManager, Health Connect, Biometric, Security/crypto), llama.cpp / whisper.cpp / TTS native binaries (not downloaded in this phase) |
| **Risks** | RSK-001 (alarm reliability), RSK-006 (cross-platform alarm compromise — mitigated by native Android), RSK-011 (env vars — AURIVO env on D: only, never UBOS), RSK-016 (iOS verification — out of scope for this doc), RSK-017 (USE_EXACT_ALARM Play policy), RSK-004 (model RAM on low-end) |
| **Acceptance criteria** | §22 |
| **References** | §23 |
| **Change history** | §24 |

---

## 1. Purpose

This document specifies the **native Android architecture** for AURIVO Life Manager under approved decision DN-003 (Native Kotlin + Native Swift, UI not shared). It is a Phase 3 architecture-design document: it defines modules, responsibilities, contracts, data flow, and failure handling, but contains no implementation code, installs no SDKs, and downloads no models.

The Android alarm engine is the most reliability-critical part of the application (NFR-REL-001/002, RSK-001). Alarms are triggered by the native OS (Android AlarmManager exact alarms), never by an AI model (NFR-REL-006). This document therefore devotes its largest section to the alarm subsystem and its failure handling.

All Android claims in this document are sourced from developer.android.com (accessed 2026-12-13) and are marked VERIFIED, ASSUMED, or UNVERIFIED accordingly, matching the evidence standard of ANDROID_PLATFORM.md.

---

## 2. Scope

**In scope:**
- Android tech stack: Kotlin, Jetpack Compose, Android Architecture Components (ViewModel, Flow, Coroutines), Room/SQLite, DataStore, WorkManager, AlarmManager
- Alarm subsystem: repository, scheduler, OS adapter, receiver, execution service, event processor, recovery coordinator
- Failure handling: permission revocation, reboot, app update, time-zone change, DST, manual time change, duplicate delivery, delayed delivery, process termination, battery restrictions, missed delivery
- Notifications: channels, importance levels, foreground services (only where justified)
- Health Connect integration
- Permissions, Android Keystore, biometric authentication, encryption at rest
- JNI integration boundary: llama.cpp, whisper.cpp, TTS (design only — no JNI implementation in this phase)
- App lifecycle, process death, device reboot, Doze mode, battery optimisation, OEM restrictions
- Android version compatibility (minSdk/targetSdk)

**Out of scope:**
- iOS architecture (ARCH-04)
- Shared cross-platform business logic/core contracts (to be specified separately under DN-003 "shared business logic and data contracts where practical")
- UI design, screen layouts, design system
- Cloud sync protocol (OQ-003, open)
- Threat model (B-005, open)
- Any implementation code, SDK installation, model download, or Git commit

---

## 3. Version and status

- **Document version:** 1.0 (Phase 3 draft)
- **Document status:** PROPOSED — prepared as Phase 3 input. Ratification is blocked until the Phase 2 exit gate (BLOCKED on B-001 through B-008 per PHASE2_EXIT_GATE.md) is resolved.
- **Kotlin:** 2.x (coroutines + Flow)
- **minSdk:** 24 (Android 7.0, Nougat) — ASSUMED; to be confirmed against device market data
- **targetSdk / compileSdk:** 36 (Android 16)
- **Jetpack Compose:** latest stable BOM at implementation time
- **WorkManager:** 2.9.x or later stable
- **Room:** latest stable
- **Health Connect Jetpack SDK:** 1.1.0 stable or later (VERIFIED: 1.1.0 stable per ANDROID_PLATFORM.md §7)

---

## 4. Related requirements

| Requirement | Relevance to this document |
|-------------|---------------------------|
| FR-WAKE-001 | One-time alarms via native OS |
| FR-WAKE-002 | Repeating alarms |
| FR-WAKE-004 | Smart wake-up windows (behaviour data optional) |
| FR-WAKE-005/006/007 | Personalised spoken alarms, name pronunciation, voice selection (TTS integration) |
| FR-WAKE-008 | Gradual volume (audio output) |
| FR-WAKE-011–013 | Snooze, acknowledgement, escalation |
| FR-WAKE-014 | Persistent alarm states (Room) |
| FR-WAKE-015 | Emergency fallback notification |
| FR-WAKE-017 | Missed-alarm detection |
| FR-WAKE-018 | Alarm reliability diagnostics |
| FR-WAKE-019/020 | Time-zone and DST handling, travel-aware schedules |
| FR-WAKE-023 | Multi-device alarm coordination |
| FR-WAKE-024 | Permission monitoring and recovery guidance |
| NFR-REL-001–006 | Alarm scheduling/delivery reliability, reboot recovery, permission revocation detection, offline operation, AI-independent alarms |
| NFR-SEC-001/003/006 | Encryption at rest, Keystore, secure model loading |
| NFR-ACC-004 | Non-audio alarm alternatives (vibration/visual) |

---

## 5. Related decisions

| Decision | Content | Status |
|----------|---------|--------|
| DN-003 | Native Kotlin (Android) + Native Swift (iOS); shared business logic and data contracts where practical; UI not shared | APPROVED |
| DN-005 | Qwen2.5 (0.5B/1.5B/7B) + llama.cpp + whisper.cpp + Kokoro-82M; all permissive licences | APPROVED |
| DN-004 | All AURIVO-controlled files on D: drive; SDK roots under D:\AURIVO\sdk\ | APPROVED |

---

## 6. Assumptions

| # | Assumption | Type | Basis |
|---|------------|------|-------|
| A-01 | minSdk 24 is acceptable; exact-alarm features are gated behind API 31+ runtime checks | ASSUMED | Product decision pending device-market data |
| A-02 | OEM vendors (Samsung, Xiaomi, OnePlus, OPPO, vivo, etc.) apply aggressive background killing and custom battery optimisation that can prevent alarm delivery even with all official permissions granted | ENGINEERING ASSUMPTION | Not documented on developer.android.com (ANDROID_PLATFORM.md §12) |
| A-03 | `setExactAndAllowWhileIdle` / `setAlarmClock` alarms fire during Doze, subject to the ~once-per-9-minute-per-app quota | VERIFIED | developer.android.com Doze guide (A5) |
| A-04 | A foreground service is justified only for the duration of alarm alert presentation (ringing/TTS/vibration), not for ongoing background work | ASSUMED | Platform behaviour + NFR-REL-006 |
| A-05 | `USE_EXACT_ALARM` (API 33+) remains auto-granted but Play-policy-limited; AURIVO designs for `SCHEDULE_EXACT_ALARM` as the primary path | VERIFIED (behaviour) + ASSUMED (policy longevity) | developer.android.com (A2); RSK-017 |
| A-06 | Re-registering all active persisted alarms on first launch after an app update is safe (re-setting an existing AlarmManager alarm replaces it) | ASSUMED | Standard AlarmManager semantics |
| A-07 | EncryptedSharedPreferences / Android Keystore are sufficient for encryption-at-rest key storage (NFR-SEC-001/003) | VERIFIED (platform capability) | Android Security library / Keystore |

---

## 7. Dependencies

| Dependency | Role | Status |
|------------|------|--------|
| Android SDK (compileSdk 36, build-tools) | Build platform | Not installed (DN-004: D:\AURIVO\sdk\android\) |
| Java JDK | Gradle/Kotlin compilation | Not installed |
| Kotlin + Coroutines + Flow | Application language and async model | Not installed |
| Jetpack Compose BOM | UI toolkit | Not installed |
| AndroidX Activity/Fragment/ViewModel | Architecture components | Not installed |
| Room + SQLite | Local structured persistence | Not installed |
| DataStore (Preferences + Proto) | Settings and small structured state | Not installed |
| WorkManager | Deferrable/persistent background work | Not installed |
| Health Connect Jetpack SDK | Health/fitness data read/write | Not installed |
| androidx.biometric | Biometric authentication | Not installed |
| androidx.security.crypto (EncryptedSharedPreferences) | Encryption at rest | Not installed |
| Hilt (DI) | Dependency injection | ASSUMED choice |
| llama.cpp native library (.so) | Offline LLM inference via JNI | Not downloaded (design only) |
| whisper.cpp native library (.so) | Offline STT via JNI | Not downloaded (design only) |
| TTS engine native binaries (Kokoro-82M via ONNX/sherpa-onnx or platform TextToSpeech) | Offline/on-device TTS | Not downloaded (design only) |

---

## 8. Risks

| Risk | Impact | Mitigation in this architecture |
|------|--------|---------------------------------|
| RSK-001: Alarm reliability compromised by OEM background restrictions | Critical | Native AlarmManager exact alarms; alarm reliability diagnostics (FR-WAKE-018); permission monitoring (FR-WAKE-024); honest "no guarantee" communication |
| RSK-006: Cross-platform framework sacrifices alarm reliability | Critical | Mitigated by DN-003 — direct native AlarmManager access, no abstraction between scheduler and OS |
| RSK-007: AI unavailability causes missed critical alarm | Critical | Alarm scheduler independent of AI; AI never on alarm critical path (NFR-REL-006) |
| RSK-011: Env var conflict with UBOS | High | All AURIVO env vars (ANDROID_HOME, GRADLE_USER_HOME, etc.) process/user-scoped; never modify UBOS (DN-004) |
| RSK-017: `USE_EXACT_ALARM` Play policy restricts use case | High | Primary path = `SCHEDULE_EXACT_ALARM`; fallback to inexact alarms; user-education flow |
| RSK-004: Model RAM pressure on low-end devices | High | Model selection by tier (DN-005); load/unload on demand (§19) |

---

## 9. Platform baseline — verified facts (developer.android.com, 2026-12-13)

The following are treated as VERIFIED platform facts and constrain the design:

1. **Exact alarms** (`setExact`, `setExactAndAllowWhileIdle`, `setAlarmClock`) require `SCHEDULE_EXACT_ALARM` for apps targeting API 31+ unless exempt from battery restrictions (VERIFIED).
2. `SCHEDULE_EXACT_ALARM` is **user-grantable and revocable**. Revocation cancels **all** exact alarms and **stops the app**. `canScheduleExactAlarms()` must be checked before scheduling (VERIFIED).
3. `USE_EXACT_ALARM` (API 33+) is auto-granted, not user-revocable, limited to specific use cases, Play-policy-limited (VERIFIED).
4. All alarms are **cleared when the device is powered off and rebooted**; `RECEIVE_BOOT_COMPLETED` + manifest `BroadcastReceiver` required to reschedule (VERIFIED).
5. Doze defers standard/inexact alarms; only `setAlarmClock`, `setAndAllowWhileIdle`, and `setExactAndAllowWhileIdle` can fire during Doze, rate-limited ~once per 9 minutes per app (VERIFIED).
6. `setWindow` minimum window on API 31+ is 10 minutes; sub-10-minute windows are typically clipped to 600,000 ms (VERIFIED).
7. `POST_NOTIFICATIONS` runtime permission required API 33+; new installs have notifications off by default (VERIFIED).
8. `RECEIVE_BOOT_COMPLETED` is an install-time normal permission (VERIFIED).
9. Android 14+: every foreground service must declare a matching foreground service type. Android 15+: `dataSync`/`mediaProcessing` FGS limited to 6h/24h; `BOOT_COMPLETED` receivers may not launch several FGS types (VERIFIED).
10. WorkManager persists across reboots but does **not** run during Doze (VERIFIED).
11. Android's built-in `SpeechRecognizer` is network-backed; `createOnDeviceSpeechRecognizer`/`isOnDeviceRecognitionAvailable` are deprecated — offline STT cannot rely on platform APIs (VERIFIED).

---

## 10. Target versions and compatibility

| API level | Android version | Notes |
|-----------|----------------|-------|
| 24 | Android 7.0 (Nougat) | minSdk (ASSUMED). Core app functionality. Exact alarms available but not permission-gated until API 31. |
| 28 | Android 9 (Pie) | Health Connect compatible from SDK 28 (VERIFIED); `FOREGROUND_SERVICE` permission required (API 28+) |
| 31 | Android 12 (S) | `SCHEDULE_EXACT_ALARM` required for exact alarms; `setWindow` min 10 min; inexact alarms deferred in Doze |
| 33 | Android 13 (T) | `POST_NOTIFICATIONS` runtime permission; `USE_EXACT_ALARM` available |
| 34 | Android 14 (U) | Foreground service types required for every FGS; background activity launch restrictions |
| 35 | Android 15 (V) | FGS time limits (6h/24h for dataSync/mediaProcessing); BOOT_COMPLETED receivers blocked from launching most FGS types; DND global-state changes no longer allowed by apps |
| 36 | Android 16 | targetSdk/compileSdk; granular health permissions replace BODY_SENSORS (VERIFIED: ANDROID_PLATFORM.md §11) |

**Compatibility rule:** Features are feature-detected at runtime (`canScheduleExactAlarms()`, `Build.VERSION.SDK_INT`, Health Connect availability check). No API above minSdk is called unconditionally. Exact-alarm and Health Connect code paths are gated behind version checks.

---

## 11. Technology stack

| Layer | Technology | Status |
|-------|-----------|--------|
| Language | Kotlin (coroutines, Flow) | PROPOSED |
| UI | Jetpack Compose (Material 3), Compose Navigation | PROPOSED |
| Architecture | ViewModel, UI state as Flow/StateFlow, unidirectional data flow | PROPOSED |
| DI | Hilt | ASSUMED |
| Local DB | Room (SQLite) + encrypted via SQLCipher or Room cipher delegate | PROPOSED (encryption per NFR-SEC-001) |
| Settings / small state | DataStore Preferences (non-sensitive), EncryptedSharedPreferences / Proto DataStore (sensitive) | PROPOSED |
| Background work | WorkManager (expedited + deferrable + periodic) | PROPOSED |
| Alarms | AlarmManager (exact + inexact) + manifest BroadcastReceiver | PROPOSED |
| Notifications | NotificationManager channels (importance HIGH for alarms) | PROPOSED |
| Health data | Health Connect Jetpack SDK | PROPOSED |
| Biometrics | androidx.biometric (BiometricPrompt) | PROPOSED |
| Crypto / keys | Android Keystore + androidx.security.crypto | PROPOSED |
| Offline AI | llama.cpp (.so via JNI) — design only | UNVERIFIED (integration) |
| Offline STT | whisper.cpp (.so via JNI) — design only | UNVERIFIED (integration) |
| TTS | Platform TextToSpeech OR Kokoro-82M native via JNI — to be decided | UNVERIFIED |

---

## 12. Layered architecture

### 12.1 Presentation layer (Jetpack Compose)

- Screens are Compose `@Composable` functions navigated via Compose Navigation.
- UI state is exposed as `StateFlow` from ViewModels; ViewModels depend only on domain use cases.
- RTL support for Urdu/Arabic (`layoutDirection` per locale) — NFR-ACC-006.
- Accessibility: TalkBack labels, large text scaling, reduced motion — NFR-ACC-001 to 003.
- No business logic in Composable functions.

### 12.2 Domain layer

- Pure Kotlin (no Android SDK dependencies except platform-independent types).
- Use cases: `ScheduleAlarmUseCase`, `CancelAlarmUseCase`, `SnoozeAlarmUseCase`, `CheckAlarmPermissionUseCase`, `RecoverAlarmsAfterRebootUseCase`, `EvaluateMissedAlarmsUseCase`.
- Domain models: `Alarm`, `AlarmInstance`, `AlarmState` (the 13 states from ALARM_STATE_MODEL.md), `TimeZonePolicy` (home vs local for travel).
- State machine transitions are deterministic and independent of OS and AI.

### 12.3 Data layer

- **Room** (`AlarmDao`, `AlarmInstanceDao`, `StateTransitionDao`): persists alarms, per-occurrence states, and transition history with timestamps (FR-WAKE-014). Database encrypted at rest (NFR-SEC-001).
- **DataStore**: user preferences (tone, voice, language, gradual volume, snooze defaults).
- **EncryptedSharedPreferences**: sensitive tokens/keys only; never alarm schedules (schedules are not secrets but integrity matters).
- Repository interfaces in domain; implementations in data module map between domain models and Room entities.

### 12.4 Platform/OS adapters

Thin, testable wrappers over Android framework APIs:
- `OsAlarmAdapter` — AlarmManager, PendingIntent, permission checks, settings intents.
- `OsNotificationAdapter` — NotificationManager channels, posting, cancellation.
- `OsPowerAdapter` — Doze/battery-optimisation checks (`PowerManager.isIgnoringBatteryOptimizations`).
- `OsTimeAdapter` — time-zone change broadcasts, clock checks.
- `OsHealthAdapter` — Health Connect availability + per-type permissions.
- `OsKeystoreAdapter` — key generation/storage/retrieval.
- `OsBiometricAdapter` — BiometricPrompt invocation.

Adapters return platform-primitive results; domain layer never imports `android.*`.

---

## 13. Alarm subsystem (critical)

This section defines the alarm subsystem in detail. **No component claims guaranteed alarm delivery under all device conditions** (§13.11).

### 13.1 Responsibility separation

| Component | Responsibility | Touches OS APIs? | Persists state? |
|-----------|---------------|------------------|-----------------|
| **Alarm repository** | Domain CRUD for alarms/instances/state history; single source of truth; emits state changes as Flow | No | Yes (Room) |
| **Alarm scheduler** | Translates domain alarm → platform alarm request; decides exact vs inexact; checks `canScheduleExactAlarms()`; computes UTC instant + zone | No (delegates to OS adapter) | No |
| **OS alarm adapter** | Wraps AlarmManager + PendingIntent; requests exact-alarm permission via settings intent; reads permission state | Yes | No |
| **Alarm receiver** | Manifest `BroadcastReceiver` for alarm fire intents and `BOOT_COMPLETED`; hands fire events to event processor; boot to recovery coordinator | Yes (receives) | No |
| **Alarm execution service** | Short-lived foreground service for alarm alert presentation (audio, TTS, vibration, visual) — only where permitted | Yes (starts FGS) | No |
| **Alarm event processor** | Runs the 13-state machine on fire/dismiss/snooze events; dedupes duplicate delivery; records transitions with timestamps | No | Yes (Room) |
| **Recovery coordinator** | Orchestrates recovery after reboot, permission restore, time-zone change, app update, process termination | No (delegates) | Yes (reads Room) |

**Rule:** The scheduler never touches `AlarmManager` directly; the OS alarm adapter never touches domain models. The event processor is the only component that writes state transitions.

### 13.2 Alarm repository (`AlarmRepository`)

Interface (domain):
- `getAlarms(): Flow<List<Alarm>>`
- `getAlarm(id): Flow<Alarm?>`
- `saveAlarm(Alarm): Completable`
- `deleteAlarm(id): Completable`
- `setEnabled(id, enabled): Completable`
- `recordStateTransition(instanceId, from, to, timestamp, reason)` 
- `getInstancesForAlarm(alarmId): Flow<List<AlarmInstance>>`

Implementation backs onto Room. All state transitions are persisted with timestamps and survive process death and reboot (FR-WAKE-014, NFR-REL-003). The repository is the single source of truth; the OS alarm state (pending intents) is considered a cache that may be lost (reboot) and is rebuilt from Room.

### 13.3 Alarm scheduler (`AlarmScheduler`)

Responsibilities:
1. Receive a domain `Alarm` from a use case.
2. Validate: `canScheduleExactAlarms()` == true → use exact alarm; else → inexact alarm with degraded guarantee + RECOVERY_REQUIRED guidance path.
3. Compute trigger instant:
   - Store wall-clock time + `ZoneId` (not raw UTC only) so time-zone moves are explicit (FR-WAKE-019/020).
   - One-time alarm: trigger at `zonedDateTime.toInstant()`.
   - Repeating alarm: store recurrence rule (weekday bitmask + time + zone); compute next occurrence; schedule each occurrence or use a single inexact repeating alarm with instance expansion in the event processor.
4. Build platform request (`AlarmManager.AlarmClockInfo` or exact/inexact `setExact`/`setWindow`) via `OsAlarmAdapter`.
5. Attach a PendingIntent with an idempotency key = `alarmId + occurrenceId + scheduledEpochMillis`.
6. Return scheduling result (`Scheduled` / `DegradedInexact` / `PermissionRequired`) to the use case; the UI shows the guarantee level to the user.

**Exact vs inexact selection:**
| Condition | Alarm type | API | Guarantee |
|-----------|-----------|-----|-----------|
| `canScheduleExactAlarms()` true | Exact, wakeup | `setExactAndAllowWhileIdle` or `setAlarmClock` | High (but not absolute — §13.11) |
| Permission denied/revoked | Inexact | `setWindow` (min 10 min API 31+) or `set` | Low — within ~1 hour, deferred in Doze/battery saver |
| Doze/battery saver active | Exact + allow-while-idle where allowed | `setExactAndAllowWhileIdle` | Rate-limited ~once/9 min per app |

### 13.4 OS alarm adapter (`OsAlarmAdapter`)

Platform-only wrapper:
- `scheduleExactAlarm(triggerAtMillis, pendingIntent)` → `setExactAndAllowWhileIdle` (Doze-capable) or `setAlarmClock` (highest priority, shows clock UI).
- `scheduleInexactAlarm(windowMillis, pendingIntent)` → `setWindow`.
- `cancelAlarm(pendingIntent)`.
- `canScheduleExactAlarms(): Boolean`.
- `requestExactAlarmPermission()` → starts `Settings.ACTION_REQUEST_SCHEDULE_EXACT_ALARM`.
- `isAlarmPermissionRevoked(): Boolean` → `canScheduleExactAlarms()` false.
- Registers manifest `BroadcastReceiver`s (`AlarmReceiver`, boot receiver) — enabled/disabled programmatically (`android:enabled="false"` by default for boot receiver, enabled when user has an active alarm — VERIFIED practice per ANDROID_PLATFORM.md §9).

### 13.5 Alarm receiver (`AlarmReceiver`)

Manifest-registered `BroadcastReceiver` (so it works while the app process is dead):
- **Intent `ACTION_ALARM_FIRE`** (exact-alarm fire): forwards `(alarmId, occurrenceId, scheduledInstant, fireInstant)` to the `AlarmEventProcessor`. If the app process is alive, delivers in-process; if dead, the OS starts the process to deliver the broadcast (VERIFIED AlarmManager behaviour: broadcast automatically starts the target application).
- **Intent `ACTION_BOOT_COMPLETED`**: hands the boot event to the `RecoveryCoordinator` (does not start long work itself; on Android 15+ boot receivers must not launch most foreground service types — VERIFIED A9).
- **Intent `ACTION_TIMEZONE_CHANGED` / `ACTION_TIME_CHANGED`**: hands to `RecoveryCoordinator`.
- **Intent `ACTION_MY_PACKAGE_REPLACED`** (app update): hands to `RecoveryCoordinator`.
- **Intent `ACTION_SCHEDULE_EXACT_ALARM_PERMISSION_STATE_CHANGED`** (grant only — revocation is not broadcast — VERIFIED A2): hands to `RecoveryCoordinator` to reschedule.

Receiver logic is minimal: extract extras, enqueue to event processor / recovery coordinator, return quickly (broadcast receivers have a 10-second-ish execution window; long work goes to the execution service or WorkManager).

### 13.6 Alarm execution service (`AlarmExecutionService`)

A short-lived `Service` started in foreground **only for the duration of alarm alert presentation**:

**Justification (foreground service, only where justified):**
- Alarm alerting is user-visible and time-critical (NFR-REL-002, NFR-REL-006).
- `setAlarmClock`-class alarms are explicitly treated as critical interruptions and are permitted to start a foreground service even from background (VERIFIED A1/A2).
- The service runs only while the alarm is ringing/speaking/awaiting acknowledgement; it is stopped on dismiss/snooze/escalation. It is NOT used for ongoing monitoring or sync.
- Android 14+: declares `foregroundServiceType="specialUse"` (alarm alerting is a special-use, short-duration, user-initiated interruption). `dataSync`/`mediaProcessing` types are NOT used for alarms (avoids 6h/24h limits — VERIFIED A9).
- Android 15+: the boot receiver never starts this service; post-reboot alerting for missed alarms is handled by the event processor on next app launch, not by a boot-launched FGS.

**Fallback where FGS is not permitted:** post a `importance=HIGH` notification with sound + vibration + full-screen intent (where permitted) and rely on the notification; escalation (FR-WAKE-013) covers non-acknowledgement.

**Non-audio alternatives:** vibration + visual flashing/flashlight where platform allows (NFR-ACC-004). Full-screen intent usage is restricted on API 34+ — degrade gracefully if `SYSTEM_ALERT_WINDOW`/full-screen intent is unavailable (ASSUMED).

### 13.7 Alarm event processor (`AlarmEventProcessor`)

Runs the deterministic 13-state machine (ALARM_STATE_MODEL.md / FR-WAKE-014):

**Transitions handled:**
- `SCHEDULED → DELIVERED` on OS fire (records fire timestamp; computes lateness = fireInstant − scheduledInstant).
- `DELIVERED → ACKNOWLEDGED` on user dismiss/snooze/acknowledge tap (from notification or execution service UI).
- `DELIVERED → SNOOZED` on snooze; `SNOOZED → DELIVERED` after snooze duration (re-schedules via scheduler); `SNOOZED → MISSED` after max snooze count.
- `DELIVERED → MISSED` after escalation window without acknowledgement (FR-WAKE-017).
- `DELIVERED → INTERRUPTED` on system interruption (incoming call, low battery); `INTERRUPTED → DELIVERED` (retry) on recovery.
- `SCHEDULED → CANCELLED` on user cancel (cancels OS alarm via adapter).
- Any state → `RECOVERY_REQUIRED` on system detection (permission revoked, battery restriction blocking); `RECOVERY_REQUIRED → SCHEDULED` (reschedule) after restore.

**Duplicate delivery protection:** every processed fire is recorded with idempotency key `alarmId + occurrenceId + scheduledEpochMillis + fireEpochMillis`; a repeat fire of the same key within a short dedup window (e.g., 60 seconds) is ignored. Duplicate PendingIntents are replaced by ID, so at most one pending intent per occurrence exists.

**Delayed delivery:** lateness is recorded per fire. If lateness exceeds the escalation window and no acknowledgement occurred → `MISSED` (miss reason = "delayed_delivery"). Normal-condition target: delivery within 1 minute of scheduled time for 95% of alarms (NFR-REL-002 threshold; to be validated by benchmarking).

### 13.8 Recovery coordinator (`RecoveryCoordinator`)

Orchestrates recovery scenarios (each is a distinct flow; all reads/writes go through the repository and scheduler):

| Trigger | Detection | Recovery action |
|---------|-----------|-----------------|
| Device reboot | `ACTION_BOOT_COMPLETED` broadcast | Read all non-terminal alarms from Room; re-schedule each via scheduler (exact if permitted, else inexact + guidance). Restore state from Room. |
| Power-off | Not detectable (alarms cleared; nothing runs while off) | Same as reboot on next boot. Honest: no alarm can fire while powered off (§13.11). |
| Exact-alarm permission revoked | `canScheduleExactAlarms()` false (checked on launch, on resume, periodically via FR-WAKE-018 diagnostics) | Set active alarms `RECOVERY_REQUIRED`; fall back to inexact scheduling; show restore-permission guidance with settings deep-link (FR-WAKE-024); on permission restored (`ACTION_SCHEDULE_EXACT_ALARM_PERMISSION_STATE_CHANGED` or next launch check), re-schedule exactly and clear `RECOVERY_REQUIRED`. |
| Permission granted | Broadcast / launch-time check | Re-schedule all `RECOVERY_REQUIRED` alarms exactly. |
| App update | `ACTION_MY_PACKAGE_REPLACED` on first launch | Verify Room schedules vs pending OS alarms (re-schedule all active alarms idempotently). Room persists across updates, so no data loss. |
| Time-zone change | `ACTION_TIMEZONE_CHANGED` | Recompute trigger instants for zone-relative alarms; for travel, apply user's home-vs-local policy (FR-WAKE-019/020); re-schedule changed occurrences. |
| DST transition | Zone-aware recurrence computation via `java.time.ZoneRules` | Ambiguous local time (fall-back) → user clarification or wall-time rule; nonexistent time (spring-forward) → shift forward per zone rules. Re-schedule affected occurrences. |
| Manual time change | `ACTION_TIME_CHANGED` | Re-evaluate alarms whose scheduled instant is now in the past; reschedule next occurrence or notify user. |
| Process termination | Process killed by system/OEM | On restart (via alarm broadcast or user launch), repository restores state from Room; event processor reconciles any in-flight notifications; execution service restarted if alert still active. |
| Battery restrictions / Doze | `PowerManager` checks + diagnostics (FR-WAKE-018) | Prefer `setExactAndAllowWhileIdle`/`setAlarmClock`; prompt user to whitelist battery optimisation (Play-policy-restricted request — ASSUMED justified only for core alarm function); degrade to inexact + honest warning if refused. |
| Missed delivery | Event processor escalation timeout | `DELIVERED → MISSED` → escalation reminders (FR-WAKE-013) → emergency fallback notification (FR-WAKE-015). |

### 13.9 Failure-mode handling matrix (all required situations)

| Situation | Detection | App behaviour | Guarantee? |
|-----------|-----------|---------------|------------|
| Exact-alarm permission denied at scheduling | `canScheduleExactAlarms()` == false | Schedule inexact; mark alarm `RECOVERY_REQUIRED`; show guidance | **No** — within ~1 hour, deferred in Doze |
| Exact-alarm revoked after scheduling | `canScheduleExactAlarms()` false on check; app may be stopped by system | All exact alarms canceled by OS; set `RECOVERY_REQUIRED`; guide user to Settings; reschedule after restore | **No** until restored |
| Device reboot | `ACTION_BOOT_COMPLETED` | Reschedule all active alarms from Room on boot | **No** if app never launches after reboot; alarms cleared by OS |
| Device power-off | Not detectable while off | Nothing runs; recovery on next boot | **No** — nothing can fire while powered off |
| App update | `ACTION_MY_PACKAGE_REPLACED` | Idempotent re-schedule of all active alarms from Room | Room persists schedules; OS pending intents may need refresh |
| Time-zone change | `ACTION_TIMEZONE_CHANGED` | Recompute per home/local policy; re-schedule | User chooses policy; edge ambiguous times clarified |
| DST transition | `java.time.ZoneRules` evaluation | Adjust recurrence per zone rules; clarify ambiguous times | Depends on zone database freshness |
| Manual time change | `ACTION_TIME_CHANGED` | Re-evaluate past-due alarms; reschedule next occurrence | Handled best-effort |
| Duplicate delivery | Idempotency key match | Ignore duplicate fire within dedup window | Prevents double-alert |
| Delayed delivery | Lateness = fireInstant − scheduledInstant | Record lateness; if beyond escalation window without ack → MISSED | **No** absolute timing guarantee |
| Process termination | Process death (system/OEM) | State restored from Room on restart; in-flight alerts reconciled | **No** guarantee during termination window |
| Battery restrictions / Doze | `PowerManager` / `isIgnoringBatteryOptimizations` | Exact + allow-while-Idle where allowed; inexact deferred otherwise; diagnostics + user guidance | **No** under battery saver / Doze for inexact alarms |
| Missed delivery | Escalation window expiry without acknowledgement | `MISSED` → escalation → emergency fallback | Escalation itself relies on alarm/notification delivery |

**Explicit statement (required by task):** AURIVO does **not** guarantee alarm delivery under all device conditions. Delivery depends on: exact-alarm permission grant, device being powered on, Doze/battery-saver state, OEM background behaviour, and app process survival. The app detects, reports, and guides the user through conditions where delivery cannot be guaranteed (FR-WAKE-018, FR-WAKE-024), but cannot eliminate those conditions. This is consistent with the verified Android facts that alarms are cleared on power-off, revocation cancels all exact alarms, and Doze defers inexact alarms.

### 13.10 Data flow sequences

**Setting an alarm:** User picks time → use case validates permission → scheduler computes instant + zone → `OsAlarmAdapter.scheduleExactAlarm(...)` → PendingIntent registered in AlarmManager → repository saves `SCHEDULED` state → UI shows guarantee level.

**Alarm fires while app alive:** OS broadcasts `ACTION_ALARM_FIRE` → `AlarmReceiver` → event processor → `DELIVERED` → execution service started (foreground, specialUse) → audio/TTS/vibration/visual → user taps dismiss → `ACKNOWLEDGED` → service stopped.

**Alarm fires while app dead:** OS starts process, delivers broadcast → same path above; repository restored from Room first.

**Reboot:** `BOOT_COMPLETED` → receiver → recovery coordinator → reschedule from Room → states restored.

**Revocation:** `canScheduleExactAlarms()` flips false → `RECOVERY_REQUIRED` → inexact fallback + guidance → restore → reschedule exact.

### 13.11 No-delivery-guarantee statement

Alarms are a best-effort OS service on Android, subject to: exact-alarm permission (grantable/revocable), device power state (cleared on power-off), Doze/App Standby, battery saver, OEM-specific background restrictions, and process termination. AURIVO maximises delivery probability via exact alarms, boot recovery, and diagnostics, but **never guarantees delivery under all conditions**. Users are informed of the actual guarantee level for every alarm.

---

## 14. Background execution

| Mechanism | Use case | Notes |
|-----------|----------|-------|
| **AlarmManager (exact)** | Alarm firing at precise time | Can fire in Doze with `setExactAndAllowWhileIdle`/`setAlarmClock`; cleared on reboot |
| **AlarmManager (inexact)** | Degraded fallback when permission denied | Deferred in Doze; ~1-hour window API 12+ |
| **WorkManager** | Periodic sync, log upload, model integrity checks, non-urgent maintenance | Persists across reboot; does NOT run in Doze; minimum 15-min periodic interval |
| **Foreground service (specialUse)** | Alarm alert presentation only (ringing/TTS/vibration) | Short-lived; stopped on user action; Android 14+ type required |
| **Expedited work** | Short urgent work (e.g., send acknowledgement to family) | One-time, higher priority than normal WorkManager |

Foreground services are NOT used for: continuous sensor monitoring, AI inference, cloud sync, or long-running background processing. Health-connect reads happen on-demand or via WorkManager where Health Connect permits.

---

## 15. Notifications

| Channel | Importance | Sound | Vibration | Purpose |
|---------|-----------|-------|-----------|---------|
| `alarms` | HIGH | Yes | Yes | Alarm alert presentation |
| `reminders` | DEFAULT | Yes | Optional | Voice/text reminders (FR-WAKE-010) |
| `escalation` | HIGH | Yes | Yes | Escalation and emergency fallback |
| `diagnostics` | DEFAULT | No | No | Reliability diagnostics |

- `POST_NOTIFICATIONS` requested at runtime (API 33+); denial handled gracefully (alarms may not be audible/visible — PERMISSION_MATRIX.md).
- Notification channels created at first launch; user can change importance in system settings; app reads `areNotificationsEnabled()` and adapts.
- Alarm notification uses `fullScreenIntent` only where permitted (API 34+ restrictions); degrades to heads-up/notification if unavailable (ASSUMED).
- DND: apps cannot unconditionally override DND on Android 15+ (AutomaticZenRule only — VERIFIED A9); alarm importance HIGH is the platform mechanism; honesty about DND blocking in diagnostics.

---

## 16. Health Connect

- Availability checked at runtime (SDK 28+ compatible — VERIFIED).
- Per-data-type read/write permissions requested in-platform consent UI (sleep analysis, steps, heart rate).
- Used for: sleep-phase input to smart wake-up windows (FR-WAKE-004, optional), behaviour learning (Aurivo Patterns, optional, consent-controlled).
- No Health Connect data leaves the device without explicit consent (NFR-PRIV-005).
- If Health Connect is absent on a device, sleep-based features degrade gracefully.

---

## 17. Permissions

See PERMISSION_MATRIX.md for the full matrix. Key Android permissions:

| Permission | Grant model | Required for | Denial behaviour |
|------------|-------------|--------------|------------------|
| `SCHEDULE_EXACT_ALARM` (API 31+) | User, revocable | Exact alarms | Alarms unreliable; guided to restore (FR-WAKE-024) |
| `USE_EXACT_ALARM` (API 33+) | Auto, not revocable | Alternative exact-alarm path | Play-policy-limited |
| `POST_NOTIFICATIONS` (API 33+) | User, runtime | Alarm/reminder notifications | Notifications off; guided to enable |
| `RECEIVE_BOOT_COMPLETED` | Install-time (normal) | Boot recovery | Alarms not restored after reboot |
| `MICROPHONE` / `RECORD_AUDIO` | User, runtime | Offline STT (whisper.cpp) | Voice unavailable; text fallback |
| `ACTIVITY_RECOGNITION` | User, runtime | Behaviour learning | Limited inferences |
| `ACCESS_FINE_LOCATION` / `ACCESS_BACKGROUND_LOCATION` | User, runtime | Optional time-zone detection | Manual zone only |
| `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` | Install-time | Battery-exemption prompt | Play-policy-restricted request |
| Health Connect per-type permissions | User (in-platform) | Sleep/health data | Feature disabled gracefully |

Revocation handling follows PERMISSION_MATRIX.md §"Permission Revocation Handling": detection within 5 minutes target (NFR-REL-004), graceful degradation, settings deep-link recovery, reschedule after restore.

---

## 18. Security

### 18.1 Encryption at rest (NFR-SEC-001/003)
- All personal data in Room is encrypted at rest (SQLCipher or Room cipher delegate).
- Keys are stored in the **Android Keystore** (hardware-backed where available), never in plaintext.
- `EncryptedSharedPreferences` (Security crypto library) for small sensitive values.
- DataStore Preferences is NOT used for secrets.

### 18.2 Biometric authentication
- `BiometricPrompt` (androidx.biometric) for app unlock and re-authentication before sensitive operations (viewing child health data, changing alarm-critical settings).
- Fallback to device PIN/pattern when biometric unavailable or user chooses it.

### 18.3 Secure model loading (NFR-SEC-006)
- Downloaded AI models (GGUF for llama.cpp, whisper.cpp models, TTS voices) are integrity-verified (checksum/signature) before loading into JNI memory.
- Model files stored in app-private storage, not external storage.

### 18.4 Encryption in transit (NFR-SEC-002)
- Any network traffic (optional cloud sync) uses TLS 1.2+. Certificates validated. No cleartext personal data.

---

## 19. JNI integration boundary (design only — NOT implemented in this phase)

AURIVO binds to llama.cpp (LLM), whisper.cpp (STT), and TTS engines via JNI. This section defines the boundary contract; implementation is deferred to a later phase.

### 19.1 Integration options
- **Primary:** Direct JNI to llama.cpp / whisper.cpp C/C++ libraries (MIT licence), matching DN-003/DN-005 and the architecture scorecard rationale (no serialization boundary, full memory control).
- **Alternative:** ONNX Runtime Mobile with NNAPI execution provider (Android) as fallback engine.
- **TTS:** Platform `TextToSpeech` (online/offline depends on device) or native Kokoro-82M via JNI/ONNX — decision deferred pending language verification (Urdu/Arabic unsupported by Kokoro — VERIFIED per SPEECH_TECHNOLOGY_EVALUATION.md).

### 19.2 ABI compatibility and native library packaging
- ABIs: `armeabi-v7a`, `arm64-v8a`, `x86_64` (arm64-v8a required for 64-bit-only devices and Play 64-bit rule).
- Native libraries packaged per-ABI or as a fat APK/app bundle; `.so` files under `src/main/jniLibs/<abi>/`.
- Minimum NDK target consistent with minSdk 24.
- JNI version: JNI_OnLoad exports; native methods registered explicitly (`RegisterNatives`) rather than by naming convention, for stability across obfuscation (R8/ProGuard).

### 19.3 Memory ownership
- Native context (llama.cpp `llama_context`, whisper.cpp `whisper_context`) owned by a Java/Kotlin peer object implementing `Closeable`.
- Peer holds a `long` native handle; `release()` / `Closeable.close()` frees native memory deterministically; `finalize()` as safety net only (not relied upon).
- Model data mmap'd where supported (llama.cpp GGUF mmap) to reduce RAM pressure; tensors allocated in native heap owned by the context.
- Audio buffers (PCM) passed as `ByteBuffer` (direct) or `byte[]` copies; zero-copy preferred for large audio.
- No Kotlin object references stored in native code without JNI `NewGlobalRef`/`DeleteGlobalRef` pairing.

### 19.4 Threading and cancellation
- Native inference runs on a **native thread pool** (not the Android UI thread, not `Main` coroutine dispatcher).
- Kotlin callers use `withContext(Dispatchers.Default)` to invoke suspending JNI wrappers.
- Cancellation: llama.cpp abort callback and whisper.cpp cancellation flag exposed via JNI; Kotlin `CancellationException` propagates to native abort; on cancellation, native inference stops and context may be reused or released.
- No blocking native calls on UI thread; model loading (hundreds of MB) on background dispatcher with progress reporting.

### 19.5 Lifecycle management
- Models loaded **on demand** (not at app start) to respect low-end RAM budgets (NFR-RES-001).
- Load → infer → unload cycle per session; contexts released when the feature screen is closed or the app enters background for extended periods (tied to ViewModel lifecycle via `close()`).
- Concurrent model instances limited (one LLM context at a time on low-end devices — ASSUMED).
- Memory-mapped models remain resident only while in use.

### 19.6 Error propagation and native crash isolation
- JNI functions wrapped in exception-catch macros; C++ exceptions caught and rethrown as Kotlin exceptions (`IllegalStateException`, `IOException`, `IllegalArgumentException`) with mapped error codes.
- Native return codes mapped: `LLAMA_ERR_*` / whisper error codes → typed Kotlin exceptions.
- **Native crash isolation:** A SIGSEGV/abort inside native code can terminate the whole process (JNI cannot fully isolate arbitrary native crashes). Mitigations:
  - Validate all inputs before crossing into native (null, lengths, sample rates).
  - Load models from verified integrity-checked files (§18.3).
  - Optional: run heaviest inference in a separate `:inference` process via AIDL/Messenger so a native crash kills only the worker process (design option, not committed).
- Native crashes logged via `__android_log_write` and captured by crash reporter with native stack tombstones.

### 19.7 Model loading/unloading and version compatibility
- Model files versioned (filename encodes model name + quantisation + format version, e.g., `qwen2.5-0.5b-q4_k_m.gguf`).
- At load time, the JNI layer checks engine-model compatibility (llama.cpp version vs GGUF version) and rejects mismatches with a clear error → UI offers model re-download.
- Model update/rollback procedure is open (B-006); this architecture assumes versioned artifacts with checksum verification and rollback to the previous known-good file.
- No model download happens in this phase (design only; OQ-009 open).

---

## 20. App lifecycle, process death, reboot, battery, Doze, OEM restrictions

| Scenario | Architecture response |
|----------|----------------------|
| App backgrounded | UI state held in ViewModel (survives configuration change); alarms persist in Room and AlarmManager (OS retains them while device on) |
| Process killed (low memory) | AlarmManager broadcast restarts process on fire; repository restores from Room; event processor reconciles |
| Configuration change (rotation) | Compose + ViewModel survives; no alarm state loss |
| Device reboot | Alarms cleared by OS (VERIFIED); `BOOT_COMPLETED` → recovery coordinator reschedules from Room |
| Device power-off | Nothing executes; recovery on next boot; no guarantee while off |
| Doze mode | Exact + allow-while-Idle / `setAlarmClock` fire (rate-limited); inexact and WorkManager deferred |
| Battery saver | Inexact/exact may be affected; diagnostics detect and guide (FR-WAKE-018); battery-optimisation exemption prompt where justified and permitted by Play policy |
| OEM restrictions | Assumed aggressive killing; mitigate via user guidance to battery settings, exact alarms, WorkManager; document per-OEM limitations honestly (§8 A-02) |
| User force-stop | Components, alarms, and jobs removed by platform; user must relaunch and re-schedule (ASSUMED platform behaviour) |

---

## 21. Android version compatibility matrix

| Capability | API 24–30 | API 31–32 | API 33 | API 34 | API 35 | API 36 |
|------------|-----------|-----------|--------|--------|--------|--------|
| Exact alarms (permission-gated) | Not gated | `SCHEDULE_EXACT_ALARM` required | + `USE_EXACT_ALARM` option | Same | Same | Same |
| `setWindow` min 10 min | No | Yes | Yes | Yes | Yes | Yes |
| `POST_NOTIFICATIONS` | Not required | Not required | Required | Required | Required | Required |
| FGS types required | No | No | No | Yes | Yes (+ 6h limits dataSync/mediaProcessing) | Same |
| BOOT_COMPLETED → FGS | Allowed | Allowed | Allowed | Allowed | Blocked for several types | Same |
| DND control by app | Allowed | Allowed | Allowed | Allowed | `AutomaticZenRule` only | Same |
| Health Connect | SDK 28+ (from 28) | Yes | Yes | Yes | Yes | Granular health permissions replace BODY_SENSORS |
| On-device SpeechRecognizer | Deprecated | Deprecated | Deprecated | Deprecated | Deprecated | Deprecated |

**Gate rule:** any API > minSdk is called inside `Build.VERSION.SDK_INT >= X` guards; feature availability is checked at runtime before use.

---

## 22. Acceptance criteria

| ID | Criterion |
|----|-----------|
| ARCH-AC-01 | Alarm subsystem defines the seven separated responsibilities (alarm repository, alarm scheduler, OS alarm adapter, alarm receiver, alarm execution service, alarm event processor, recovery coordinator) with no component crossing into another's domain. |
| ARCH-AC-02 | Every alarm scheduling path checks `canScheduleExactAlarms()` and degrades to inexact + guidance when false; no path assumes exact-alarm permission. |
| ARCH-AC-03 | Boot recovery: all non-terminal alarms rescheduled from Room on `ACTION_BOOT_COMPLETED`; states survive reboot. |
| ARCH-AC-04 | Duplicate delivery prevented via idempotency key per `(alarmId, occurrenceId, scheduledInstant, fireInstant)`. |
| ARCH-AC-05 | Permission revocation → `RECOVERY_REQUIRED`; reschedule on restore; guidance deep-link to Settings. |
| ARCH-AC-06 | Time-zone change, DST, manual time change each handled by recovery coordinator with user-facing policy where ambiguous. |
| ARCH-AC-07 | App update triggers idempotent re-synchronisation of Room schedules with AlarmManager. |
| ARCH-AC-08 | Foreground service used only for alarm alert presentation, type `specialUse` (API 34+), stopped on user action; not used for sync/inference/monitoring. |
| ARCH-AC-09 | Notification channel `alarms` at importance HIGH; `POST_NOTIFICATIONS` denial handled gracefully. |
| ARCH-AC-10 | JNI boundary defines ABI, memory ownership, threading, cancellation, lifecycle, error propagation, crash isolation, and version compatibility — with no JNI implementation code in this phase. |
| ARCH-AC-11 | No claim of guaranteed alarm delivery under all conditions appears anywhere in the document; every failure mode lists the guarantee as conditional or "No". |
| ARCH-AC-12 | All Android platform claims marked VERIFIED/ASSUMED/UNVERIFIED; no invented capabilities. |

---

## 23. References

1. ANDROID_PLATFORM.md — `D:\AURIVO\docs\09-mobile-platform-architecture\ANDROID_PLATFORM.md` (verified Android facts, developer.android.com, 2026-12-13)
2. ALARM_STATE_MODEL.md — `D:\AURIVO\docs\06-functional-requirements\ALARM_STATE_MODEL.md`
3. FR-WAKE-INTELLIGENT-ALARMS.md — `D:\AURIVO\docs\06-functional-requirements\FR-WAKE-INTELLIGENT-ALARMS.md`
4. PERMISSION_MATRIX.md — `D:\AURIVO\docs\06-functional-requirements\PERMISSION_MATRIX.md`
5. NFR-REQUIREMENTS.md — `D:\AURIVO\docs\07-non-functional-requirements\NFR-REQUIREMENTS.md`
6. DECISION_LOG.md — DN-003, DN-004, DN-005
7. PHASE2_EXIT_GATE.md — blockers B-001 through B-008
8. RISK_REGISTER.md — RSK-001, RSK-006, RSK-007, RSK-011, RSK-017
9. AI_MODEL_SELECTION_RECOMMENDATION.md — llama.cpp / whisper.cpp / Kokoro-82M stack
10. SPEECH_TECHNOLOGY_EVALUATION.md — STT/TTS evaluation
11. developer.android.com — AlarmManager, alarms guide, Manifest.permission, Doze/Standby, WorkManager, Health Connect, foreground services (accessed 2026-12-13)

---

## 24. Change history

| Version | Date | Author | Change |
|---------|------|--------|--------|
| 1.0 | 2026-12-13 | Platform Architecture Lead — Android | Initial Phase 3 draft. Architecture design only; no implementation. Status PROPOSED pending Phase 2 exit gate resolution. |

---

**End of ARCH-03 — Android Architecture.** This document is a design specification only. No code, SDKs, models, or commits are associated with it.