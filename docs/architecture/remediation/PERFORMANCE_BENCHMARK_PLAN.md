# PERFORMANCE BENCHMARK PLAN

**Product:** Aurivo Life Manager  
**Brand:** AURIVO  
**Work Package:** WP-3R.11 — Performance Benchmark Specification  
**Version:** 1.0  
**Status:** Draft — Phase 3 Remediation  
**Date:** 2026-12-13  
**Related:** ARCH-16-TEST-ARCHITECTURE.md, NFR-PERF-001 through NFR-PERF-005, NFR-RES-001 through NFR-RES-003  

---

## 1. Purpose

Define performance benchmark requirements for AURIVO Life Manager. All benchmarks must be executed on representative devices before production release. No benchmark results are assumed or fabricated.

---

## 2. Device Test Matrix

| Tier | Android Devices | iOS Devices | RAM | OS Version | Purpose |
|------|----------------|-------------|-----|------------|---------|
| Low-end | Entry-level Android (Go edition) | iPhone SE (2nd/3rd gen) | 2–3 GB | Android 12+, iOS 16+ | Minimum viable device |
| Mid-range | Pixel 6a, Samsung Galaxy A5x | iPhone 12/13 | 4–6 GB | Android 12+, iOS 16+ | Representative user device |
| Flagship | Pixel 8, Samsung Galaxy S24 | iPhone 14/15/16 | 8+ GB | Android 14+, iOS 17+ | Premium device |

**Note:** Specific device models to be selected based on target market availability (Pakistan, Saudi Arabia, Bahrain, UAE, UK, EU, US).

---

## 3. Benchmark Metrics

| Metric | Method | Target (Engineering Estimate) | Status | Notes |
|--------|--------|------------------------------|--------|---------|
| Cold application startup | Time to first interactive frame | < 3 seconds (low-end) | To be benchmarked | Engineering estimate only |
| Warm application startup | Time to first interactive frame | < 1 second | To be benchmarked | Engineering estimate only |
| Alarm scheduling | Time to schedule alarm via OS | < 100 ms | To be benchmarked | Engineering estimate only |
| Alarm acknowledgement | Time to process acknowledgement | < 200 ms | To be benchmarked | Engineering estimate only |
| AI inference latency | Time-to-first-token (LLM) | < 2 seconds (mid-range) | To be benchmarked | Engineering estimate only |
| Speech recognition latency | Speech end to transcription | < 1 second | To be benchmarked | Engineering estimate only |
| Text-to-speech latency | Text to first audio | < 500 ms | To be benchmarked | Engineering estimate only |
| RAM usage | Resident memory with model | < 1.5 GB (low-end), < 3 GB (mid-range), < 5 GB (flagship) | To be benchmarked | Engineering estimate only |
| Battery consumption | 24-hour background drain with alarms scheduled | To be benchmarked | To be benchmarked | Engineering estimate only |
| Storage consumption | Application + models installed | < 100 MB (base), < 300 MB (with 0.5B model), < 4 GB (with 7B model) | To be benchmarked | Engineering estimate only |
| Model download | Download time for 0.5B model (~0.25 GB) | < 2 minutes on 5 Mbps | To be benchmarked | Engineering estimate only |
| Model rollback | Time to revert to previous model version | < 10 seconds | To be benchmarked | Engineering estimate only |

**Note:** All targets are engineering estimates, not verified results. Actual benchmarks must be executed on representative devices before production release.

---

## 7. Test Conditions

| Factor | Specification |
|--------|---------------|
| Device models | As specified in device test matrix |
| Operating systems | As specified in device test matrix |
| RAM | As specified per device tier |
| CPU | As per device specifications |
| Storage | At least 2 GB free storage |
| Battery condition | Charged to 80% before testing |
| Network condition | Wi-Fi (stable), 4G/LTE, offline (no network) |
| Model version | Qwen2.5-0.5B (low-end), Qwen2.5-1.5B (mid-range), Qwen2.5-7B (flagship) |
| Quantisation | Q4_K_M (4-bit) for all models |
| Language | English (primary), Urdu/Arabic (if benchmarked) |
| Sample size | Minimum 20 runs per metric per device |
| Measurement method | Automated instrumentation where possible; manual timing where not |

---

## 8. Acceptance Criteria

| Metric | Pass Criterion |
|--------|---------------|
| Cold application startup | < 3 seconds on low-end device |
| Warm application startup | < 1 second on low-end device |
| Alarm scheduling | < 100 ms on low-end device |
| AI inference latency | < 2 seconds on mid-range device |
| RAM usage | < 1.5 GB (low-end), < 3 GB (mid-range), < 5 GB (flagship) with model loaded |
| Battery consumption | To be defined after baseline measurement |
| Model download | < 2 minutes for 0.5B model on 5 Mbps connection |
| Model rollback | < 10 seconds to revert to previous version |

---

## 9. Risks

| Risk ID | Risk | Mitigation |
|---------|------|------------|
| RSK-004 | Large model forced onto low-end devices causing poor battery/performance | Model selection by device capability; offline-first design; benchmarking |
| RSK-018 | No model quality benchmarks run | Execute benchmarks on representative devices |
| B-008 | Performance baselines not established | Execute benchmarks; establish baseline values |

---

## 10. Open Questions

| OQ ID | Question |
|-------|----------|
| OQ-026 | Measure actual RAM/latency/battery of chosen stack on representative low/mid/flagship devices |
| OQ-028 | RAM threshold for 7B model eligibility |

---
