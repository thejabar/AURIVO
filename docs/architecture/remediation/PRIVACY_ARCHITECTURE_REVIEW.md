# PRIVACY ARCHITECTURE REVIEW

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**Work Package:** WP-3R.9 — Privacy and Regulatory Architecture Review  
**Version:** 1.0  
**Status:** Draft — Phase 3 Remediation  
**Date:** 2026-12-13  
**Related:** ARCH-13-PRIVACY-COMPLIANCE.md, PRIVACY_REQUIREMENTS.md, REGULATORY_ASSESSMENT.md, LEGAL_QUESTIONS.md  

---

## 1. Purpose

Review the privacy architecture across all target markets (Pakistan, Saudi Arabia, Bahrain, UAE, UK, EU, US). Separate verified legal requirements from best practices and unverified assumptions. Identify gaps requiring legal counsel.

---

## 2. Target Markets and Regulatory Status

| Market | Primary Regulation | Status | Verification Status | Consent Age | Notes |
|--------|-------------------|--------|---------------------|-------------|-------|
| European Union | GDPR (Regulation 2016/679); AI Act 2024/1689 | Tier 1 — Verified | Verified | 13–16 (per Member State) | Art. 8 GDPR; AI Act may apply to AI features |
| United Kingdom | UK Data Protection Act 2018; UK GDPR | Tier 1 — Verified | Verified | 13 | Age 13 under DPA 2018 |
| United States | COPPA; FTC Act; state laws | Tier 1 — Verified | Verified | < 13 | COPPA applies to children under 13 |
| Pakistan | Personal Data Protection Act, 2023 | Tier 2 — Not directly retrieved | UNVERIFIED | Unverified | Requires legal counsel |
| Saudi Arabia | PDPL (Royal Decree M/148) | Tier 2 — Not directly retrieved | UNVERIFIED | Unverified | Requires legal counsel |
| Bahrain | PDPL (Law No. 30 of 2018) | Tier 2 — Not directly retrieved | UNVERIFIED | Unverified | Requires legal counsel |
| UAE | Federal Decree-Law No. 45 of 2021 | Tier 2 — Not directly retrieved | UNVERIFIED | Unverified | Requires legal counsel |

**Critical Finding:** GCC/Pakistan markets (Saudi Arabia, Bahrain, UAE, Pakistan) have UNVERIFIED child-data protection requirements. Digital age of consent and parental consent requirements are unknown.

---

## 2. Data Classification and Protections

| Classification | Examples | Protection Required | Consent Required |
|----------------|----------|---------------------|-------------------|
| Public | App version, schema versions, contract IDs | Standard | No |
| Internal | Name, language preference, alarm labels, device name | Encrypted at rest | No (implied by use) |
| Sensitive | Email, phone, location, voice recordings | Encrypted at rest + in transit | Yes |
| Highly Sensitive | Child name/DOB/photo, medication, sleep patterns, behaviour observations, AI inferences | Encrypted at rest + in transit; strict access | Yes (explicit, guardian for children) |

**Child data protection (Highly Sensitive):**
- Parental/guardian consent required for collection
- Parental access is role-limited, not unrestricted
- Child data never transmitted to cloud without explicit parent consent
- Account deletion removes child data from local and cloud storage
- Behaviour learning for children requires explicit parental consent

---

## 3. Consent Architecture

| Consent Category | Description | Required For | Withdrawable | Default |
|------------------|-------------|--------------|--------------|---------|
| Behaviour learning | Learning routine patterns from permitted data | FR-PATTERN-001 | Yes (immediate effect) | Denied |
| Location/geofencing | Location data for time-zone, travel, geofencing | FR-SCHOOL-008, FR-WAKE-020 | Yes (immediate effect) | Denied |
| Health data | Medication, sleep, health information | FR-DAILY-005 | Yes (immediate effect) | Denied |
| Cloud synchronisation | Syncing data across devices | FR-SYNC-002 | Yes (immediate effect) | Denied |
| AI model usage | AI processing of user data | FR-INTEL-001 | Yes (immediate effect) | Denied |
| Child data processing | Processing children's personal data | FR-FAMILY-003 | Yes (parent/guardian) | Denied |

**Consent withdrawal:** Consent withdrawal takes effect immediately. Data collected under withdrawn consent is deleted per retention policy.

---

## 4. Data Retention and Deletion

| Data Type | Retention Period | Deletion Trigger | Automatic Deletion |
|-----------|-----------------|-----------------|-------------------|
| User account | Until account deletion + 30-day grace | User deletion | Yes |
| Household | Until household closure + 30-day grace | Administrator closure | Yes |
| Child profile | Until removal + 30-day grace | Parent removal | Yes |
| Alarms | Until deleted or 2 years | User deletion | Yes (configurable) |
| Behaviour observations | Until deleted or consent withdrawn | User deletion/withdrawal | Yes |
| Behaviour inferences | Until deleted or corrected | User deletion/correction | Yes |
| Consent records | Until withdrawn + 1 year | User withdrawal | Yes |
| Audit log | 7 years | System retention policy | Yes |
| Audit log vs. deletion conflict | Data export requests and deletion requests trigger audit logs | 7 years or deletion trigger | Yes |

**Deletion Flow:**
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

**Child account deletion:** Requires parent/guardian consent verification.

---

## 5. Privacy Risks

| Risk ID | Risk | Mitigation | Status |
|---------|------|------------|--------|
| RSK-005 | Child-data privacy breach or non-compliance | Privacy by design; RBAC; household isolation; consent management; legal review | Open |
| RSK-009 | Behaviour inferences presented as facts | Confidence scores; explainable inferences; no covert surveillance | Open |
| GCC/Pakistan consent ages | Unverified child-data protection requirements | Engage legal counsel | Open |

---

## 6. Gaps Requiring Legal Counsel

| Gap | Market | Required Action |
|-----|--------|-----------------|
| Digital age of consent | Pakistan, Saudi Arabia, Bahrain, UAE | Engage qualified local counsel |
| Parental consent requirements for children's data | Pakistan, Saudi Arabia, Bahrain, UAE | Engage qualified local counsel |
| Data retention periods | All markets (varies by jurisdiction) | Review against local requirements |
| Cross-border data transfers | Pakistan, Saudi Arabia, Bahrain, UAE | Review against local requirements |
| AI Act applicability (EU) | European Union | Confirm if AURIVO AI features fall under AI Act scope |

---

## 7. Conclusion

The privacy architecture is sound at the design level:
- Consent-based architecture with user withdrawal
- Data classification (4 levels) with appropriate protections
- Child-data protection with guardian authorisation
- Data retention and deletion policies defined
- 7 target markets assessed

**Critical gaps requiring legal counsel:**
1. GCC/Pakistan child-data protection requirements (B-004)
2. AI Act applicability for EU market
3. Data retention periods per jurisdiction

These gaps do not invalidate the architecture documentation but must be resolved before production release.

---
