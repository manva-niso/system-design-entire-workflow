# AUDIT.md — Blueprint Expansion Audit (Phase 0)

**Date:** 2026-12-20  
**Source files audited:** `index.html` (402 KB, 7,649 lines), `systems-map.md` (319 KB, 9 volumes), `blueprint-expansion-prompt.md`  
**Build model:** `src/` modular sources → `build.py` → single self-contained `index.html` (zero runtime CDN/network dependencies)

---

## 1. What We Reuse (Unchanged, Never Broken)

| Existing Asset | Details | Reuse Strategy |
|---|---|---|
| `ICONS` (47 icons) | Inline SVG 24×24 stroke icons (`client`, `isp`, `backbone`, `dns`, `cdn`, `lb4`, `lb7`, `api_gateway`, `cache`, `metadata_db`, `dlm`, `cdc`, etc.) | Keep all 47 untouched. Add missing icons in `src/atlas/icons.js` and merge into `ICONS` at runtime. |
| `nodeData` (47 entries) | Component cards with plain-English & technical fields | Keep untouched; legacy Blueprint Canvas & Inspector continue to work. |
| `DICTIONARY` (34 terms) | Architectural dictionary with `[HLD]`/`[LLD]`/`[HLD+LLD]` badges | Keep untouched; Dictionary modal still opens from Tools & Views. |
| `ELI5_MAP` | Plain-English label/subtitle overrides | Keep untouched; global ELI5 toggle drives both legacy canvas and new Atlas/Lesson views. |
| `SCENARIOS` (17 scenarios) | `web_read`, `data_write`, `auth_login`, `video_upload`, `ai_search`, `payment_lock`, `chat_realtime`, `analytics_cdc`, `batch_etl`, `mlops_pipeline`, `video_playback`, `failure_disaster`, `observability_otel`, `webhook_fanout`, `iot_ota`, `social_feed`, `ride_hailing` | Keep all 17 playable inside the legacy Blueprint view **and** expose every one as a leaf under the **"Existing Flows"** branch of the Atlas mindmap. |
| `LATENCY_DATA` | Harmonized latency table matching `systems-map.md` Vol. VIII | Keep untouched; Cheatsheet modal works unchanged. |
| `JARGON_GLOSSARY` | Inline glossary tooltips | Keep untouched; Jargon Buster modal works unchanged. |
| Legacy UI & Modals | Header, search, Scope filter, Tools & Views dropdown, Scale Calculator, Where It Lives, Network Journey, Inside DB, Quizzes, Minimap | Keep untouched inside the **Blueprint Canvas** mode. Add top-level mode switcher: **Blueprint** \| **Atlas** (with instant jump between mindmap, flow lessons, and the 17 existing flows). |
| Step Player & Theme | Dark teal blueprint palette (`#051a22`, `#08242e`, `#2dd4bf`, `#22d3ee`, `#f43f5e`, `#f59e0b`, `#10b981`, `#a855f7`), keyboard shortcuts (`←/→`, `Space`, `Esc`), `localStorage` wrapped in `try/catch` | Reuse visual language and keyboard model. Extend with pure-function state derivation for visual flow lessons. |

### `systems-map.md` (9 Volumes) → Atlas Branch Mapping
- **Vol. I** (Where the System Lies) → `System Design` / `Existing Flows`
- **Vol. II** (System Design Methodology & Patterns) → `System Design` & `Distributed Systems`
- **Vol. III** (Genuine LLD) → `Low-Level Design`
- **Vol. IV** (Runtime Data Flows & Failures) → `Existing Flows` & `Distributed Systems`
- **Vol. V** (Computer Networks) → `Networks`
- **Vol. VI** (DBMS Deep Internals) → `Databases`
- **Vol. VII** (OS, Containers & SRE) → `Operating Systems` & `System Design`
- **Vol. VIII** (Optimization & Hardware) → `Operating Systems` & `System Design`
- **Vol. IX** (Dictionary & Metaphors) → `Tools` / Dictionary + ELI5 overlays

---

## 2. What We Add (New Architecture)

1. **`src/` modular workspace + `build.py`**
   - `src/base_index.html` — snapshot of today's working `index.html` preserved intact (baseline reference for regression checks).
   - `src/atlas/styles.css` — Atlas mindmap, Flow Lesson layout (actors, packet anatomy, state panel, HOW/WHY lanes, scrub bar, what-if pills, compare mode, worked controls, visual quiz, collapsible legend, mobile stack).
   - `src/atlas/icons.js` — new stroke-consistent icons: `router`, `switch`, `hub`, `firewall`, `nat`, `cable`, `antenna`, `process`, `thread`, `cpu`, `ram`, `disk`, `page`, `lock`, `key`, `queue`, `topic`, `partition`, `shard`, `leader`, `follower`, `bloom`, `trie`, `tree`, `graph`, `gpu`, `vector`, `server`, `packet`, `clock`, `shield`, `globe`.
   - `src/atlas/legend.js` — single shared `LEGEND` object with semantic colors (color-blind-safe with shape/pattern cues) and arrow/box types.
   - `src/atlas/helpers.js` — reusable pure helpers: `computeCRC()`, `computeSubnet()`, `computeBellmanFord()`, `buildARQSteps()`, `buildCompareFrames()`, `deriveLessonState(lesson, stepIndex, whatIfFlags)`.
   - `src/atlas/mindmap.js` — `MINDMAP` tree covering all 9 branches (`Networks`, `System Design`, `Low-Level Design`, `Operating Systems`, `Databases`, `Distributed Systems`, `Security`, `Data & ML`, `Existing Flows`) + learning paths (`CN exam path`, `Interview path`, `Zero to HLD`).
   - `src/atlas/lessons_golden.js` — Phase 2 Golden Vertical Slice (6 complete interactive visual flow lessons).
   - `src/atlas/engine.js` — Atlas radial/tree SVG mindmap (expand/collapse progressive disclosure, animated sibling dim, mastery rings, difficulty dots, fuzzy jump search, breadcrumb, learning path glow) + Flow Lesson Player (fixed layout, moving packet boxes with unfoldable field strips, numbered arrow badges, live flashing state panel, scrub + replay + speed `0.5×/1×/2×`, what-if failure/recovery red/green overlays, worked numeric inputs, compare twin side-by-side synced steps, cross-links, visual mini-quizzes, ELI5 actor/how swap, `aria-live` accessibility, touch swipe).
   - `build.py` — deterministically inlines all `src/atlas/*` files into `index.html` right before `</body>` without modifying a single line of existing legacy logic. Keep output well under 6 MB.

2. **Quality & Verification Scripts**
   - `tests/lint_and_unit.mjs` — schema lint (≤8 words HOW/WHY, ≤5 words title, ≤3 words actor, valid `LEGEND` colors, valid `needs/next` refs, required `whatIf`/`worked`/`quiz`) + independent numerical correctness tests (CRC remainders, GBN/SR window bounds, subnet math, Bellman-Ford convergence & count-to-infinity).
   - `tests/verify_visual.mjs` — headless Chromium (CDP via Node v24 built-in `WebSocket`) verification script capturing 1280px desktop and 390px mobile screenshots, asserting zero console errors and zero broken layouts.
   - `TESTS.md` — recorded test runs and results.

---

## 3. Golden Vertical Slice (Phase 2 — Pause Point for Approval)

Per Section C1 & C5 of `blueprint-expansion-prompt.md`, Phase 2 delivers exactly these **6 complete lessons**, then pauses with screenshots for user approval before scaling to the rest of Part B:

1. **`cn.dll.crc`** — **CRC Error Detection (Worked)**: canonical input `1101011011` / generator `10011`, animated binary long division (XOR steps), remainder appended, transit bit-flip what-if, receiver check ≠ 0 drop, polynomial ↔ bitstring converter, burst-error coverage bar.
2. **`cn.dll.stop-and-wait`** — **Stop-and-Wait ARQ (What-if)**: timeline lanes Sender/Receiver, animated frames + ACK + RTO clock ring, what-ifs (`data lost`, `ACK lost`, `premature timeout` duplicate + 1-bit seq explanation), worked efficiency `1/(1+2a)` slider.
3. **`cn.transport.tcp-handshake`** — **TCP 3-Way Handshake + State Machine**: Client/Server `CLOSED`/`LISTEN` → `SYN_SENT`/`SYN_RCVD` → `ESTABLISHED`, unfoldable packet field strips (`SRC|DST|SEQ|ACK|FLAGS`), live dual-side TCP FSM state panel highlighting current state, what-ifs (`SYN lost`, `SYN flood`).
4. **`cn.net.distance-vector`** — **Distance Vector + Count-to-Infinity (Worked, Draggable Graph)**: draggable SVG nodes, live Bellman-Ford round-by-round routing table exchange, state panel showing per-node vector convergence, what-if `link down` triggering count-to-infinity, toggles for `Split Horizon` and `Poison Reverse`.
5. **`cn.dll.gbn-vs-sr`** — **Go-Back-N vs Selective Repeat (Compare)**: side-by-side twin synced timelines, window `N ≤ 2^k − 1` vs `N ≤ 2^(k−1)` bounds, what-if `frame 2 lost` showing GBN discard+retransmit vs SR buffer+NAK, live retransmission count bar chart.
6. **`cn.net.subnetting`** — **IPv4 Subnetting (Worked)**: interactive IP/mask input + draggable borrow-bits bar, visual 32-bit `Network | Subnet | Host` split bar, live computed subnet table (network ID, usable range, broadcast, host count), packet-delivery step animation checking if two IPs share a subnet.

---

## 4. Assumptions

1. Existing `index.html` is the canonical baseline; `src/base_index.html` is copied from it verbatim before Phase 1 changes.
2. No external npm packages or CDN links are used anywhere at runtime (100% offline single-file `index.html`).
3. Browser verification uses local Chrome (`C:\Program Files\Google\Chrome\Application\chrome.exe`) via Chrome DevTools Protocol (CDP) driven by Node v24 built-in `WebSocket` and `fetch`.
4. `localStorage` mastery progress is keyed under `bp_atlas_mastery_v1` inside `try/catch` so blocked storage degrades gracefully.
5. In the current workspace, **Phase 0 → Phase 1 → Phase 2** will be built, linted, unit-tested, and visually screenshot-verified, then presented for approval before expanding to Phases 3–6.
