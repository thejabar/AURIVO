# ARCH-15 — Model Distribution and Lifecycle

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**Module:** Aurivo Local AI  
**Work Package:** WP-3.15 — Model Distribution and Lifecycle  
**Version:** 1.0 (Phase 3 baseline)  
**Status:** Draft — PROPOSED  
**Related:** FR-504, DN-005, NFR-SEC-006, DN003_RECOMMENDATION.md  
**Date:** 2026-12-13

---

## 1. Purpose

Define the model distribution and lifecycle architecture for offline AI models. Models are never downloaded in Phase 3; this document defines the architecture for when model distribution is implemented.

---

## 2. Model Catalogue

| Field | Type | Description | Example |
|-------|------|-------------|---------|
| model_id | UUID | Unique model identifier | 550e8400-e29b-41d4-a716-446655440000 |
| name | String | Human-readable name | Qwen2.5-1.5B-Instruct |
| version | String | Exact version string | Qwen2.5-1.5B-Instruct-v1.0 |
| type | Enum | LLM, STT, TTS | LLM |
| licence | String | Licence identifier | Apache-2.0 |
| commercial_use | Boolean | Commercial use permitted | true |
| attribution_required | Boolean | Attribution required | false |
| quantisation | String | Quantisation level | Q4_K_M |
| size_bytes | Integer | Model file size | 838860800 |
| min_ram_mb | Integer | Minimum RAM required | 2048 |
| platforms | List | Supported platforms | [android, ios] |
| languages | List | Supported languages (vendor-claimed) | [en, ar] |
| languages_verified | List | Verified languages | [en] |
| checksum_sha256 | String | SHA-256 hash | a1b2c3... |
| signature | String | Cryptographic signature (optional) | base64(...) |
| download_url | String | Trusted download source | https://models.aurivo.com/... |
| min_os_android | String | Minimum Android version | Android 12 (API 31) |
| min_os_ios | String | Minimum iOS version | iOS 16 |
| release_notes | String | Release notes | Initial release |
| rollback_target | UUID | Model to rollback to | previous model_id |
| created_at | Timestamp | Catalogue entry date | 2026-12-13 |

---

## 3. Model Distribution Architecture

### 3.1 Distribution Components

| Component | Responsibility | Platform |
|-----------|--------------|----------|
| Model catalogue server | Serves model manifests and metadata | Backend (optional) |
| Model download manager | Downloads models with verification | Android/iOS client |
| Model installer | Installs verified models to storage | Android/iOS client |
| Model activator | Loads/unloads models in memory | llama.cpp / whisper.cpp / Kokoro-82M |
| Model rollback manager | Reverts to previous version on failure | Android/iOS client |
| Model uninstaller | Removes models from storage | Android/iOS client |

### 3.2 Download Flow

```
1. User selects model in settings
2. App checks device meets minimum requirements (RAM, OS version)
3. App checks available storage
4. App downloads model to temporary location
5. App verifies SHA-256 checksum against trusted manifest
6. App verifies cryptographic signature (if available)
7. App moves model to approved models directory
8. App records model in model registry
9. App activates model on first use
10. User notified of successful installation
```

### 3.3 Verification Requirements

| Check | Method | Required | On Failure |
|-------|--------|----------|------------|
| SHA-256 checksum | Compare against manifest | Yes | Delete model; notify user |
| Cryptographic signature | Verify against trusted key | Recommended | Delete model; notify user |
| Licence compatibility | Check against allowed licences | Yes | Block installation; notify user |
| Device compatibility | Check RAM, OS, platform | Yes | Block installation; notify user |
| Storage availability | Check free space | Yes | Block installation; notify user |

---

## 4. Model Lifecycle States

| State | Description | Transitions To |
|-------|-------------|---------------|
| catalogued | Model listed in catalogue; not installed | downloading |
| downloading | Model being downloaded | installing, failed |
| installing | Model being verified and installed | active, failed |
| active | Model installed and ready for use | updating, uninstalling |
| updating | Model being updated to new version | active, rolled_back |
| rolled_back | Model reverted to previous version | active, uninstalling |
| uninstalling | Model being removed | removed |
| removed | Model completely removed | — |
| failed | Installation/update failed | downloading (retry), uninstalling |

---

## 5. Rollback Architecture

### 5.1 Rollback Triggers

| Trigger | Action | User Notification |
|---------|--------|-------------------|
| Model load failure | Revert to previous version | "Model update failed; previous version restored" |
| Checksum verification failure | Reject model; keep previous | "Model verification failed; installation aborted" |
| Signature verification failure | Reject model; keep previous | "Model signature invalid; installation aborted" |
| Quality degradation (user-reported) | Revert to previous version | "Model rolled back due to quality issue" |
| Security advisory | Immediate revocation; block new downloads | "Model revoked for security reasons" |
| Licence change | Stop distribution; remove from catalogue | "Model no longer available" |

### 5.2 Rollback Flow

```
1. Rollback trigger detected
2. App identifies previous model version from registry
3. App unloads current model from memory
4. App loads previous model into memory
5. App updates model registry to point to previous version
6. App notifies user of rollback
7. App offers option to retry with different quantisation
```

---

## 6. Model Storage

| Aspect | Specification |
|--------|--------------|
| Storage location | App private storage (Android app container / iOS app container) |
| Encryption | Models stored encrypted at rest (AES-256) |
| Key storage | Encryption keys in platform secure store (Keystore/Keychain) |
| Integrity | Checksum stored in model registry; verified on load |
| Size management | User can see model sizes; can remove unused models |
| Multiple quantisations | Multiple quantisations of same model can coexist |

---

## 7. Update Architecture

### 7.1 Update Check Flow

```
1. App checks model catalogue on launch (if online)
2. App compares installed version with catalogue version
3. If newer version available: notify user
4. User chooses: update now, update later, or skip
5. If update now: download and verify new version
6. If verification passes: activate new version
7. If verification fails: keep previous version; notify user
```

### 7.2 Staged Rollout

| Stage | Percentage | Purpose |
|-------|-----------|---------|
| Canary | 5% | Early detection of issues |
| Beta | 15% | Broader testing |
| General | 80% | Full release |
| Paused | 0% | Halted due to issues |

Staged rollout is optional; all users can opt out of automatic updates.

---

## 8. Model Removal

| Trigger | Action | Data Impact |
|---------|--------|-------------|
| User removes model | Delete model files; update registry | AI features using model become unavailable |
| Licence revocation | Remove from catalogue; block new installs | Existing installs may continue (per licence) |
| Security advisory | Immediate revocation; force remove | All instances disabled; user notified |
| App uninstall | Remove all models | All AI features unavailable on reinstall |

---

## 9. Acceptance Criteria

| Test ID | Criterion |
|---------|-----------|
| AT-MODEL-001 | Model download with checksum verification succeeds |
| AT-MODEL-002 | Tampered model rejected by checksum verification |
| AT-MODEL-003 | Model installation succeeds on compatible device |
| AT-MODEL-004 | Model installation rejected on incompatible device |
| AT-MODEL-005 | Model rollback restores previous version |
| AT-MODEL-006 | Model uninstall removes all files |
| AT-MODEL-007 | Model registry updated after install/uninstall |
| AT-MODEL-008 | Insufficient storage blocks installation |

---

## 10. Risks

| Risk ID | Risk | Mitigation |
|---------|------|------------|
| RSK-021 | Model update/rollback not defined | Define versioned distribution with rollback (this document) |

---

## 11. Open Questions

| OQ ID | Question |
|-------|----------|
| OQ-009 | Secure model download and integrity verification mechanism |
| OQ-027 | Model update and rollback procedures |
| OQ-028 | RAM threshold for 7B model eligibility |

---
