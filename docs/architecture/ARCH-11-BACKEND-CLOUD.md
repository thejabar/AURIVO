# ARCH-11 — Backend and Cloud Architecture

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**Module:** All modules (optional cloud layer)  
**Work Package:** WP-3R.4 — Backend and Cloud Architecture  
**Version:** 1.0 (Phase 3 baseline)  
**Status:** Draft — PROPOSED  
**Related:** FR-SYNC-001 to FR-SYNC-005, OFFLINE_BEHAVIOUR_SPECIFICATION.md, NFR-SEC-002, NFR-REL-005, NFR-REL-006  
**Date:** 2026-12-13  

---

## 1. Purpose

Define the optional cloud backend architecture for AURIVO Life Manager. The cloud layer is **optional** — core alarms, schedules, routines, and spoken reminders must work without internet. The cloud provides cross-device synchronisation, optional cloud AI, and account recovery services.

---

## 2. Scope

### In scope
- Backend service architecture (optional cloud synchronisation)
- Authentication and authorisation
- Household services
- Device registration
- Synchronisation API
- Optional cloud AI gateway
- User data export and account deletion
- Audit and diagnostics
- API versioning, rate limiting, idempotency

### Out of scope
- Cloud AI as a requirement for core alarms (explicitly prohibited)
- Paid cloud AI as a business model (post-MVP decision)
- Smart speaker integration (Phase 8)
- Calendar integration from external providers (Phase 8)

---

## 3. Cloud Architecture Principles

| Principle | Description |
|-----------|-------------|
| Offline-first | Core functions work without cloud. Cloud is an enhancement, not a dependency. |
| Optional synchronisation | Users can disable cloud sync and continue using the app locally. |
| Encrypted in transit | All cloud traffic uses TLS 1.2+. |
| Encrypted at rest | Cloud-stored data is encrypted. |
| Household isolation | One household's data is never accessible to another household. |
| Consent-gated | Cloud sync requires explicit user consent. |
| Account deletion | Cloud data is deleted when user deletes their account. |
| No AI dependency | Core alarms never depend on cloud AI. |

---

## 4. Backend Architecture Options

### 4.1 Option 1: Modular Monolith (RECOMMENDED)

A single deployable service with clear module boundaries:
- Auth service
- Household service
- Sync service
- Notification service
- Optional cloud AI service

**Advantages:**
- Simpler deployment and operations
- Easier data consistency
- Lower operational complexity
- Suitable for AURIVO's expected scale (family-scale data, not high-volume telemetry)

**Disadvantages:**
- Less independent scaling
- Single point of failure (mitigated by multi-AZ deployment)

### 4.2 Option 2: Microservices

Separate services for each domain:
- Auth service
- Household service
- Sync service
- Notification service
- AI service

**Advantages:**
- Independent scaling
- Technology flexibility per service

**Disadvantages:**
- Higher operational complexity
- Network latency between services
- More complex deployment and monitoring
- Over-engineered for AURIVO's expected scale

### 4.3 Decision

**Selected: Modular Monolith** (ADR-011)

Rationale: AURIVO's synchronisation volumes are modest (family-scale data, not high-frequency telemetry). A modular monolith is simpler to deploy, operate, and secure. Microservices can be adopted later if scale justifies it.

---

## 5. Backend Service Components

### 5.1 Authentication Service

| Responsibility | Description |
|----------------|-------------|
| User registration | Create user account with email + password |
| Authentication | Validate credentials, issue session tokens |
| Session management | Issue, validate, revoke session tokens |
| Password reset | Send reset link, validate reset token |
| Account deletion | Mark account for deletion, schedule data removal |

### 5.2 Household Service

| Responsibility | Description |
|----------------|-------------|
| Household creation | Create household, assign administrator |
| Membership management | Add/remove members, assign roles |
| Role management | Define and assign roles (parent, child, guardian, caregiver) |
| Household isolation | Enforce household data boundaries |

### 5.3 Sync Service

| Responsibility | Description |
|----------------|-------------|
| Change ingestion | Receive device change sets |
| Conflict detection | Detect conflicting changes across devices |
| Conflict resolution | Apply conflict resolution policy |
| State distribution | Push changes to other devices |
| Cursor management | Track synchronisation cursors per device |

### 5.4 Notification Service

| Responsibility | Description |
|----------------|-------------|
| Push notifications | Send FCM/APNs notifications |
| Emergency alerts | Send emergency contact notifications |
| Security alerts | Send security event notifications |

### 5.5 Optional Cloud AI Service

| Responsibility | Description |
|----------------|-------------|
| Model distribution | Distribute approved model files |
| Optional AI assistance | Process AI requests (optional, user-consented) |
| Model metadata | Serve model metadata and integrity information |

**Rule:** Cloud AI is never required for core alarm functionality. Alarms never depend on cloud AI.

---

## 6. API Architecture

### 6.1 API Design Principles

| Principle | Description |
|-----------|-------------|
| RESTful | Resource-oriented URLs, HTTP methods |
| Versioned | API version in URL path (`/api/v1/`) |
| Idempotent | Safe to retry identical requests |
| JSON | JSON request/response bodies |
| Authenticated | All endpoints require authentication |
| Rate-limited | Per-user rate limiting |
| Error-standardised | Consistent error format |

### 6.2 API Endpoints (Proposed)

| Endpoint | Method | Purpose | Auth Required |
|----------|--------|---------|---------------|
| `/api/v1/auth/register` | POST | Create account | No |
| `/api/v1/auth/login` | POST | Authenticate user | No |
| `/api/v1/auth/logout` | POST | Invalidate session | Yes |
| `/api/v1/auth/reset-password` | POST | Password reset | No |
| `/api/v1/households` | POST | Create household | Yes |
| `/api/v1/households/{id}/members` | POST | Invite member | Yes |
| `/api/v1/households/{id}/members/{memberId}` | DELETE | Remove member | Yes |
| `/api/v1/sync` | POST | Synchronise changes | Yes |
| `/api/v1/sync/conflicts` | GET | List pending conflicts | Yes |
| `/api/v1/notifications` | POST | Send push notification | Yes |
| `/api/v1/account/export` | GET | Export user data | Yes |
| `/api/v1/account/delete` | DELETE | Delete account | Yes |

### 6.3 API Versioning Strategy

- Version in URL path: `/api/v1/`
- Backward compatibility: Minor versions are backward compatible
- Breaking changes: Major version with migration window
- Deprecation: Deprecate old version for one release cycle before retirement

### 6.4 Error Response Format

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Email address is already registered",
    "field": "email",
    "timestamp": "2026-12-13T10:30:00Z",
    "requestId": "req_abc123"
  }
}
```

---

## 7. Authentication and Authorisation

### 7.1 Authentication Flow

```
1. User provides email + password
2. App validates credentials locally (offline)
3. If online, app verifies with auth service
4. Auth service issues session token (JWT)
5. App stores session token in secure key storage
6. App includes token in API requests
```

### 7.2 Authorisation Model

| Resource | Parent | Child | Guardian | Caregiver |
|----------|--------|-------|----------|-----------|
| Own profile | Full | Full | Read | Read |
| Household schedule | Full | Read | Read | Read |
| Child profile | Full (own child) | Read (own) | Read (assigned) | Read (assigned) |
| Household settings | Full | Read | Read | None |
| Emergency overrides | Full | None | Read | None |

---

## 8. Device Registration

| Field | Type | Description |
|-------|------|-------------|
| device_id | UUID | Unique device identifier |
| user_id | UUID | Owning user |
| device_name | String | User-visible name |
| device_type | String | phone, tablet |
| platform | String | android, ios |
| registered_at | Timestamp | Registration time |
| last_sync_at | Timestamp | Last successful sync |
| revoked_at | Timestamp | Revocation time (if revoked) |

---

## 9. Synchronisation Protocol

### 9.1 Sync Flow

```
1. User makes change locally
2. Change written to local database
3. Change appended to local write queue
4. If online: attempt immediate sync
5. Sync client sends queue entries to server
6. Server applies changes, detects conflicts
7. Server returns sync response
8. Local queue updated
9. Failed entries retried with exponential backoff
```

### 9.2 Conflict Resolution Policies

| Data Type | Conflict Policy |
|-----------|----------------|
| Alarm schedule | Last-write-wins with timestamp |
| Alarm acknowledgement | First-write-wins |
| Task completion | First-write-wins |
| Task creation | Merge (both tasks preserved) |
| Routine definition | Last-write-wins |
| Behaviour observation | Merge (both preserved) |
| Consent record | Last-write-wins |
| Child profile | Manual resolution (parent review) |
| Household membership | Manual resolution (administrator review) |

---

## 10. Optional Cloud AI

| Aspect | Specification |
|--------|---------------|
| Dependency | Optional — never required for alarms |
| Consent | Required before any data sent to cloud AI |
| Data minimisation | Only necessary data sent |
| Model distribution | Cloud serves as model distribution point |
| User control | User can disable cloud AI at any time |

---

## 11. Data Isolation

| Isolation Level | Implementation |
|-----------------|----------------|
| Household isolation | `household_id` on every household-scoped record |
| User isolation | `user_id` on every user-scoped record |
| Child data isolation | `guardian_id` on child data access |
| Cross-household prevention | Database-level row-level security |

---

## 12. Disaster Recovery

| Scenario | Recovery Procedure | RTO Target |
|----------|-------------------|------------|
| Build server failure | Rebuild from source on alternative CI | 4 hours |
| Code repository loss | Git repository mirrored; developer machines have copies | 1 hour |
| Signing key loss | New signing key; app update with new package name | 24 hours |
| Cloud backend failure | Local-first app continues; sync disabled | 0 hours (local-first) |
| Model catalogue loss | Local models remain; no new downloads | 0 hours (local-first) |

---

## 13. Acceptance Criteria

| Test ID | Criterion |
|---------|-----------|
| AT-SYNC-001 | Local-first data: alarms work without cloud |
| AT-SYNC-002 | Changes sync on reconnection |
| AT-SYNC-003 | Sync conflicts resolved |
| AT-SYNC-004 | User can disable sync |
| AT-SYNC-005 | Disabled sync → cloud data deletion requested |
| AT-SYNC-006 | Cloud API requires authentication |
| AT-SYNC-007 | All cloud traffic encrypted (TLS 1.2+) |
| AT-SYNC-008 | Household isolation enforced in cloud |
| AT-SYNC-009 | Child data not synced without consent |
| AT-SYNC-010 | Account deletion removes cloud data |

---

## 13. Risks

| Risk ID | Risk | Mitigation |
|---------|------|------------|
| RSK-008 | Family sync conflicts and data loss during disconnection | Offline-first local storage; encrypted sync with conflict resolution |
| OQ-003 | Encrypted optional cloud sync — sync protocol and conflict resolution strategy | Define protocol in ARCH-05 |

---

## 14. Open Questions

| OQ ID | Question |
|-------|----------|
| OQ-003 | Encrypted optional cloud sync — what sync protocol and conflict resolution strategy? |

---
