# ADR-016: Test Architecture

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**ADR ID:** ADR-016  
**Title:** Test Architecture  
**Status:** PROPOSED  
**Date:** 2026-12-13  
**Owner:** QA Architect  

---

## Context

AURIVO requires a comprehensive test architecture that verifies alarm reliability, offline operation, AI quality, accessibility, security, and privacy across multiple device tiers.

## Problem

Define the test architecture including test types, device matrix, alarm reliability testing, AI quality testing, and accessibility testing.

## Requirements Affected

- All NFR-REL-001 through NFR-REL-006 (alarm reliability)
- NFR-ACC-001 through NFR-ACC-006 (accessibility)
- NFR-PERF-001 through NFR-PERF-005 (performance)
- All acceptance tests in ACCEPTANCE_CRITERIA.md

## Options Considered

| Option | Description |
|--------|-------------|
| Option A | Comprehensive test pyramid with device matrix (SELECTED) |
| Option B | Unit tests only | Rejected — insufficient for alarm reliability |
| Option C | Manual testing only | Rejected — insufficient for regression testing |

## Chosen Decision

**Option A: Comprehensive test pyramid with device matrix**

Test pyramid: Unit → Integration → End-to-End → Device testing. Device matrix: low-end/mid-range/flagship Android, supported iPhone generations.

## Consequences

### Positive
- Comprehensive test coverage across all layers
- Device matrix covers low/mid/flagship devices
- Alarm reliability testing prioritised
- AI quality testing includes Urdu/Arabic benchmarks

### Negative
- Device matrix requires physical devices for iOS testing (RSK-014)
- Performance baselines not yet established (B-008)
- Detailed test procedures not yet created (B-007)

## Security Implications

- Security testing included in test pyramid
- Privacy testing for child data and behaviour data
- Model integrity verification tests

## Privacy Implications

- Test data does not contain real personal data
- Child data in tests is synthetic
- Voice recordings in tests are synthetic

## Operational Implications

- CI/CD pipeline for automated testing
- Physical device lab for manual testing
- Performance benchmarks executed on representative devices

## Rejected Alternatives

- **Option B (unit tests only):** Rejected because alarm reliability requires device-level testing.
- **Option C (manual tests only):** Rejected because regression testing requires automation.

## Evidence and References

- ARCH-16-TEST-ARCHITECTURE.md (full test architecture)
- TEST_STRATEGY.md (test strategy)
- NFR-REL-001 through NFR-REL-006 (alarm reliability requirements)
- ACCEPTANCE_CRITERIA.md (acceptance criteria for all requirements)

## Open Questions

- OQ-026: RAM/latency/battery benchmarks on representative devices
- OQ-027: Model update and rollback procedures
- OQ-028: RAM threshold for 7B model eligibility

## Revisit Conditions

- Revisit when performance benchmarks are executed (OQ-026)
- Revisit when model update/rollback procedures are tested (B-006)
- Revisit when iOS device testing is possible (B-001)

---

**Approver:** Product Owner  
**Approval Status:** PENDING