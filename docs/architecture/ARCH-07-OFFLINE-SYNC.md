# ARCH-07 — Offline-First and Synchronisation Architecture

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**Module:** All modules  
**Work Package:** WP-3.7 — Offline-First and Synchronisation Architecture  
**Version:** 1.0 (Phase 3 baseline)  
**Status:** Draft — PROPOSED  
**Related:** FR-SYNC-001 to FR-SYNC-005, OFFLINE_BEHAVIOUR_SPECIFICATION.md, NFR-REL-005, NFR-REL-006, DECISION_LOG DN-003/DN-005  
**Date:** 2026-12-13

---

## 1. Purpose

Define the offline-first and synchronisation architecture for AURIVO Life Manager. Core functions (alarms, schedules, routines, spoken reminders, task management, basic behaviour learning) must work without internet. Cloud synchronisation is optional and never required for a previously configured alarm to ring.

---

## 2. Scope

In scope:
- Local source of truth design
- Local write queue and retry strategy
- Synchronisation protocol and conflict resolution
- Offline operation for all core functions
- Multi-device synchronisation
- Account logout, deletion, and device replacement synchronisation
- Network interruption handling

Out of scope:
- Cloud AI service implementation (optional, post-MVP)
- Push notification server implementation (optional)
- School calendar import from external providers (Phase 8)

---

## 3. Core Principles

| Principle | Description | Source |
|-----------|-------------|--------|
| Local-first | All data written locally first; synchronisation is secondary | FR-SYNC-001 |
| Offline core | Alarms, schedules, routines, spoken reminders work without internet | NFR-REL-005, NFR-REL-006 |
| Optional cloud | Cloud sync never required for critical alarms | DN-003, DN-005 |
| Deterministic sync | Same inputs produce same sync result on all devices | FR-SYNC-004 |
| Conflict transparency | Users are notified of conflicts and can resolve them | FR-SYNC-004 |
| Idempotent operations | Repeated sync of same operation has no additional effect | FR-SYNC-005 |

---

## 4. Local Source of Truth

### 4.1 Local Database

Each platform maintains a local encrypted database as the source of truth:

| Platform | Database | Encryption | Location |
|----------|----------|------------|----------|
| Android | Room (SQLite) | SQLCipher or Android Keystore-encrypted | App private storage |
| iOS | SwiftData or Core Data (SQLite) | File Protection + Keychain | App container |

### 4.2 Local Write Queue

All mutations are written to a local write queue before synchronisation:

| Field | Type | Description |
|-------|------|-------------|
| queue_id | UUID | Unique queue entry identifier |
| entity_type | String | Type of entity (alarm, task, routine, etc.) |
| entity_id | UUID | ID of affected entity |
| operation | Enum | CREATE, UPDATE, DELETE |
| payload | JSON | Serialised entity data |
| timestamp | Timestamp | When operation was queued |
| retry_count | Integer | Number of sync retry attempts |
| status | Enum | PENDING, SYNCED, FAILED, CONFLICT |
| sync_cursor | String | Cursor position at time of operation |

### 4.3 Offline Capabilities by Module

| Module | Offline Capable | Offline Mechanism | Online Enhancement |
|--------|----------------|-----------------|-------------------|
| Aurivo Wake (alarms) | Yes | Native OS alarm scheduling; local state persistence | Multi-device coordination |
| Aurivo Intelligence (AI) | Yes (with local models) | llama.cpp, whisper.cpp, Kokoro-82M bundled locally | Enhanced model sizes, cloud AI optional |
| Aurivo Family | Yes | Local household data; local acknowledgement tracking | Cross-device family sync |
| Aurivo Daily | Yes | Local schedules and tasks | Calendar integration (Phase 8) |
| Aurivo Patterns | Yes | Local pattern recognition; local confidence scoring | Cross-device behaviour sync |
| Aurivo Local AI | Yes | Local model inference | Model updates from trusted source |

---

## 5. Synchronisation Architecture

### 5.1 Sync Protocol Selection (ADR-005)

The sync protocol is proposed but not yet selected. Options:

| Option | Pros | Cons | Status |
|--------|------|------|--------|
| Versioned JSON over HTTPS | Simple, human-readable, easy to debug | Verbose, no built-in schema validation | PROPOSED |
| Protobuf | Compact, schema-enforced, code generation | Requires .proto files, less debuggable | PROPOSED |
| SQLite WAL file transfer | Efficient for bulk sync | Complex merge logic, platform differences | REJECTED (too complex) |
| Event sourcing (event stream) | Natural conflict resolution, audit trail | Higher storage, complex replay | PROPOSED |

**Decision:** Not yet selected. ADR-005 is PROPOSED pending owner approval.

### 5.2 Sync Entities and Conflict Policies

Sync is not one-size-fits-all. Conflict policies vary by data type:

| Data Type | Conflict Policy | Merge Strategy | User Involvement |
|-----------|----------------|---------------|------------------|
| Alarm schedule | Last-write-wins with timestamp | Most recent timestamp wins | Notify user of change |
| Alarm acknowledgement | First-write-wins | First acknowledgement persists | No user involvement (factual) |
| Task completion | First-write-wins | First completion persists | No user involvement (factual) |
| Task creation | Merge | Both tasks preserved with unique IDs | Notify user of duplicate |
| Routine definition | Last-write-wins | Most recent version wins | Notify user of change |
| Behaviour observation | Merge | Both observations preserved | No user involvement |
| Consent record | Last-write-wins | Most recent consent wins | Notify user of change |
| Child profile | Manual resolution | Conflict flagged for parent review | Parent must resolve |
| Household membership | Manual resolution | Conflict flagged for administrator | Administrator must resolve |

### 5.3 Sync Flow

```
1. User makes change locally
2. Change written to local database
3. Change appended to local write queue (status: PENDING)
4. If online: attempt immediate sync
5. If offline: queue persists; sync on reconnection
6. Sync client sends queue entries to server
7. Server applies changes, detects conflicts
8. Server returns sync response (synced/conflict/failed)
9. Local queue updated (SYNCED/CONFLICT/FAILED)
10. Failed entries retried with exponential backoff
11. Conflicts presented to user for resolution (if critical)
```

### 5.4 Retry Strategy

| Failure Type | Retry Strategy | Max Retries | Backoff |
|--------------|---------------|-------------|---------|
| Network timeout | Exponential backoff | 5 | 1s, 2s, 4s, 8s, 16s |
| Server error (5xx) | Exponential backoff | 5 | 1s, 2s, 4s, 8s, 16s |
| Conflict | User resolution required | N/A | N/A |
| Authentication error | Re-authenticate | 1 | Immediate |
| Storage full | User action required | N/A | N/A |

### 5.5 Idempotency

All sync operations are idempotent:
- Each operation includes a unique operation ID
- Server deduplicates by operation ID
- Repeated delivery of same operation has no additional effect
- Clients deduplicate by sync cursor

### 5.6 Clock Drift and Time Changes

- All timestamps stored in UTC
- Local time displayed per user's time zone
- Device time changes trigger re-evaluation of scheduled alarms
- Sync uses logical timestamps (Lambert clocks or vector clocks) for ordering
- Clock drift tolerance: ±30 seconds acceptable for non-critical operations

---

## 6. Operations That Must Remain Local

| Operation | Reason | Fallback if Cloud Unavailable |
|-----------|--------|------------------------------|
| Alarm scheduling | Native OS handles delivery | Alarm fires via OS |
| Alarm acknowledgement | User-device interaction | Recorded locally, synced later |
| Snooze | User-device interaction | Recorded locally, synced later |
| Task completion | User-device interaction | Recorded locally, synced later |
| Spoken reminder | Local TTS | Tone fallback |
| Voice command | Local STT + LLM | Manual entry fallback |
| Behaviour learning | Local pattern recognition | No learning (deterministic only) |
| Consent management | Local storage | Sync queued |
| Account deletion | Local data marked for deletion | Cloud deletion requested on reconnection |

---

## 7. Device Replacement and Multi-Device

### 7.1 Device Registration

| Field | Type | Description |
|-------|------|-------------|
| device_id | UUID | Unique device identifier |
| user_id | UUID | Owning user |
| device_name | String | User-visible name |
| device_type | Enum | phone, tablet, watch |
| registered_at | Timestamp | Registration time |
| last_sync_at | Timestamp | Last successful sync |
| revoked_at | Timestamp | Revocation time (if revoked) |

### 7.2 Device Replacement Flow

1. User installs app on new device
2. User authenticates (FR-AUTH-002)
3. Device registered (FR-AUTH-009)
4. Local database populated from cloud sync (if enabled) or local backup
5. Alarms rescheduled via native OS
6. User can revoke old device from any registered device

### 7.3 Multi-Device Alarm Coordination

| Scenario | Behaviour |
|----------|-----------|
| Same alarm on multiple devices | Coordinated via sync; primary device fires; others sync state |
| Primary device offline | Secondary device can take over (user-configurable failover) |
| Duplicate alarm detected | One cancelled; user notified |
| Alarm acknowledged on one device | State syncs to all devices |

---

## 8. Offline Indicators

| Indicator | Condition | User Message |
|-----------|-----------|--------------|
| Offline | No network connectivity | "Offline — changes will sync when reconnected" |
| Sync pending | Changes queued but not uploaded | "Syncing..." or "X changes pending" |
| Sync failed | Retry exhausted | "Sync failed — tap to retry" |
| Conflict | Data conflict detected | "Conflict — tap to resolve" |

---

## 9. Acceptance Criteria

| Test ID | Criterion |
|---------|-----------|
| AT-OFF-001 | Alarm set offline fires at scheduled time |
| AT-OFF-002 | Alarm acknowledgement recorded offline |
| AT-OFF-003 | Spoken reminder works offline (local TTS) |
| AT-OFF-004 | Voice command works offline (local STT) |
| AT-OFF-005 | Schedule created offline |
| AT-OFF-006 | Task completed offline |
| AT-OFF-007 | Child profile created offline |
| AT-OFF-008 | Preparation checklist works offline |
| AT-OFF-009 | Behaviour learning works offline |
| AT-OFF-010 | Consent changes stored offline |
| AT-OFF-011 | Data exported offline to local file |
| AT-OFF-011 | Changes sync on reconnection |
| AT-OFF-012 | Sync conflicts resolved |
| AT-OFF-013 | "Offline" indicator shown |
| AT-OFF-014 | "Sync pending" indicator shown |
| AT-OFF-015 | Core functions work for 30 days offline |

---

## 10. Risks

| Risk ID | Risk | Mitigation |
|---------|------|------------|
| RSK-008 | Family sync conflicts and data loss during disconnection | Offline-first local storage; encrypted sync with conflict resolution |
| RSK-023 | Test procedures and device matrix not defined | Create test procedures; define device test matrix |

---

## 11. Open Questions

| OQ ID | Question |
|-------|----------|
| OQ-003 | Encrypted optional cloud sync — what sync protocol and conflict resolution strategy? |

---
