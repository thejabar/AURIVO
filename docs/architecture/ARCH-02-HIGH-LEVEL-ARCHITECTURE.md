# ARCH-02: High-Level Logical Architecture

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**Document ID:** ARCH-02  
**Version:** 1.0  
**Status:** PROPOSED (Phase 3 architecture design — NO implementation, NO SDK installs, NO model downloads, NO Git commits)  
**Owner:** Principal Software Architect  
**Related requirements:** All FR-* requirements; NFR-REL-001–006; NFR-PERF-001–005; NFR-RES-001–003; NFR-SEC-001–006; NFR-PRIV-001–005; NFR-ACC-001–006; NFR-MAIN-001–003  
**Related decisions:** DN-001 (brand), DN-002 (visual identity), DN-003 (native Kotlin + Swift with shared logic/contracts), DN-005 (AI stack: Qwen2.5 + llama.cpp + whisper.cpp + Kokoro-82M)  
**Assumptions:** Layered architecture with strict dependency direction; deterministic scheduler isolated from AI and network; shared business logic implemented once per platform with identical data contracts  
**Dependencies:** ARCH-01-SYSTEM-CONTEXT.md, MASTER_SPECIFICATION.md, DECISION_LOG.md, DATA_REQUIREMENTS.md, PERMISSION_MATRIX.md, OFFLINE_BEHAVIOUR_SPECIFICATION.md, ALARM_STATE_MODEL.md  
**Risks:** RSK-001 (OEM background restrictions), RSK-004 (model size on low-end), RSK-006 (cross-platform alarm risk), RSK-007 (AI unavailability → missed alarm), RSK-020 (threat model missing), RSK-021 (model update/rollback missing)  
**Technical detail:** Layer definitions with responsibilities/components/inputs/outputs/dependencies/data ownership/error handling/security boundary/offline behaviour/testing; component and dependency diagrams; circular dependency prevention; native codebase sharing strategy  
**References:** DECISION_LOG.md (DN-003, DN-005), MASTER_SPECIFICATION.md, ARCH-01-SYSTEM-CONTEXT.md, OFFLINE_BEHAVIOUR_SPECIFICATION.md, DATA_REQUIREMENTS.md, PERMISSION_MATRIX.md, RISK_REGISTER.md  
**Change history:** v1.0 — 2026-12-13 — Initial Phase 3 high-level architecture (layer definitions, component diagrams, circular dependency prevention, cross-platform sharing strategy)

---

## 1. Purpose

This document defines the high-level logical architecture of Aurivo Life Manager. It decomposes the system into architectural layers, specifies each layer's responsibilities, components, inputs, outputs, dependencies, data ownership, error handling, security boundary, offline behaviour, and testing requirements. It defines component and dependency relationships, establishes rules for preventing circular dependencies, and specifies how the two native codebases (Kotlin on Android, Swift on iOS) share business logic and data contracts without sharing UI.

**Governing principle (preserved):** Core alarm and routine experience must NOT depend on internet, cloud AI, or any remote service. The Scheduling/Alarm Engine layer is isolated from AI, network, and cloud layers.

---

## 2. Scope

### In scope

- Fourteen architectural layers: Presentation, Application Orchestration, Domain Services, Scheduling/Alarm Engine, Family/Household, Personal Routine, School/Child, Intelligence/Recommendation, Local AI Runtime, Voice/Language, Notification, Local Persistence, Synchronisation, Backend Services, Security/Privacy, Observability/Diagnostics.
- For each layer: responsibilities, components, inputs, outputs, dependencies, data ownership, error handling, security boundary, offline behaviour, testing requirements.
- Component diagram and dependency diagram (Mermaid).
- Circular dependency prevention rules.
- Cross-platform sharing strategy: how Kotlin and Swift codebases share business logic and data contracts (UI not shared, per DN-003).

### Out of scope

- Detailed class design, API method signatures, database schema definitions (beyond data contract principles).
- UI wireframes or visual design (DN-002 covers visual identity; UI is platform-native).
- Backend service implementation (optional cloud sync is identified but not designed here).
- SDK installation, model downloads, or benchmark execution (Phase 3 is design only).

---

## 3. Layer Definitions

Fourteen layers are defined, ordered by dependency direction (higher-numbered layers are more foundational; lower-numbered layers depend on them but never vice versa). The dependency rule: **a layer may depend only on layers below it; never on layers above or at the same level.**

### Layer 1 — Presentation

| Attribute | Specification |
|-----------|---------------|
| **Responsibilities** | Renders platform-native UI; captures user input; displays alarms, reminders, schedules, family readiness, settings; accessibility rendering (screen readers, large text, high contrast, reduced motion, RTL); offline/online indicators |
| **Components** | Android: Jetpack Compose activities/fragments/composables. iOS: SwiftUI/UIKit view controllers/views. Screen register implementations (docs/05-user-journeys/SCREEN_REGISTER.md, 27 screens). Platform-specific accessibility wrappers |
| **Inputs** | User gestures/touch/voice; navigation intents; view models or presenters from Application Orchestration; theme and brand assets (DN-002 deep navy upside-down V symbol) |
| **Outputs** | Rendered UI frames; user action events; accessibility notifications; offline/sync status indicators |
| **Dependencies** | Application Orchestration (layer 2) only |
| **Data ownership** | None (transient UI state only); does not own business data |
| **Error handling** | Displays error messages and recovery guidance from orchestration layer; never crashes on invalid input |
| **Security boundary** | UI is within app sandbox; no sensitive data logged to screen without consent; child data masked per role |
| **Offline behaviour** | Renders cached/local data; shows "Offline" indicator and "Sync pending" indicator (OFFLINE_BEHAVIOUR_SPECIFICATION.md §6) |
| **Testing requirements** | UI tests per screen; accessibility tests (TalkBack/VoiceOver); RTL layout tests (Urdu/Arabic — UNVERIFIED quality); screenshot tests; no arbitrary performance claims |
| **Status** | PROPOSED |

### Layer 2 — Application Orchestration

| Attribute | Specification |
|-----------|---------------|
| **Responsibilities** | Coordinates use cases across layers; translates user actions into domain service calls; manages navigation state; enforces the "alarm never depends on AI/network" rule at orchestration boundary |
| **Components** | Use-case interactors (set alarm, acknowledge alarm, create routine, consent change); view model / presenter equivalents; flow controllers for alarm-acknowledge-escalation sequences |
| **Inputs** | User actions from Presentation; domain events from Domain Services |
| **Outputs** | View state to Presentation; commands to Domain Services / Scheduling/Alarm Engine |
| **Dependencies** | Domain Services (layer 3), Scheduling/Alarm Engine (layer 4) |
| **Data ownership** | Transient orchestration state only |
| **Error handling** | Converts domain errors into user-facing messages; recovery paths per ERROR_AND_RECOVERY_SPECIFICATION.md |
| **Security boundary** | Enforces role-based permissions before delegating to domain services; audits sensitive actions |
| **Offline behaviour** | Functions fully offline; queues mutating operations for sync |
| **Testing requirements** | Unit tests for each use case; integration tests with domain services; alarm-path tests must exclude AI/mock network |
| **Status** | PROPOSED |

### Layer 3 — Domain Services

| Attribute | Specification |
|-----------|---------------|
| **Responsibilities** | Pure business logic: alarm validation, routine scheduling logic, family membership validation, consent validation, behaviour inference application, schedule conflict detection |
| **Components** | Alarm domain service, routine domain service, family domain service, consent domain service, behaviour domain service, preparation engine domain service |
| **Inputs** | Commands from Application Orchestration; raw data from Local Persistence |
| **Outputs** | Domain events; validated commands; inference results with confidence scores |
| **Dependencies** | Local Persistence (layer 12); Security/Privacy (layer 14) for validation |
| **Data ownership** | Does not persist data; owns in-memory domain state during a request |
| **Error handling** | Returns typed domain errors (validation, permission, conflict, not-found); never throws unrecoverable exceptions across layer boundary |
| **Security boundary** | Validates consent and role-based access before any data operation; child-data access requires parent consent |
| **Offline behaviour** | Fully offline; all domain logic executes locally |
| **Testing requirements** | Unit tests for every domain rule; property-based tests for scheduling logic; no network or AI mocks required for core domain |
| **Status** | PROPOSED |

### Layer 4 — Scheduling / Alarm Engine (Aurivo Wake)

| Attribute | Specification |
|-----------|---------------|
| **Responsibilities** | Native OS alarm scheduling and delivery; alarm state machine (13 states, ALARM_STATE_MODEL.md); snooze, escalation, missed-alarm detection; reboot rescheduling; permission revocation detection and recovery; reliability diagnostics |
| **Components** | Alarm scheduler (native OS bridge), alarm state machine, snooze manager, escalation manager, missed-alarm detector, boot-reschedule receiver, reliability diagnostic service, emergency fallback notification |
| **Inputs** | Alarm set requests (Domain Services); OS alarm callbacks; boot completed events; permission change events |
| **Outputs** | OS alarm registrations; alarm state transitions; delivery/acknowledgement/snooze events; diagnostic reports |
| **Dependencies** | Local Persistence (layer 12); OS alarm APIs (Android AlarmManager / iOS AlarmKit — UNVERIFIED); Security/Privacy (layer 14) for key access |
| **Data ownership** | Owns alarm entity and alarm occurrence entity lifecycle (DATA_REQUIREMENTS.md) |
| **Error handling** | Permission revocation → recovery_required state + user guidance; boot failure → reschedule on next boot; OS delivery failure → missed-alarm detection + escalation |
| **Security boundary** | Runs within app sandbox; alarm data encrypted at rest; no AI or network in the alarm trigger path |
| **Offline behaviour** | **Fully offline — alarms schedule, deliver, acknowledge, snooze, escalate without any network or AI involvement** |
| **Testing requirements** | Alarm scheduling tests; background execution tests; reboot/recovery tests; permission revocation detection within 5 minutes (NFR-REL-004); alarm must ring with AI crashed and network disabled (NFR-REL-006) |
| **Status** | VERIFIED (Android behaviour); UNVERIFIED (iOS AlarmKit — B-001) |

### Layer 5 — Family / Household (Aurivo Family)

| Attribute | Specification |
|-----------|---------------|
| **Responsibilities** | Household creation and lifecycle; member management; role assignment (parent/child/guardian/caregiver); household isolation; shared calendar; family readiness dashboard; emergency overrides; household time-zone settings |
| **Components** | Household service, membership service, role service, readiness dashboard service, emergency override service |
| **Inputs** | Household commands (create, invite, remove member); role changes; shared calendar events |
| **Outputs** | Household state changes; membership events; readiness state; audit log entries |
| **Dependencies** | Local Persistence (layer 12); Security/Privacy (layer 14); Synchronisation (layer 13, optional) |
| **Data ownership** | Owns household, membership, and role entities (DATA_REQUIREMENTS.md); child data Highly Sensitive |
| **Error handling** | Cross-household access blocked; consent denial → operation rejected; household closure → 30-day grace period |
| **Security boundary** | Household isolation enforced (NFR-SEC-005); role-based access; parent consent required for child data |
| **Offline behaviour** | Household data available locally; changes queued for optional sync |
| **Testing requirements** | Household isolation tests (0 cross-household accesses); role-based access tests; consent flow tests; multi-device sync conflict tests |
| **Status** | PROPOSED |

### Layer 6 — Personal Routine (Aurivo Daily)

| Attribute | Specification |
|-----------|---------------|
| **Responsibilities** | Personal schedules, tasks, appointments, medication reminders (opt-in), shopping, travel preparation, focus sessions, rest/sleep routines, tomorrow's agenda, previous-evening preparation engine for children |
| **Components** | Schedule service, task service, appointment service, medication service, preparation engine service, focus session service |
| **Inputs** | Schedule/task creation requests; user completion confirmations; time-zone and travel data |
| **Outputs** | Schedule state; task completion events; reminder triggers; preparation checklist |
| **Dependencies** | Scheduling/Alarm Engine (layer 4) for reminder timing; Local Persistence (layer 12); Voice/Language (layer 10) for spoken reminders |
| **Data ownership** | Owns schedule, task, appointment entities |
| **Error handling** | Invalid schedule rejected; missed tasks flagged; medication reminders opt-in only with explicit consent |
| **Security boundary** | Personal data access limited to the owning user; household tasks visible per role |
| **Offline behaviour** | Fully offline; schedules and tasks execute without network |
| **Testing requirements** | Schedule creation/execution tests; task completion tests; preparation engine tests; offline 30-day operation (NFR-REL-005) |
| **Status** | PROPOSED |

### Layer 7 — School / Child (Aurivo Daily + Aurivo Family)

| Attribute | Specification |
|-----------|---------------|
| **Responsibilities** | Child school profiles, class/grade, timetable, homework, exams, sports, events, uniform, lunch/bag prep, transport, holidays, special days; age-appropriate interfaces |
| **Components** | Child profile service, school timetable service, homework/exam service, transport service, age-appropriate UI coordinator |
| **Inputs** | Child profile data (parent-entered, consented); timetable entries; school events |
| **Outputs** | Child schedule view; preparation checklist; acknowledgement requests to parents |
| **Dependencies** | Family/Household (layer 5) for consent and role; Local Persistence (layer 12); Presentation (layer 1) for age-appropriate rendering |
| **Data ownership** | Owns child profile and school timetable entities (Highly Sensitive — DATA_REQUIREMENTS.md) |
| **Error handling** | Missing consent → child data features disabled; invalid timetable rejected; data correction/deletion per user request |
| **Security boundary** | Child data requires parent consent (NFR-PRIV-002); parental access role-limited, not unrestricted; never transmitted without consent |
| **Offline behaviour** | Fully offline; timetable and preparation available without network |
| **Testing requirements** | Child profile consent tests; timetable tests; age-appropriate UI tests; data deletion tests |
| **Status** | PROPOSED (legal consent ages unverified — B-004) |

### Layer 8 — Intelligence / Recommendation (Aurivo Intelligence + Aurivo Patterns)

| Attribute | Specification |
|-----------|---------------|
| **Responsibilities** | Personalised reminders and recommendations; behaviour inference coordination; confidence scores and explainable inferences; schedule conflict detection; missed task detection; never interprets uncertain sensor data as confirmed behaviour |
| **Components** | Recommendation engine, behaviour inference coordinator, conflict detector, explanation generator, preference service |
| **Inputs** | Behaviour observations (Local AI Runtime); schedule/routine data; user corrections and feedback |
| **Outputs** | Recommendations with confidence scores; explanations; corrected profiles; behaviour summaries |
| **Dependencies** | Local AI Runtime (layer 9); Local Persistence (layer 12); Security/Privacy (layer 14) for consent |
| **Data ownership** | Owns behaviour profile/inference entities; inferences marked with confidence and basis |
| **Error handling** | Uncertain inferences not presented as facts; user can inspect, correct, reset, delete learned profiles; degraded to no recommendations if models unavailable |
| **Security boundary** | Behaviour data encrypted at rest; never sent to cloud AI without explicit consent; consent withdrawal stops processing immediately |
| **Offline behaviour** | Fully offline inference; learning patterns stored locally |
| **Testing requirements** | Confidence score tests; explainability tests; correction/reset/delete tests; uncertain-data handling tests |
| **Status** | PROPOSED (Urdu/Arabic language quality UNVERIFIED — B-002/B-003) |

### Layer 9 — Local AI Runtime (Aurivo Local AI)

| Attribute | Specification |
|-----------|---------------|
| **Responsibilities** | On-device inference: LLM (Qwen2.5 0.5B/1.5B/7B by device tier), STT (whisper.cpp), TTS (Kokoro-82M); model loading and unloading; model integrity verification; resource management (RAM/ battery) by device tier |
| **Components** | llama.cpp binding (JNI on Android / Obj-C++ on iOS); whisper.cpp binding; Kokoro-82M binding; model manager; integrity verifier (checksum/signature); inference scheduler; quantisation manager |
| **Inputs** | Text for LLM inference; audio for STT; text for TTS; model files; inference requests from Intelligence/Recommendation and Voice/Language |
| **Outputs** | LLM responses; transcriptions; spoken audio; model load/unload events; integrity verification results |
| **Dependencies** | Local Persistence (layer 12) for model storage; Security/Privacy (layer 14) for model integrity; device capabilities for tier selection |
| **Data ownership** | Owns model files and inference sessions; does not own user data |
| **Error handling** | Model load failure → graceful degradation to manual entry with notification (FR-INTEL-007); corrupt model → rejected by integrity check; OOM → unload and retry with smaller model |
| **Security boundary** | Model files integrity-verified before loading (NFR-SEC-006); inference entirely on-device, no network; model updates require integrity verification |
| **Offline behaviour** | Fully offline; all inference local; model download optional and queued |
| **Testing requirements** | Model loading tests; integrity verification tests; inference tests per device tier; graceful degradation tests; OOM handling tests |
| **Status** | PROPOSED (Urdu unsupported — B-002; Arabic vendor-claimed — B-003; model rollback missing — B-006) |

### Layer 10 — Voice / Language

| Attribute | Specification |
|-----------|---------------|
| **Responsibilities** | Voice interaction pipeline: wake word (optional), speech-to-text via whisper.cpp, text-to-speech via Kokoro-82M, language selection per user/family member, custom pronunciation, speaking speed and tone, name pronunciation settings |
| **Components** | STT pipeline, TTS pipeline, language manager, voice selector, pronunciation settings, audio output manager |
| **Inputs** | Microphone audio (optional permission); text for TTS; language/voice preferences |
| **Outputs** | Transcribed text; spoken audio; language change events |
| **Dependencies** | Local AI Runtime (layer 9) for STT/TTS engines; Local Persistence (layer 12) for preferences; Security/Privacy (layer 14) for microphone consent |
| **Data ownership** | Owns voice/language preferences; does not store recordings unless explicitly consented |
| **Error handling** | Microphone denied → text input fallback; TTS failure → text display fallback; missing language → English fallback with user notification |
| **Security boundary** | Microphone access requires permission; recordings not stored without consent; no cloud speech services |
| **Offline behaviour** | Fully offline STT/TTS; degrades gracefully if models missing |
| **Testing requirements** | STT/TTS tests per language (English VERIFIED-capable; Urdu UNVERIFIED — B-002; Arabic UNVERIFIED — B-003); fallback tests; language switch tests |
| **Status** | PROPOSED |

### Layer 11 — Notification

| Attribute | Specification |
|-----------|---------------|
| **Responsibilities** | Displays alarm and reminder notifications; notification channels/categories; DND and focus-mode handling; emergency fallback notification; vibration/visual alternatives for hearing accessibility |
| **Components** | Notification builder, channel manager, DND handler, accessibility alert manager (vibration/visual/flashlight) |
| **Inputs** | Alarm delivery events (layer 4); reminder events (layer 8/10); user notification preferences |
| **Outputs** | OS notifications; vibration patterns; visual alerts |
| **Dependencies** | OS notification APIs (Android POST_NOTIFICATIONS / iOS UNUserNotificationCenter); Security/Privacy (layer 14) for notification consent |
| **Data ownership** | Transient notification state only |
| **Error handling** | Notification permission denied → user guided to settings; DND active → visual/vibration fallback; notification failure logged and reported |
| **Security boundary** | Notification content limited per user preference; child data not in notification content without consent |
| **Offline behaviour** | Local notifications work offline; push notifications (FCM/APNs) optional and network-dependent |
| **Testing requirements** | Notification delivery tests; DND behaviour tests; accessibility alert tests; permission denial tests |
| **Status** | PROPOSED (iOS background notification behaviour UNVERIFIED) |

### Layer 12 — Local Persistence

| Attribute | Specification |
|-----------|---------------|
| **Responsibilities** | Encrypted local storage of all application data; database schema management; data retention enforcement; export/import; backup/restore; encryption key management via platform secure store |
| **Components** | Encrypted database (SQLite + SQLCipher or platform equivalent); DAOs/repositories per entity; retention policy engine; export/import service; backup/restore service; key store wrapper |
| **Inputs** | Write requests from all upper layers; read queries; retention/deletion triggers; export requests |
| **Outputs** | Query results; persisted entities; export files; backup/restore confirmation; audit log entries |
| **Dependencies** | Security/Privacy (layer 14) for encryption keys; platform secure store (Keystore/Keychain); file system |
| **Data ownership** | Owns all persisted entities per DATA_REQUIREMENTS.md ownership table |
| **Error handling** | Corrupt database → recovery from backup; storage exhaustion → user notification; write failure → retry with backoff; encryption failure → operation blocked |
| **Security boundary** | All personal data AES-256 encrypted at rest; keys in platform secure store; household isolation enforced at query level |
| **Offline behaviour** | Primary data store; all operations local; sync queue persisted locally for later upload |
| **Testing requirements** | Encryption tests (at rest and in transit); key storage tests; retention policy tests; export/import tests; backup/restore tests; storage exhaustion tests |
| **Status** | PROPOSED |

### Layer 13 — Synchronisation

| Attribute | Specification |
|-----------|---------------|
| **Responsibilities** | Optional encrypted cloud synchronisation; change queue management; conflict detection and resolution; state reconciliation; retry with exponential backoff; sync status indicators |
| **Components** | Sync engine, change queue, conflict detector, conflict resolution UI, retry scheduler, sync status provider |
| **Inputs** | Local changes from Local Persistence; remote changes from Backend Services; sync enable/disable consent |
| **Outputs** | Uploaded changes; downloaded changes; reconciliation results; sync status |
| **Dependencies** | Backend Services (layer 14 in dependency order — note: Backend Services is listed as layer 14 in the document numbering but functionally sits below Synchronisation); Local Persistence (layer 12); Security/Privacy (layer 14) for TLS and consent |
| **Data ownership** | Does not own data; manages sync metadata and sync records |
| **Error handling** | Network failure → queue and retry; conflict → user resolution for critical data, automatic for non-critical; partial sync → failed items remain queued |
| **Security boundary** | TLS 1.2+ in transit; AES-256 at rest before upload; consent-gated; child data never synced without explicit parent consent |
| **Offline behaviour** | All changes queued locally; sync resumes on reconnection; app fully functional while offline |
| **Testing requirements** | Sync queue tests; conflict detection/resolution tests; retry/backoff tests; partial sync tests; offline-then-sync tests |
| **Status** | PROPOSED (sync protocol and conflict resolution not yet researched — OQ-003) |

### Layer 14 — Backend Services (optional)

| Attribute | Specification |
|-----------|---------------|
| **Responsibilities** | Optional cloud backend: encrypted data storage, sync endpoint, account services, optional cloud AI endpoint |
| **Components** | Sync API, account service, optional cloud AI API, device registration, revocation service |
| **Inputs** | Sync requests from Synchronisation layer; account operations; optional cloud AI requests |
| **Outputs** | Synced data; account tokens; optional cloud AI responses |
| **Dependencies** | Security/Privacy (layer 15 in document numbering — Security/Privacy spans all layers); network; TLS termination |
| **Data ownership** | Stores only synced copies of user-consented data; does not own source of truth (local device is source of truth) |
| **Error handling** | Service unavailable → sync queued; invalid token → re-authentication required; partial failure → per-item error reporting |
| **Security boundary** | TLS 1.2+; certificate validation; authentication tokens in secure store; never required for alarms |
| **Offline behaviour** | Not available offline; all core functions work without it |
| **Testing requirements** | Sync API tests; authentication tests; error handling tests; never-required-for-alarms tests |
| **Status** | PROPOSED (optional; never required for core alarm/routine experience) |

### Layer 15 — Security / Privacy

| Attribute | Specification |
|-----------|---------------|
| **Responsibilities** | Cross-cutting security and privacy: encryption at rest/in transit, key management, session management, authentication, RBAC, consent management, data minimisation, child-data protection, audit logging, model integrity verification |
| **Components** | Encryption service, key store wrapper, session manager, consent manager, RBAC enforcer, audit logger, data minimisation checker |
| **Inputs** | Security requests from all layers; consent changes; authentication events |
| **Outputs** | Security decisions (allow/deny); encryption/decryption results; audit entries; consent state |
| **Dependencies** | Platform secure store (Keystore/Keychain); cryptographic primitives; Local Persistence (layer 12) for audit log |
| **Data ownership** | Owns consent records and audit log; enforces ownership rules for all other data |
| **Error handling** | Security failure → operation denied and logged; consent withdrawal → immediate processing stop; key compromise → re-key and user notification |
| **Security boundary** | This IS the security boundary; all data leaving the device must be encrypted and consented |
| **Offline behaviour** | Consent and audit decisions made locally; encryption local; no network required |
| **Testing requirements** | Encryption tests; consent management tests; RBAC tests; audit logging tests; household isolation tests |
| **Status** | PROPOSED (threat model missing — B-005) |

### Layer 16 — Observability / Diagnostics

| Attribute | Specification |
|-----------|---------------|
| **Responsibilities** | Alarm reliability diagnostics; crash reporting (queued offline); performance tracing (no arbitrary metrics); battery impact monitoring; log collection and export; health checks |
| **Components** | Diagnostic collector, reliability reporter, crash reporter, trace exporter, health check service, log exporter |
| **Inputs** | Alarm state transitions; crash events; performance traces; battery events; user-initiated diagnostics |
| **Outputs** | Diagnostic reports; crash reports (queued); health check results; exportable logs |
| **Dependencies** | Local Persistence (layer 12) for log storage; Synchronisation (layer 13) for optional crash report upload |
| **Data ownership** | Owns diagnostic and log data; user-consented only |
| **Error handling** | Diagnostic collection failure → silent skip; crash report queue full → drop oldest non-critical; log export failure → user notification |
| **Security boundary** | Diagnostic data may contain sensitive information; export requires user consent; no personal data in crash reports without consent |
| **Offline behaviour** | Diagnostics collected locally; reports queued for later upload |
| **Testing requirements** | Diagnostic collection tests; crash report queue tests; health check tests; export tests |
| **Status** | PROPOSED (performance baselines missing — B-008) |

---

## 4. Component Diagram (Mermaid)

```mermaid
graph TD
    %% Presentation
    subgraph L1_Presentation ["Layer 1 — Presentation (Native UI)"]
        UI_Android[Android UI — Jetpack Compose]
        UI_iOS[iOS UI — SwiftUI / UIKit]
        UI_A11y[Accessibility — screen reader, large text, RTL]
    end

    %% Application Orchestration
    subgraph L2_Orchestration ["Layer 2 — Application Orchestration"]
        Orch_UseCases[Use-case Interactors]
        Orch_Navigation[Navigation State]
        Orch_Flow[Alarm Acknowledge → Escalation Flow]
    end

    %% Domain Services
    subgraph L3_Domain ["Layer 3 — Domain Services"]
        DS_Alarm[Alarm Domain Service]
        DS_Routine[Routine Domain Service]
        DS_Family[Family Domain Service]
        DS_Consent[Consent Domain Service]
        DS_Behaviour[Behaviour Domain Service]
        DS_Preparation[Preparation Engine]
    end

    %% Scheduling / Alarm Engine
    subgraph L4_Wake ["Layer 4 — Scheduling / Alarm Engine (Aurivo Wake)"]
        AE_Scheduler[Native Alarm Scheduler]
        AE_StateMachine[13-State Alarm State Machine]
        AE_Snooze[Snooze Manager]
        AE_Escalation[Escalation Manager]
        AE_Missed[Missed-Alarm Detector]
        AE_Boot[Boot Reschedule Receiver]
        AE_Diag[Reliability Diagnostics]
    end

    %% Family / Household
    subgraph L5_Family ["Layer 5 — Family / Household (Aurivo Family)"]
        FH_Household[Household Service]
        FH_Membership[Membership Service]
        FH_Roles[Role Service]
        FH_Readiness[Readiness Dashboard]
        FH_Emergency[Emergency Override]
    end

    %% Personal Routine
    subgraph L6_Daily ["Layer 6 — Personal Routine (Aurivo Daily)"]
        PR_Schedule[Schedule Service]
        PR_Task[Task Service]
        PR_Appointment[Appointment Service]
        PR_Medication[Medication Service]
        PR_Preparation[Preparation Engine Service]
    end

    %% School / Child
    subgraph L7_School ["Layer 7 — School / Child"]
        SC_Profile[Child Profile Service]
        SC_Timetable[School Timetable Service]
        SC_Homework[Homework / Exam Service]
        SC_Transport[Transport Service]
    end

    %% Intelligence / Recommendation
    subgraph L8_Intel ["Layer 8 — Intelligence / Recommendation"]
        I_Recommendation[Recommendation Engine]
        I_Inference[Behaviour Inference Coordinator]
        I_Conflict[Conflict Detector]
        I_Explanation[Explanation Generator]
    end

    %% Local AI Runtime
    subgraph L9_LocalAI ["Layer 9 — Local AI Runtime (Aurivo Local AI)"]
        AI_LLM[Qwen2.5 LLM — llama.cpp]
        AI_STT[whisper.cpp STT]
        AI_TTS[Kokoro-82M TTS]
        AI_ModelMgr[Model Manager + Integrity Verifier]
    end

    %% Voice / Language
    subgraph L10_Voice ["Layer 10 — Voice / Language"]
        V_STTPipeline[STT Pipeline]
        V_TTSPipeline[TTS Pipeline]
        V_LangMgr[Language Manager]
        V_Voice[Voice Selector + Pronunciation]
    end

    %% Notification
    subgraph L11_Notification ["Layer 11 — Notification"]
        N_Builder[Notification Builder]
        N_Channels[Channel Manager]
        N_A11y[Accessibility Alerts — vibration/visual]
    end

    %% Local Persistence
    subgraph L12_Persistence ["Layer 12 — Local Persistence"]
        LP_DB[Encrypted Local Database]
        LP_Retention[Retention Policy Engine]
        LP_Export[Export / Backup / Restore]
        LP_Keys[Key Store Wrapper]
    end

    %% Synchronisation
    subgraph L13_Sync ["Layer 13 — Synchronisation (Optional)"]
        S_Engine[Sync Engine]
        S_Queue[Change Queue]
        S_Conflict[Conflict Detection / Resolution]
        S_Retry[Retry with Backoff]
    end

    %% Backend Services
    subgraph L14_Backend ["Layer 14 — Backend Services (Optional)"]
        B_SyncAPI[Sync API]
        B_Account[Account Service]
        B_CloudAI[Optional Cloud AI API]
    end

    %% Security / Privacy
    subgraph L15_Security ["Layer 15 — Security / Privacy (Cross-cutting)"]
        Sec_Encryption[Encryption Service]
        Sec_Consent[Consent Manager]
        Sec_RBAC[RBAC Enforcer]
        Sec_Audit[Audit Logger]
        Sec_Session[Session Manager]
    end

    %% Observability
    subgraph L16_Observability ["Layer 16 — Observability / Diagnostics"]
        Obs_Diag[Diagnostic Collector]
        Obs_Crash[Crash Reporter]
        Obs_Health[Health Check Service]
    end

    %% Dependency direction: higher layers call lower layers
    UI_Android --> Orch_UseCases
    UI_iOS --> Orch_UseCases
    UI_A11y --> Orch_UseCases

    Orch_UseCases --> DS_Alarm
    Orch_UseCases --> DS_Routine
    Orch_UseCases --> DS_Family
    Orch_UseCases --> DS_Consent
    Orch_UseCases --> DS_Behaviour
    Orch_UseCases --> DS_Preparation

    DS_Alarm --> AE_Scheduler
    DS_Routine --> AE_Scheduler
    DS_Alarm --> AE_StateMachine
    AE_Scheduler --> AE_Snooze
    AE_Scheduler --> AE_Escalation
    AE_Scheduler --> AE_Missed
    AE_Scheduler --> AE_Boot
    AE_Scheduler --> AE_Diag

    DS_Family --> FH_Household
    DS_Family --> FH_Membership
    DS_Family --> FH_Roles

    DS_Routine --> PR_Schedule
    DS_Routine --> PR_Task

    DS_Behaviour --> I_Recommendation
    DS_Behaviour --> I_Inference

    I_Recommendation --> AI_LLM
    I_Inference --> AI_LLM
    V_STTPipeline --> AI_STT
    V_TTSPipeline --> AI_TTS

    DS_Consent --> Sec_Consent
    Sec_RBAC -.-> |enforces on| DS_Alarm
    Sec_RBAC -.-> |enforces on| DS_Family
    Sec_RBAC -.-> |enforces on| DS_Routine

    LP_DB -.-> |stores| DS_Alarm
    LP_DB -.-> |stores| FH_Household
    LP_DB -.-> |stores| PR_Schedule
    LP_DB -.-> |stores| SC_Profile
    LP_Keys --> Sec_Encryption

    S_Engine --> LP_DB
    S_Queue --> S_Engine
    S_Conflict --> S_Engine
    S_Retry --> S_Engine
    S_Engine --> B_SyncAPI

    Obs_Diag --> AE_Diag
    Obs_Crash -.-> |queued| S_Queue

    %% CRITICAL: No arrows from AE_* to AI_*, B_*, or S_* (alarm isolation)
    classDef alarmLayer fill:#e1f5e1,stroke:#2e7d32,stroke-width:2px;
    classDef aiLayer fill:#fff3e0,stroke:#ef6c00;
    classDef cloudLayer fill:#ffebee,stroke:#c62828;
    classDef uiLayer fill:#e3f2fd,stroke:#1565c0;

    class AE_Scheduler,AE_StateMachine,AE_Snooze,AE_Escalation,AE_Missed,AE_Boot,AE_Diag alarmLayer;
    class AI_LLM,AI_STT,AI_TTS,AI_ModelMgr aiLayer;
    class B_SyncAPI,B_Account,B_CloudAI cloudLayer;
    class S_Engine,S_Queue,S_Conflict,S_Retry cloudLayer;
    class UI_Android,UI_iOS,UI_A11y uiLayer;

    linkStyle default stroke-width:1px,fill:none,stroke:#999;
```

**Key architectural constraint visible in diagram:** There are NO dependency arrows from Layer 4 (Scheduling/Alarm Engine) to Layer 9 (Local AI Runtime), Layer 13 (Synchronisation), or Layer 14 (Backend Services). The alarm engine depends only on Local Persistence and OS alarm APIs. This enforces NFR-REL-006 (AI-independent alarms) and the core rule that core alarm experience must not depend on internet, cloud AI, or remote service.

---

## 5. Dependency Diagram (Mermaid)

```mermaid
graph TD
    %% Layers ordered top (Presentation) to bottom (foundational)
    L1[Layer 1 — Presentation]
    L2[Layer 2 — Application Orchestration]
    L3[Layer 3 — Domain Services]
    L4[Layer 4 — Scheduling / Alarm Engine]
    L5[Layer 5 — Family / Household]
    L6[Layer 6 — Personal Routine]
    L7[Layer 7 — School / Child]
    L8[Layer 8 — Intelligence / Recommendation]
    L9[Layer 9 — Local AI Runtime]
    L10[Layer 10 — Voice / Language]
    L11[Layer 11 — Notification]
    L12[Layer 12 — Local Persistence]
    L13[Layer 13 — Synchronisation — Optional]
    L14[Layer 14 — Backend Services — Optional]
    L15[Layer 15 — Security / Privacy — Cross-cutting]
    L16[Layer 16 — Observability / Diagnostics]

    %% Strict downward dependencies only
    L1 --> L2
    L2 --> L3
    L2 --> L4
    L3 --> L4
    L3 --> L12
    L4 --> L12
    L5 --> L12
    L5 --> L13
    L6 --> L4
    L6 --> L10
    L6 --> L12
    L7 --> L5
    L7 --> L12
    L8 --> L9
    L8 --> L12
    L9 --> L12
    L10 --> L9
    L10 --> L12
    L11 --> L15
    L12 --> L15
    L13 --> L12
    L13 --> L14
    L14 --> L15
    L15 -.-> |platform secure store| OS[OS Secure Store — Keystore / Keychain]
    L16 --> L12
    L16 --> L13

    %% OS alarm APIs called directly by Layer 4 (bypassing layer stack for reliability)
    L4 --> OS_Alarm[OS Alarm APIs — AlarmManager / AlarmKit UNVERIFIED]

    classDef alarmLayer fill:#e1f5e1,stroke:#2e7d32,stroke-width:2px;
    classDef aiLayer fill:#fff3e0,stroke:#ef6c00;
    classDef cloudLayer fill:#ffebee,stroke:#c62828;
    classDef crossLayer fill:#e3f2fd,stroke:#1565c0;

    class L4 alarmLayer;
    class L9 aiLayer;
    class L13,L14 cloudLayer;
    class L15 crossLayer;

    linkStyle default stroke-width:1px,fill:none,stroke:#666;
    style L4 stroke-width:3px;
    style L9 stroke-width:3px;
```

**Dependency rule:** Arrows point only downward. Layer N may call layers N+1 through L16, OS secure store, and OS alarm APIs (for L4 only). Layer 4 (Alarm Engine) has the most permissive downward reach because it must remain functional when all upper layers are unavailable.

---

## 6. Circular Dependency Prevention

Circular dependencies are prohibited by the following rules:

### Rule 1: Strict layer ordering

Layers are totally ordered by dependency direction (1 → 16). A component in layer N may import or call only components in layers N+1 through L16 (or OS services directly for L4 alarm APIs). No component may call a component in a lower-numbered layer.

| Violation example | Prevention |
|-------------------|------------|
| Domain Services (L3) calling Presentation (L1) | Prohibited; domain returns data, presentation pulls |
| Alarm Engine (L4) calling Intelligence (L8) | Prohibited; alarm engine is isolation boundary |
| Local Persistence (L12) calling Domain Services (L3) | Prohibited; persistence is a dumb store |
| Synchronisation (L13) calling Presentation (L1) | Prohibited; sync reports status via events/callbacks only |

### Rule 2: Alarm engine isolation boundary

Layer 4 (Scheduling/Alarm Engine) is a hard isolation boundary:
- It may call: Local Persistence (L12), Security/Privacy (L15), OS alarm APIs, OS secure store.
- It may NOT call: Local AI Runtime (L9), Voice/Language (L10), Intelligence (L8), Synchronisation (L13), Backend Services (L14), or any Presentation component.
- This guarantees NFR-REL-006: alarms ring even if AI crashes, server unavailable, or network disabled.

**Verified:** Android side of this rule is enforceable via verified AlarmManager behaviour. **UNVERIFIED:** iOS side requires AlarmKit verification (B-001).

### Rule 3: Cross-cutting layers observe, not direct

Security/Privacy (L15) and Observability (L16) are cross-cutting: they are called BY other layers but do not call application logic. L15 provides services (encryption, consent check, RBAC decision); L16 collects data. Neither initiates business flows.

**Pattern:** `RBAC Enforcer.decide(actor, action, resource)` returns allow/deny; the caller acts on the decision. The enforcer never calls back into the caller's business logic.

### Rule 4: Optional layers (cloud) depend on local, never vice versa

Synchronisation (L13) and Backend Services (L14) depend on Local Persistence (L12) and Security/Privacy (L15). No core layer depends on L13 or L14. The application must compile and pass all critical tests with L13/L14 stubbed out.

### Rule 5: Enforcement mechanism

- **Code organization:** Physical directory separation per layer; module dependency graphs enforced in build configuration (Android Gradle modules / Swift Package Manager or Xcode targets).
- **Code review:** Layer-boundary compliance checked in every pull request.
- **Automated check:** Dependency analysis tool runs in CI; any upward or same-layer dependency fails the build.
- **Testing:** Alarm-path tests run with AI, network, and cloud layers disabled/missing to prove isolation.

---

## 7. Sharing Business Logic and Data Contracts Across Native Codebases (DN-003)

Per DN-003 (APPROVED): **Native Kotlin (Android) + Native Swift (iOS), shared business logic and data contracts where practical. UI is not shared.**

### 7.1 What is shared

| Asset | Sharing Strategy | Format | Status |
|-------|-----------------|--------|--------|
| Data contracts (entities, schema) | Shared definition; implemented per-platform | Protocol Buffers (.proto) or shared SQL schema DDL | PROPOSED (per OQ-002 resolution) |
| Model files | Shared binary artifacts; platform-specific bindings | GGUF (llama.cpp), ONNX, whisper.cpp models, Kokoro-82M | PROPOSED (per DN-005) |
| Deterministic scheduling core logic | Same algorithm implemented in Kotlin and Swift; unit-tested identically | Native Kotlin source / Native Swift source | PROPOSED |
| Alarm state machine definition | Shared 13-state definition (ALARM_STATE_MODEL.md) | State transition table (shared spec) | VERIFIED (spec) |
| Data sensitivity / retention rules | Shared policy definitions | Configuration/policy files | VERIFIED (DATA_REQUIREMENTS.md) |
| Brand / visual identity assets | Shared SVG master; platform-specific export variants | SVG, platform image formats | APPROVED (DN-002) |

### 7.2 What is NOT shared

| Asset | Reason | Implementation |
|-------|--------|---------------|
| UI | DN-003: UI not shared; platform-native UI for optimal alarm reliability and RTL control | Android: Jetpack Compose; iOS: SwiftUI/UIKit |
| Platform alarm APIs | Inherently OS-bound; AlarmManager vs AlarmKit are different contracts | Direct native calls per platform (no abstraction layer between scheduler and OS) |
| Platform secure store | Keystore (Android) vs Keychain (iOS) have different APIs | Platform-native wrappers with shared data contract |
| Build systems | Gradle (Android) vs Xcode/SwiftPM (iOS) | Separate build configurations per platform |

### 7.3 Sharing mechanism

```
┌─────────────────────────────────────────────────────────────┐
│  SHARED CONTRACTS (platform-independent definitions)        │
│  ├── Protobuf schema / SQL DDL                              │
│  ├── Alarm state machine (13 states)                        │
│  ├── Data sensitivity & retention policy                    │
│  └── Model file hashes & integrity manifest                 │
└─────────────────────────────────────────────────────────────┘
                          │
        ┌─────────────────┴─────────────────┐
        ▼                                   ▼
┌───────────────┐                   ┌───────────────┐
│  ANDROID      │                   │  iOS          │
│  (Kotlin)     │                   │  (Swift)      │
│               │                   │               │
│  UI: Compose  │                   │  UI: SwiftUI  │
│  Orchestration│                   │  Orchestration│
│  Domain       │                   │  Domain       │
│  Alarm Engine │──AlarmManager───►│  Alarm Engine │──AlarmKit (UNVERIFIED)
│  Persistence  │                   │  Persistence  │
│  Local AI JNI │───llama.cpp───────│  Local AI ObjC│──llama.cpp
└───────────────┘                   └───────────────┘
```

### 7.4 Consistency guarantees

- **Identical state machine:** Both platforms implement the same 13-state alarm state machine (ALARM_STATE_MODEL.md). Unit tests on each platform assert identical state transitions for identical inputs.
- **Identical data contracts:** Protobuf schema or SQL DDL is versioned once; both platforms generate/implement from the same definition. Schema changes require coordinated updates on both platforms.
- **Identical model files:** Same GGUF/ONNX model files bundled on both platforms (per device tier: 0.5B / 1.5B / 7B). Model integrity hashes are shared.
- **Divergence handling:** Platform-specific behaviour (e.g., iOS background execution limits, Android OEM restrictions) is documented as platform variance, not absorbed into shared logic.

**Status:** PROPOSED (sharing strategy); no shared code written yet (Phase 3 is design only).

---

## 8. Acceptance / Verification Criteria

| Criterion | ID | Status | Verification Method |
|-----------|----|--------|---------------------|
| Fourteen layers defined with complete attributes | ACX-01 | PROPOSED | Review layer table against requirements |
| No circular dependencies in dependency graph | ACX-02 | PROPOSED | Automated dependency analysis; code review |
| Alarm engine isolated from AI/network/cloud | ACX-03 | VERIFIED (Android); UNVERIFIED (iOS) | Alarm-path tests with AI disabled and network off |
| Alarms ring with AI crashed and network disabled | ACX-04 | VERIFIED (Android spec); UNVERIFIED (iOS — B-001) | NFR-REL-006 test |
| Permission revocation detected within 5 minutes | ACX-05 | VERIFIED (Android); UNVERIFIED (iOS) | NFR-REL-004 test |
| Reboot rescheduling works | ACX-06 | VERIFIED (Android); UNVERIFIED (iOS) | NFR-REL-003 test |
| Core functions work offline 30 days | ACX-07 | VERIFIED (spec); UNVERIFIED (execution) | NFR-REL-005 test |
| Household isolation enforced | ACX-08 | PROPOSED | NFR-SEC-005 test (0 cross-household accesses) |
| Data encrypted at rest + in transit | ACX-09 | PROPOSED | NFR-SEC-001, NFR-SEC-002 tests |
| Shared data contracts defined once | ACX-10 | PROPOSED | Review Protobuf/SQL schema versioning |
| UI not shared across platforms | ACX-11 | PROPOSED | Confirm Compose (Android) + SwiftUI/UIKit (iOS) |
| iOS AlarmKit flagged UNVERIFIED | ACX-12 | UNVERIFIED | Blocker B-001 preserved |
| Urdu/Arabic language flagged UNVERIFIED | ACX-13 | UNVERIFIED | Blockers B-002/B-003 preserved |
| Performance baselines marked as pending | ACX-14 | PROPOSED | Blocker B-008 preserved; no arbitrary numerical claims |

---

## 9. Preserved Phase 2 Blockers

| Blocker ID | Concern | Status in ARCH-02 | Location |
|------------|---------|-------------------|----------|
| B-001 | iOS AlarmKit verification | UNVERIFIED | Layer 4, dependency diagram, ACX-03/ACX-04/ACX-12 |
| B-002 | Urdu language — no model support | UNVERIFIED | Layer 9/10, ACX-13 |
| B-003 | Arabic quality — vendor-claimed | UNVERIFIED | Layer 9/10, ACX-13 |
| B-004 | Legal consent ages — unverified | ASSUMED | Layer 7 |
| B-005 | Threat model missing | UNVERIFIED | Layer 15 |
| B-006 | Model update/rollback missing | PROPOSED | Layer 9 |
| B-007 | Test procedures/device matrix missing | PROPOSED | Layer testing requirements; ACX |
| B-008 | Performance baselines missing | PROPOSED | Layer 16, ACX-14 |

All 8 blockers are preserved and must NOT be closed.

---

## 10. References

1. ARCH-01-SYSTEM-CONTEXT.md — System context, actors, boundaries, external services
2. DECISION_LOG.md — DN-001, DN-002, DN-003, DN-004, DN-005
3. MASTER_SPECIFICATION.md — modules, governing principles, data model, security/privacy
4. PRODUCT_VISION.md — core capabilities, key product decisions, out of scope
5. OFFLINE_BEHAVIOUR_SPECIFICATION.md — offline/online behaviour matrix
6. PERMISSION_MATRIX.md — Android/iOS permissions, denial behaviour
7. DATA_REQUIREMENTS.md — entities, sensitivity, retention, encryption, ownership
8. ALARM_STATE_MODEL.md — 13-state alarm state machine
9. ERROR_AND_RECOVERY_SPECIFICATION.md — failure modes and recovery
10. NFR-REQUIREMENTS.md — all non-functional requirements
11. TEST_STRATEGY.md — required test areas, device test matrix
12. RISK_REGISTER.md — RSK-001, RSK-004, RSK-006, RSK-007, RSK-020, RSK-021
13. PHASE2_EXIT_GATE.md — Blockers B-001 through B-008
14. OPEN_QUESTIONS.md — OQ-002, OQ-003, OQ-017 through OQ-029

---

## 11. Change History

| Version | Date | Author | Change |
|---------|------|--------|--------|
| 1.0 | 2026-12-13 | Principal Software Architect | Initial Phase 3 high-level architecture: 16 layer definitions with full attributes, component diagram, dependency diagram, circular dependency prevention rules, DN-003 cross-platform sharing strategy, acceptance criteria, preserved Phase 2 blockers |

---