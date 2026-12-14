# ARCH-06 — Data Architecture

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**Document ID:** ARCH-06  
**Version:** 1.0 (Phase 3 — architecture design only; no implementation)  
**Status:** PROPOSED  
**Owner:** Data Architect  
**Related decisions:** DN-003 (APPROVED — Native Kotlin Android + Native Swift iOS), DN-005 (APPROVED — Qwen2.5 + llama.cpp + whisper.cpp + Kokoro-82M)  
**Related requirements:** DATA_REQUIREMENTS.md (18 Phase 2 entities), OFFLINE_BEHAVIOUR_SPECIFICATION.md, PRIVACY_REQUIREMENTS.md, PERMISSION_MATRIX.md, ALARM_STATE_MODEL.md  
**Dependencies:** ARCH-05 (shared contracts), DN-003, DN-005  
**Change history:** 1.0 — 2026-12-13 — Initial draft (architecture design only)

---

## 1. Purpose

Define the complete logical data model for AURIVO Life Manager, starting from the 18 Phase 2 entities in DATA_REQUIREMENTS.md and expanding to cover all functional areas (alarms, routines, tasks, school/child management, behaviour intelligence, AI, consent, synchronisation, audit, data subject rights).

This is Phase 3 — architecture design only. No SDKs are installed, no database is created, no migrations are executed, and no implementation is produced here. The model is specified so that a future implementation team can generate Room entities (Android) and SwiftData/Core Data models (iOS) directly from this document.

---

## 2. Scope

**In scope:**
- Logical entity definitions (36 entities): primary key, foreign keys, unique constraints, required/optional fields, indexes, retention, deletion behaviour, tenant/household boundary, encryption, audit requirements.
- Entity relationship diagram (Mermaid).
- Data dictionary.
- Data classification register (Public / Internal / Sensitive / Highly Sensitive).
- Retention schedule.
- Data ownership matrix.
- Local database architecture (Room/SQLite on Android; SwiftData/Core Data/SQLite on iOS — iOS [UNVERIFIED]).
- Cloud database architecture (optional encrypted backend).
- Migration strategy (schema + contract).
- Backup and restore strategy.
- Conflict resolution strategy.
- Traceability of the 8 critical data rules to the model.

**Out of scope (Phase 4+ implementation):**
- Physical DDL, Room entity annotations, SwiftData model code, cloud API implementation, backup automation.

**Assumptions:**
- Every entity is stored in an encrypted local database on both platforms.
- Synchronisation to cloud is optional and encrypted; the app is fully functional offline (OFFLINE_BEHAVIOUR_SPECIFICATION.md).
- Every household-owned record carries `household_id` as its explicit tenant boundary (Critical data rule 1).
- All identifiers are UUID v4 (per ARCH-05).
- All stored instants are UTC; local times use `hh:mm` + IANA zone (per ARCH-05).
- iOS-specific persistence (SwiftData, Core Data, Keychain, AlarmKit) is [UNVERIFIED] until macOS/Xcode verification.
- Urdu/Arabic locale handling is [UNVERIFIED] until native-speaker benchmarking.

**Dependencies:**
- ARCH-05 (shared contracts — contracts map 1:1 to logical entities).
- DN-003 (native Kotlin + Swift; local DB is platform-appropriate encrypted persistence).
- DN-005 (model registry and model installation entities support the AI stack).
- DATA_REQUIREMENTS.md (18 Phase 2 entities, sensitivity, retention, encryption).

**Risks:**
- Schema drift between Android Room and iOS SwiftData/SQLite if the shared contract and DDL are not kept in sync (mitigated by versioned shared DDL per ARCH-05).
- iOS persistence behaviour (SwiftData migration, CloudKit, background SQLite access) is [UNVERIFIED].
- Child-data retention and deletion must satisfy multiple, as-yet-unverified jurisdictional ages of digital consent (PRIVACY_REQUIREMENTS CHL-001; GCC/Pakistan [UNVERIFIED]).
- Audit log 7-year retention conflicts with right-to-erasure requests; requires documented exemptions (PRIVACY_REQUIREMENTS RET-003).

---

## 3. Data classification register

Classifications follow DATA_REQUIREMENTS.md §Data Sensitivity Classification and PRIVACY_REQUIREMENTS.md.

| Level | Description | Examples | Protection |
|---|---|---|---|
| Public | Non-sensitive, no privacy impact | App version, schema versions, contract IDs | Standard; no encryption required |
| Internal | Personal but not highly sensitive | User name, language preference, alarm labels, device name | Encrypted at rest |
| Sensitive | Personal data requiring consent | Email, phone, location, push token, adult health data | Encrypted at rest + in transit; consent required |
| Highly Sensitive | Child data, health data, behaviour inferences | Child name/DOB/photo, medication, sleep patterns, behaviour observations, AI inferences, school timetable | Encrypted at rest + in transit; parent/guardian consent + strict access |

**Classification rule:** The effective classification of a record is the highest classification of any field it contains. A record containing any Highly Sensitive field is Highly Sensitive in its entirety.

---

## 4. Entity relationship diagram (Mermaid)

```mermaid
erDiagram
    USER ||--o{ MEMBERSHIP : "holds"
    USER ||--o{ DEVICE : "registers"
    USER ||--o{ SESSION : "authenticates"
    USER ||--o{ ALARM : "owns"
    USER ||--o{ ROUTINE : "owns"
    USER ||--o{ TASK : "owns"
    USER ||--o{ CALENDAR_EVENT : "owns"
    USER ||--o{ NOTIFICATION : "receives"
    USER ||--o{ CONSENT : "grants"
    USER ||--o{ PERMISSION_GRANT : "administers"
    USER ||--o{ BEHAVIOUR_OBSERVATION : "is subject of"
    USER ||--o{ AI_RECOMMENDATION : "receives"
    USER ||--o{ AI_EXECUTION_RECORD : "triggers"
    USER ||--o{ DATA_EXPORT_REQUEST : "requests"
    USER ||--o{ DELETION_REQUEST : "requests"
    USER ||--o{ SYNC_EVENT : "generates"
    USER ||--o{ SYNC_CURSOR : "tracks"

    HOUSEHOLD ||--o{ MEMBERSHIP : "contains"
    HOUSEHOLD ||--o{ CHILD_PROFILE : "contains"
    HOUSEHOLD ||--o{ GUARDIAN_RELATIONSHIP : "scopes"
    HOUSEHOLD ||--o{ DEVICE : "scopes"
    HOUSEHOLD ||--o{ ALARM : "scopes"
    HOUSEHOLD ||--o{ ROUTINE : "scopes"
    HOUSEHOLD ||--o{ TASK : "scopes"
    HOUSEHOLD ||--o{ CALENDAR_EVENT : "scopes"
    HOUSEHOLD ||--o{ NOTIFICATION : "scopes"
    HOUSEHOLD ||--o{ SYNC_CURSOR : "tracks"
    HOUSEHOLD ||--o{ SYNC_EVENT : "tracks"

    MEMBERSHIP }o--|| CHILD_PROFILE : "links user to child (when role=child)"
    MEMBERSHIP }o--|{ GUARDIAN_RELATIONSHIP : "supports"

    GUARDIAN_RELATIONSHIP }o--|| CHILD_PROFILE : "authorises access to"

    DEVICE ||--o{ ALARM : "hosts"
    DEVICE ||--o{ SESSION : "runs on"
    DEVICE ||--o{ MODEL_INSTALLATION : "runs"
    DEVICE ||--o{ SYNC_EVENT : "generates"

    ALARM ||--o{ ALARM_SCHEDULE : "defines"
    ALARM ||--o{ ALARM_OCCURRENCE : "produces"
    ALARM_OCCURRENCE ||--o{ ALARM_EVENT : "records"

    ROUTINE ||--o{ ROUTINE_STEP : "contains"

    SCHOOL ||--o{ ACADEMIC_YEAR : "operates"
    SCHOOL ||--o{ CLASS : "contains"
    SCHOOL ||--o{ SUBJECT : "teaches"

    ACADEMIC_YEAR ||--o{ TIMETABLE : "governs"
    CLASS ||--o{ TIMETABLE : "has"
    SUBJECT ||--o{ TIMETABLE : "scheduled as"

    TIMETABLE ||--o{ HOMEWORK : "generates"
    TIMETABLE ||--o{ EXAMINATION : "scheduled in"

    CHILD_PROFILE ||--o{ HOMEWORK : "assigned to"
    CHILD_PROFILE ||--o{ EXAMINATION : "sits"
    CHILD_PROFILE ||--o{ PREPARATION_CHECKLIST : "uses"
    CHILD_PROFILE ||--o{ BEHAVIOUR_OBSERVATION : "observed"
    CHILD_PROFILE ||--o{ AI_RECOMMENDATION : "targets"

    MODEL_REGISTRY ||--o{ MODEL_INSTALLATION : "defines"

    SYNC_CURSOR ||--o{ SYNC_EVENT : "orders"

    DELETION_REQUEST ||--o{ AUDIT_LOG : "triggers"
    DATA_EXPORT_REQUEST ||--o{ AUDIT_LOG : "triggers"
```

**ERD notes:**
- `||--o{` = one-to-many, optional on the "many" side.
- `}o--||` = many-to-one.
- Household is the tenant boundary; every household-scoped entity carries `household_id`.
- USER → CHILD_PROFILE is indirect: a user is linked to a child via MEMBERSHIP (role = child) and access is further gated by GUARDIAN_RELATIONSHIP.
- GUARDIAN_RELATIONSHIP is the explicit guardian-authorised access grant (Critical data rule 3).
- ALARM_OCCURRENCE → ALARM_EVENT implements the ALARM_STATE_MODEL.md (scheduled/delivered/acknowledged/completed as distinct events).
- SYNC_CURSOR → SYNC_EVENT orders synchronisation per household/device.

---

## 5. Data dictionary

### 5.1 User identity

**Description:** Core account identity. One user may belong to multiple households via Membership. Personal record — not household-scoped.

| Attribute | Type | Required | Description |
|---|---|---|---|
| user_id | UUID | Yes (PK) | Canonical identifier |
| email | String | Yes | Login/Contact email (Sensitive) |
| password_hash | String | Yes | Hashed credential (Highly Sensitive) |
| preferred_language | String | Yes | BCP-47 tag (`en`, `ur` [UNVERIFIED], `ar` [UNVERIFIED]) |
| voice_preference | String | No | Bundled voice reference |
| accessibility_settings | JSON | No | Screen reader, large text, reduce motion |
| created_at | Timestamp UTC | Yes | Account creation |
| deleted_at | Timestamp UTC | No | Soft-delete tombstone |

**Primary key:** `user_id`  
**Foreign keys:** none  
**Unique constraints:** `email` (unique, case-insensitive)  
**Indexes:** `email` (unique), `deleted_at`  
**Tenant/household boundary:** None (identity anchor; linked to households via Membership)  
**Encryption requirements:** password_hash AES-256 at rest; email AES-256 at rest; keys in platform secure store (Keystore/Keychain)  
**Audit requirements:** create, credential change, delete (tombstone)  
**Retention:** Account lifetime + 30-day grace after deletion  
**Deletion behaviour:** Soft-delete (`deleted_at`), cascade tombstone to dependent personal records, hard purge after grace per retention policy (Critical data rule 7)

---

### 5.2 Household

**Description:** The tenant/container for family-scoped data. Owned by a household administrator.

| Attribute | Type | Required | Description |
|---|---|---|---|
| household_id | UUID | Yes (PK) | Canonical identifier |
| name | String | Yes | Household display name |
| administrator_id | UUID | Yes | → User (administrator) |
| time_zone | String | Yes | IANA zone (default household zone) |
| created_at | Timestamp UTC | Yes | Creation |
| closed_at | Timestamp UTC | No | Closure tombstone |

**Primary key:** `household_id`  
**Foreign keys:** `administrator_id → User.user_id`  
**Unique constraints:** none  
**Indexes:** `administrator_id`, `closed_at`  
**Tenant/household boundary:** `household_id` is the explicit ownership boundary (Critical data rule 1)  
**Encryption requirements:** AES-256 at rest  
**Audit requirements:** create, rename, close, administrator change  
**Retention:** Household lifetime + 30-day grace after closure  
**Deletion behaviour:** Soft-delete (`closed_at`), tombstone propagated to household-scoped records, hard purge after grace

---

### 5.3 Membership

**Description:** Links a User to a Household with a role. Membership does NOT confer automatic access to other members' personal data (Critical data rule 4).

| Attribute | Type | Required | Description |
|---|---|---|---|
| membership_id | UUID | Yes (PK) | Canonical identifier |
| household_id | UUID | Yes (FK) | → Household |
| user_id | UUID | Yes (FK) | → User |
| role | Enum | Yes | `parent` \| `child` \| `guardian` \| `caregiver` |
| joined_at | Timestamp UTC | Yes | Join time |
| left_at | Timestamp UTC | No | Leave time |

**Primary key:** `membership_id`  
**Foreign keys:** `household_id → Household.household_id`, `user_id → User.user_id`  
**Unique constraints:** `(household_id, user_id)` unique while active (no duplicate active membership)  
**Indexes:** `household_id`, `user_id`, `role`  
**Tenant/household boundary:** `household_id` (Critical data rule 1)  
**Encryption requirements:** AES-256 at rest  
**Audit requirements:** join, role change, leave  
**Retention:** Membership lifetime  
**Deletion behaviour:** Soft-delete (`left_at`); does not delete the User or Household

---

### 5.4 Guardian relationship

**Description:** Explicit guardian-authorised access grant from a guardian to a child profile. This IS the access authorisation (Critical data rule 3). Household co-membership alone is insufficient (Critical data rule 4).

| Attribute | Type | Required | Description |
|---|---|---|---|
| guardian_link_id | UUID | Yes (PK) | Canonical identifier |
| household_id | UUID | Yes (FK) | → Household |
| guardian_user_id | UUID | Yes (FK) | → User (guardian) |
| child_id | UUID | Yes (FK) | → Child profile |
| relationship | String | No | `father` \| `mother` \| `legal_guardian` \| `caregiver` |
| authorised_at | Timestamp UTC | Yes | Authorisation time |
| expires_at | Timestamp UTC | No | Expiry |
| revoked_at | Timestamp UTC | No | Revocation time |
| access_scope | JSON array | Yes | List of scopes (e.g. `child.profile.view`, `child.timetable.view`) |

**Primary key:** `guardian_link_id`  
**Foreign keys:** `household_id → Household`, `guardian_user_id → User`, `child_id → Child profile`  
**Unique constraints:** `(guardian_user_id, child_id)` unique while active  
**Indexes:** `guardian_user_id`, `child_id`, `revoked_at`, `expires_at`  
**Tenant/household boundary:** `household_id` (Critical data rule 1)  
**Encryption requirements:** AES-256 at rest (Highly Sensitive)  
**Audit requirements:** authorise, scope change, expire, revoke  
**Retention:** Link lifetime + 1 year after revocation/expiry  
**Deletion behaviour:** Soft-delete (`revoked_at`); hard purge after retention

---

### 5.5 Child profile

**Description:** Highly Sensitive child record. Requires explicit guardian-authorised access via Guardian relationship (Critical data rule 3).

| Attribute | Type | Required | Description |
|---|---|---|---|
| child_id | UUID | Yes (PK) | Canonical identifier |
| household_id | UUID | Yes (FK) | → Household |
| parent_id | UUID | Yes (FK) | → User (parent/guardian) |
| name | String | Yes | Child name |
| photograph_ref | String | No | Reference to stored photo (not inline binary) |
| date_of_birth | Local date | Yes | Calendar date |
| age_group | Enum | Yes | `infant` \| `toddler` \| `preschool` \| `school_age` \| `pre_teen` \| `teen` |
| school_name | String | No | School name |
| class_grade | String | No | Class/grade |
| consent_status | Enum | Yes | `pending` \| `granted` \| `withdrawn` |
| created_at | Timestamp UTC | Yes | Creation |

**Primary key:** `child_id`  
**Foreign keys:** `household_id → Household`, `parent_id → User`  
**Unique constraints:** none  
**Indexes:** `household_id`, `parent_id`, `consent_status`  
**Tenant/household boundary:** `household_id` (Critical data rule 1)  
**Encryption requirements:** AES-256 at rest + in transit (Highly Sensitive); photograph reference encrypted; keys in platform secure store  
**Audit requirements:** create, update, consent change, access by guardian  
**Retention:** Until child removed from household + 30-day grace  
**Deletion behaviour:** Soft-delete then hard purge; cascades to behaviour observations, AI recommendations, homework, examinations for that child (Critical data rule 7); requires guardian authorisation

---

### 5.6 Device registration

**Description:** A device registered to exactly one user.

| Attribute | Type | Required | Description |
|---|---|---|---|
| device_id | UUID | Yes (PK) | Canonical identifier |
| user_id | UUID | Yes (FK) | → User |
| device_name | String | Yes | Display name |
| device_type | Enum | Yes | `phone` \| `tablet` |
| os | Enum | Yes | `android` \| `ios` [iOS UNVERIFIED] |
| os_version | String | No | OS version |
| app_version | String | No | App version |
| registered_at | Timestamp UTC | Yes | Registration |
| last_sync_at | Timestamp UTC | No | Last sync |
| revoked_at | Timestamp UTC | No | Revocation |
| push_token_ref | String | No | Push token reference (Sensitive) |

**Primary key:** `device_id`  
**Foreign keys:** `user_id → User.user_id`  
**Unique constraints:** none  
**Indexes:** `user_id`, `revoked_at`  
**Tenant/household boundary:** None (bound to user; device inherits user's household context via Membership)  
**Encryption requirements:** AES-256 at rest; push token Sensitive  
**Audit requirements:** register, revoke, token update  
**Retention:** Device lifetime  
**Deletion behaviour:** Revoke (`revoked_at`); cascade tombstone to device-owned alarms/sessions

---

### 5.7 Session

**Description:** Authentication session on a device.

| Attribute | Type | Required | Description |
|---|---|---|---|
| session_id | UUID | Yes (PK) | Canonical identifier |
| user_id | UUID | Yes (FK) | → User |
| device_id | UUID | Yes (FK) | → Device |
| started_at | Timestamp UTC | Yes | Session start |
| last_activity_at | Timestamp UTC | Yes | Last activity |
| ended_at | Timestamp UTC | No | Session end |
| auth_method | Enum | Yes | `password` \| `biometric` \| `token_refresh` |

**Primary key:** `session_id`  
**Foreign keys:** `user_id → User`, `device_id → Device`  
**Unique constraints:** none  
**Indexes:** `user_id`, `device_id`, `ended_at`  
**Tenant/household boundary:** None (user-scoped)  
**Encryption requirements:** AES-256 at rest  
**Audit requirements:** start, activity, end  
**Retention:** Session lifetime (ended sessions purged after 30 days)  
**Deletion behaviour:** Hard purge after retention; revocation ends all sessions for user/device

---

### 5.8 Alarm

**Description:** Persistent alarm definition (per ALARM_STATE_MODEL.md). Triggered by native OS, never by AI. Personal record unless household-scoped with explicit consent.

| Attribute | Type | Required | Description |
|---|---|---|---|
| alarm_id | UUID | Yes (PK) | Canonical identifier |
| user_id | UUID | Yes (FK) | → User (owner) |
| household_id | UUID | No (FK) | → Household (household-scoped alarm) |
| device_id | UUID | Yes (FK) | → Device owned by user |
| label | String | No | Alarm label |
| scheduled_time | Local time | Yes | `hh:mm` |
| time_zone | String | Yes | IANA zone |
| is_recurring | Boolean | Yes | Recurring flag |
| recurrence_pattern | JSON | Conditional | Required if recurring |
| tone_id | String | No | Bundled tone reference |
| voice_id | String | No | Bundled voice reference [Urdu/Arabic UNVERIFIED] |
| gradual_volume | Boolean | Yes | Gradual volume flag |
| snooze_duration | Integer | Yes | Minutes (1–120) |
| max_snooze_count | Integer | Yes | 0–10 |
| state | Enum | Yes | `scheduled` \| `delivered` \| `acknowledged` \| `snoozed` \| `missed` \| `completed` \| `disabled` |
| os_alarm_id | String | No | Platform alarm identifier [iOS AlarmKit UNVERIFIED] |
| created_at | Timestamp UTC | Yes | Creation |
| updated_at | Timestamp UTC | Yes | Last update |

**Primary key:** `alarm_id`  
**Foreign keys:** `user_id → User`, `household_id → Household`, `device_id → Device`  
**Unique constraints:** none  
**Indexes:** `user_id`, `household_id`, `device_id`, `state`, `scheduled_time`  
**Tenant/household boundary:** `household_id` when household-scoped (Critical data rule 1); otherwise personal (Critical data rules 2 & 4)  
**Encryption requirements:** AES-256 at rest  
**Audit requirements:** create, update, enable/disable, delete  
**Retention:** Until alarm deleted or 2 years  
**Deletion behaviour:** Soft-delete then hard purge; cascades to alarm schedules, occurrences, events (Critical data rule 7); never silently overwrite (Critical data rule 8)

---

### 5.9 Alarm schedule

**Description:** Recurrence schedule definition for a recurring alarm.

| Attribute | Type | Required | Description |
|---|---|---|---|
| schedule_id | UUID | Yes (PK) | Canonical identifier |
| alarm_id | UUID | Yes (FK) | → Alarm |
| recurrence_type | Enum | Yes | `daily` \| `weekly` \| `weekdays` \| `weekends` \| `custom` |
| days_of_week | JSON array | Conditional | Required for weekly/custom |
| interval_weeks | Integer | No | Week interval |
| start_date | Local date | Yes | Schedule start |
| end_date | Local date | No | Schedule end |
| active | Boolean | Yes | Schedule active |

**Primary key:** `schedule_id`  
**Foreign keys:** `alarm_id → Alarm.alarm_id`  
**Unique constraints:** none  
**Indexes:** `alarm_id`, `active`  
**Tenant/household boundary:** Inherits from parent Alarm  
**Encryption requirements:** AES-256 at rest  
**Audit requirements:** create, update, deactivate  
**Retention:** Alarm lifetime  
**Deletion behaviour:** Cascade delete with parent alarm

---

### 5.10 Alarm occurrence

**Description:** A single fired instance of an alarm (per ALARM_STATE_MODEL.md).

| Attribute | Type | Required | Description |
|---|---|---|---|
| occurrence_id | UUID | Yes (PK) | Canonical identifier |
| alarm_id | UUID | Yes (FK) | → Alarm |
| scheduled_time | Timestamp UTC | Yes | Scheduled instant |
| delivered_at | Timestamp UTC | No | Delivery instant |
| acknowledged_at | Timestamp UTC | No | Acknowledgement instant |
| state | Enum | Yes | `scheduled` \| `delivered` \| `acknowledged` \| `snoozed` \| `missed` \| `completed` |
| user_confirmed_awake_at | Timestamp UTC | No | Awake confirmation |
| routine_started_at | Timestamp UTC | No | Linked routine start |
| task_completed_at | Timestamp UTC | No | Linked task completion |
| ready_to_leave_at | Timestamp UTC | No | Departure readiness |
| departure_confirmed_at | Timestamp UTC | No | Departure confirmation |

**Primary key:** `occurrence_id`  
**Foreign keys:** `alarm_id → Alarm.alarm_id`  
**Unique constraints:** `(alarm_id, scheduled_time)` unique  
**Indexes:** `alarm_id`, `scheduled_time`, `state`  
**Tenant/household boundary:** Inherits from parent Alarm  
**Encryption requirements:** AES-256 at rest  
**Audit requirements:** state transitions  
**Retention:** Occurrence lifetime  
**Deletion behaviour:** Cascade delete with parent alarm

---

### 5.11 Alarm event

**Description:** State-change event for an alarm occurrence (audit of alarm interactions).

| Attribute | Type | Required | Description |
|---|---|---|---|
| alarm_event_id | UUID | Yes (PK) | Canonical identifier |
| alarm_id | UUID | Yes (FK) | → Alarm |
| occurrence_id | UUID | No (FK) | → Alarm occurrence |
| event_type | Enum | Yes | `scheduled` \| `delivered` \| `acknowledged` \| `snoozed` \| `dismissed` \| `missed` \| `escalated` |
| occurred_at | Timestamp UTC | Yes | Event instant |
| local_time | Local time | Yes | Local wall-clock time |
| time_zone | String | Yes | IANA zone |
| snooze_count | Integer | Yes | Current snooze count |
| acknowledged_by | UUID | No (FK) | → User |
| awake_confirmed_at | Timestamp UTC | No | Awake confirmation |
| metadata | JSON | No | Event metadata |

**Primary key:** `alarm_event_id`  
**Foreign keys:** `alarm_id → Alarm`, `occurrence_id → Alarm occurrence`, `acknowledged_by → User`  
**Unique constraints:** none  
**Indexes:** `alarm_id`, `occurred_at`, `event_type`  
**Tenant/household boundary:** Inherits from parent Alarm  
**Encryption requirements:** AES-256 at rest  
**Audit requirements:** All events are themselves audit records of alarm interaction  
**Retention:** Alarm lifetime  
**Deletion behaviour:** Cascade delete with parent alarm

---

### 5.12 Routine

**Description:** Personal or household-scoped routine (e.g. school morning, bedtime).

| Attribute | Type | Required | Description |
|---|---|---|---|
| routine_id | UUID | Yes (PK) | Canonical identifier |
| user_id | UUID | Yes (FK) | → User (owner) |
| household_id | UUID | No (FK) | → Household |
| title | String | Yes | Routine title |
| description | String | No | Description |
| type | Enum | Yes | `morning` \| `evening` \| `school_prep` \| `bedtime` \| `custom` |
| is_recurring | Boolean | Yes | Recurring flag |
| recurrence_pattern | JSON | Conditional | Required if recurring |
| start_time | Local time | Yes | Start time |
| time_zone | String | Yes | IANA zone |
| active | Boolean | Yes | Active flag |
| created_at | Timestamp UTC | Yes | Creation |
| updated_at | Timestamp UTC | Yes | Last update |

**Primary key:** `routine_id`  
**Foreign keys:** `user_id → User`, `household_id → Household`  
**Unique constraints:** none  
**Indexes:** `user_id`, `household_id`, `type`, `active`  
**Tenant/household boundary:** `household_id` when scoped (Critical data rule 1); otherwise personal  
**Encryption requirements:** AES-256 at rest  
**Audit requirements:** create, update, activate/deactivate  
**Retention:** Routine lifetime  
**Deletion behaviour:** Soft-delete then hard purge; cascades to routine steps

---

### 5.13 Routine step

**Description:** A step within a routine.

| Attribute | Type | Required | Description |
|---|---|---|---|
| routine_step_id | UUID | Yes (PK) | Canonical identifier |
| routine_id | UUID | Yes (FK) | → Routine |
| step_index | Integer | Yes | Position within routine |
| title | String | Yes | Step title |
| description | String | No | Step description |
| duration_minutes | Integer | Yes | Duration |
| order_dependency | JSON array | No | Dependent step indexes |
| active | Boolean | Yes | Active flag |
| created_at | Timestamp UTC | Yes | Creation |

**Primary key:** `routine_step_id`  
**Foreign keys:** `routine_id → Routine.routine_id`  
**Unique constraints:** `(routine_id, step_index)` unique  
**Indexes:** `routine_id`, `step_index`  
**Tenant/household boundary:** Inherits from parent Routine  
**Encryption requirements:** AES-256 at rest  
**Audit requirements:** create, update, reorder  
**Retention:** Routine lifetime  
**Deletion behaviour:** Cascade delete with parent routine

---

### 5.14 Task

**Description:** Personal or household-scoped task.

| Attribute | Type | Required | Description |
|---|---|---|---|
| task_id | UUID | Yes (PK) | Canonical identifier |
| user_id | UUID | Yes (FK) | → User (owner) |
| household_id | UUID | No (FK) | → Household |
| title | String | Yes | Task title |
| description | String | No | Description |
| due_date | Local date | No | Due date |
| due_time | Local time | No | Due time |
| time_zone | String | No | IANA zone |
| completed | Boolean | Yes | Completion flag |
| completed_at | Timestamp UTC | No | Completion instant |
| completed_by | UUID | No (FK) | → User who completed |
| priority | Enum | Yes | `low` \| `medium` \| `high` |
| created_at | Timestamp UTC | Yes | Creation |
| updated_at | Timestamp UTC | Yes | Last update |

**Primary key:** `task_id`  
**Foreign keys:** `user_id → User`, `household_id → Household`, `completed_by → User`  
**Unique constraints:** none  
**Indexes:** `user_id`, `household_id`, `due_date`, `completed`, `priority`  
**Tenant/household boundary:** `household_id` when scoped (Critical data rule 1); otherwise personal  
**Encryption requirements:** AES-256 at rest  
**Audit requirements:** create, update, complete, reassign  
**Retention:** Task lifetime  
**Deletion behaviour:** Soft-delete then hard purge

---

### 5.15 Calendar event

**Description:** Calendar/schedule event (personal or household-scoped).

| Attribute | Type | Required | Description |
|---|---|---|---|
| calendar_event_id | UUID | Yes (PK) | Canonical identifier |
| user_id | UUID | Yes (FK) | → User (owner) |
| household_id | UUID | No (FK) | → Household |
| title | String | Yes | Event title |
| description | String | No | Description |
| start_time | Timestamp UTC | Yes | Start instant |
| end_time | Timestamp UTC | Yes | End instant |
| time_zone | String | Yes | IANA zone |
| is_all_day | Boolean | Yes | All-day flag |
| type | Enum | Yes | `appointment` \| `reminder` \| `event` \| `holiday` |
| active | Boolean | Yes | Active flag |
| created_at | Timestamp UTC | Yes | Creation |
| updated_at | Timestamp UTC | Yes | Last update |

**Primary key:** `calendar_event_id`  
**Foreign keys:** `user_id → User`, `household_id → Household`  
**Unique constraints:** none  
**Indexes:** `user_id`, `household_id`, `start_time`, `end_time`  
**Tenant/household boundary:** `household_id` when scoped (Critical data rule 1); otherwise personal  
**Encryption requirements:** AES-256 at rest  
**Audit requirements:** create, update, delete  
**Retention:** Event lifetime  
**Deletion behaviour:** Soft-delete then hard purge

---

### 5.16 School

**Description:** Educational institution reference data.

| Attribute | Type | Required | Description |
|---|---|---|---|
| school_id | UUID | Yes (PK) | Canonical identifier |
| name | String | Yes | School name |
| address | String | No | Address |
| time_zone | String | Yes | IANA zone |
| active | Boolean | Yes | Active flag |
| created_at | Timestamp UTC | Yes | Creation |

**Primary key:** `school_id`  
**Foreign keys:** none  
**Unique constraints:** none  
**Indexes:** `name`, `active`  
**Tenant/household boundary:** None (reference data; linked to child via household context)  
**Encryption requirements:** AES-256 at rest (Internal)  
**Audit requirements:** create, update, deactivate  
**Retention:** Reference lifetime  
**Deletion behaviour:** Soft-deactivate; hard purge when no longer referenced

---

### 5.17 Academic year

**Description:** Academic year definition.

| Attribute | Type | Required | Description |
|---|---|---|---|
| academic_year_id | UUID | Yes (PK) | Canonical identifier |
| school_id | UUID | Yes (FK) | → School |
| label | String | Yes | e.g. `2026/27` |
| start_date | Local date | Yes | Year start |
| end_date | Local date | Yes | Year end |
| active | Boolean | Yes | Active flag |

**Primary key:** `academic_year_id`  
**Foreign keys:** `school_id → School.school_id`  
**Unique constraints:** `(school_id, label)` unique  
**Indexes:** `school_id`, `active`  
**Tenant/household boundary:** None (reference data)  
**Encryption requirements:** AES-256 at rest  
**Audit requirements:** create, update, activate/deactivate  
**Retention:** Reference lifetime  
**Deletion behaviour:** Soft-deactivate; hard purge when unreferenced

---

### 5.18 Class

**Description:** Class/grade within a school.

| Attribute | Type | Required | Description |
|---|---|---|---|
| class_id | UUID | Yes (PK) | Canonical identifier |
| school_id | UUID | Yes (FK) | → School |
| name | String | Yes | Class name (e.g. `Grade 3`) |
| academic_year_id | UUID | Yes (FK) | → Academic year |
| teacher | String | No | Class teacher |
| active | Boolean | Yes | Active flag |

**Primary key:** `class_id`  
**Foreign keys:** `school_id → School`, `academic_year_id → Academic year`  
**Unique constraints:** `(school_id, name, academic_year_id)` unique  
**Indexes:** `school_id`, `academic_year_id`, `active`  
**Tenant/household boundary:** None (reference data)  
**Encryption requirements:** AES-256 at rest  
**Audit requirements:** create, update  
**Retention:** Reference lifetime  
**Deletion behaviour:** Soft-deactivate

---

### 5.19 Subject

**Description:** Subject taught in a school.

| Attribute | Type | Required | Description |
|---|---|---|---|
| subject_id | UUID | Yes (PK) | Canonical identifier |
| school_id | UUID | Yes (FK) | → School |
| name | String | Yes | Subject name |
| code | String | No | Subject code |
| active | Boolean | Yes | Active flag |

**Primary key:** `subject_id`  
**Foreign keys:** `school_id → School.school_id`  
**Unique constraints:** `(school_id, name)` unique  
**Indexes:** `school_id`, `active`  
**Tenant/household boundary:** None (reference data)  
**Encryption requirements:** AES-256 at rest  
**Audit requirements:** create, update  
**Retention:** Reference lifetime  
**Deletion behaviour:** Soft-deactivate

---

### 5.20 Timetable

**Description:** School timetable entry — Highly Sensitive child data (Critical data rule 3).

| Attribute | Type | Required | Description |
|---|---|---|---|
| timetable_id | UUID | Yes (PK) | Canonical identifier |
| child_id | UUID | Yes (FK) | → Child profile |
| household_id | UUID | Yes (FK) | → Household |
| academic_year_id | UUID | Yes (FK) | → Academic year |
| subject_id | UUID | Yes (FK) | → Subject |
| class_id | UUID | Yes (FK) | → Class |
| day_of_week | Integer | Yes | 1 (Mon) – 7 (Sun) |
| start_time | Local time | Yes | Start time |
| end_time | Local time | Yes | End time (> start) |
| room | String | No | Room |
| teacher | String | No | Teacher |
| active | Boolean | Yes | Active flag |
| created_at | Timestamp UTC | Yes | Creation |

**Primary key:** `timetable_id`  
**Foreign keys:** `child_id → Child profile`, `household_id → Household`, `academic_year_id → Academic year`, `subject_id → Subject`, `class_id → Class`  
**Unique constraints:** `(child_id, day_of_week, start_time)` unique while active  
**Indexes:** `child_id`, `household_id`, `day_of_week`, `active`  
**Tenant/household boundary:** `household_id` (Critical data rule 1); access via Guardian relationship only (Critical data rule 3)  
**Encryption requirements:** AES-256 at rest + in transit (Highly Sensitive)  
**Audit requirements:** create, update, access by guardian  
**Retention:** Timetable lifetime  
**Deletion behaviour:** Cascade with child profile removal (Critical data rule 7)

---

### 5.21 Homework

**Description:** Homework assigned to a child — Highly Sensitive (Critical data rule 3).

| Attribute | Type | Required | Description |
|---|---|---|---|
| homework_id | UUID | Yes (PK) | Canonical identifier |
| child_id | UUID | Yes (FK) | → Child profile |
| household_id | UUID | Yes (FK) | → Household |
| subject | String | Yes | Subject |
| title | String | Yes | Title |
| description | String | No | Description |
| due_date | Local date | Yes | Due date |
| due_time | Local time | No | Due time |
| time_zone | String | No | IANA zone |
| status | Enum | Yes | `assigned` \| `in_progress` \| `completed` \| `submitted` \| `overdue` |
| completed_at | Timestamp UTC | No | Completion instant |
| created_at | Timestamp UTC | Yes | Creation |

**Primary key:** `homework_id`  
**Foreign keys:** `child_id → Child profile`, `household_id → Household`  
**Unique constraints:** none  
**Indexes:** `child_id`, `household_id`, `due_date`, `status`  
**Tenant/household boundary:** `household_id` (Critical data rule 1); guardian-authorised access (Critical data rule 3)  
**Encryption requirements:** AES-256 at rest + in transit (Highly Sensitive)  
**Audit requirements:** create, update, status change  
**Retention:** Until task/completion + grace  
**Deletion behaviour:** Cascade with child profile removal

---

### 5.22 Examination

**Description:** Examination record for a child — Highly Sensitive (Critical data rule 3).

| Attribute | Type | Required | Description |
|---|---|---|---|
| examination_id | UUID | Yes (PK) | Canonical identifier |
| child_id | UUID | Yes (FK) | → Child profile |
| household_id | UUID | Yes (FK) | → Household |
| subject | String | Yes | Subject |
| title | String | Yes | Title |
| exam_date | Local date | Yes | Exam date |
| start_time | Local time | No | Start time |
| duration_minutes | Integer | No | Duration |
| location | String | No | Location |
| grade_awarded | String | No | Grade |
| status | Enum | Yes | `scheduled` \| `completed` \| `results_published` \| `cancelled` |
| created_at | Timestamp UTC | Yes | Creation |

**Primary key:** `examination_id`  
**Foreign keys:** `child_id → Child profile`, `household_id → Household`  
**Unique constraints:** none  
**Indexes:** `child_id`, `household_id`, `exam_date`, `status`  
**Tenant/household boundary:** `household_id` (Critical data rule 1); guardian-authorised access (Critical data rule 3)  
**Encryption requirements:** AES-256 at rest + in transit (Highly Sensitive)  
**Audit requirements:** create, update, status change  
**Retention:** Examination lifetime  
**Deletion behaviour:** Cascade with child profile removal

---

### 5.23 Preparation checklist

**Description:** Previous-evening preparation checklist for a child's next-day needs (MASTER_SPECIFICATION §3.4).

| Attribute | Type | Required | Description |
|---|---|---|---|
| checklist_id | UUID | Yes (PK) | Canonical identifier |
| child_id | UUID | Yes (FK) | → Child profile |
| household_id | UUID | Yes (FK) | → Household |
| target_date | Local date | Yes | Date the prep is for |
| title | String | Yes | Checklist title |
| items | JSON array | Yes | Checklist items |
| completed | Boolean | Yes | Completion flag |
| completed_at | Timestamp UTC | No | Completion instant |
| created_at | Timestamp UTC | Yes | Creation |

**Primary key:** `checklist_id`  
**Foreign keys:** `child_id → Child profile`, `household_id → Household`  
**Unique constraints:** `(child_id, target_date)` unique  
**Indexes:** `child_id`, `target_date`, `completed`  
**Tenant/household boundary:** `household_id` (Critical data rule 1); guardian-authorised access (Critical data rule 3)  
**Encryption requirements:** AES-256 at rest + in transit (Highly Sensitive)  
**Audit requirements:** create, update, complete  
**Retention:** Checklist lifetime  
**Deletion behaviour:** Cascade with child profile removal

---

### 5.24 Notification

**Description:** Notification delivered to a user. Personal record (Critical data rules 2 & 4).

| Attribute | Type | Required | Description |
|---|---|---|---|
| notification_id | UUID | Yes (PK) | Canonical identifier |
| recipient_user_id | UUID | Yes (FK) | → User |
| household_id | UUID | No (FK) | → Household |
| type | Enum | Yes | `alarm` \| `reminder` \| `routine` \| `task` \| `homework` \| `examination` \| `consent` \| `system` \| `ai_suggestion` |
| title | String | Yes | Title |
| body | String | Yes | Body |
| channel | Enum | Yes | `in_app` \| `push` \| `spoken` [spoken TTS Urdu/Arabic UNVERIFIED] |
| scheduled_at | Timestamp UTC | No | Scheduled instant |
| delivered_at | Timestamp UTC | No | Delivery instant |
| acknowledged_at | Timestamp UTC | No | Acknowledgement instant |
| read | Boolean | Yes | Read flag |
| priority | Enum | Yes | `low` \| `normal` \| `high` \| `urgent` |
| deep_link | String | No | App deep link |
| created_at | Timestamp UTC | Yes | Creation |

**Primary key:** `notification_id`  
**Foreign keys:** `recipient_user_id → User`, `household_id → Household`  
**Unique constraints:** none  
**Indexes:** `recipient_user_id`, `household_id`, `read`, `created_at`  
**Tenant/household boundary:** `household_id` when scoped (Critical data rule 1); otherwise personal  
**Encryption requirements:** AES-256 at rest  
**Audit requirements:** create, deliver, acknowledge  
**Retention:** Until acknowledged + 30 days  
**Deletion behaviour:** Hard purge after retention

---

### 5.25 Consent

**Description:** Consent record — explicit purpose + lawful basis (Critical data rule 5).

| Attribute | Type | Required | Description |
|---|---|---|---|
| consent_id | UUID | Yes (PK) | Canonical identifier |
| user_id | UUID | Yes (FK) | → User (consenting user) |
| child_id | UUID | No (FK) | → Child profile (child-data consents) |
| category | Enum | Yes | `behaviour_learning` \| `cloud_sync` \| `location` \| `health_data` \| `child_profile` \| `ai_suggestions` \| `marketing` |
| status | Enum | Yes | `granted` \| `denied` \| `withdrawn` |
| timestamp | Timestamp UTC | Yes | Consent instant |
| version | String | Yes | Consent notice version |
| purpose | String | Yes | Plain-language purpose |
| lawful_basis | String | Yes | `consent` \| `contract` \| `legal_obligation` \| `vital_interests` |

**Primary key:** `consent_id`  
**Foreign keys:** `user_id → User`, `child_id → Child profile`  
**Unique constraints:** none  
**Indexes:** `user_id`, `child_id`, `category`, `status`  
**Tenant/household boundary:** `household_id` inherited via user's household context when child-data consent  
**Encryption requirements:** AES-256 at rest  
**Audit requirements:** grant, deny, withdraw (immutable history — new record per change)  
**Retention:** Until consent withdrawn + 1 year  
**Deletion behaviour:** Hard purge after retention; withdrawal status retained as tombstone

---

### 5.26 Permission grant

**Description:** Platform/runtime permission grant state (camera, microphone, location, notifications, health, alarms) — distinct from legal Consent.

| Attribute | Type | Required | Description |
|---|---|---|---|
| permission_grant_id | UUID | Yes (PK) | Canonical identifier |
| user_id | UUID | Yes (FK) | → User |
| device_id | UUID | Yes (FK) | → Device |
| permission | Enum | Yes | `camera` \| `microphone` \| `location` \| `notifications` \| `alarms` \| `health` \| `activity` |
| status | Enum | Yes | `granted` \| `denied` \| `not_determined` |
| granted_at | Timestamp UTC | No | Grant instant |
| denied_at | Timestamp UTC | No | Denial instant |
| source | Enum | Yes | `platform_dialog` \| `settings` \| `system_default` |

**Primary key:** `permission_grant_id`  
**Foreign keys:** `user_id → User`, `device_id → Device`  
**Unique constraints:** `(device_id, permission)` unique  
**Indexes:** `device_id`, `permission`, `status`  
**Tenant/household boundary:** None (device/user-scoped)  
**Encryption requirements:** AES-256 at rest  
**Audit requirements:** grant, deny, change  
**Retention:** Device lifetime  
**Deletion behaviour:** Cascade with device revocation

---

### 5.27 Behaviour observation

**Description:** Observed behaviour data point — Highly Sensitive; requires active consent reference (Critical data rule 5; PRIVACY_REQUIREMENTS CHL-002/HLT-002).

| Attribute | Type | Required | Description |
|---|---|---|---|
| observation_id | UUID | Yes (PK) | Canonical identifier |
| user_id | UUID | Yes (FK) | → User (observed user) |
| child_id | UUID | No (FK) | → Child profile |
| data_source | Enum | Yes | `alarm_interaction` \| `task_completion` \| `motion_activity` \| `calendar` \| `manual_entry` \| `voice` |
| timestamp | Timestamp UTC | Yes | Observation instant |
| local_time | Local time | No | Local wall-clock |
| time_zone | String | No | IANA zone |
| value | JSON | Yes | Observation value (schema by source) |
| consent_reference | UUID | Yes (FK) | → Consent (active) |
| created_at | Timestamp UTC | Yes | Creation |

**Primary key:** `observation_id`  
**Foreign keys:** `user_id → User`, `child_id → Child profile`, `consent_reference → Consent`  
**Unique constraints:** none  
**Indexes:** `user_id`, `child_id`, `data_source`, `timestamp`, `consent_reference`  
**Tenant/household boundary:** `household_id` inherited via user/child context  
**Encryption requirements:** AES-256 at rest + in transit (Highly Sensitive)  
**Audit requirements:** create (consent-linked); observation itself is auditable  
**Retention:** Until user deletes profile or withdraws consent  
**Deletion behaviour:** Purge on consent withdrawal or profile deletion (Critical data rule 7)

---

### 5.28 AI recommendation

**Description:** AI-generated recommendation — Highly Sensitive behaviour inference; explainable and correctable (PRIVACY_REQUIREMENTS AI-005).

| Attribute | Type | Required | Description |
|---|---|---|---|
| recommendation_id | UUID | Yes (PK) | Canonical identifier |
| user_id | UUID | Yes (FK) | → User (target) |
| child_id | UUID | No (FK) | → Child profile |
| recommendation_type | Enum | Yes | `routine_adjustment` \| `bedtime_suggestion` \| `departure_time` \| `task_priority` \| `alarm_timing` |
| title | String | Yes | Title |
| description | String | Yes | Description |
| basis | String | Yes | Explainable basis for inference |
| confidence_score | Decimal | Yes | 0.0–1.0 |
| model_id | String | Yes | → Model registry reference |
| model_version | String | Yes | Model version |
| status | Enum | Yes | `proposed` \| `accepted` \| `rejected` \| `dismissed` \| `expired` |
| acted_at | Timestamp UTC | No | Action instant |
| acted_by | UUID | No (FK) | → User |
| expires_at | Timestamp UTC | No | Expiry |
| created_at | Timestamp UTC | Yes | Creation |

**Primary key:** `recommendation_id`  
**Foreign keys:** `user_id → User`, `child_id → Child profile`, `acted_by → User`  
**Unique constraints:** none  
**Indexes:** `user_id`, `child_id`, `status`, `model_id`, `created_at`  
**Tenant/household boundary:** `household_id` inherited via user/child context  
**Encryption requirements:** AES-256 at rest + in transit (Highly Sensitive)  
**Audit requirements:** propose, accept, reject, dismiss  
**Retention:** Until user deletes profile or corrects  
**Deletion behaviour:** Purge on profile deletion or correction (Critical data rule 7)

---

### 5.29 AI execution record

**Description:** Record of an AI model inference execution (for accountability and model governance).

| Attribute | Type | Required | Description |
|---|---|---|---|
| execution_id | UUID | Yes (PK) | Canonical identifier |
| user_id | UUID | Yes (FK) | → User |
| model_id | String | Yes | → Model registry reference |
| model_version | String | Yes | Model version |
| input_ref | String | Yes | Reference to input (not inline sensitive data) |
| output_ref | String | Yes | Reference to output (not inline sensitive data) |
| latency_ms | Integer | Yes | Inference latency |
| device_id | UUID | Yes (FK) | → Device |
| executed_at | Timestamp UTC | Yes | Execution instant |
| success | Boolean | Yes | Success flag |
| error_code | String | No | Error code if failed |

**Primary key:** `execution_id`  
**Foreign keys:** `user_id → User`, `device_id → Device`  
**Unique constraints:** none  
**Indexes:** `user_id`, `model_id`, `executed_at`, `success`  
**Tenant/household boundary:** None (user-scoped)  
**Encryption requirements:** AES-256 at rest  
**Audit requirements:** Every execution logged (model governance)  
**Retention:** 90 days  
**Deletion behaviour:** Hard purge after retention; input/output refs purged with the record

---

### 5.30 Model registry

**Description:** Registry of approved AI models (supports DN-005 model governance).

| Attribute | Type | Required | Description |
|---|---|---|---|
| model_id | String | Yes (PK) | Model identifier (e.g. `qwen2.5-1.5b`) |
| model_type | Enum | Yes | `llm` \| `stt` \| `tts` |
| version | String | Yes | Model version |
| artefact_ref | String | Yes | Reference to stored artefact (GGUF/ONNX) |
| licence | String | Yes | Licence (permissive per DN-005) |
| sha256 | String | Yes | Artefact integrity hash |
| size_bytes | Integer | Yes | Artefact size |
| min_ram_mb | Integer | Yes | Minimum RAM |
| supported_languages | JSON array | Yes | e.g. `[en]`, `[en,ur,ar]` [ur/ar UNVERIFIED] |
| approved | Boolean | Yes | Approved for distribution |
| created_at | Timestamp UTC | Yes | Registration |

**Primary key:** `model_id`  
**Foreign keys:** none  
**Unique constraints:** `(model_id, version)` unique  
**Indexes:** `model_type`, `approved`  
**Tenant/household boundary:** None (global reference)  
**Encryption requirements:** Artefacts encrypted at rest  
**Audit requirements:** register, approve, version change  
**Retention:** Reference lifetime  
**Deletion behaviour:** Retire (unapprove); retain artefact hash for audit

---

### 5.31 Model installation

**Description:** Installation state of a model on a device.

| Attribute | Type | Required | Description |
|---|---|---|---|
| installation_id | UUID | Yes (PK) | Canonical identifier |
| device_id | UUID | Yes (FK) | → Device |
| model_id | String | Yes (FK) | → Model registry |
| version | String | Yes | Installed version |
| installed_at | Timestamp UTC | Yes | Install instant |
| state | Enum | Yes | `downloading` \| `installed` \| `outdated` \| `failed` \| `removed` |
| integrity_verified | Boolean | Yes | SHA-256 verified |

**Primary key:** `installation_id`  
**Foreign keys:** `device_id → Device`, `model_id → Model registry`  
**Unique constraints:** `(device_id, model_id)` unique  
**Indexes:** `device_id`, `model_id`, `state`  
**Tenant/household boundary:** None (device-scoped)  
**Encryption requirements:** Model artefacts encrypted at rest  
**Audit requirements:** install, update, remove, integrity check  
**Retention:** Device lifetime  
**Deletion behaviour:** Remove artefact on uninstall; purge record after grace

---

### 5.32 Sync cursor

**Description:** Synchronisation cursor per household/device/entity for incremental sync.

| Attribute | Type | Required | Description |
|---|---|---|---|
| sync_cursor_id | UUID | Yes (PK) | Canonical identifier |
| household_id | UUID | Yes (FK) | → Household |
| device_id | UUID | Yes (FK) | → Device |
| entity_type | String | Yes | Entity type name |
| last_synced_at | Timestamp UTC | Yes | Last sync instant |
| last_sequence | Integer | Yes | Last sequence number |
| updated_at | Timestamp UTC | Yes | Cursor update |

**Primary key:** `sync_cursor_id`  
**Foreign keys:** `household_id → Household`, `device_id → Device`  
**Unique constraints:** `(household_id, device_id, entity_type)` unique  
**Indexes:** `household_id`, `device_id`, `entity_type`  
**Tenant/household boundary:** `household_id` (Critical data rule 1)  
**Encryption requirements:** AES-256 at rest  
**Audit requirements:** cursor advance  
**Retention:** Until superseded  
**Deletion behaviour:** Purge when device unregistered

---

### 5.33 Sync event

**Description:** Synchronisation outbox event (create/update/delete/restore) for optional encrypted cloud sync.

| Attribute | Type | Required | Description |
|---|---|---|---|
| sync_event_id | UUID | Yes (PK) | Canonical identifier |
| device_id | UUID | Yes (FK) | → Device |
| household_id | UUID | No (FK) | → Household |
| event_type | Enum | Yes | `create` \| `update` \| `delete` \| `restore` |
| entity_type | String | Yes | Entity type |
| entity_id | UUID | Yes | Entity identifier |
| entity_version | Integer | Yes | Entity version |
| occurred_at | Timestamp UTC | Yes | Event instant |
| sync_status | Enum | Yes | `pending` \| `synced` \| `conflict` \| `failed` |
| conflict_detail | JSON | Conditional | Required if conflict |
| schema_version | String | Yes | Contract schema version |

**Primary key:** `sync_event_id`  
**Foreign keys:** `device_id → Device`, `household_id → Household`  
**Unique constraints:** none  
**Indexes:** `device_id`, `household_id`, `sync_status`, `occurred_at`  
**Tenant/household boundary:** `household_id` when scoped (Critical data rule 1)  
**Encryption requirements:** AES-256 at rest + in transit (TLS 1.2+)  
**Audit requirements:** All sync events auditable  
**Retention:** Until sync superseded  
**Deletion behaviour:** Purge after successful sync + grace; conflict events retained until resolved (Critical data rule 8 — never silently overwrite)

---

### 5.34 Audit log

**Description:** Immutable append-only audit trail. Must NOT expose unnecessary sensitive content (Critical data rule 6) — reference sensitive records by ID only.

| Attribute | Type | Required | Description |
|---|---|---|---|
| audit_id | UUID | Yes (PK) | Canonical identifier |
| actor_id | UUID | Yes (FK) | → User (or `system`) |
| action | String | Yes | Action name (e.g. `child_profile.view`) |
| target_type | String | Yes | Target entity type |
| target_id | UUID | Yes | Target entity identifier |
| occurred_at | Timestamp UTC | Yes | Event instant |
| household_id | UUID | No (FK) | → Household |
| details | JSON | No | Sanitised details (no sensitive content) |
| retention_until | Timestamp UTC | Yes | Retention expiry |

**Primary key:** `audit_id`  
**Foreign keys:** `actor_id → User`, `household_id → Household`  
**Unique constraints:** none  
**Indexes:** `actor_id`, `target_type`, `target_id`, `occurred_at`, `household_id`  
**Tenant/household boundary:** `household_id` when scoped (Critical data rule 1)  
**Encryption requirements:** AES-256 at rest  
**Audit requirements:** Immutable — audit records are never edited or deleted except per retention  
**Retention:** 7 years (compliance)  
**Deletion behaviour:** Purge after retention; legal-hold capable (Critical data rule 7); never exposes sensitive content in `details` (Critical data rule 6)

---

### 5.35 Data export request

**Description:** Data subject export (portability/access) request.

| Attribute | Type | Required | Description |
|---|---|---|---|
| export_request_id | UUID | Yes (PK) | Canonical identifier |
| user_id | UUID | Yes (FK) | → User (requesting user) |
| child_id | UUID | No (FK) | → Child profile (if exporting child data) |
| status | Enum | Yes | `requested` \| `processing` \| `ready` \| `downloadable` \| `expired` |
| requested_at | Timestamp UTC | Yes | Request instant |
| completed_at | Timestamp UTC | No | Completion instant |
| expires_at | Timestamp UTC | No | Download expiry |
| format | Enum | Yes | `json` |
| record_count | Integer | No | Number of records exported |

**Primary key:** `export_request_id`  
**Foreign keys:** `user_id → User`, `child_id → Child profile`  
**Unique constraints:** none  
**Indexes:** `user_id`, `status`, `requested_at`  
**Tenant/household boundary:** `household_id` inherited via user/child context  
**Encryption requirements:** Export package encrypted at rest  
**Audit requirements:** request, fulfill, download  
**Retention:** Until download + 30 days  
**Deletion behaviour:** Purge package and record after expiry (Critical data rule 7)

---

### 5.36 Deletion request

**Description:** Data subject deletion (erasure) request with exemption tracking.

| Attribute | Type | Required | Description |
|---|---|---|---|
| deletion_request_id | UUID | Yes (PK) | Canonical identifier |
| user_id | UUID | Yes (FK) | → User (requesting user) |
| child_id | UUID | No (FK) | → Child profile |
| scope | Enum | Yes | `account` \| `child_profile` \| `specific_data` |
| status | Enum | Yes | `requested` \| `processing` \| `completed` \| `exempt_partial` |
| requested_at | Timestamp UTC | Yes | Request instant |
| completed_at | Timestamp UTC | No | Completion instant |
| exemption_reason | String | No | Legal exemption reason if partial |
| local_purged | Boolean | Yes | Local data purged |
| cloud_purged | Boolean | Yes | Cloud data purged |
| derived_purged | Boolean | Yes | Derived data purged |
| backup_purged | Boolean | Yes | Backups purged per retention |

**Primary key:** `deletion_request_id`  
**Foreign keys:** `user_id → User`, `child_id → Child profile`  
**Unique constraints:** none  
**Indexes:** `user_id`, `status`, `requested_at`  
**Tenant/household boundary:** `household_id` inherited via user/child context  
**Encryption requirements:** AES-256 at rest  
**Audit requirements:** request, purge verification, completion  
**Retention:** 7 years (record of deletion, not the deleted data)  
**Deletion behaviour:** Record retained 7 years; actual data purged per Critical data rule 7 (local, cloud, derived, backups)

---

## 6. Retention schedule

| Data type | Retention period | Deletion trigger | Notes |
|---|---|---|---|
| User account | Account lifetime + 30-day grace | User deletion | Soft-delete then hard purge |
| Household | Household lifetime + 30-day grace | Administrator closure | Soft-delete then hard purge |
| Membership | Membership lifetime | User leave / removal | Soft-delete (`left_at`) |
| Child profile | Until child removed + 30-day grace | Parent/guardian removal | Cascade to dependent child data |
| Device registration | Device lifetime | Device revocation | Revoke (`revoked_at`) |
| Session | Session lifetime + 30 days | Session end | Hard purge |
| Alarm | Until alarm deleted or 2 years | User deletion | Cascade to occurrences/events |
| Alarm schedule | Alarm lifetime | Alarm deletion | Cascade |
| Alarm occurrence | Occurrence lifetime | Alarm deletion | Cascade |
| Alarm event | Alarm lifetime | Alarm deletion | Cascade |
| Routine | Routine lifetime | Routine deletion | Cascade to steps |
| Routine step | Routine lifetime | Routine deletion | Cascade |
| Task | Task lifetime | Task deletion | Soft-delete then hard purge |
| Calendar event | Event lifetime | Event deletion | Soft-delete then hard purge |
| School / Academic year / Class / Subject | Reference lifetime | Unreferenced | Soft-deactivate |
| Timetable | Timetable lifetime | Child removal | Cascade with child profile |
| Homework | Until completion + grace | Completion / removal | Cascade with child profile |
| Examination | Examination lifetime | Child removal | Cascade with child profile |
| Preparation checklist | Checklist lifetime | Child removal | Cascade with child profile |
| Notification | Until acknowledged + 30 days | Acknowledgement | Hard purge |
| Consent | Until withdrawn + 1 year | User withdrawal | Withdrawal status tombstone retained |
| Permission grant | Device lifetime | Device revocation | Cascade |
| Behaviour observation | Until profile deletion or consent withdrawal | Withdrawal / deletion | Purge on withdrawal |
| AI recommendation | Until profile deletion or correction | Deletion / correction | Purge |
| AI execution record | 90 days | Time-based | Hard purge |
| Model registry | Reference lifetime | Retirement | Retain hash for audit |
| Model installation | Device lifetime | Uninstall | Remove artefact |
| Sync cursor | Until superseded | Device unregistration | Purge |
| Sync event | Until sync superseded | Successful sync | Conflict events until resolved |
| Audit log | 7 years | Time-based | Compliance; legal-hold capable |
| Data export request | Until download + 30 days | Download / expiry | Purge package + record |
| Deletion request | 7 years | Time-based | Record of deletion retained |

---

## 7. Data ownership matrix

| Data type | Owner | Can be deleted by | Can be exported by | Household boundary |
|---|---|---|---|---|
| User account | User | User | User | No |
| Household | Household administrator | Administrator | Administrator | Yes (`household_id`) |
| Membership | Household (administered) | Administrator | User (own record) | Yes |
| Guardian relationship | Guardian (granting user) | Guardian | Guardian | Yes |
| Child profile | Parent/guardian | Parent/guardian | Parent/guardian (with consent) | Yes |
| Device registration | Registered user | User | User | No (user-bound) |
| Session | User | User / System | User | No |
| Alarm | Owning user | User | User | Yes if household-scoped |
| Routine | Owning user | User | User | Yes if household-scoped |
| Task | Owning user | User | User | Yes if household-scoped |
| Calendar event | Owning user | User | User | Yes if household-scoped |
| Timetable / Homework / Examination / Checklist | Parent/guardian | Parent/guardian | Parent/guardian | Yes |
| Notification | Recipient user | User | User | Yes if household-scoped |
| Consent | Consenting user | User | User | Yes if child-data |
| Behaviour observation | Observed user | User | User | Yes (via context) |
| AI recommendation | Target user | User | User | Yes (via context) |
| AI execution record | System | System | System | No |
| Model registry / installation | System | System | System | No |
| Sync cursor / Sync event | System | System | System | Yes (sync cursor) |
| Audit log | System | System (retention only) | System | Yes if scoped |
| Data export / deletion request | Requesting user | User | User | Yes (via context) |

---

## 8. Local database architecture

### 8.1 Android — Room / SQLite

- **Persistence library:** Room (SQLite abstraction) with Kotlin.
- **Encryption:** SQLCipher or EncryptedSharedPreferences-adjacent approach; full database encrypted at rest using AES-256; key stored in Android Keystore (hardware-backed where available).
- **Entity mapping:** One Room `@Entity` per logical entity in §5, mapping 1:1 to ARCH-05 contracts.
- **Primary keys:** UUID stored as TEXT; Room auto-generated IDs NOT used (canonical UUIDs required for offline-first and sync).
- **Concurrency:** Room DAOs with Kotlin coroutines (`suspend`) + Flow for observation.
- **Migrations:** Room `Migration` objects versioned to match `schema_version` in ARCH-05; destructive migrations prohibited for user data.
- **Background access:** WorkManager for scheduled sync/backup; alarms use AlarmManager (not Room-triggered).
- **iOS note:** Android side is VERIFIED (developer.android.com).

### 8.2 iOS — SwiftData / Core Data / SQLite [UNVERIFIED]

- **Persistence library:** SwiftData (preferred, iOS 17+) with fallback to Core Data/SQLite; [UNVERIFIED] until macOS/Xcode verification.
- **Encryption:** Core Data SQLite file encrypted via CryptoKit/file-level protection (AES-256); key stored in iOS Keychain. SwiftData store encryption configuration to be confirmed [UNVERIFIED].
- **Entity mapping:** One SwiftData `@Model` per logical entity in §5, mapping 1:1 to ARCH-05 contracts.
- **Primary keys:** UUID stored as String; `@Attribute(.unique)` for business keys.
- **Concurrency:** `@MainActor` / `ModelActor` for container access.
- **Migrations:** SwiftData automatic migration or explicit versioned migration store; [UNVERIFIED].
- **Background access:** BackgroundTasks / App Background refresh for sync; AlarmKit for alarms [UNVERIFIED].
- **Risk:** iOS persistence behaviour (SwiftData migration, CloudKit sync, background SQLite access) is [UNVERIFIED] and must be verified in macOS/Xcode.

### 8.3 Shared local schema contract

- A single versioned `.sql` DDL file (shared contract) defines canonical table structure, PK/FK/unique constraints, and indexes.
- Consumed by Room (Android) and by the iOS persistence layer to keep both schemas aligned.
- Versioned in lockstep with ARCH-05 `schema_version`.

---

## 9. Cloud database architecture (optional encrypted backend)

**Synchronisation is optional; the app is fully functional offline.** When enabled:

- **Logical model:** Mirrors the local logical data model (§5) with the same entities, keys, and constraints.
- **Sync transport:** Entities synchronised as ARCH-05 versioned JSON contracts over TLS 1.2+.
- **Sync cursor:** `Sync cursor` + `Sync event` entities drive incremental, idempotent sync per household/device/entity.
- **Encryption:** All data encrypted at rest (AES-256) and in transit (TLS 1.2+); per-user or per-household encryption keys managed server-side; client-side encryption optional for Highly Sensitive child data.
- **Authentication:** OIDC / session-backed; device-bound access tokens.
- **Household isolation:** Row-level security / tenant filter on `household_id` so one household cannot read another's records (Critical data rule 1).
- **Access control:** Personal records not visible to household members absent explicit grant (Critical data rules 2 & 4); child records gated on Guardian relationship (Critical data rule 3).
- **Soft-delete:** Cloud mirrors local soft-delete tombstones (`deleted_at`, `closed_at`, `revoked_at`, `left_at`) before hard purge.
- **iOS/cloud note:** Any iOS cloud sync (e.g. CloudKit) is [UNVERIFIED] until macOS/Xcode verification.

---

## 10. Migration strategy

### 10.1 Schema migration (local)
- Schema versions track ARCH-05 `schema_version` (SemVer).
- Additive changes (MINOR/PATCH): applied via forward-only migration scripts; new columns nullable with defaults; no data loss.
- Breaking changes (MAJOR): require coordinated app update; migration script provided; old clients detect unsupported schema and refuse sync with upgrade prompt.
- No destructive migrations of user data; soft-delete tombstones used instead of hard deletes during migration windows.

### 10.2 Contract migration (cross-platform)
- Per ARCH-05 §5: producers adopt new version first; consumers tolerate unknown fields; deprecated versions retained one release cycle; retired versions removed only after MAJOR migration window.

### 10.3 Data migration (deletion / retention)
- Retention-driven purge jobs run locally and (when sync enabled) in cloud; deletion requests (`Deletion request` entity) tracked to completion.
- Purged records are not re-synced; tombstones propagated to sync to inform other devices.

---

## 11. Backup and restore strategy

### 11.1 Local backup
- Encrypted local database backup to device-private storage (AES-256), keyed via platform secure store.
- Backup frequency: daily incremental when device is idle and charging (battery-aware).
- Retention: last 7 daily backups locally; older backups purged.

### 11.2 Cloud backup (optional, when sync enabled)
- Encrypted cloud backup mirroring local soft-delete state.
- Restore flow: re-download contracts, re-apply sync events in cursor order, rebuild local state idempotently.

### 11.3 Restore and deletion coverage (Critical data rule 7)
- Deletion covers: local database, local backups, cloud data, derived data (AI inferences/recommendations), and cloud backups — per the retention schedule.
- Restore does NOT resurrect records deleted via a completed `Deletion request`; deletion is authoritative across all copies.

### 11.4 Backup verification
- Restore drills are a documented acceptance activity (implementation phase); not part of this design.

---

## 12. Conflict resolution strategy

**Core rule (Critical data rule 8): never silently overwrite conflicting user changes.**

### 12.1 Conflict detection
- A sync conflict occurs when the same entity is modified on more than one device with different `entity_version` or `updated_at` before sync reconciles.
- Detected at sync time via `Sync event` with `sync_status = conflict` + `conflict_detail`.

### 12.2 Resolution policy
| Conflict type | Resolution |
|---|---|
| Different fields edited on different devices (non-overlapping) | Automatic field-level merge |
| Same field edited on different devices | Flag as conflict; surface to user; never auto-overwrite |
| Delete vs. edit conflict | Flag as conflict; user chooses restore or confirm delete |
| Soft-delete tombstone vs. edit | Edit rejected; record already deleted |
| Clock skew | Use `entity_version` (monotonic) as tie-breaker, not wall-clock |

### 12.3 User-facing conflict UI
- Conflict list with side-by-side values; user picks winner or merges manually.
- Resolved conflicts written as new `Sync event` with `sync_status = synced`; original conflict retained for audit.

### 12.4 AI-derived data conflicts
- AI recommendations and behaviour inferences are derived data; conflicts resolved by re-deriving from source observations, not by merging inference outputs. Users may correct inferences (`User confirmation`), which overrides derived values.

---

## 13. Critical data rules — model traceability

| # | Critical data rule | Model enforcement |
|---|---|---|
| 1 | Every household-owned record has explicit household ownership boundary | `household_id` FK on all household-scoped entities (Household, Membership, Guardian relationship, Child profile, household-scoped Alarm/Routine/Task/Notification/Timetable/Homework/Examination/Checklist, Sync cursor, Sync event) |
| 2 | Personal records not automatically visible to all household members | Personal entities (User, personal Alarm, personal Task, Notification) omit `household_id` or set null; access requires explicit grant |
| 3 | Child records require explicit guardian-authorised access | Child profile + Timetable/Homework/Examination/Checklist/Behaviour observation gated by `Guardian relationship` with active `access_scope` |
| 4 | No household member gains access solely by sharing a household | Membership grants household linkage only, not data access; Guardian relationship + Consent required for child/sensitive data |
| 5 | Sensitive data must have explicit purpose and access policy | Consent entity records `purpose` + `lawful_basis` + `category`; every Sensitive/Highly Sensitive entity references an active Consent where required |
| 6 | Audit records must not expose unnecessary sensitive content | Audit log `details` field is sanitised; sensitive records referenced by ID only |
| 7 | Deletion covers local, cloud, derived data, backups per retention | `Deletion request` tracks local/cloud/derived/backup purge flags; retention schedule defines per-type periods |
| 8 | Never silently overwrite conflicting user changes | Sync conflict detected via `sync_status = conflict`; user-facing resolution; derived data re-derived, not merged |

---

## 14. Acceptance criteria

| ID | Criterion | Status |
|---|---|---|
| ACC-06-01 | All 36 entities specify PK, FK, unique constraints, required/optional fields, indexes, retention, deletion behaviour, tenant/household boundary, encryption, and audit requirements. | PROPOSED |
| ACC-06-02 | Mermaid ERD is valid and covers all 36 entities with correct cardinalities. | PROPOSED |
| ACC-06-03 | Data classification register uses Public / Internal / Sensitive / Highly Sensitive. | PROPOSED |
| ACC-06-04 | Retention schedule covers every entity with defined periods and triggers. | PROPOSED |
| ACC-06-05 | Data ownership matrix maps owner, deletion, export rights, and household boundary per entity. | PROPOSED |
| ACC-06-06 | Local database architecture covers Room/SQLite (Android) and SwiftData/Core Data/SQLite (iOS, [UNVERIFIED]). | PROPOSED |
| ACC-06-07 | Cloud database architecture is optional, encrypted, household-isolated. | PROPOSED |
| ACC-06-08 | Migration strategy covers schema, contract, and data (deletion/retention) migration. | PROPOSED |
| ACC-06-09 | Backup and restore strategy covers local + cloud and Critical data rule 7 (full deletion coverage). | PROPOSED |
| ACC-06-10 | Conflict resolution strategy enforces Critical data rule 8 (no silent overwrite). | PROPOSED |
| ACC-06-11 | All 8 critical data rules are traced to model enforcement. | PROPOSED |
| ACC-06-12 | iOS-specific persistence items tagged [UNVERIFIED]; Urdu/Arabic items tagged [UNVERIFIED]. | PROPOSED |

---

## 15. References

- ARCH-05-SHARED-CONTRACTS.md — shared contracts (1:1 mapping to logical entities)
- DECISION_LOG.md — DN-003, DN-005
- docs/06-functional-requirements/DATA_REQUIREMENTS.md — 18 Phase 2 entities, sensitivity, retention, encryption
- docs/06-functional-requirements/ALARM_STATE_MODEL.md — 13-state alarm state machine
- docs/06-functional-requirements/OFFLINE_BEHAVIOUR_SPECIFICATION.md — offline-first
- docs/16-privacy-and-child-safety/PRIVACY_REQUIREMENTS.md — consent, children's data, AI obligations
- MASTER_SPECIFICATION.md §5 — data model scope; §3.4 preparation engine
- ISO-8601 — date/time
- IANA tz database — time zones
- SemVer — schema versioning

---

## 16. Change history

| Version | Date | Author | Change |
|---|---|---|---|
| 1.0 | 2026-12-13 | Data Architect | Initial draft — Phase 3 architecture design only |

---

## End of ARCH-06
