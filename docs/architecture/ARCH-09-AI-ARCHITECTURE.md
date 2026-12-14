# ARCH-09 — AI and Intelligence Architecture

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**Module:** Aurivo Intelligence, Aurivo Local AI, Aurivo Patterns  
**Work Package:** WP-3.9 — AI and Intelligence Architecture  
**Version:** 1.0 (Phase 3 baseline)  
**Status:** Draft — PROPOSED  
**Related:** FR-INTEL-001 to FR-INTEL-007, FR-PATTERN-001 to FR-PATTERN-005, FR-VOICE-001 to FR-VOICE-003, DN-005, NFR-REL-006  
**Date:** 2026-12-13

---

## 1. Purpose

Define the AI and intelligence architecture for AURIVO Life Manager. The architecture must be provider-independent, offline-first, and ensure AI never compromises alarm reliability or user autonomy.

---

## 2. Core Principles

| Principle | Description | Source |
|-----------|-------------|--------|
| AI never triggers critical alarms | Alarms scheduled and delivered by deterministic OS logic, never by AI model | NFR-REL-006 |
| AI is optional | Core functions work without AI; AI unavailability degrades gracefully | NFR-REL-006, FR-INTEL-007 |
| Provider-independent | AI components abstracted behind interfaces; models can be swapped | DN-005 |
| Local-first | Inference runs on-device; cloud AI optional | PRODUCT_VISION.md |
| Explainable | Every AI suggestion has explanation + confidence score | FR-INTEL-005 |
| Confirmation required | AI cannot change critical schedules or family settings without explicit user confirmation | FR-INTEL-006 |
| No covert surveillance | Behaviour inferences never presented as facts; uncertain sensor data never = confirmed behaviour | PRODUCT_VISION.md |

---

## 3. Architecture Layers

### 3.1 Layer 1: Intent Recognition

| Aspect | Specification |
|--------|--------------|
| Responsibility | Convert natural language input (typed or spoken) into structured intent |
| Input | Text (from STT or typing), voice audio |
| Output | Structured intent: action, entities, confidence score |
| Component | Intent recognition service |
| Offline | Yes (via local LLM + STT) |
| Dependencies | STT (whisper.cpp), LLM (llama.cpp/Qwen2.5) |

### 3.2 Layer 2: Conversation Management

| Aspect | Specification |
|--------|--------------|
| Responsibility | Manage conversation state, context, and multi-turn dialogue |
| Input | Intent, user responses, conversation history |
| Output | Dialogue state, next action, clarification questions |
| Component | Conversation manager |
| Offline | Yes (local state) |

### 3.3 Layer 3: Schedule Interpretation

| Aspect | Specification |
|--------|--------------|
| Responsibility | Convert interpreted intent into schedule/routine operations |
| Input | Intent entities (time, duration, activity, recurrence) |
| Output | Schedule creation requests, confirmation prompts |
| Component | Schedule interpretation service |
| Offline | Yes |
| Deterministic validation | All schedule changes validated by deterministic scheduler before execution |

### 3.4 Layer 4: Recommendation Generation

| Aspect | Specification |
|--------|--------------|
| Responsibility | Generate personalised suggestions (preparation, schedule adjustments, routine optimisation) |
| Input | User profile, behaviour patterns, calendar, alarms, tasks |
| Output | Recommendations with explanation + confidence score |
| Component | Recommendation engine |
| Offline | Yes (local behaviour patterns) |

### 3.5 Layer 5: Behaviour Analysis

| Aspect | Specification |
|--------|--------------|
| Responsibility | Learn routine patterns from explicitly permitted data; produce confidence-scored inferences |
| Input | Alarm interactions, task completions, optionally motion/sleep/calendar/location |
| Output | Behaviour observations, behaviour summaries, confidence scores |
| Component | Behaviour analysis engine (Aurivo Patterns) |
| Offline | Yes (local inference) |

### 3.6 Layer 6: Routine Optimisation

| Aspect | Specification |
|--------|--------------|
| Responsibility | Suggest routine adjustments based on behaviour patterns |
| Input | Behaviour patterns, schedule conflicts, preparation durations |
| Output | Routine adjustment suggestions with confidence scores |
| Component | Routine optimisation service |
| Offline | Yes |

### 3.7 Layer 7: Language Processing

| Aspect | Specification |
|--------|--------------|
| Responsibility | Speech recognition (STT) and speech synthesis (TTS) |
| Input | Audio (STT), text (TTS) |
| Output | Text (STT), audio (TTS) |
| Component | STT engine (whisper.cpp), TTS engine (Kokoro-82M) |
| Offline | Yes (local models) |

### 3.8 Layer 8: Model Management

| Aspect | Specification |
|--------|--------------|
| Responsibility | Model download, verification, installation, activation, rollback, removal |
| Input | Model catalogue, device capabilities, user preferences |
| Output | Installed model, activation status, rollback record |
| Component | Model manager |
| Offline | Yes (local model management; download requires network) |

### 3.9 Layer 9: Safety and Policy Enforcement

| Aspect | Specification |
|--------|--------------|
| Responsibility | Enforce AI safety rules; validate AI output; enforce confirmation requirements |
| Input | AI suggestions, user confirmations, safety policies |
| Output | Approved/rejected actions, audit records |
| Component | Safety enforcement layer |
| Offline | Yes (local policy evaluation) |

---

## 4. Initial Technology Direction (DN-005)

| Component | Technology | Licence | Role | Status |
|-----------|-------------|---------|------|--------|
| LLM | Qwen2.5 0.5B / 1.5B / 7B | Apache 2.0 | Language understanding, intent recognition, recommendation generation | PROPOSED (pending verification) |
| Inference | llama.cpp | MIT | LLM inference on Android and iOS | PROPOSED (pending verification) |
| STT | whisper.cpp | MIT | Offline speech recognition | PROPOSED (pending verification) |
| TTS | Kokoro-82M | Apache 2.0 | Offline text-to-speech | PROPOSED (pending verification) |

**Critical language risks (B-002, B-003):**
- No evaluated model lists Urdu as a supported language
- Arabic is vendor-claimed but unverified quality
- English is solid across all candidates

**Do not claim Urdu or Arabic capability without measured evidence.**

---

## 5. AI Safety Rules

The AI must NOT independently:

| Prohibited Action | Reason | Enforcement |
|------------------|--------|-------------|
| Delete user data | Data integrity | Safety enforcement layer blocks; audit log |
| Change important alarm schedules without confirmation | Alarm reliability | Deterministic validation required; user confirmation |
| Share child information | Child-data privacy | Household isolation; RBAC |
| Change consent | Privacy by design | Consent management layer; user-only changes |
| Grant household permissions | Security | RBAC; administrator-only |
| Send sensitive information externally | Privacy | Local-first; no remote AI without consent |
| Make medical decisions | Safety; not a medical device | Explicit medication disclaimer; opt-only reminders |
| Claim a person is awake without adequate evidence | Surveillance risk | Confidence scores; observed vs inferred separation |

---

## 6. Confirmation Requirements

| Action Type | Confirmation Required | Who Confirms |
|-------------|----------------------|--------------|
| Create alarm | Yes | User |
| Modify alarm time | Yes | User |
| Delete alarm | Yes | User |
| Create schedule item | Yes | User |
| Modify schedule item | Yes | User |
| Change medication reminder | Yes | User (or guardian for dependent) |
| Change child schedule | Yes | Parent/guardian |
| Change household settings | Yes | Household administrator |
| Change consent | Yes | User (or guardian for child data) |
| Enable cloud sync | Yes | User |
| Download AI model | Yes | User (size, licence notice) |

---

## 7. Confidence Scoring

| Score Range | Meaning | UI Treatment |
|-------------|---------|-------------|
| 80–100 | High confidence | Presented as suggestion with confidence indicator |
| 50–79 | Medium confidence | Presented as suggestion with "low confidence" indicator |
| 0–49 | Low confidence | Not presented as suggestion; flagged for review if shown |
| No data | Insufficient data | No inference made; "not enough data" message |

---

## 8. Model Management Architecture

### 8.1 Model Catalogue

| Field | Type | Description |
|-------|------|-------------|
| model_id | UUID | Unique model identifier |
| name | String | Human-readable name |
| version | String | Exact version string |
| type | Enum | LLM, STT, TTS |
| licence | String | Licence identifier (Apache 2.0, MIT, etc.) |
| quantisation | String | Quantisation level (e.g., Q4_K_M) |
| size_bytes | Integer | Model file size |
| min_ram_mb | Integer | Minimum RAM required |
| platforms | List | Android, iOS |
| languages | List | Supported languages (vendor-claimed) |
| checksum | String | SHA-256 hash |
| signature | String | Cryptographic signature |
| download_url | String | Trusted download source |
| min_os_version | String | Minimum OS version |

### 8.2 Model Installation Flow

```
1. User selects model to download
2. App verifies device meets minimum requirements
3. App downloads model to temporary location
4. App verifies checksum against trusted manifest
5. App verifies signature (if available)
6. App installs model to approved models directory
7. App activates model (loads into memory on first use)
8. App records model activation in model registry
9. If verification fails: model deleted; user notified
```

### 8.3 Model Rollback

| Trigger | Action | User Notification |
|---------|--------|-------------------|
| Model load failure | Revert to previous version | "Model update failed; previous version restored" |
| Quality degradation (user-reported) | Revert to previous version | "Model rolled back due to quality issue" |
| Security advisory | Immediate revocation; no new downloads | "Model revoked for security reasons" |
| Licence change | Stop distribution; remove from catalogue | "Model no longer available" |

---

## 9. AI Safety Architecture

### 9.1 Safety Enforcement Layer

The safety enforcement layer sits between AI output and action execution:

```
AI Output → Safety Enforcement → Deterministic Validation → User Confirmation → Execution
```

The safety enforcement layer:
- Validates that AI suggestions do not violate safety rules
- Checks that confirmation was obtained for consequential changes
- Logs all AI actions for audit
- Blocks actions that violate safety policies

### 9.2 Structured Tool Invocation

AI interacts with the application through structured tool invocations:

| Tool | Parameters | Safety Constraint |
|------|-----------|-------------------|
| create_alarm | time, label, tone, voice | Requires user confirmation |
| modify_alarm | alarm_id, new_time | Requires user confirmation |
| delete_alarm | alarm_id | Requires user confirmation |
| create_schedule | title, start_time, end_time | Requires user confirmation |
| create_reminder | message, time, voice | Requires user confirmation |
| get_schedule | date_range | Read-only; no confirmation |
| get_behaviour_insights | user_id, time_range | Read-only; confidence scores included |

### 9.3 Prompt Injection Protection

- System prompts define clear boundaries for AI behaviour
- User input is treated as untrusted; never executed as commands
- Output validation ensures AI responses match expected schema
- Rate limiting prevents abuse
- No AI access to system-level operations (file system, network, device settings)

---

## 10. Language Coverage Levels

| Level | English | Urdu | Arabic |
|-------|---------|------|--------|
| Interface translation | Supported | Supported (RTL) | Supported (RTL) |
| Text generation | Strong | Not verified | Vendor-claimed |
| Intent recognition | Strong | Not verified | Vendor-claimed |
| Speech recognition | Strong | Not supported (no model lists Urdu) | Vendor-claimed |
| Speech synthesis | Strong | Not supported (no model lists Urdu) | Not listed (Kokoro) |
| Name pronunciation | Supported | Not verified | Not verified |
| Mixed-language | Not evaluated | Not evaluated | Not evaluated |

**Production readiness rule:** A language is production-ready only after native-speaker benchmarking passes.

---

## 11. Failure Handling

| Failure | Detection | User Impact | Recovery |
|---------|-----------|-------------|----------|
| Model load failure | Checksum/signature verification fails | AI features unavailable | Offer reinstall; manual entry fallback |
| Model corrupt | Inference returns error | AI features unavailable | Offer model re-download |
| Model too large for device | RAM check fails | AI features unavailable | Offer smaller quantisation |
| Inference timeout | Response exceeds threshold | AI features unavailable | Manual entry fallback |
| Language not supported | Language not in supported list | Feature disabled for that language | Notify user; offer English fallback |

---

## 12. Acceptance Criteria

| Test ID | Criterion |
|---------|-----------|
| AT-INTEL-001 | Natural-language input understood offline |
| AT-INTEL-002 | Confirmation required before consequential changes |
| AT-INTEL-003 | AI works offline; model unavailable → manual fallback |
| AT-INTEL-004 | Every suggestion has explanation + confidence score |
| AT-INTEL-005 | AI cannot change critical schedules without confirmation |
| AT-VOICE-001 | STT works offline |
| AT-VOICE-002 | TTS works offline |
| AT-VOICE-003 | English fully supported; Urdu/Arabic only after benchmark |

---

## 13. Risks

| Risk ID | Risk | Mitigation |
|---------|------|------------|
| RSK-003 | No commercially usable model with good Urdu/Arabic quality | Benchmark actual quality; treat as stretch goal |
| RSK-004 | Large model on low-end devices | Model selection by device capability; optional 7B model |
| RSK-007 | AI unavailability causes missed critical alarm | Deterministic scheduler independent of AI |
| RSK-018 | No model quality benchmarks | Run native-speaker benchmarks before shipping |
| RSK-021 | Model update/rollback not defined | Define versioned distribution with rollback (this document) |

---

## 12. Open Questions

| OQ ID | Question |
|-------|----------|
| OQ-022 | Urdu offline — identify permissively-licensed Urdu model or budget fine-tuning |
| OQ-023 | Arabic — run native-speaker benchmarks before shipping |
| OQ-026 | Measure actual RAM/latency/battery on representative devices |
| OQ-027 | Model update and rollback procedures |
| OQ-028 | RAM threshold for 7B model eligibility |

---
