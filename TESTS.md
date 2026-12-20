# TESTS.md — Full 114-Flow Atlas Verification Report

**Date:** 2026-12-20  
**Build output:** `index.html` (`746,238 bytes` / `728.7 KB` — limit 6 MB)  
**Runtime dependencies:** None (100% single-file, offline)

## 1. Build Syntax Gate (`build.py`)
- **PASS** — `node --check` passed on combined `src/atlas/*.js` bundle (12 modules).

## 2. Schema Lint & Independent Numerical Unit Tests (`tests/lint_and_unit.mjs`)
- **3,551 passed, 0 failed**
  - All **97 live visual flow lessons** pass strict visual-only lint (title ≤ 5 words, actor ≤ 3 words, HOW/WHY ≤ 8 words, valid `ATLAS_ICONS` & `LEGEND` colors, resolved `needs`/`next` cross-links, ≥ 1 `whatIf`/`worked`, ≥ 1 visual quiz).
  - **0 dead-end / planned leaf nodes** remain in `MINDMAP`.
  - All **8 patterns** in `PATTERN_MAP_70` resolve to live clickable lessons.
  - Numerical checks passed: CRC, Bit Stuffing, Stop-and-Wait efficiency, GBN/SR window bounds, IPv4 Subnetting, Bellman-Ford convergence & poison reverse, backward-scrub purity, and `WHICH_DB_MATRIX`.

## 3. Headless Chromium Visual & Regression Verification (`tests/verify_visual.mjs`)
- **PASS** — **0 console/runtime errors**
- Verified `new_pattern_map_1280.png`, `new_job_scheduler_1280.png`, `atlas_desktop_1280.png`, `grill_mode_1280.png`, and mobile `390×844` views.
