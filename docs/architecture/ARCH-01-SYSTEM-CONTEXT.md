# ARCH-01: System Context

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**Document ID:** ARCH-01  
**Version:** 1.0  
**Status:** PROPOSED (Phase 3 architecture design — NO implementation, NO SDK installs, NO model downloads, NO Git commits)  
**Owner:** Principal Software Architect  
**Related requirements:** All FR-* requirements (docs/06-functional-requirements/), NFR-REL-001 through NFR-REL-006, NFR-PRIV-001 through NFR-PRIV-005, NFR-SEC-001 through NFR-SEC-006, NFR-ACC-001 through NFR-ACC-006  
**Related decisions:** DN-001 (brand), DN-002 (visual identity), DN-003 (native Kotlin + Swift with shared logic/contracts), DN-005 (AI stack: Qwen2.5 + llama.cpp + whisper.cpp + Kokoro-82M)  
**Assumptions:** Native OS alarm services (Android AlarmManager / iOS AlarmKit) are the sole trigger for configured alarms; AI and cloud services are never on the critical path for alarm delivery  
**Dependencies:** MASTER_SPECIFICATION.md, DECISION_LOG.md, OFFLINE_BEHAVIOUR_SPECIFICATION.md, PERMISSION_MATRIX.md, DATA_REQUIREMENTS.md  
**Risks:** RSK-001 (OEM background restrictions), RSK-006 (cross-platform alarm risk), RSK-007 (AI unavailability → missed alarm), RSK-014 (iOS build requires macOS/Xcode), RSK-016 (iOS AlarmKit unverified)  
**Technical detail:** External services, internal system boundaries, device-level dependencies, trust boundaries, data flows, offline/online modes, family/household boundaries, platform boundaries  
**References:** DECISION_LOG.md (DN-001, DN-002, DN-003, DN-005), MASTER_SPECIFICATION.md (§1–§7), OFFLINE_BEHAVIOUR_SPECIFICATION.md, PERMISSION_MATRIX.md, DATA_REQUIREMENTS.md, RISK_REGISTER.md  
**Change history:** v1.0 — 2026-12-13 — Initial Phase 3 architecture design (context diagram + actor + boundary + data flow specification)

---

## 1. Purpose

This document defines the system context of Aurivo Life Manager: what the system is, who uses it, what external systems it interacts with, where its boundaries lie, and how data crosses those boundaries. It establishes the operating context for all subsequent architecture decisions and is intentionally implementation-independent at the interface level (native platform APIs are specified where they are reliability-critical, per DN-003).

**Governing principle (preserved):** Core alarm and routine experience must NOT depend on internet, cloud AI, or any remote service. Alarms are triggered by the native OS (Android AlarmManager / iOS AlarmKit — UNVERIFIED), never by an AI model.

---

## 2. Scope

### In scope

- The Aurivo Life Manager mobile application on Android and iOS.
- Internal system boundaries: Aurivo Wake, Aurivo Intelligence, Aurivo Family, Aurivo Daily, Aurivo Patterns, Aurivo Local AI.
- External actors: parents, children, teenagers, working professionals, students, elderly users, caregivers.
- External services: Android OS, iOS OS, optional cloud backend, app stores.
- Device-level dependencies: local encrypted storage, secure key store, device sensors (optional).
- Trust boundaries: device boundary, household boundary, cloud boundary, OS permission boundary.
- Data flows into and out of the system, including offline and online operating modes.
- Family and household boundaries (household isolation).
- Platform boundaries (Android vs iOS, native UI per platform).

### Out of scope

- Wearable / smartwatch integration (out of scope for MVP per PRODUCT_VISION.md §6).
- Smart speaker integration (out of scope for MVP).
- Calendar import from external providers (out of scope for MVP).
- Subscription and purchase management (post-MVP).
- Paid cloud AI (optional, post-MVP).
- Backend service implementation details (optional cloud sync is identified as an external dependency but not designed in this document).

---

## 3. System Context Diagram (Mermaid)

```mermaid
C4Context
  title System Context — Aurivo Life Manager (v1.0)

  Person(parent, "Parent / Guardian", "Manages household, child profiles, consents, family schedules")
  Person(child, "Child", "Age-appropriate profile; school timetable, routines, alarms")
  Person(teenager, "Teenager", "Own schedule, alarms, routines; limited household role")
  Person(professional, "Working Professional", "Work schedules, meetings, appointments, routines")
  Person(student, "Student", "Class schedule, exams, homework, preparation reminders")
  Person(elderly, "Elderly User", "Medication reminders, simple alarms, accessibility needs")
  Person(caregiver, "Caregiver / Delegated Guardian", "Delegated access to child/elderly member routines and alarms")

  System_Boundary(aurivo, "Aurivo Life Manager") {
    Container_Boundary(wake, "Aurivo Wake — Intelligent Alarm Engine", "Native OS alarm scheduling, alarm state machine, snooze, escalation, missed-alarm detection", "Technology: Kotlin (Android) / Swift (iOS); native OS alarm APIs")
    Container_Boundary(intelligence, "Aurivo Intelligence — Voice Assistant", "Spoken reminders, voice commands, intent handling, language preferences", "Technology: Kotlin (Android) / Swift (iOS); local AI runtime")
    Container_Boundary(family, "Aurivo Family — Household Management", "Household, members, roles, permissions, shared calendar, readiness dashboard", "Technology: Kotlin (Android) / Swift (iOS)")
    Container_Boundary(daily, "Aurivo Daily — Personal Routines", "Schedules, tasks, appointments, medication, preparation engine", "Technology: Kotlin (Android) / Swift (iOS)")
    Container_Boundary(patterns, "Aurivo Patterns — Behaviour Intelligence", "Local pattern learning, confidence scores, explainable inferences", "Technology: Kotlin (Android) / Swift (iOS); local ML")
    Container_Boundary(localAI, "Aurivo Local AI — On-Device Inference", "LLM (Qwen2.5), STT (whisper.cpp), TTS (Kokoro-82M), model integrity", "Technology: llama.cpp, whisper.cpp, Kokoro-82M; C/C++ via JNI / Obj-C++")
  }

  System_Ext(androidOS, "Android OS", "AlarmManager, exact-alarm permissions, boot receiver, notifications, Keystore, Health Connect (optional)", "Operating system")
  System_Ext(iosOS, "iOS OS", "AlarmKit (UNVERIFIED), notifications, Keychain, HealthKit (optional), background execution", "Operating system")
  System_Ext(cloudBackend, "Optional Cloud Backend", "Encrypted synchronisation, optional cloud AI, account services", "Third-party / AURIVO-operated (optional)")
  System_Ext(appStores, "App Stores", "Google Play, Apple App Store — distribution, updates, model downloads (optional)", "Google / Apple")

  Rel(parent, aurivo, "Configures household, alarms, routines, consents", "Native UI (Kotlin/Swift)")
  Rel(child, aurivo, "Receives alarms, spoken reminders, routines", "Native UI (Kotlin/Swift)")
  Rel(teenager, aurivo, "Manages own alarms and routines", "Native UI (Kotlin/Swift)")
  Rel(professional, aurivo, "Schedules meetings, appointments, routines", "Native UI (Kotlin/Swift)")
  Rel(student, aurivo, "Tracks classes, exams, preparation", "Native UI (Kotlin/Swift)")
  Rel(elderly, aurivo, "Simple alarms, medication reminders", "Native UI (Kotlin/Swift)")
  Rel(caregiver, aurivo, "Delegated routine and alarm oversight", "Native UI (Kotlin/Swift)")

  Rel(aurivo, androidOS, "Schedules/delivers alarms; reads/writes local storage; requests permissions", "Android AlarmManager, Keystore, SQLite/EncryptedStore, system APIs")
  Rel(aurivo, iosOS, "Schedules/delivers alarms (AlarmKit — UNVERIFIED); reads/writes local storage; requests permissions", "iOS AlarmKit (UNVERIFIED), Keychain, Core Data/EncryptedStore, system APIs")
  Rel(aurivo, cloudBackend, "Optional encrypted sync; optional cloud AI; account verification", "HTTPS/TLS 1.2+ (optional, never required for alarms)")
  Rel(aurivo, appStores, "App distribution; updates; optional model downloads", "Store APIs")

  BiRel(parent, child, "Family relationship; parental consent and oversight", "Household boundary")
  BiRel(parent, teenager, "Delegated guardianship", "Household boundary")
  BiRel(parent, elderly, "Caregiver oversight where configured", "Household boundary")
  BiRel(caregiver, child, "Delegated access (guardian delegation)", "Household boundary")

  UpdateLayoutConfig($c4ShapeInRow = 3, $c4BoundaryInRow = 1)
```

---

## 4. External Actors

| Actor | Role | Primary Interaction | Platform Boundary Relevance |
|-------|------|---------------------|-----------------------------|
| Parent / Guardian | Household administrator; creates household, child profiles, consents, family schedules | Configures alarms, routines, consents; views readiness dashboard | Both Android and iOS; family data crosses device boundary only via optional cloud sync |
| Child | Household member with age-appropriate interface | Receives alarms, spoken reminders, routines, preparation checklist | Child data classified Highly Sensitive; never leaves device without explicit parent consent |
| Teenager | Household member with own schedule and limited household role | Manages own alarms, routines, tasks | Same device boundary as child; role-based permissions limit parental visibility per configuration |
| Working Professional | Individual adult user | Work schedules, meetings, appointments, routines, focus sessions | Individual account; household membership optional |
| Student | Individual or household member | Class schedule, exams, homework, preparation reminders | May belong to a household or use individually |
| Elderly User | Individual adult user, possibly with caregiver | Simple alarms, medication reminders, accessibility-optimised UI | Accessibility requirements (NFR-ACC-001 to 006) apply |
| Caregiver / Delegated Guardian | Delegated access to another member's routines and alarms | Views and manages delegated routines, acknowledgement tracking | Operates within household boundary; role-based permissions apply |

**Verified:** Actor list derived from PRODUCT_VISION.md §2 (Target users).  
**Status:** VERIFIED.

---

## 5. Internal System Boundaries

The system is partitioned into six internal modules (per DECISION_LOG DN-001 and MASTER_SPECIFICATION §3). These are logical boundaries within a single mobile application; they are not separate applications or separately deployable services.

| Module | Responsibility | Alarms Depend On It? | Offline Capable? |
|--------|---------------|----------------------|------------------|
| Aurivo Wake | Intelligent alarm engine: scheduling, state machine, snooze, escalation, missed-alarm detection, reliability diagnostics | — (this IS the alarm module) | Yes — fully |
| Aurivo Intelligence | AI assistant and orchestration: spoken reminders, voice commands, intent handling, language preferences | No — alarms never depend on AI | Yes — local models (Qwen2.5/whisper.cpp/Kokoro-82M) |
| Aurivo Family | Household and family management: members, roles, permissions, shared calendar, readiness dashboard | No | Yes — local first; sync optional |
| Aurivo Daily | Personal schedules, habits, routines: schedules, tasks, appointments, medication, preparation engine | No | Yes — fully |
| Aurivo Patterns | Behaviour and routine intelligence: local pattern learning, confidence scores, explainable inferences | No | Yes — local processing |
| Aurivo Local AI | Offline AI and on-device inference: LLM, STT, TTS, model integrity verification | No — never on alarm critical path | Yes — fully offline |

**Verified:** Module responsibilities from DECISION_LOG DN-001 §1 and MASTER_SPECIFICATION §3.  
**Status:** VERIFIED (module definitions); AI language quality UNVERIFIED (Urdu unsupported; Arabic vendor-claimed — see blockers B-002/B-003).

---

## 6. External Services

### 6.1 Android OS (MANDATORY)

| Capability | Dependency Type | Status | Notes |
|------------|----------------|--------|-------|
| AlarmManager (exact alarms) | Mandatory | VERIFIED (Android docs, 2026-12-13) | `SCHEDULE_EXACT_ALARM` user-grantable/revocable API 31+; `USE_EXACT_ALARM` API 33+ auto-granted but Play-policy-limited |
| RECEIVE_BOOT_COMPLETED | Mandatory | VERIFIED | Required to reschedule alarms after reboot (alarms cleared on power-off/reboot) |
| POST_NOTIFICATIONS | Mandatory | VERIFIED | Required for alarm/reminder notifications |
| Keystore / encrypted local storage | Mandatory | VERIFIED | Platform secure key storage; AES-256 at rest |
| Health Connect | Optional | VERIFIED (API availability) | Sleep/health data for behaviour learning; optional permission |
| Calendar integration | Optional | ASSUMED | Out of scope for MVP (PRODUCT_VISION §6) |
| Push notifications (FCM) | Optional | ASSUMED | Only if cloud sync enabled; not required for alarms |
| App store (Google Play) | Optional | ASSUMED | Distribution and updates |

### 6.2 iOS OS (MANDATORY — AlarmKit UNVERIFIED)

| Capability | Dependency Type | Status | Notes |
|------------|----------------|--------|-------|
| AlarmKit | Mandatory for alarms | UNVERIFIED | Requires macOS/Xcode verification (RSK-016, B-001); Apple docs inaccessible during research |
| UNUserNotificationCenter | Mandatory for notifications | UNVERIFIED | iOS notification authorisation |
| Keychain / encrypted local storage | Mandatory | UNVERIFIED | Platform secure key storage |
| HealthKit | Optional | UNVERIFIED | Sleep/health data; requires macOS/Xcode verification |
| Core Motion | Optional | UNVERIFIED | Activity recognition for behaviour learning |
| Background execution | Optional | UNVERIFIED | Time-limited and system-scheduled on iOS |
| Push notifications (APNs) | Optional | ASSUMED | Only if cloud sync enabled; not required for alarms |
| App Store (Apple) | Optional | ASSUMED | Distribution and updates; requires macOS/Xcode for build/signing (RSK-014) |

**Blocker preserved:** B-001 — iOS AlarmKit verification — UNVERIFIED, requires macOS/Xcode environment.

### 6.3 Optional Cloud Backend (OPTIONAL)

| Capability | Dependency Type | Status | Notes |
|------------|----------------|--------|-------|
| Encrypted synchronisation | Optional | PROPOSED | Sync protocol and conflict resolution not yet researched (OQ-003); never required for alarms |
| Optional cloud AI | Optional | PROPOSED | Enhanced capabilities only; local models are the default |
| Account verification / email | Optional | ASSUMED | Requires network; account can be created unverified and verified later |

**Core rule (preserved):** Core alarm and routine experience must NOT depend on internet, cloud AI, or remote service.

### 6.4 App Stores (OPTIONAL)

| Store | Platform | Purpose | Status |
|-------|----------|---------|--------|
| Google Play | Android | Distribution, updates | ASSUMED |
| Apple App Store | iOS | Distribution, updates | ASSUMED (build requires macOS/Xcode — RSK-014) |

---

## 7. Device-Level Dependencies

| Dependency | Purpose | Mandatory/Optional | Storage Location |
|------------|---------|-------------------|------------------|
| Local encrypted database | Alarms, schedules, tasks, profiles, consents, audit log | Mandatory | D: drive only for project-controlled files (developer machines); device-local storage on user devices |
| Platform secure store (Keystore/Keychain) | Encryption keys, credentials | Mandatory | Device secure hardware/keychain |
| Model files (GGUF/ONNX) | Qwen2.5, whisper.cpp, Kokoro-82M inference | Mandatory for AI features | Device-local storage; optional download |
| Audio output | Spoken alarms, reminders, TTS | Mandatory for voice features | Device speakers/headphones |
| Microphone | Speech recognition (STT) | Optional | Hardware permission required |
| Sensors (activity, location, health) | Behaviour learning, time-zone, geofencing | Optional | Hardware permissions required |
| Network interface | Cloud sync, cloud AI, app updates, model download | Optional | Wi-Fi / cellular |

**Drive policy (preserved):** All AURIVO-controlled development files, SDKs, caches, and build outputs reside on the D: drive (DN-004). User-device storage is platform-determined and out of AURIVO's control.

---

## 8. Trust Boundaries

```mermaid
graph TD
    subgraph DeviceBoundary ["Device Boundary (Trusted Computing Base)"]
        subgraph AppBoundary ["Aurivo Life Manager App Boundary"]
            subgraph AlarmContext ["Aurivo Wake — Alarm Context (High Integrity)"]
                AlarmScheduler[Native OS Alarm Scheduler]
                AlarmState[Local Alarm State Machine]
            end
            subgraph AppContext ["Application Context"]
            end
        end
        subgraph OS ["Operating System (Android / iOS)"]
            AlarmOS[Native Alarm Service — AlarmManager / AlarmKit UNVERIFIED]
            KeyStore[Secure Key Store — Keystore / Keychain]
            Storage[Encrypted Local Storage]
        end
    end

    subgraph HouseholdBoundary ["Household / Family Boundary"]
        HouseholdData[Household Data — Encrypted, Role-Isolated]
    end

    subgraph CloudBoundary ["Cloud Boundary (Untrusted Network)"]
        CloudSync[Optional Encrypted Sync]
        CloudAI[Optional Cloud AI]
    end

    AlarmOS --> |triggers| AlarmScheduler
    KeyStore --> |protects keys| AppContext
    Storage --> |persists| AlarmState
    HouseholdData -.-> |optional sync| CloudSync
    CloudAI -.-> |optional, never alarm-critical| AppContext

    classDef trusted fill:#e1f5e1,stroke:#2e7d32;
    classDef untrusted fill:#ffebee,stroke:#c62828;
    classDef boundary fill:#e3f2fd,stroke:#1565c0;

    class DeviceBoundary,AppBoundary,AlarmContext boundary;
    class AlarmScheduler,AlarmState,OS,HouseholdData trusted;
    class CloudBoundary,CloudSync,CloudAI untrusted;
```

### Trust Boundary Definitions

| Boundary | What Crosses | Protection Mechanism | Verification Status |
|----------|-------------|---------------------|---------------------|
| Device boundary | App ↔ OS (alarm APIs, storage, key store, sensors) | Platform permissions; OS-enforced sandbox | Android VERIFIED; iOS UNVERIFIED (B-001) |
| Application boundary | Modules within app (Wake, Intelligence, Family, Daily, Patterns, Local AI) | Internal interfaces; deterministic scheduler isolated from AI | PROPOSED (to be enforced in Phase 4+) |
| Household boundary | Member data within a household | Role-based access control; household isolation (NFR-SEC-005) | PROPOSED |
| Cloud boundary | Device ↔ optional cloud backend | TLS 1.2+; AES-256 at rest; consent-gated; never required for alarms | PROPOSED (OQ-003 open) |
| AI model boundary | App ↔ local AI runtime (llama.cpp/whisper.cpp/Kokoro-82M) | In-process; no network; model integrity verification (NFR-SEC-006) | PROPOSED |

---

## 9. Data Flows

### 9.1 Alarm scheduling flow (offline-capable, AI-independent)

```
User sets alarm (Aurivo Daily / Aurivo Wake UI)
        │
        ▼
Aurivo Wake validates and persists alarm locally (encrypted storage)
        │
        ▼
Aurivo Wake calls native OS alarm API
        ├─ Android: AlarmManager.setExact() + SCHEDULE_EXACT_ALARM
        └─ iOS: AlarmKit (UNVERIFIED)
        │
        ▼
Native OS holds alarm independently of app and network
        │
        ▼
At scheduled time: OS delivers alarm → Aurivo Wake state machine (DELIVERED)
        │
        ▼
User acknowledges / snoozes → state transitions recorded locally
        │
        ▼
[If cloud sync enabled] State changes queued and synced on reconnection
```

**Key property:** No network, no AI model, no cloud service is involved in the scheduling or delivery path. Status: VERIFIED for Android; UNVERIFIED for iOS (B-001).

### 9.2 Voice command flow (offline-capable)

```
User speaks (microphone, optional permission)
        │
        ▼
whisper.cpp performs offline speech-to-text
        │
        ▼
Qwen2.5 (local) interprets intent
        │
        ▼
Aurivo Intelligence / Aurivo Wake acts on intent (set alarm, reminder, etc.)
        │
        ▼
Kokoro-82M (local TTS) speaks response
```

**Key property:** Entirely on-device; degrades gracefully to text input if models missing (FR-INTEL-007). Language quality: English supported; Urdu UNVERIFIED (no model supports it — B-002); Arabic vendor-claimed UNVERIFIED (B-003).

### 9.3 Family data flow (household boundary)

```
Parent configures child profile and consents (local, encrypted)
        │
        ▼
Child data stored locally, marked Highly Sensitive
        │
        ▼
[If parent consents to sync] Encrypted household changes queued
        │
        ▼
On reconnection: changes uploaded to optional cloud backend; other family devices download on reconnection
        │
        ▼
Conflict resolution if same data modified on multiple devices (user or automatic per FR-SYNC-004)
```

**Key property:** Child data never leaves device without explicit parent consent; household isolation enforced (NFR-SEC-005).

---

## 10. Offline and Online Operating Modes

### 10.1 Offline mode (default, always available)

| Function | Offline Behaviour | Evidence Source |
|----------|------------------|-----------------|
| Alarm scheduling | Native OS alarm; stored locally | OFFLINE_BEHAVIOUR_SPECIFICATION.md; NFR-REL-005, NFR-REL-006 |
| Alarm delivery | OS delivers independently of app/network | OFFLINE_BEHAVIOUR_SPECIFICATION.md |
| Alarm acknowledgement / snooze / escalation | Recorded locally | OFFLINE_BEHAVIOUR_SPECIFICATION.md |
| Missed-alarm detection | Local | OFFLINE_BEHAVIOUR_SPECIFICATION.md |
| Personal schedules / routines | Created and executed locally | OFFLINE_BEHAVIOUR_SPECIFICATION.md |
| Task management | Created/completed locally | OFFLINE_BEHAVIOUR_SPECIFICATION.md |
| Spoken reminders | Offline TTS (Kokoro-82M) | OFFLINE_BEHAVIOUR_SPECIFICATION.md |
| Voice commands | Offline STT (whisper.cpp) + local LLM | OFFLINE_BEHAVIOUR_SPECIFICATION.md |
| Behaviour learning | Local pattern recognition | OFFLINE_BEHAVIOUR_SPECIFICATION.md |
| Child profiles / school timetables | Stored locally | OFFLINE_BEHAVIOUR_SPECIFICATION.md |
| Consent management | Stored locally | OFFLINE_BEHAVIOUR_SPECIFICATION.md |
| Data export | Local file export | OFFLINE_BEHAVIOUR_SPECIFICATION.md |

**Verified:** Offline behaviour matrix from OFFLINE_BEHAVIOUR_SPECIFICATION.md.  
**Status:** VERIFIED (specification); AI language quality for Urdu/Arabic UNVERIFIED (B-002/B-003).

### 10.2 Online mode (optional enhancements)

| Function | Online Behaviour | Offline Fallback |
|----------|-----------------|-----------------|
| Cloud synchronisation | Cross-device sync | Queued for later sync |
| Account creation with email verification | Verification email sent | Account created unverified; verification queued |
| Password reset | Reset link emailed | Reset queued |
| Family invitation | Invitation emailed | Invitation queued |
| Optional cloud AI | Enhanced capabilities | Local models used |
| App store updates | Check for updates | Not available |
| Model download | Download new models | Use existing models |
| Crash reporting | Reports sent | Queued for later |

**Source:** OFFLINE_BEHAVIOUR_SPECIFICATION.md §5. Status: VERIFIED (specification); sync protocol details open (OQ-003).

### 10.3 Graceful degradation

- If AI models are missing or corrupt: app degrades to manual entry with user notification (FR-INTEL-007). Core functions (alarms, schedules) never depend on AI.
- If network is unavailable: all core functions continue; changes queued for sync.
- If exact-alarm permission is revoked: all exact alarms cancelled; user guided to restore (NFR-REL-004).
- If device reboots: alarms rescheduled via BOOT_COMPLETED receiver (NFR-REL-003).

---

## 11. Family and Household Boundaries

```mermaid
graph TD
    subgraph DeviceA ["Device A (Parent's Phone)"]
        LocalDataA[Local Encrypted Storage — Household H1 Data]
        AppA[Aurivo App — Parent Role]
    end

    subgraph DeviceB ["Device B (Child's Tablet)"]
        LocalDataB[Local Encrypted Storage — Child Profile H1]
        AppB[Aurivo App — Child Role]
    end

    subgraph DeviceC ["Device C (Other Household H2)"]
        LocalDataC[Local Encrypted Storage — Household H2 Data]
        AppC[Aurivo App — H2 Member]
    end

    subgraph Cloud ["Optional Cloud (Encrypted)"]
        SyncH1[Household H1 Sync State]
        SyncH2[Household H2 Sync State]
    end

    AppA --> |reads/writes| LocalDataA
    AppB --> |reads/writes| LocalDataB
    AppC --> |reads/writes| LocalDataC

    LocalDataA -.-> |optional encrypted sync| SyncH1
    LocalDataB -.-> |optional encrypted sync| SyncH1
    LocalDataC -.-> |optional encrypted sync| SyncH2

    SyncH1 -.X. SyncH2

    classDef isolated fill:#e1f5e1,stroke:#2e7d32;
    classDef shared fill:#fff3e0,stroke:#ef6c00;
    class DeviceA,DeviceB,DeviceC isolated;
    class Cloud shared;
```

### Household Boundary Rules

1. **Household isolation (NFR-SEC-005):** One household's data must not be accessible to members of another household. Zero successful cross-household accesses is the acceptance threshold.
2. **Role-based access:** Parent/guardian, child, caregiver roles with age-appropriate interfaces (FR-208, FR-209).
3. **Parental consent:** Child data (name, photo, DOB, school) requires explicit parent consent (NFR-PRIV-002).
4. **Parental access is role-limited, not unrestricted:** Each member retains privacy and personal control (MASTER_SPECIFICATION §3.3).
5. **Consent withdrawal:** Withdrawing consent stops processing immediately (PERMISSION_MATRIX.md § Consent vs Permission).
6. **Sync scope:** Household data syncs only within the same household; cross-household sync is impossible by design.

**Status:** PROPOSED (boundary rules); implementation in Phase 4+.

---

## 12. Platform Boundaries

| Aspect | Android | iOS | Cross-Platform Handling |
|--------|---------|-----|------------------------|
| Language | Kotlin | Swift | No shared UI; shared business logic and data contracts where practical (DN-003) |
| UI Framework | Jetpack Compose | SwiftUI / UIKit | Platform-native UI per platform |
| Alarm API | AlarmManager (VERIFIED) | AlarmKit (UNVERIFIED — B-001) | Thin shared interface; direct OS access on each platform |
| Secure storage | Keystore | Keychain | Abstracted via shared data contract; platform-native implementation |
| Local database | Encrypted SQLite / platform store | Encrypted SQLite / Core Data | Shared schema (Protobuf/SQLite contract per OQ-002 resolution) |
| AI inference | llama.cpp via JNI | llama.cpp via Obj-C++ / C binding | Shared model files (GGUF/ONNX); platform-native bindings |
| Health data | Health Connect | HealthKit (UNVERIFIED) | Optional; platform-native |
| Background execution | WorkManager / AlarmManager + boot receiver | BackgroundTasks (UNVERIFIED) | Platform-native |
| Notifications | POST_NOTIFICATIONS + FCM (optional) | UNUserNotificationCenter + APNs (optional) | Platform-native |
| Build environment | Windows workstation (JDK, Android SDK on D:) | Requires macOS/Xcode (RSK-014) | Remote Mac/CI strategy for iOS |

**Status:** Android platform boundary VERIFIED (docs/09-mobile-platform-architecture/ANDROID_PLATFORM.md, 23 official sources). iOS platform boundary UNVERIFIED (requires macOS/Xcode — RSK-014, B-001).

---

## 13. External Dependencies: Mandatory vs Optional

### Mandatory

| Dependency | Purpose | Platform | Verification Status |
|------------|---------|----------|---------------------|
| Android OS — AlarmManager | Exact alarm scheduling and delivery | Android | VERIFIED (developer.android.com, 2026-12-13) |
| iOS OS — AlarmKit | Alarm scheduling and delivery | iOS | UNVERIFIED (B-001; requires macOS/Xcode) |
| Local encrypted storage | Alarm state, schedules, profiles, consents | Both | VERIFIED (specification; implementation pending) |
| Platform secure store (Keystore/Keychain) | Encryption keys | Both | Android VERIFIED; iOS UNVERIFIED |

### Optional

| Dependency | Purpose | Platform | Verification Status |
|------------|---------|----------|---------------------|
| Health Connect | Sleep/health data for behaviour learning | Android | VERIFIED (API availability); optional permission |
| HealthKit | Sleep/health data for behaviour learning | iOS | UNVERIFIED |
| Calendar integration | Schedule import | Both | ASSUMED (out of scope for MVP) |
| Push notifications (FCM/APNs) | Cloud sync alerts | Both | ASSUMED (only if cloud sync enabled) |
| Optional cloud sync | Cross-device synchronisation | Both | PROPOSED (OQ-003 open) |
| Optional cloud AI | Enhanced AI capabilities | Both | PROPOSED (never required for alarms) |
| App stores | Distribution and updates | Both | ASSUMED |
| School integrations | School timetable import | Both | ASSUMED (out of scope for MVP) |
| Wearable integrations | Smartwatch alarms | Both | ASSUMED (Phase 8, out of scope for MVP) |

**Core rule (preserved):** Core alarm and routine experience must NOT depend on internet, cloud AI, or remote service. All optional dependencies degrade gracefully.

---

## 14. Preserved Phase 2 Blockers

The following Phase 2 exit gate blockers are preserved in this document and must NOT be closed:

| Blocker ID | Concern | Status in ARCH-01 | Location in Document |
|------------|---------|-------------------|---------------------|
| B-001 | iOS AlarmKit verification — behaviour not verified | UNVERIFIED | §6.2, §12, §13 |
| B-002 | Urdu language — no evaluated model supports Urdu | UNVERIFIED | §4, §9.2, §10.1 |
| B-003 | Arabic quality — vendor-claimed, unverified | UNVERIFIED | §4, §9.2, §10.1 |
| B-004 | Legal consent ages for GCC/Pakistan — unverified | ASSUMED (legal counsel required) | §11 |
| B-005 | Threat model — not yet created | UNVERIFIED | §8 (trust boundaries outlined; STRIDE threat model pending) |
| B-006 | Model update/rollback — not defined | PROPOSED | §9.2 (model integrity); rollback pending |
| B-007 | Test procedures and device matrix — not created | PROPOSED | §15 (testing requirements outlined) |
| B-008 | Performance baselines — not established | PROPOSED | §15 (benchmarks pending) |

---

## 15. Acceptance / Verification Criteria

| Criterion | ID | Status | Verification Method |
|-----------|----|--------|---------------------|
| Context diagram matches internal module boundaries | ACX-001 | PROPOSED | Review against DECISION_LOG DN-001 module table |
| All mandatory external dependencies identified | ACX-002 | VERIFIED | Cross-reference PERMISSION_MATRIX.md and OFFLINE_BEHAVIOUR_SPECIFICATION.md |
| Core alarm path contains no network/AI/cloud dependency | ACX-003 | VERIFIED (Android); UNVERIFIED (iOS) | Trace alarm flow from UI to OS API; confirm no cloud/AI in path |
| iOS AlarmKit dependency flagged UNVERIFIED | ACX-004 | UNVERIFIED | Mark per blocker B-001; verify in macOS/Xcode |
| Urdu/Arabic language items flagged UNVERIFIED | ACX-005 | UNVERIFIED | Mark per blockers B-002/B-003 |
| Family/household boundary defined with isolation rule | ACX-006 | PROPOSED | Review against NFR-SEC-005 and DATA_REQUIREMENTS.md ownership table |
| Offline mode covers all core functions | ACX-007 | VERIFIED | Cross-reference OFFLINE_BEHAVIOUR_SPECIFICATION.md §4 |
| Trust boundaries identified with protection mechanisms | ACX-008 | PROPOSED | Review trust boundary table; threat model pending (B-005) |

---

## 16. References

1. DECISION_LOG.md — DN-001, DN-002, DN-003, DN-004, DN-005
2. MASTER_SPECIFICATION.md — §1 (brand), §2 (governing principles), §3 (modules), §5 (data model), §6 (security/privacy), §7 (UX/accessibility)
3. PRODUCT_VISION.md — vision, target users, core capabilities, key product decisions, out of scope
4. OFFLINE_BEHAVIOUR_SPECIFICATION.md — offline/online function matrix, acceptance tests
5. PERMISSION_MATRIX.md — Android/iOS permissions, denial behaviour, consent vs permission
6. DATA_REQUIREMENTS.md — entities, sensitivity, retention, encryption, ownership
7. ALARM_STATE_MODEL.md — 13-state alarm state machine
8. RISK_REGISTER.md — RSK-001, RSK-006, RSK-007, RSK-014, RSK-016
9. OPEN_QUESTIONS.md — OQ-002, OQ-003, OQ-017 through OQ-023
10. docs/09-mobile-platform-architecture/ — ANDROID_PLATFORM.md, IOS_PLATFORM.md, PLATFORM_CAPABILITY_MATRIX.md
11. PHASE2_EXIT_GATE.md — Blockers B-001 through B-008

---

## 17. Change History

| Version | Date | Author | Change |
|---------|------|--------|--------|
| 1.0 | 2026-12-13 | Principal Software Architect | Initial Phase 3 architecture design: system context, actors, boundaries, external services, device dependencies, trust boundaries, data flows, offline/online modes, family/household boundaries, platform boundaries, mandatory vs optional dependencies, preserved Phase 2 blockers |

---