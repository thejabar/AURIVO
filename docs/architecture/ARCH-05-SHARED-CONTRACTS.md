# ARCH-05 — Shared Contract Architecture (Kotlin / Swift)

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**Document ID:** ARCH-05  
**Version:** 1.0 (Phase 3 — architecture design only; no implementation)  
**Status:** PROPOSED  
**Owner:** Data & Integration Architect  
**Related decisions:** DN-003 (APPROVED — Native Kotlin Android + Native Swift iOS, shared business logic and data contracts where practical, UI not shared), DN-005 (APPROVED — Qwen2.5 + llama.cpp + whisper.cpp + Kokoro-82M)  
**Related requirements:** DATA_REQUIREMENTS.md (18 Phase 2 entities), OFFLINE_BEHAVIOUR_SPECIFICATION.md, PERMISSION_MATRIX.md, PRIVACY_REQUIREMENTS.md  
**Dependencies:** DN-003, DN-005, ARCH-06 (logical data model)  
**Change history:** 1.0 — 2026-12-13 — Initial draft (architecture design only)

---

## 1. Purpose

Define the shared data-contract architecture between the native Kotlin (Android) and native Swift (iOS) codebases. This document selects the canonical interchange format(s), defines shared primitives (identifiers, timestamps, decimals, enums, nullability), and specifies every cross-platform data contract required by AURIVO.

**Design constraint:** This is Phase 3 — architecture design only. No SDKs are installed, no code is generated, no models are downloaded, and no implementation is produced here. Contracts are specified so that a future implementation team can generate platform bindings (Kotlin data classes / Swift structs or Codable models) directly from this document.

---

## 2. Scope

**In scope:**
- Evaluation and selection of shared contract format(s) between Kotlin and Swift.
- Canonical data primitives: identifiers, timestamps (UTC + local time/time-zone), decimal/monetary values, enums, nullability.
- Schema migration policy and backward/forward compatibility rules.
- Full field-level specification of 21 shared contracts: User, Household, Household membership, Child profile, Guardian relationship, Device, Alarm, Alarm event, Routine, Routine step, Task, School timetable, Homework, Examination, Consent, Notification, AI suggestion, User confirmation, Behaviour observation, Synchronisation event, Audit event.
- For each contract: unique identifier, field names, data types, required/optional, validation, ownership, privacy classification, version, compatibility rules, example payload.

**Out of scope (Phase 4+ implementation):**
- Serialization code generation, platform model classes, network service implementation, local database schema DDL (covered separately in ARCH-06), cloud API implementation.
- UI contracts (UI is not shared per DN-003).

**Assumptions:**
- Both platforms can parse and emit JSON natively (Kotlin: kotlinx.serialization / org.json; Swift: JSONSerialization / Foundation JSONDecoder/Codable).
- Both platforms can embed and read versioned JSON contract files at build time for validation.
- Cloud synchronisation is optional and encrypted; the app is fully functional offline (OFFLINE_BEHAVIOUR_SPECIFICATION.md).
- Contracts are the single source of truth for field names and types shared between platforms; each platform may add platform-only fields not part of the shared contract.

**Dependencies:**
- DN-003 (native Kotlin + Swift) — drives the need for a language-neutral shared contract.
- DN-005 (Qwen2.5 + llama.cpp + whisper.cpp + Kokoro-82M) — AI suggestion and AI execution contracts reference model artefacts.
- ARCH-06 (logical data model) — contracts map 1:1 to logical entities.

**Risks:**
- Contract drift between platforms if a field is added to one side and not the other (mitigated by explicit versioning and a shared contract registry).
- JSON has no built-in schema enforcement at the wire level (mitigated by explicit `schema_version` + client-side validation rules documented here).
- iOS-specific behaviours (AlarmKit, HealthKit, Core ML) are UNVERIFIED until macOS/Xcode verification — contracts referencing them are marked accordingly.
- Urdu/Arabic language and RTL items are UNVERIFIED until native-speaker benchmarking.

---

## 3. Contract format evaluation and decision

### 3.1 Options evaluated

| Criterion | Protobuf (binary, schema-driven) | Versioned JSON (text, self-describing) | SQLite schema contract (shared DDL) | OpenAPI (HTTP REST) | Event contracts (JSON event envelopes) |
|---|---|---|---|---|---|
| Cross-platform (Kotlin + Swift) | Good via generated code; requires protoc + platform plugins (kotlinx.serialization protobuf, SwiftProtobuf) | Excellent — native JSON on both platforms, no codegen required | N/A (local persistence structure, not a wire format) | N/A (API description language, not a data payload format) | Excellent — JSON envelopes, platform-native |
| Human readability / debuggability | Poor — binary; requires tooling to inspect | Excellent — plain text, inspectable in logs/debuggers | Good — SQL DDL is human-readable | Good — YAML/JSON spec | Excellent — plain-text event logs |
| Schema evolution (backward/forward compat) | Good — field numbers, optional fields, reserved names | Good — requires explicit `schema_version` and tolerance for unknown fields | Good — additive migrations, but DB-specific | Good — versioned API paths / content negotiation | Good — event version field + tolerant consumers |
| Build complexity | High — protoc toolchain, generated code committed or generated at build | Low — no toolchain beyond JSON parsers already present | Low — shared .sql file consumed by build | Medium — OpenAPI generator or hand-written | Low — JSON envelope structure |
| Offline-first suitability | Good — compact binary for local store | Good — slightly larger, but compresses well | Excellent — this IS the local store structure | N/A — requires network | Excellent — outbox/sync event store |
| AI model / tensor payload fit | Good — binary tensors | Poor — verbose for large tensors | N/A | N/A | N/A |
| Licence / tooling maturity | Mature, permissive (protobuf BSD-style; implementations vary) | Mature, zero dependency | Mature, zero dependency | Mature | Mature |
| AURIVO relevance (modest sync volume, child data privacy, debuggability) | Over-engineered for current sync volumes; binary obscures child-data audits | Strong fit — aligns with offline-first, debuggable, platform-native | Required for local DB consistency | Required for optional cloud API surface | Required for sync outbox / event sourcing |

### 3.2 Decision

**Selected: versioned JSON as the canonical shared contract format**, supplemented by:

- **SQLite schema contract** (a shared, versioned `.sql` DDL file) for local database table structure on both platforms — consumed by Room (Android) and a SQLite/SwiftData wrapper (iOS). See ARCH-06 for the local database architecture.
- **OpenAPI** for the optional encrypted cloud API surface.
- **JSON event contracts** for synchronisation events / outbox.
- **Protobuf is evaluated and explicitly NOT selected as the primary shared contract format.** Rationale: AURIVO's synchronisation volumes are modest (family-scale data, not high-frequency telemetry); Protobuf's binary format reduces debuggability of child/sensitive data in logs and crash reports; the protoc codegen toolchain adds build complexity on both Gradle and Xcode without a compensating benefit at current scale. Protobuf is retained as a documented fallback should high-volume tensor or sync payloads later justify it; any future adoption requires a new decision record and must not remove the JSON canonical form.

**Encoding rules for versioned JSON contracts:**
- Every contract payload carries a top-level `schema_version` (semver, e.g. `1.0.0`) and `contract_id`.
- Unknown fields must be ignored by consumers (forward compatibility).
- Required fields must be present; optional fields may be omitted or `null` (see nullability rules below).
- Numbers are JSON numbers; dates/times are ISO-8601 strings; identifiers are UUID strings.
- No comments, no trailing commas, UTF-8 only.

---

## 4. Shared primitives

### 4.1 Canonical identifiers

| Primitive | Type | Format | Generation | Notes |
|---|---|---|---|---|
| Entity ID | String | UUID v4 (canonical, lowercase, hyphenated) | Client-generated at creation (offline-safe) | Never reuse after deletion; never expose sequential IDs |
| Household ID | String | UUID v4 | Client-generated | Tenant boundary key |
| User ID | String | UUID v4 | Client-generated | Identity provider anchor |
| Device ID | String | UUID v4 | Client-generated at registration | Bound to one user |
| Sync event ID | String | UUID v4 | Client-generated | Idempotency key for sync |
| Consent ID | String | UUID v4 | Client-generated | Audit anchor |

**Identifier rule:** All cross-platform identifiers are UUID v4 strings. Platforms may keep platform-local row IDs (e.g. SQLite `ROWID`, SwiftData persistent model ID) but must never expose them across the contract boundary. A record is addressed by its canonical UUID everywhere.

### 4.2 Timestamps and time-zone representation

| Primitive | Type | Format | Time base | Usage |
|---|---|---|---|---|
| Instant | String | ISO-8601 `YYYY-MM-DDThh:mm:ss.sssZ` | UTC | Server/cloud timestamps, audit, sync cursors, created_at/updated_at |
| Local time | String | ISO-8601 `hh:mm` | Local (wall-clock) | Alarm scheduled time, routine step time, school timetable periods |
| Local date | String | ISO-8601 `YYYY-MM-DD` | Local calendar date | Child DOB, homework due date, examination date |
| Time zone | String | IANA tz database name (e.g. `Asia/Karachi`, `Europe/London`, `America/New_York`) | IANA | Household time zone, user preferred time zone, device time zone |
| Offset | String | ISO-8601 `±hh:mm` | Derived | Display offset for a given instant in a zone |

**Timestamp rules:**
- All stored instants are UTC with trailing `Z`. No local-time instants without an associated time zone.
- Local alarm/routine times are stored as `hh:mm` **plus** the owning household/user time zone (IANA). Conversion to a UTC instant happens at scheduling time, using the zone rules in force at that date (DST-aware).
- Time-zone changes (travel, household zone update) re-compute affected future alarm/routine UTC instants; past occurrences are not rewritten.
- Date-only values (DOB, due dates) carry no time and no zone — they are calendar dates, not instants.
- Urdu/Arabic locale formatting (RTL, numeral systems) is a presentation concern, UNVERIFIED until language benchmarking; it does not affect the contract representation.

### 4.3 Decimal / monetary precision

| Primitive | Type | Format | Precision | Usage |
|---|---|---|---|---|
| Decimal amount | String | Decimal string, optional sign, optional fraction (e.g. `1250.50`, `-0.00`) | Arbitrary; scale carried in string | Any monetary or measured value persisted or exchanged |
| Integer count | Integer | JSON number | 64-bit safe | Counts, durations in minutes, snooze counts |
| Confidence score | Number | JSON number `0.0`–`1.0` | Double | AI inference confidence |

**Decimal rule:** Monetary and measured quantities are exchanged as decimal strings, never binary floating point, to avoid rounding drift between Kotlin (Double) and Swift (Double). Platforms parse to a fixed-point decimal type (Kotlin: `BigDecimal` or a dedicated money type; Swift: `Decimal`) before computation.

### 4.4 Enum compatibility

| Primitive | Type | Format | Rules |
|---|---|---|---|
| Enumeration | String | Stable string code (snake_case, e.g. `alarm_state.snoozed`) | String codes, never integer ordinals (ordinals break when values are reordered). Unknown codes must be treated as `unknown` and not fail parsing. |

### 4.5 Nullability

| Nullability | Meaning | JSON representation |
|---|---|---|
| Required | Must be present and non-null | Field present, value != `null` |
| Optional | May be absent or present with a value | Field present, value != `null` |
| Nullable | Explicitly absent / unknown | Field present with value `null`, OR field absent (treated identically) |

**Nullability rule:** Required fields are enforced on both platforms. Optional fields may be omitted. `null` and absent are semantically equivalent for optional fields; producers should omit rather than send `null` where practical.

---

## 5. Schema migration and compatibility

### 5.1 Versioning model

- Every contract has a `schema_version` following SemVer (MAJOR.MINOR.PATCH).
- **MAJOR** bump = breaking change (removed field, changed type, changed identifier format). Requires coordinated client + cloud migration; old clients must be able to detect incompatibility and refuse or upgrade.
- **MINOR** bump = additive change (new optional field, new enum code). Backward compatible — old clients ignore unknown fields; new clients handle missing optional fields.
- **PATCH** bump = editorial fix (clarification, example correction) with no semantic change.

### 5.2 Compatibility rules

1. **Backward compatibility:** Newer producers must remain consumable by older clients where the change is MINOR/PATCH (additive only). Breaking changes require a MAJOR version and a migration window.
2. **Forward compatibility:** Older producers must remain consumable by newer clients. Newer clients treat missing optional fields as absent/default and unknown enum codes as `unknown`.
3. **No silent field removal:** A field may not be removed in a MINOR release; removal requires MAJOR + deprecation notice in the previous MINOR.
4. **No type coercion:** A field's type may not change without a MAJOR bump and a new field name.
5. **Contract registry:** All contract versions are recorded in a shared contract registry (JSON index file) listing contract ID, version, status (draft/active/deprecated/retired), and change summary. Both platforms validate received payloads against the registry at runtime.

### 5.3 Migration procedure

1. Propose contract change → add to registry as `draft` with new MINOR/MAJOR version.
2. Review against backward/forward compatibility rules above.
3. Implement producer (sender) first, then consumer (receiver), so older receivers ignore new optional fields.
4. Mark old version `deprecated`, retain for one release cycle, then `retired`.
5. Breaking changes (MAJOR) require a client app update; the app must refuse to sync with a contract version it cannot interpret and surface an upgrade prompt.

---

## 6. Data contracts

Each contract below specifies:

- **Contract ID** — stable identifier, e.g. `contract.user.v1`
- **Schema version** — current SemVer
- **Fields** — name, type, required/optional, validation, ownership, privacy classification
- **Ownership** — who owns the record and the household boundary
- **Privacy classification** — Public / Internal / Sensitive / Highly Sensitive (per DATA_REQUIREMENTS.md and PRIVACY_REQUIREMENTS.md)
- **Compatibility rules** — backward/forward notes
- **Example payload** — illustrative JSON

> Privacy classifications follow DATA_REQUIREMENTS.md §Data Sensitivity Classification:
> - **Public** — no privacy impact (e.g. app version).
> - **Internal** — personal but not highly sensitive (e.g. name, language, alarm labels); encrypted at rest.
> - **Sensitive** — personal data requiring consent (e.g. email, phone, location); encrypted + consent.
> - **Highly Sensitive** — child data, health data, behaviour inferences (e.g. child name/DOB/photo, medication, sleep patterns); encrypted + parent consent + strict access.

> **iOS-specific items are [UNVERIFIED]** until macOS/Xcode verification.  
> **Urdu/Arabic items are [UNVERIFIED]** until native-speaker benchmarking.

---

### 6.1 User

| Field | Type | Req | Validation | Ownership | Privacy |
|---|---|---|---|---|---|
| user_id | UUID string | Yes | UUID v4 | User (self) | Internal |
| email | String | Yes | Valid email format, max 254 chars | User | Sensitive |
| password_hash | String | Yes | Non-empty, hashed (never plaintext) | User | Highly Sensitive |
| preferred_language | String | Yes | BCP-47 tag (`en`, `ur`, `ar`); `ur`/`ar` [UNVERIFIED] | User | Internal |
| voice_preference | String | No | Non-empty, references a bundled voice | User | Internal |
| accessibility_settings | JSON object | No | Valid JSON object | User | Internal |
| created_at | UTC instant | Yes | ISO-8601, not in future | System | Internal |
| deleted_at | UTC instant | No | ISO-8601, >= created_at | System | Internal |
| schema_version | String | Yes | `1.0.0` | System | Public |

**Ownership:** User owns their own account record. Household boundary: not applicable (user is identity anchor, may belong to multiple households via Membership).

**Compatibility:** Adding `phone` or `profile_photo_url` would be MINOR (optional). Removing `voice_preference` requires MAJOR.

**Example payload:**
```json
{
  "contract_id": "contract.user.v1",
  "schema_version": "1.0.0",
  "user_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "email": "parent@example.com",
  "password_hash": "$2a$12$...",
  "preferred_language": "en",
  "voice_preference": "kokoro-female-1",
  "accessibility_settings": { "large_text": true, "reduce_motion": false },
  "created_at": "2026-12-13T09:00:00.000Z",
  "deleted_at": null
}
```

---

### 6.2 Household

| Field | Type | Req | Validation | Ownership | Privacy |
|---|---|---|---|---|---|
| household_id | UUID string | Yes | UUID v4 | Household administrator | Internal |
| name | String | Yes | 1–100 chars, non-empty after trim | Household administrator | Internal |
| administrator_id | UUID string | Yes | Must reference an existing User | Household administrator | Internal |
| time_zone | String | No | IANA time-zone name; default household locale zone | Household administrator | Internal |
| created_at | UTC instant | Yes | Not in future | System | Internal |
| closed_at | UTC instant | No | >= created_at | System | Internal |
| schema_version | String | Yes | `1.0.0` | System | Public |

**Ownership:** Household administrator owns the household record. Every household-owned record must carry `household_id` as its explicit tenant boundary (Critical data rule 1).

**Privacy note:** Household membership does not grant automatic access to all household members' personal records (Critical data rule 4).

**Compatibility:** `name` max length change requires MAJOR. Adding `invite_code` optional = MINOR.

**Example payload:**
```json
{
  "contract_id": "contract.household.v1",
  "schema_version": "1.0.0",
  "household_id": "h1111111-2222-3333-4444-555555555555",
  "name": "Ahmed Family",
  "administrator_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "time_zone": "Asia/Karachi",
  "created_at": "2026-12-13T08:30:00.000Z",
  "closed_at": null
}
```

---

### 6.3 Household membership

| Field | Type | Req | Validation | Ownership | Privacy |
|---|---|---|---|---|---|
| membership_id | UUID string | Yes | UUID v4 | Membership record owner (household administrator creates; user is subject) | Internal |
| household_id | UUID string | Yes | References existing Household | Household | Internal |
| user_id | UUID string | Yes | References existing User | User | Internal |
| role | Enum | Yes | `parent` \| `child` \| `guardian` \| `caregiver` | Household administrator | Internal |
| joined_at | UTC instant | Yes | Not in future | System | Internal |
| left_at | UTC instant | No | >= joined_at | System | Internal |
| schema_version | String | Yes | `1.0.0` | System | Public |

**Ownership:** Joint — household scope, administered by household administrator; the referenced `user_id` is the subject. Membership does not convey automatic access to other members' personal data (Critical data rule 4).

**Compatibility:** Adding `invitation_status` optional = MINOR. Changing role enum values requires MAJOR (use additive codes).

**Example payload:**
```json
{
  "contract_id": "contract.membership.v1",
  "schema_version": "1.0.0",
  "membership_id": "m2222222-3333-4444-5555-666666666666",
  "household_id": "h1111111-2222-3333-4444-555555555555",
  "user_id": "c9999999-8888-7777-6666-555555555555",
  "role": "child",
  "joined_at": "2026-12-13T08:35:00.000Z",
  "left_at": null
}
```

---

### 6.4 Child profile

| Field | Type | Req | Validation | Ownership | Privacy |
|---|---|---|---|---|---|
| child_id | UUID string | Yes | UUID v4 | Parent/guardian | Highly Sensitive |
| household_id | UUID string | Yes | References existing Household | Parent/guardian | Highly Sensitive |
| parent_id | UUID string | Yes | References User with role parent/guardian | Parent/guardian | Highly Sensitive |
| name | String | Yes | 1–100 chars | Parent/guardian | Highly Sensitive |
| photograph | String (URL/ref) | No | Non-empty; stored reference, not inline binary | Parent/guardian | Highly Sensitive |
| date_of_birth | Local date | Yes | ISO-8601 date, not in future | Parent/guardian | Highly Sensitive |
| age_group | Enum | Yes | `infant` \| `toddler` \| `preschool` \| `school_age` \| `pre_teen` \| `teen` | Parent/guardian | Highly Sensitive |
| school_name | String | No | 1–100 chars | Parent/guardian | Highly Sensitive |
| class_grade | String | No | 1–50 chars | Parent/guardian | Highly Sensitive |
| consent_status | Enum | Yes | `pending` \| `granted` \| `withdrawn` | Parent/guardian | Highly Sensitive |
| created_at | UTC instant | Yes | Not in future | System | Highly Sensitive |
| schema_version | String | Yes | `1.0.0` | System | Public |

**Ownership:** Parent/guardian owns the child profile. Child records require explicit guardian-authorised access (Critical data rule 3). Access is not granted by household co-membership alone (Critical data rule 4).

**Consent rule:** `consent_status` must be `granted` before behaviour observations, AI inferences, or school data for the child are collected/processed (PRIVACY_REQUIREMENTS CHL-002, CHL-005; ages under digital-consent threshold UNVERIFIED for GCC/Pakistan).

**Compatibility:** Adding `allergies` optional = MINOR. Changing `age_group` codes requires MAJOR (additive).

**Example payload:**
```json
{
  "contract_id": "contract.child_profile.v1",
  "schema_version": "1.0.0",
  "child_id": "ch3333333-4444-5555-6666-777777777777",
  "household_id": "h1111111-2222-3333-4444-555555555555",
  "parent_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "name": "Ali Ahmed",
  "photograph": "refs://local/child_photos/ali_1.jpg",
  "date_of_birth": "2018-05-20",
  "age_group": "school_age",
  "school_name": "City Primary School",
  "class_grade": "Grade 3",
  "consent_status": "granted",
  "created_at": "2026-12-13T09:00:00.000Z"
}
```

---

### 6.5 Guardian relationship

| Field | Type | Req | Validation | Ownership | Privacy |
|---|---|---|---|---|---|
| guardian_link_id | UUID string | Yes | UUID v4 | Guardian (granting user) | Highly Sensitive |
| household_id | UUID string | Yes | References existing Household | Guardian | Highly Sensitive |
| guardian_user_id | UUID string | Yes | References User (role parent/guardian/caregiver) | Guardian | Highly Sensitive |
| child_id | UUID string | Yes | References Child profile | Guardian | Highly Sensitive |
| relationship | String | No | e.g. `father`, `mother`, `legal_guardian`, `caregiver` | Guardian | Internal |
| authorised_at | UTC instant | Yes | Not in future | Guardian | Highly Sensitive |
| expires_at | UTC instant | No | >= authorised_at | Guardian | Highly Sensitive |
| revoked_at | UTC instant | No | >= authorised_at | Guardian | Highly Sensitive |
| access_scope | JSON array of strings | Yes | Each item a valid access scope (e.g. `child.profile.view`, `child.timetable.view`, `child.behaviour.view`) | Guardian | Highly Sensitive |
| schema_version | String | Yes | `1.0.0` | System | Public |

**Ownership:** Guardian who authorised the link. Child records require explicit guardian-authorised access — this contract IS the authorisation record (Critical data rule 3).

**Access rule:** A guardian can access a child's data only via an active, non-revoked, non-expired `Guardian relationship` whose `access_scope` covers the requested data. Household co-membership alone is insufficient (Critical data rule 4).

**Compatibility:** Adding new scope strings is data, not schema. Changing `relationship` vocabulary is MINOR (additive).

**Example payload:**
```json
{
  "contract_id": "contract.guardian_relationship.v1",
  "schema_version": "1.0.0",
  "guardian_link_id": "g4444444-5555-6666-7777-888888888888",
  "household_id": "h1111111-2222-3333-4444-555555555555",
  "guardian_user_id": "p1111111-2222-3333-4444-555555555555",
  "child_id": "ch3333333-4444-5555-6666-777777777777",
  "relationship": "father",
  "authorised_at": "2026-12-13T09:10:00.000Z",
  "expires_at": null,
  "revoked_at": null,
  "access_scope": [ "child.profile.view", "child.timetable.view", "child.homework.view", "child.behaviour.view" ]
}
```

---

### 6.6 Device

| Field | Type | Req | Validation | Ownership | Privacy |
|---|---|---|---|---|---|
| device_id | UUID string | Yes | UUID v4 | Registered user | Internal |
| user_id | UUID string | Yes | References User | Registered user | Internal |
| device_name | String | Yes | 1–100 chars | Registered user | Internal |
| device_type | Enum | Yes | `phone` \| `tablet` | Registered user | Internal |
| os | Enum | Yes | `android` \| `ios` [iOS UNVERIFIED] | Registered user | Internal |
| os_version | String | No | Non-empty | Registered user | Internal |
| app_version | String | No | Non-empty | Registered user | Internal |
| registered_at | UTC instant | Yes | Not in future | System | Internal |
| last_sync_at | UTC instant | No | >= registered_at | System | Internal |
| revoked_at | UTC instant | No | >= registered_at | System | Internal |
| push_token | String | No | Non-empty; platform notification token | Registered user | Internal |
| schema_version | String | Yes | `1.0.0` | System | Public |

**Ownership:** The user who registered the device. A device is bound to exactly one user.

**Compatibility:** Adding `is_primary` optional = MINOR.

**Example payload:**
```json
{
  "contract_id": "contract.device.v1",
  "schema_version": "1.0.0",
  "device_id": "d5555555-6666-7777-8888-999999999999",
  "user_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "device_name": "Parent Pixel 8",
  "device_type": "phone",
  "os": "android",
  "os_version": "14",
  "app_version": "1.0.0",
  "registered_at": "2026-12-13T09:00:00.000Z",
  "last_sync_at": "2026-12-13T10:15:00.000Z",
  "revoked_at": null,
  "push_token": "fcm-or-apns-token-reference"
}
```

---

### 6.7 Alarm

| Field | Type | Req | Validation | Ownership | Privacy |
|---|---|---|---|---|---|
| alarm_id | UUID string | Yes | UUID v4 | Owning user | Internal |
| user_id | UUID string | Yes | References User | Owning user | Internal |
| household_id | UUID string | No | References Household (household-owned alarms only) | Owning user / Household | Internal |
| device_id | UUID string | Yes | References Device owned by user | Owning user | Internal |
| label | String | No | 1–80 chars | Owning user | Internal |
| scheduled_time | Local time | Yes | `hh:mm` | Owning user | Internal |
| time_zone | String | Yes | IANA name; defaults to household/user zone | Owning user | Internal |
| is_recurring | Boolean | Yes | `true`/`false` | Owning user | Internal |
| recurrence_pattern | JSON object | Required if is_recurring | Valid recurrence spec (days of week, interval, end date) | Owning user | Internal |
| tone_id | String | No | References a bundled tone | Owning user | Internal |
| voice_id | String | No | References a bundled voice [Urdu/Arabic UNVERIFIED] | Owning user | Internal |
| gradual_volume | Boolean | Yes | `true`/`false` | Owning user | Internal |
| snooze_duration | Integer | Yes | Minutes, 1–120 | Owning user | Internal |
| max_snooze_count | Integer | Yes | 0–10 | Owning user | Internal |
| state | Enum | Yes | `scheduled` \| `delivered` \| `acknowledged` \| `snoozed` \| `missed` \| `completed` \| `disabled` | Owning user | Internal |
| os_alarm_id | String | No | Platform alarm identifier (Android alarmManager id / iOS AlarmKit id) [iOS UNVERIFIED] | System | Internal |
| created_at | UTC instant | Yes | Not in future | System | Internal |
| updated_at | UTC instant | Yes | >= created_at | System | Internal |
| schema_version | String | Yes | `1.0.0` | System | Public |

**Ownership:** Owning user. Alarms are personal — not automatically visible to household members (Critical data rules 2 and 4). Household-scoped alarms (e.g. family wake) require explicit household_id and consent.

**Trigger rule:** Alarms are triggered by the native OS (Android AlarmManager / iOS AlarmKit [UNVERIFIED]), never by an AI model (MASTER_SPECIFICATION §3.1).

**Compatibility:** Adding `smart_window_minutes` optional = MINOR. Changing `state` vocabulary requires MAJOR (additive codes preferred).

**Example payload:**
```json
{
  "contract_id": "contract.alarm.v1",
  "schema_version": "1.0.0",
  "alarm_id": "al6666666-7777-8888-9999-000000000000",
  "user_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "household_id": null,
  "device_id": "d5555555-6666-7777-8888-999999999999",
  "label": "School morning",
  "scheduled_time": "07:00",
  "time_zone": "Asia/Karachi",
  "is_recurring": true,
  "recurrence_pattern": { "days_of_week": [1,2,3,4,5], "interval_weeks": 1 },
  "tone_id": "gentle_chime",
  "voice_id": "kokoro-female-1-en",
  "gradual_volume": true,
  "snooze_duration": 5,
  "max_snooze_count": 3,
  "state": "scheduled",
  "os_alarm_id": null,
  "created_at": "2026-12-13T09:00:00.000Z",
  "updated_at": "2026-12-13T09:00:00.000Z"
}
```

---

### 6.8 Alarm event

| Field | Type | Req | Validation | Ownership | Privacy |
|---|---|---|---|---|---|
| alarm_event_id | UUID string | Yes | UUID v4 | Owning user | Internal |
| alarm_id | UUID string | Yes | References Alarm | Owning user | Internal |
| occurrence_id | UUID string | No | References Alarm occurrence | Owning user | Internal |
| event_type | Enum | Yes | `scheduled` \| `delivered` \| `acknowledged` \| `snoozed` \| `dismissed` \| `missed` \| `escalated` | Owning user | Internal |
| occurred_at | UTC instant | Yes | Not in future | System | Internal |
| local_time | Local time | Yes | `hh:mm` at occurrence | Owning user | Internal |
| time_zone | String | Yes | IANA name | Owning user | Internal |
| snooze_count | Integer | Yes | 0–max_snooze_count | Owning user | Internal |
| acknowledged_by | UUID string | No | References User | Owning user | Internal |
| awake_confirmed_at | UTC instant | No | >= occurred_at | Owning user | Internal |
| metadata | JSON object | No | Valid JSON object | Owning user | Internal |
| schema_version | String | Yes | `1.0.0` | System | Public |

**Ownership:** Owning user. Alarm events are personal interaction data.

**Compatibility:** Adding `wake_latency_seconds` optional = MINOR.

**Example payload:**
```json
{
  "contract_id": "contract.alarm_event.v1",
  "schema_version": "1.0.0",
  "alarm_event_id": "ae7777777-8888-9999-0000-111111111111",
  "alarm_id": "al6666666-7777-8888-9999-000000000000",
  "occurrence_id": null,
  "event_type": "acknowledged",
  "occurred_at": "2026-12-14T07:03:12.000Z",
  "local_time": "07:03",
  "time_zone": "Asia/Karachi",
  "snooze_count": 1,
  "acknowledged_by": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "awake_confirmed_at": "2026-12-14T07:05:00.000Z",
  "metadata": { "snooze_pressed_at": "07:01:00" }
}
```

---

### 6.9 Routine

| Field | Type | Req | Validation | Ownership | Privacy |
|---|---|---|---|---|---|
| routine_id | UUID string | Yes | UUID v4 | Owning user | Internal |
| user_id | UUID string | Yes | References User | Owning user | Internal |
| household_id | UUID string | No | References Household | Owning user / Household | Internal |
| title | String | Yes | 1–100 chars | Owning user | Internal |
| description | String | No | Max 500 chars | Owning user | Internal |
| type | Enum | Yes | `morning` \| `evening` \| `school_prep` \| `bedtime` \| `custom` | Owning user | Internal |
| is_recurring | Boolean | Yes | `true`/`false` | Owning user | Internal |
| recurrence_pattern | JSON object | Required if is_recurring | Valid recurrence spec | Owning user | Internal |
| start_time | Local time | Yes | `hh:mm` | Owning user | Internal |
| time_zone | String | Yes | IANA name | Owning user | Internal |
| active | Boolean | Yes | `true`/`false` | Owning user | Internal |
| created_at | UTC instant | Yes | Not in future | System | Internal |
| updated_at | UTC instant | Yes | >= created_at | System | Internal |
| schema_version | String | Yes | `1.0.0` | System | Public |

**Ownership:** Owning user. Routines are personal unless household-scoped with explicit consent (Critical data rules 2 and 4).

**Compatibility:** Adding `target_departure_time` optional = MINOR.

**Example payload:**
```json
{
  "contract_id": "contract.routine.v1",
  "schema_version": "1.0.0",
  "routine_id": "ro8888888-9999-0000-1111-222222222222",
  "user_id": "ch3333333-4444-5555-6666-777777777777",
  "household_id": "h1111111-2222-3333-4444-555555555555",
  "title": "School morning routine",
  "description": "Prepare bag, uniform, breakfast, depart by 07:30",
  "type": "school_prep",
  "is_recurring": true,
  "recurrence_pattern": { "days_of_week": [1,2,3,4,5] },
  "start_time": "06:30",
  "time_zone": "Asia/Karachi",
  "active": true,
  "created_at": "2026-12-13T09:00:00.000Z",
  "updated_at": "2026-12-13T09:00:00.000Z"
}
```

---

### 6.10 Routine step

| Field | Type | Req | Validation | Ownership | Privacy |
|---|---|---|---|---|---|
| routine_step_id | UUID string | Yes | UUID v4 | Owning user (via Routine) | Internal |
| routine_id | UUID string | Yes | References Routine | Owning user | Internal |
| step_index | Integer | Yes | >= 0, unique within routine | Owning user | Internal |
| title | String | Yes | 1–100 chars | Owning user | Internal |
| description | String | No | Max 300 chars | Owning user | Internal |
| duration_minutes | Integer | Yes | 1–480 | Owning user | Internal |
| order_dependency | JSON array of step_index | No | Each references a step in same routine | Owning user | Internal |
| active | Boolean | Yes | `true`/`false` | Owning user | Internal |
| created_at | UTC instant | Yes | Not in future | System | Internal |
| schema_version | String | Yes | `1.0.0` | System | Public |

**Ownership:** Inherits from parent Routine (owning user / household boundary).

**Compatibility:** Adding `is_skippable` optional = MINOR.

**Example payload:**
```json
{
  "contract_id": "contract.routine_step.v1",
  "schema_version": "1.0.0",
  "routine_step_id": "rs9999999-0000-1111-2222-333333333333",
  "routine_id": "ro8888888-9999-0000-1111-222222222222",
  "step_index": 1,
  "title": "Pack school bag",
  "description": "Check timetable and pack books for today",
  "duration_minutes": 10,
  "order_dependency": [],
  "active": true,
  "created_at": "2026-12-13T09:00:00.000Z"
}
```

---

### 6.11 Task

| Field | Type | Req | Validation | Ownership | Privacy |
|---|---|---|---|---|---|
| task_id | UUID string | Yes | UUID v4 | Owning user | Internal |
| user_id | UUID string | Yes | References User | Owning user | Internal |
| household_id | UUID string | No | References Household | Owning user / Household | Internal |
| title | String | Yes | 1–120 chars | Owning user | Internal |
| description | String | No | Max 1000 chars | Owning user | Internal |
| due_date | Local date | No | ISO-8601 date | Owning user | Internal |
| due_time | Local time | No | `hh:mm` | Owning user | Internal |
| time_zone | String | No | IANA name | Owning user | Internal |
| completed | Boolean | Yes | `true`/`false` | Owning user | Internal |
| completed_at | UTC instant | No | >= created_at; required if completed | Owning user | Internal |
| completed_by | UUID string | No | References User | Owning user | Internal |
| priority | Enum | Yes | `low` \| `medium` \| `high` | Owning user | Internal |
| created_at | UTC instant | Yes | Not in future | System | Internal |
| updated_at | UTC instant | Yes | >= created_at | System | Internal |
| schema_version | String | Yes | `1.0.0` | System | Public |

**Ownership:** Owning user. Household-scoped tasks visible only to members with explicit scope (Critical data rule 4).

**Compatibility:** Adding `category` optional = MINOR.

**Example payload:**
```json
{
  "contract_id": "contract.task.v1",
  "schema_version": "1.0.0",
  "task_id": "tk0000000-1111-2222-3333-444444444444",
  "user_id": "ch3333333-4444-5555-6666-777777777777",
  "household_id": "h1111111-2222-3333-4444-555555555555",
  "title": "Complete maths homework",
  "description": "Page 42, exercises 1–5",
  "due_date": "2026-12-14",
  "due_time": "17:00",
  "time_zone": "Asia/Karachi",
  "completed": false,
  "completed_at": null,
  "completed_by": null,
  "priority": "high",
  "created_at": "2026-12-13T09:00:00.000Z",
  "updated_at": "2026-12-13T09:00:00.000Z"
}
```

---

### 6.12 School timetable

| Field | Type | Req | Validation | Ownership | Privacy |
|---|---|---|---|---|---|
| timetable_id | UUID string | Yes | UUID v4 | Parent/guardian (on behalf of child) | Highly Sensitive |
| child_id | UUID string | Yes | References Child profile | Parent/guardian | Highly Sensitive |
| household_id | UUID string | Yes | References Household | Parent/guardian | Highly Sensitive |
| subject | String | Yes | 1–100 chars | Parent/guardian | Highly Sensitive |
| day_of_week | Integer | Yes | 1 (Monday) – 7 (Sunday) | Parent/guardian | Highly Sensitive |
| start_time | Local time | Yes | `hh:mm` | Parent/guardian | Highly Sensitive |
| end_time | Local time | Yes | > start_time | Parent/guardian | Highly Sensitive |
| room | String | No | 1–50 chars | Parent/guardian | Highly Sensitive |
| teacher | String | No | 1–100 chars | Parent/guardian | Highly Sensitive |
| academic_year | String | Yes | Non-empty, e.g. `2026/27` | Parent/guardian | Highly Sensitive |
| active | Boolean | Yes | `true`/`false` | Parent/guardian | Highly Sensitive |
| created_at | UTC instant | Yes | Not in future | System | Highly Sensitive |
| schema_version | String | Yes | `1.0.0` | System | Public |

**Ownership:** Parent/guardian. Child records require explicit guardian-authorised access (Critical data rule 3). Timetable is Highly Sensitive child data.

**Compatibility:** Adding `term` optional = MINOR.

**Example payload:**
```json
{
  "contract_id": "contract.school_timetable.v1",
  "schema_version": "1.0.0",
  "timetable_id": "tt1111111-2222-3333-4444-555555555555",
  "child_id": "ch3333333-4444-5555-6666-777777777777",
  "household_id": "h1111111-2222-3333-4444-555555555555",
  "subject": "Mathematics",
  "day_of_week": 1,
  "start_time": "08:30",
  "end_time": "09:15",
  "room": "Room 12",
  "teacher": "Ms. Khan",
  "academic_year": "2026/27",
  "active": true,
  "created_at": "2026-12-13T09:00:00.000Z"
}
```

---

### 6.13 Homework

| Field | Type | Req | Validation | Ownership | Privacy |
|---|---|---|---|---|---|
| homework_id | UUID string | Yes | UUID v4 | Parent/guardian (on behalf of child) | Highly Sensitive |
| child_id | UUID string | Yes | References Child profile | Parent/guardian | Highly Sensitive |
| household_id | UUID string | Yes | References Household | Parent/guardian | Highly Sensitive |
| subject | String | Yes | 1–100 chars | Parent/guardian | Highly Sensitive |
| title | String | Yes | 1–150 chars | Parent/guardian | Highly Sensitive |
| description | String | No | Max 1000 chars | Parent/guardian | Highly Sensitive |
| due_date | Local date | Yes | ISO-8601 date | Parent/guardian | Highly Sensitive |
| due_time | Local time | No | `hh:mm` | Parent/guardian | Highly Sensitive |
| time_zone | String | No | IANA name | Parent/guardian | Highly Sensitive |
| status | Enum | Yes | `assigned` \| `in_progress` \| `completed` \| `submitted` \| `overdue` | Parent/guardian | Highly Sensitive |
| completed_at | UTC instant | No | >= created_at | Parent/guardian | Highly Sensitive |
| created_at | UTC instant | Yes | Not in future | System | Highly Sensitive |
| schema_version | String | Yes | `1.0.0` | System | Public |

**Ownership:** Parent/guardian. Highly Sensitive child data (Critical data rule 3).

**Compatibility:** Adding `estimated_minutes` optional = MINOR.

**Example payload:**
```json
{
  "contract_id": "contract.homework.v1",
  "schema_version": "1.0.0",
  "homework_id": "hw2222222-3333-4444-5555-666666666666",
  "child_id": "ch3333333-4444-5555-6666-777777777777",
  "household_id": "h1111111-2222-3333-4444-555555555555",
  "subject": "Mathematics",
  "title": "Fractions worksheet",
  "description": "Complete exercises 1–10 on page 42",
  "due_date": "2026-12-15",
  "due_time": "16:00",
  "time_zone": "Asia/Karachi",
  "status": "assigned",
  "completed_at": null,
  "created_at": "2026-12-13T10:00:00.000Z"
}
```

---

### 6.14 Examination

| Field | Type | Req | Validation | Ownership | Privacy |
|---|---|---|---|---|---|
| examination_id | UUID string | Yes | UUID v4 | Parent/guardian (on behalf of child) | Highly Sensitive |
| child_id | UUID string | Yes | References Child profile | Parent/guardian | Highly Sensitive |
| household_id | UUID string | Yes | References Household | Parent/guardian | Highly Sensitive |
| subject | String | Yes | 1–100 chars | Parent/guardian | Highly Sensitive |
| title | String | Yes | 1–150 chars | Parent/guardian | Highly Sensitive |
| exam_date | Local date | Yes | ISO-8601 date | Parent/guardian | Highly Sensitive |
| start_time | Local time | No | `hh:mm` | Parent/guardian | Highly Sensitive |
| duration_minutes | Integer | No | 1–480 | Parent/guardian | Highly Sensitive |
| location | String | No | 1–100 chars | Parent/guardian | Highly Sensitive |
| grade_awarded | String | No | 1–20 chars | Parent/guardian | Highly Sensitive |
| status | Enum | Yes | `scheduled` \| `completed` \| `results_published` \| `cancelled` | Parent/guardian | Highly Sensitive |
| created_at | UTC instant | Yes | Not in future | System | Highly Sensitive |
| schema_version | String | Yes | `1.0.0` | System | Public |

**Ownership:** Parent/guardian. Highly Sensitive child data (Critical data rule 3).

**Compatibility:** Adding `exam_board` optional = MINOR.

**Example payload:**
```json
{
  "contract_id": "contract.examination.v1",
  "schema_version": "1.0.0",
  "examination_id": "ex3333333-4444-5555-6666-777777777777",
  "child_id": "ch3333333-4444-5555-6666-777777777777",
  "household_id": "h1111111-2222-3333-4444-555555555555",
  "subject": "Mathematics",
  "title": "Mid-term exam",
  "exam_date": "2026-12-18",
  "start_time": "09:00",
  "duration_minutes": 60,
  "location": "Hall A",
  "grade_awarded": null,
  "status": "scheduled",
  "created_at": "2026-12-13T10:00:00.000Z"
}
```

---

### 6.15 Consent

| Field | Type | Req | Validation | Ownership | Privacy |
|---|---|---|---|---|---|
| consent_id | UUID string | Yes | UUID v4 | Consenting user | Internal |
| user_id | UUID string | Yes | References User | Consenting user | Internal |
| child_id | UUID string | No | References Child profile (for child-data consents) | Parent/guardian | Highly Sensitive |
| category | Enum | Yes | `behaviour_learning` \| `cloud_sync` \| `location` \| `health_data` \| `child_profile` \| `ai_suggestions` \| `marketing` | Consenting user | Internal |
| status | Enum | Yes | `granted` \| `denied` \| `withdrawn` | Consenting user | Internal |
| timestamp | UTC instant | Yes | Not in future | System | Internal |
| version | String | Yes | Consent version / notice version | Consenting user | Internal |
| purpose | String | Yes | 1–300 chars, plain language | Consenting user | Internal |
| lawful_basis | String | Yes | e.g. `consent`, `contract`, `legal_obligation`, `vital_interests` | System | Internal |
| schema_version | String | Yes | `1.0.0` | System | Public |

**Ownership:** The user who gave/withdrew consent. Child-data consents are given by the parent/guardian (CHL-002).

**Retention rule:** Consent records retained until consent withdrawn + 1 year (DATA_REQUIREMENTS.md).

**Compatibility:** Adding `source` optional = MINOR.

**Example payload:**
```json
{
  "contract_id": "contract.consent.v1",
  "schema_version": "1.0.0",
  "consent_id": "cs4444444-5555-6666-7777-888888888888",
  "user_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "child_id": "ch3333333-4444-5555-6666-777777777777",
  "category": "behaviour_learning",
  "status": "granted",
  "timestamp": "2026-12-13T09:15:00.000Z",
  "version": "1.0",
  "purpose": "Learn bedtime patterns to suggest school-morning routine improvements",
  "lawful_basis": "consent",
  "schema_version": "1.0.0"
}
```

---

### 6.16 Notification

| Field | Type | Req | Validation | Ownership | Privacy |
|---|---|---|---|---|---|
| notification_id | UUID string | Yes | UUID v4 | Recipient user | Internal |
| recipient_user_id | UUID string | Yes | References User | Recipient user | Internal |
| household_id | UUID string | No | References Household | Recipient user / Household | Internal |
| type | Enum | Yes | `alarm` \| `reminder` \| `routine` \| `task` \| `homework` \| `examination` \| `consent` \| `system` \| `ai_suggestion` | Recipient user | Internal |
| title | String | Yes | 1–100 chars | Recipient user | Internal |
| body | String | Yes | 1–500 chars | Recipient user | Internal |
| channel | Enum | Yes | `in_app` \| `push` \| `spoken` [spoken TTS Urdu/Arabic UNVERIFIED] | Recipient user | Internal |
| scheduled_at | UTC instant | No | Not in past | System | Internal |
| delivered_at | UTC instant | No | >= scheduled_at | System | Internal |
| acknowledged_at | UTC instant | No | >= delivered_at | Recipient user | Internal |
| read | Boolean | Yes | `true`/`false` | Recipient user | Internal |
| priority | Enum | Yes | `low` \| `normal` \| `high` \| `urgent` | Recipient user | Internal |
| deep_link | String | No | Valid URL or app route | Recipient user | Internal |
| created_at | UTC instant | Yes | Not in future | System | Internal |
| schema_version | String | Yes | `1.0.0` | System | Public |

**Ownership:** Recipient user. Notifications are personal (Critical data rules 2 and 4).

**Compatibility:** Adding `action_buttons` optional = MINOR.

**Example payload:**
```json
{
  "contract_id": "contract.notification.v1",
  "schema_version": "1.0.0",
  "notification_id": "nt5555555-6666-7777-8888-999999999999",
  "recipient_user_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "household_id": null,
  "type": "alarm",
  "title": "School morning alarm",
  "body": "Time to wake up for school, Ali",
  "channel": "spoken",
  "scheduled_at": "2026-12-14T06:55:00.000Z",
  "delivered_at": null,
  "acknowledged_at": null,
  "read": false,
  "priority": "high",
  "deep_link": "aurivo://alarm/al6666666-7777-8888-9999-000000000000",
  "created_at": "2026-12-13T10:00:00.000Z"
}
```

---

### 6.17 AI suggestion

| Field | Type | Req | Validation | Ownership | Privacy |
|---|---|---|---|---|---|
| suggestion_id | UUID string | Yes | UUID v4 | Target user | Highly Sensitive |
| user_id | UUID string | Yes | References User | Target user | Highly Sensitive |
| child_id | UUID string | No | References Child profile | Parent/guardian | Highly Sensitive |
| suggestion_type | Enum | Yes | `routine_adjustment` \| `bedtime_suggestion` \| `departure_time` \| `task_priority` \| `alarm_timing` | Target user | Highly Sensitive |
| title | String | Yes | 1–100 chars | Target user | Highly Sensitive |
| description | String | Yes | 1–500 chars | Target user | Highly Sensitive |
| basis | String | Yes | 1–500 chars, explainable basis for inference | Target user | Highly Sensitive |
| confidence_score | Decimal | Yes | 0.0–1.0 | Target user | Highly Sensitive |
| model_id | String | Yes | References Model registry entry | System | Internal |
| model_version | String | Yes | Non-empty | System | Internal |
| status | Enum | Yes | `proposed` \| `accepted` \| `rejected` \| `dismissed` \| `expired` | Target user | Highly Sensitive |
| acted_at | UTC instant | No | >= created_at | Target user | Highly Sensitive |
| acted_by | UUID string | No | References User | Target user | Highly Sensitive |
| expires_at | UTC instant | No | >= created_at | System | Highly Sensitive |
| created_at | UTC instant | Yes | Not in future | System | Highly Sensitive |
| schema_version | String | Yes | `1.0.0` | System | Public |

**Ownership:** Target user. AI behaviour inferences are Highly Sensitive; explainable and correctable (PRIVACY_REQUIREMENTS AI-005, MASTER_SPECIFICATION §3.5).

**AI Act note:** Behaviour/emotion inference from children's voice/activity in an education context is a flagged risk (AI-002); suggestions remain explainable and correctable.

**Compatibility:** Adding `alternative_options` optional = MINOR.

**Example payload:**
```json
{
  "contract_id": "contract.ai_suggestion.v1",
  "schema_version": "1.0.0",
  "suggestion_id": "ai6666666-7777-8888-9999-000000000000",
  "user_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "child_id": "ch3333333-4444-5555-6666-777777777777",
  "suggestion_type": "bedtime_suggestion",
  "title": "Earlier bedtime on school nights",
  "description": "Based on wake-up patterns, suggest lights-out at 20:00 on school nights",
  "basis": "Observed weekday wake times and school-morning readiness over 14 days",
  "confidence_score": 0.72,
  "model_id": "qwen2.5-1.5b",
  "model_version": "1.0.0",
  "status": "proposed",
  "acted_at": null,
  "acted_by": null,
  "expires_at": "2026-12-27T09:00:00.000Z",
  "created_at": "2026-12-13T10:00:00.000Z"
}
```

---

### 6.18 User confirmation

| Field | Type | Req | Validation | Ownership | Privacy |
|---|---|---|---|---|---|
| confirmation_id | UUID string | Yes | UUID v4 | Confirming user | Internal |
| user_id | UUID string | Yes | References User | Confirming user | Internal |
| related_type | String | Yes | e.g. `ai_suggestion`, `alarm`, `task`, `routine` | Confirming user | Internal |
| related_id | UUID string | Yes | References the related record | Confirming user | Internal |
| confirmation_type | Enum | Yes | `accept` \| `reject` \| `dismiss` \| `correct` \| `confirm_awake` | Confirming user | Internal |
| value | JSON | No | The confirmed/corrected value | Confirming user | Internal |
| timestamp | UTC instant | Yes | Not in future | System | Internal |
| schema_version | String | Yes | `1.0.0` | System | Public |

**Ownership:** Confirming user. User confirmations are the mechanism by which users correct AI inferences (Critical data rule: behaviour inferences correctable by user).

**Compatibility:** Adding `source_channel` optional = MINOR.

**Example payload:**
```json
{
  "contract_id": "contract.user_confirmation.v1",
  "schema_version": "1.0.0",
  "confirmation_id": "uc7777777-8888-9999-0000-111111111111",
  "user_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "related_type": "ai_suggestion",
  "related_id": "ai6666666-7777-8888-9999-000000000000",
  "confirmation_type": "accept",
  "value": { "suggested_bedtime": "20:00" },
  "timestamp": "2026-12-13T10:30:00.000Z"
}
```

---

### 6.19 Behaviour observation

| Field | Type | Req | Validation | Ownership | Privacy |
|---|---|---|---|---|---|
| observation_id | UUID string | Yes | UUID v4 | Observed user (or child via guardian) | Highly Sensitive |
| user_id | UUID string | Yes | References User | Observed user | Highly Sensitive |
| child_id | UUID string | No | References Child profile | Parent/guardian | Highly Sensitive |
| data_source | Enum | Yes | `alarm_interaction` \| `task_completion` \| `motion_activity` \| `calendar` \| `manual_entry` \| `voice` | Observed user | Highly Sensitive |
| timestamp | UTC instant | Yes | Not in future | System | Highly Sensitive |
| local_time | Local time | No | `hh:mm` | Observed user | Highly Sensitive |
| time_zone | String | No | IANA name | Observed user | Highly Sensitive |
| value | JSON object | Yes | Valid JSON object; schema depends on data_source | Observed user | Highly Sensitive |
| consent_reference | UUID string | Yes | References active Consent record | Parent/guardian | Highly Sensitive |
| created_at | UTC instant | Yes | Not in future | System | Highly Sensitive |
| schema_version | String | Yes | `1.0.0` | System | Public |

**Ownership:** Observed user / parent-guardian for child. Behaviour observations are Highly Sensitive and require an active consent reference (PRIVACY_REQUIREMENTS CHL-002, HLT-002).

**Retention:** Until user deletes profile or withdraws consent (DATA_REQUIREMENTS.md).

**Compatibility:** Adding `accuracy` optional = MINOR.

**Example payload:**
```json
{
  "contract_id": "contract.behaviour_observation.v1",
  "schema_version": "1.0.0",
  "observation_id": "bo8888888-9999-0000-1111-222222222222",
  "user_id": "ch3333333-4444-5555-6666-777777777777",
  "child_id": "ch3333333-4444-5555-6666-777777777777",
  "data_source": "alarm_interaction",
  "timestamp": "2026-12-14T07:03:12.000Z",
  "local_time": "07:03",
  "time_zone": "Asia/Karachi",
  "value": { "alarm_id": "al6666666-7777-8888-9999-000000000000", "snooze_count": 1, "awake_confirmed": true },
  "consent_reference": "cs4444444-5555-6666-7777-888888888888",
  "created_at": "2026-12-14T07:03:12.000Z"
}
```

---

### 6.20 Synchronisation event

| Field | Type | Req | Validation | Ownership | Privacy |
|---|---|---|---|---|---|
| sync_event_id | UUID string | Yes | UUID v4 | Syncing user / device | Internal |
| device_id | UUID string | Yes | References Device | Syncing user | Internal |
| household_id | UUID string | No | References Household | Syncing user | Internal |
| event_type | Enum | Yes | `create` \| `update` \| `delete` \| `restore` | Syncing user | Internal |
| entity_type | String | Yes | e.g. `alarm`, `task`, `consent`, `child_profile` | Syncing user | Internal |
| entity_id | UUID string | Yes | References the entity | Syncing user | Internal |
| entity_version | Integer | Yes | >= 1 | Syncing user | Internal |
| occurred_at | UTC instant | Yes | Not in future | System | Internal |
| sync_status | Enum | Yes | `pending` \| `synced` \| `conflict` \| `failed` | System | Internal |
| conflict_detail | JSON object | No | Required if sync_status = `conflict` | System | Internal |
| schema_version | String | Yes | `1.0.0` | System | Public |

**Ownership:** Syncing user/device. Sync events form the outbox for optional encrypted cloud sync.

**Conflict rule:** Conflicts are never silently overwritten (Critical data rule 8); `sync_status = conflict` requires manual or policy-driven resolution (see ARCH-06 conflict resolution strategy).

**Compatibility:** Adding `checksum` optional = MINOR.

**Example payload:**
```json
{
  "contract_id": "contract.sync_event.v1",
  "schema_version": "1.0.0",
  "sync_event_id": "se9999999-0000-1111-2222-333333333333",
  "device_id": "d5555555-6666-7777-8888-999999999999",
  "household_id": "h1111111-2222-3333-4444-555555555555",
  "event_type": "update",
  "entity_type": "alarm",
  "entity_id": "al6666666-7777-8888-9999-000000000000",
  "entity_version": 3,
  "occurred_at": "2026-12-13T10:15:00.000Z",
  "sync_status": "pending",
  "conflict_detail": null
}
```

---

### 6.21 Audit event

| Field | Type | Req | Validation | Ownership | Privacy |
|---|---|---|---|---|---|
| audit_id | UUID string | Yes | UUID v4 | System | Internal |
| actor_id | UUID string | Yes | References User (or `system`) | System | Internal |
| action | String | Yes | 1–100 chars, e.g. `child_profile.view`, `data.export`, `consent.withdraw` | System | Internal |
| target_type | String | Yes | e.g. `child_profile`, `alarm`, `consent` | System | Internal |
| target_id | UUID string | Yes | References the target record | System | Internal |
| occurred_at | UTC instant | Yes | Not in future | System | Internal |
| household_id | UUID string | No | References Household | System | Internal |
| details | JSON object | No | Sanitised — must NOT expose unnecessary sensitive content (Critical data rule 6) | System | Internal |
| retention_until | UTC instant | Yes | Per retention schedule (audit log: 7 years) | System | Internal |
| schema_version | String | Yes | `1.0.0` | System | Public |

**Ownership:** System (immutable append-only). Audit records must not expose unnecessary sensitive content — `details` must exclude child names, health values, behaviour details (Critical data rule 6). Reference sensitive records by ID only.

**Retention:** 7 years compliance (DATA_REQUIREMENTS.md).

**Compatibility:** Adding `outcome` optional = MINOR.

**Example payload:**
```json
{
  "contract_id": "contract.audit_event.v1",
  "schema_version": "1.0.0",
  "audit_id": "au0000000-1111-2222-3333-444444444444",
  "actor_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "action": "child_profile.view",
  "target_type": "child_profile",
  "target_id": "ch3333333-4444-5555-6666-777777777777",
  "occurred_at": "2026-12-13T10:30:00.000Z",
  "household_id": "h1111111-2222-3333-4444-555555555555",
  "details": { "access_reason": "guardian_dashboard", "scope": "profile.view" },
  "retention_until": "2033-12-13T10:30:00.000Z"
}
```

---

## 7. Cross-cutting contract rules

1. **Every household-owned record carries `household_id`** as its explicit tenant boundary (Critical data rule 1). Records not household-scoped (e.g. personal User, personal Alarm) omit `household_id` or set it to `null`.
2. **Personal records are not automatically visible to household members.** Household co-membership does not imply data access (Critical data rules 2 and 4). Access requires an explicit grant (Membership role, Guardian relationship, or Consent).
3. **Child records require explicit guardian-authorised access** (Critical data rule 3), enforced via the Guardian relationship contract with an active `access_scope`.
4. **Sensitive data carries explicit purpose and access policy.** Consent contract records purpose + lawful basis; every Sensitive/Highly Sensitive contract references a consent where required (Critical data rule 5).
5. **Audit records do not expose unnecessary sensitive content** (Critical data rule 6). Audit `details` references IDs only.
6. **No silent overwrite of conflicting user changes** (Critical data rule 8). Sync conflict contract surfaces `sync_status = conflict` with `conflict_detail`.
7. **Deletion covers local, cloud, derived data, and backups** per retention policy (Critical data rule 7); `deleted_at` soft-delete tombstones are propagated through sync events before hard purge.

---

## 8. Acceptance criteria

| ID | Criterion | Status |
|---|---|---|
| ACC-05-01 | All 21 contracts specify unique identifier, field names, data types, required/optional, validation, ownership, privacy classification, version, compatibility rules, and example payload. | PROPOSED |
| ACC-05-02 | Format evaluation (Protobuf vs versioned JSON vs SQLite schema vs OpenAPI vs event contracts) is documented with a non-Protobuf-default decision and rationale. | PROPOSED |
| ACC-05-03 | Canonical identifiers are UUID v4 strings; no platform-local IDs cross the contract boundary. | PROPOSED |
| ACC-05-04 | Timestamps use UTC instants (`Z`) for instants, `hh:mm` + IANA zone for local times, ISO dates for calendar dates. | PROPOSED |
| ACC-05-05 | Decimal/monetary values are decimal strings, never binary float. | PROPOSED |
| ACC-05-06 | Enums are stable string codes; unknown codes tolerated as `unknown`. | PROPOSED |
| ACC-05-07 | Nullability distinguishes required / optional / nullable; `null` and absent equivalent for optional. | PROPOSED |
| ACC-05-08 | Schema migration uses SemVer; MAJOR for breaking, MINOR additive, PATCH editorial; no silent field removal. | PROPOSED |
| ACC-05-09 | Every contract carries `contract_id` and `schema_version`. | PROPOSED |
| ACC-05-10 | iOS-specific fields are tagged [UNVERIFIED]; Urdu/Arabic fields tagged [UNVERIFIED]. | PROPOSED |
| ACC-05-11 | All 8 critical data rules are reflected in contract ownership/privacy/access fields. | PROPOSED |

---

## 9. References

- DECISION_LOG.md — DN-003 (architecture approach), DN-005 (AI model stack)
- docs/06-functional-requirements/DATA_REQUIREMENTS.md — 18 Phase 2 entities, sensitivity classification, retention, encryption
- docs/06-functional-requirements/OFFLINE_BEHAVIOUR_SPECIFICATION.md — offline-first behaviour
- docs/06-functional-requirements/PERMISSION_MATRIX.md — platform permissions
- docs/16-privacy-and-child-safety/PRIVACY_REQUIREMENTS.md — consent, children's data, AI obligations
- docs/08-system-architecture/DN003_RECOMMENDATION.md — DN-003 evidence
- MASTER_SPECIFICATION.md §5 — data model scope
- ISO-8601 — date/time representation
- IANA tz database — time-zone names
- SemVer — schema versioning

---

## 10. Change history

| Version | Date | Author | Change |
|---|---|---|---|
| 1.0 | 2026-12-13 | Data & Integration Architect | Initial draft — Phase 3 architecture design only |

---

## End of ARCH-05
