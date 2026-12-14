# OFFLINE RECOVERY AUDIT

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**Work Package:** WP-3R.15 — Offline-First Failure and Recovery Audit  
**Version:** 1.0  
**Status:** Draft — Phase 3 Remediation  
**Date:** 2026-12-13  
**Related:** OFFLINE_BEHAVIOUR_SPECIFICATION.md, ERROR_AND_RECOVERY_SPECIFICATION.md, FR-SYNC-001 through FR-SYNC-005  

---

## 1. Purpose

Audit all critical workflows to ensure they work offline and recover correctly after disconnections, device failures, and other disruptions.

---

## 2. Offline-First Workflow Audit

| Workflow | Offline Behavior | Local Dependencies | Cloud Dependencies | Failure State | Recovery Process | User Communication | Data Integrity |
|----------|-----------------|-------------------|-------------------|---------------|------------------|-------------------|----------------|
| Alarm scheduling | Native OS alarm; stored locally | Local storage; OS alarm API | None | Alarm persists in local storage | Reschedule on app restart | User sees scheduled alarm | Data persisted locally |
| Alarm acknowledgement | Recorded locally | Local storage | None | Acknowledgement queued | Sync on reconnection | User sees acknowledgement status | Data persisted locally |
| Voice reminder | Offline TTS (Kokoro-82M) | Local TTS model; local storage | None | Text fallback if TTS missing | Retry TTS on model availability | User sees text fallback | Data persisted locally |
| Voice command | Offline STT (whisper.cpp) + local LLM | Local models; local storage | None | Text input fallback | Retry speech on model availability | User sees text input fallback | Data persisted locally |
| Child profile creation | Stored locally | Local encrypted storage | None | Profile stored locally | Sync on reconnection | User sees profile created | Data persisted locally |
| Task completion | Recorded locally | Local storage | None | Completion queued | Sync on reconnection | User sees completion status | Data persisted locally |
| Family readiness | Computed locally | Local household data | None | Readiness computed locally | Sync on reconnection | User sees readiness status | Data persisted locally |
| Account deletion | Marked locally | Local encrypted storage | Cloud deletion requested | Deletion queued | Complete on reconnection | User sees deletion confirmation | Data deleted locally and remotely |
| Data export | Exported locally | Local encrypted storage | None | Export file created locally | N/A | User receives export file | Data exported locally |
| Consent change | Recorded locally | Local encrypted storage | None | Consent change stored locally | Sync on reconnection | User sees consent status | Data persisted locally |
| Model download | Downloaded locally | Local storage | Internet for download | Download queued | Retry on reconnection | User sees download status | Model integrity verified |
| Account recovery | Email verification | Local account data | Email service | Recovery queued | Complete on reconnection | User sees recovery status | Account recovered locally |
| Account isolation | Enforced locally | Local encrypted storage | None | Isolation enforced locally | N/A | User sees isolated data | Data isolated per household |

---

## 7. Recovery Scenarios

### Scenario 1: Device Reboot

| Aspect | Behavior |
|--------|----------|
| Detection | `BOOT_COMPLETED` broadcast (Android) / app relaunch (iOS) |
| Recovery Action | Reschedule all active alarms from local storage; restore alarm states |
| User Impact | Alarms may fire late if reboot occurred during scheduled time |
| Data Integrity | Alarm states persisted in local storage; no data loss |
| User Communication | User sees alarms rescheduled after reboot |

### Scenario 2: Device Power-Off

| Aspect | Behavior |
|--------|----------|
| Detection | Not detectable while powered off |
| Recovery Action | Nothing executes while off; recovery on next boot |
| User Impact | Alarms scheduled during power-off will not fire |
| Data Integrity | Alarm states persisted; no data loss |
| User Communication | User informed that alarms did not fire while device was off |

### Scenario 3: Permission Revocation

| Aspect | Behavior |
|--------|----------|
| Detection | `canScheduleExactAlarms()` check (Android) / authorization status (iOS) |
| Recovery Action | Set alarms `RECOVERY_REQUIRED`; guide user to restore permission; reschedule after restoration |
| User Impact | Alarms may not fire until permission restored |
| Data Integrity | Alarm states persisted; no data loss |
| User Communication | User guided to restore permission via settings deep-link |

### Scenario 4: Network Disconnection

| Aspect | Behavior |
|--------|----------|
| Detection | `ConnectivityManager` (Android) / `NWPathMonitor` (iOS) |
| Recovery Action | Queue changes locally; sync on reconnection |
| User Impact | Core functions work offline; sync queued |
| Data Integrity | All changes persisted locally; no data loss |
| User Communication | "Offline" indicator shown; "Sync pending" indicator shown |

### Scenario 5: Model Corruption

| Aspect | Behavior |
|--------|----------|
| Detection | Checksum/signature verification failure on model load |
| Recovery Action | Reject model; offer re-download; fall back to text input |
| User Impact | AI features unavailable until model restored |
| Data Integrity | No data corruption; model file replaced |
| User Communication | User notified of model corruption; offered re-download |

### Scenario 6: Storage Exhaustion

| Aspect | Behavior |
|--------|----------|
| Detection | Storage full error on write |
| Recovery Action | User notified to free space; retry failed operations |
| User Impact | Cannot save new data until space freed |
| Data Integrity | Existing data preserved; new writes blocked |
| User Communication | User notified to free space; retry offered |

---

## 7. Acceptance Criteria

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
| AT-OFF-011 | Data export exported offline to local file |
| AT-OFF-012 | Changes sync on reconnection |
| AT-OFF-013 | Sync conflicts resolved |
| AT-OFF-014 | "Offline" indicator shown |
| AT-OFF-015 | "Sync pending" indicator shown |
| AT-OFF-016 | Core functions work for 30 days offline |
| AT-OFF-017 | Model corruption detected and handled |
| AT-OFF-018 | Account deletion queued offline and completed on reconnection |
| AT-OFF-019 | Consent change stored offline and synced on reconnection |
| AT-OFF-020 | Data recovery after reboot preserves alarm states |

---

## 11. Risks

| Risk ID | Risk | Mitigation |
|---------|------|------------|
| RSK-008 | Family sync conflicts and data loss during disconnection | Offline-first local storage; encrypted sync with conflict resolution |
| RSK-023 | Test procedures and device matrix not defined | Create test procedures; define device test matrix |
| B-007 | Test procedures and device matrix not created | Create test procedures; define device test matrix |

---
