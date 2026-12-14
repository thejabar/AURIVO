# ARCH-13 — Privacy and Regulatory Compliance Architecture

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**Work Package:** WP-3.13 — Privacy and Regulatory Architecture  
**Version:** 1.0 (Phase 3 baseline)  
**Status:** Draft — PROPOSED  
**Related:** FR-PRIV-*, NFR-PRIV-*, REGULATORY_ASSESSMENT.md, PRIVACY_REQUIREMENTS.md, LEGAL_QUESTIONS.md  
**Date:** 2026-12-13

---

## 1. Purpose

Define the privacy and regulatory compliance architecture for AURIVO Life Manager across all target markets. Technical design supports compliance; legal requirements remain subject to specialist verification.

---

## 2. Target Markets

| Market | Primary Regulation | Status | Notes |
|--------|-------------------|--------|-------|
| Pakistan | Personal Data Protection Act, 2023 (PDPA 2023) | Tier 2 (not directly retrieved) | Requires counsel verification |
| Saudi Arabia | Personal Data Protection Law (PDPL), Royal Decree M/148 | Tier 2 (not directly retrieved) | Requires counsel verification |
| Bahrain | Personal Data Protection Law No. 30 of 2018 | Tier 2 (not directly retrieved) | Requires counsel verification |
| UAE | Federal Decree-Law No. 45 of 2021 | Tier 2 (not directly retrieved) | Requires counsel verification |
| United Kingdom | UK Data Protection Act 2018; UK GDPR | Tier 1 (directly retrieved) | Verified |
| European Union | GDPR; EU AI Act 2024/1689 | Tier 1 (directly retrieved) | Verified |
| United States | COPPA; FTC Act; state laws | Tier 1 (FTC directly retrieved) | COPPA verified |

**Important:** All market-specific findings marked Tier 2 require confirmation by qualified local counsel before production release.

---

## 3. Data Classification and Sensitivity

| Classification | Examples | Protection Required | Consent Required |
|----------------|----------|-------------------|------------------|
| Public | App version, UI settings | Standard | No |
| Internal | Name, language preference, alarm labels | Encrypted at rest | No (implied by use) |
| Sensitive | Email, phone, location, voice recordings | Encrypted + consent | Yes |
| Highly Sensitive | Child name/DOB/photo, school, medication, sleep, behaviour inferences | Encrypted + strict access + consent | Yes (explicit, guardian for children) |

---

## 4. Consent Architecture

### 4.1 Consent Categories

| Category | Description | Required For | Withdrawable |
|----------|-------------|--------------|----------------|
| Behaviour learning | Learning routine patterns from permitted data | FR-PATTERN-001 | Yes (immediate effect) |
| Location/geofencing | Location data for time-zone, travel, geofencing | FR-SCHOOL-008, FR-WAKE-020 | Yes (immediate effect) |
| Health data | Medication, sleep, health information | FR-DAILY-005 | Yes (immediate effect) |
| Cloud synchronisation | Syncing data across devices | FR-SYNC-002 | Yes (immediate effect; cloud deletion requested) |
| AI usage | AI processing of user data | FR-INTEL-001 | Yes (immediate effect) |
| Child data processing | Processing children's personal data | FR-FAMILY-003 | Yes (parent/guardian) |

### 4.2 Consent Management Flow

```
1. User encounters feature requiring consent
2. App presents consent dialog with purpose, data types, retention
3. User grants or denies consent
4. App records consent with timestamp and version
5. Feature enabled/disabled based on consent
6. User can review/change consent in settings at any time
7. Withdrawal takes effect immediately
8. Data collected under withdrawn consent is deleted per retention policy
```

### 4.3 Child Consent

| Aspect | Specification |
|--------|--------------|
| Consent giver | Parent/guardian (not child) |
| Verification | Parent account required; guardian delegation |
| Age threshold | Varies by market (COPPA <13 US; GDPR Art. 8 13–16 EU; GCC/Pakistan unverified) |
| Withdrawal | Parent can withdraw at any time; child data processing stops |
| Data retention | Child data deleted when consent withdrawn or account deleted |

**B-004:** Digital age of consent for GCC/Pakistan markets unverified — requires legal counsel.

---

## 5. Data Minimisation Architecture

| Data Category | Collected | Purpose | Retention | Can User Delete |
|---------------|-----------|---------|-----------|-----------------|
| Account identity | Yes | Account management | Account lifetime | Yes |
| Alarm data | Yes | Alarm functionality | Until deleted | Yes |
| Schedule data | Yes | Routine management | Until deleted | Yes |
| Task data | Yes | Task management | Until deleted | Yes |
| Child profile | Yes (with consent) | School management | Until removed | Yes (parent) |
| Behaviour observations | Yes (with consent) | Pattern learning | Until deleted | Yes |
| Voice recordings | No (processed locally, not stored) | N/A | Not stored | N/A |
| Health data | Yes (with consent) | Medication reminders | Until deleted | Yes |
| Location data | Yes (with consent, optional) | Time-zone, travel | Until deleted | Yes |
| Voice preferences | Yes | TTS personalisation | Until deleted | Yes |
| Consent records | Yes | Compliance | Until deleted | Yes |
| Audit logs | Yes | Security/audit | 7 years | No (compliance) |

**Rule:** No data collected without explicit purpose. No covert surveillance (PRODUCT_VISION.md).

---

## 6. Data Subject Rights Architecture

| Right | Technical Implementation | User Interface |
|-------|-------------------------|----------------|
| Access | Data export in JSON (FR-AUTH-007) | "Export my data" in settings |
| Rectification | Edit profile/data in app | Profile settings |
| Erasure | Account deletion + data removal (FR-AUTH-006) | "Delete account" with confirmation |
| Portability | JSON export; machine-readable | "Export my data" |
| Restriction | Consent withdrawal disables processing | Consent settings |
| Object | Consent withdrawal stops processing | Consent settings |
| Withdraw consent | Consent toggles in settings | Consent settings |

---

## 7. Data Retention and Deletion Architecture

### 7.1 Retention Schedule

| Data Type | Retention Period | Deletion Trigger | Automatic? |
|-----------|-----------------|-----------------|------------|
| User account | Until deletion + 30-day grace | User deletion | Yes |
| Household | Until closure + 30-day grace | Administrator closure | Yes |
| Child profile | Until removal + 30-day grace | Parent removal | Yes |
| Alarms | Until deleted or 2 years | User deletion | Yes (configurable) |
| Behaviour observations | Until deleted or consent withdrawn | User deletion/withdrawal | Yes |
| Behaviour inferences | Until deleted or corrected | User deletion/correction | Yes |
| Consent records | Until withdrawn + 1 year | User withdrawal | Yes |
| Audit log | 7 years | System retention | Yes (system) |
| Sync records | Until superseded | System | Yes |

### 7.2 Deletion Flow

```
1. User requests account deletion
2. App confirms with password re-entry
3. App shows data deletion summary
4. User confirms deletion
5. App marks account for soft deletion
6. Local data encrypted-and-queued for deletion
7. Cloud data deletion requested (if synced)
8. Confirmation email sent
9. After grace period: permanent irreversible deletion
10. Deletion audit record created
```

**Child account deletion:** Requires parent/guardian consent verification.

---

## 7. Data Protection Impact Assessment (DPIA) Framework

### 7.1 DPIA Triggers

A DPIA is required when:
- Processing children's data
- Processing health data
- Processing behaviour inferences
- Profiling that may affect users
- Large-scale processing of sensitive data

### 7.2 DPIA Components

| Component | Description | Status |
|-----------|-------------|--------|
| Data flow mapping | Map all data flows including third parties | PROPOSED |
| Necessity assessment | Justify each data collection | PROPOSED |
| Proportionality assessment | Balance benefits vs risks | PROPOSED |
| Risk identification | Identify privacy risks | PROPOSED |
| Risk mitigation | Define mitigations for each risk | PROPOSED |
| Consultation | Consult with stakeholders where required | PROPOSED |
| Sign-off | Documented approval | PROPOSED |

**Status:** DPIA framework defined; actual DPIAs not yet completed (requires legal counsel).

---

## 8. Privacy by Design Controls

| Control | Description | Implementation |
|---------|-------------|----------------|
| Default-off data collection | No data collected without consent | Consent management layer |
| Purpose limitation | Data used only for stated purpose | Data classification; access logging |
| Data minimisation | Collect only necessary data | Feature design reviews |
| Storage limitation | Retain only as long as necessary | Retention schedule; automatic deletion |
| Integrity and confidentiality | Encrypt data at rest and in transit | AES-256; TLS 1.2+ |
| Accountability | Maintain audit logs | Immutable audit trail |
| Child protection | Enhanced protections for children | Consent; role-limited access; no covert surveillance |
| Transparency | Clear privacy notices | Privacy policy; in-app explanations |

---

## 9. Privacy Risks

| Risk ID | Risk | Mitigation |
|---------|------|------------|
| RSK-005 | Child-data privacy breach or non-compliance | Privacy by design; RBAC; household isolation; consent management; legal review |
| RSK-009 | Behaviour inferences presented as facts | Confidence scores; explainable inferences; no covert surveillance |

---

## 10. Open Questions

| OQ ID | Question |
|-------|----------|
| OQ-010 | Which launch markets and which child-protection laws apply? |
| OQ-011 | What consent is required for children's data and behaviour learning? |

---

## 11. Not Legal Advice

This document is technical architecture only. It does not constitute legal advice. All market-specific legal requirements must be verified by qualified local counsel before production release in each market.

---
