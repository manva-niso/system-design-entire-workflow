# TESTS.md — Full 101-Flow Atlas + Interview Grill Mode Verification

**Date:** 2026-12-20  
**Build output:** `index.html` (`716,476 bytes` / `699.7 KB` — limit 6 MB)  
**Runtime dependencies:** None (100% single-file, offline)

## 1. Build Syntax Gate (`build.py`)
- **PASS** — `node --check` passed on combined `src/atlas/*.js` bundle (11 modules including `grill.js`).

## 2. Schema Lint & Independent Numerical Unit Tests (`tests/lint_and_unit.mjs`)
- **3,122 passed, 0 failed**
  - All **84 live visual flow lessons** pass strict visual-only lint (title ≤ 5 words, actor ≤ 3 words, HOW/WHY ≤ 8 words, valid `ATLAS_ICONS` & `LEGEND` colors, resolved `needs`/`next` cross-links, ≥ 1 `whatIf`/`worked`, ≥ 1 visual quiz).
  - **0 dead-end / planned leaf nodes** remain in `MINDMAP`.
  - Numerical checks passed: CRC, Bit Stuffing, Stop-and-Wait efficiency, GBN/SR window bounds, IPv4 Subnetting, Bellman-Ford convergence & poison reverse, backward-scrub purity, and `WHICH_DB_MATRIX`.

## 3. New Study & Interview Upgrades
- **Interview Grill Mode (`Grill` button in every lesson):** 3-layer-deep follow-ups tailored per domain (`Scale 10×`, `Failure / DR`, `Trade-offs / Gotchas`) with `Reveal Strong Answer` toggles.
- **Mastery Progress HUD:** live `X/84 mastered · Y seen` pill + gradient progress bar in the Atlas bar.
- **`Next Unstudied →` button:** jumps straight to the next unvisited or unmastered lesson.
- **`Next Lesson →` button:** chains directly to the next connected lesson from every lesson footer.
