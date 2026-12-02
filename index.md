---
title: Engineering & Product Documentation — Hathcock Labs
description: Vault homepage detailing Hathcock Labs' verification-first software philosophy, Squadron Harness v1, deterministic-first wave3-gate.py, Five-Tier lossless memory & local RAG, RAM-tiered Apple Silicon + Linux parity (32/32 doctor in 0.35s), native iOS Simulator visual gates, HALCYON Flight Deck voice PWA, and chapter map across products, AI systems, and engineering deep dives.
tags:
  - index
  - engineering
  - ai-systems
  - architecture
  - hathcock-labs
updated: 2026-12-02
---

# Engineering & Product Documentation — Hathcock Labs

Most software failures in regulated operations, clinical education, programmatic media rendering, and physical floor tooling do not happen because a UI framework lacked animations. They happen because someone left statutory licensing rules in a PDF binder instead of TypeScript evaluators, let cold-start mobile devices overwrite live database records, trusted an unconstrained LLM to verify its own clinical claims, or shipped a mobile web layout without testing how iOS Safari handles `<dialog>` and `AudioContext`.

At **Hathcock Labs**, every codebase and AI engineering workflow follows one core standard: **human-directed, verification-first craftsmanship** orchestrated across **12 repositories** under **`Halcyon` (XO & Flight Director)**, **18 specialized roles**, and external adversarial auditor **`Muse`**.

```mermaid
flowchart LR
    Human["Human Architect\nScope · Risk Tolerances · Sign-Off"] --> AI["AI Cognitive Stack\nHalcyon XO + 18 Specialists · <=2,000-Token Contexts · Hybrid RRF"]
    AI --> Verify["Verification Stack\nAdversarial Auditor · <5ms Hooks · 24/24 Pro Rulesets · Playwright WCAG"]
    Verify --> Products["Production Systems (12 Repos)\nSecurity ERP + PTT · iOS Board Prep · Video Engine · PWAs · CAD"]
```

---

## Core Engineering Axioms

### 1. Deterministic Code Over Prose Rules
Whether checking if a Pennsylvania security officer holds an active Act 235 card before releasing an expandable baton (`18 Pa. C.S. § 908`), calculating FLSA `29 C.F.R. § 778.115` weighted-average overtime in integer cents, or enforcing a `<= 2,000`-token ceiling on subagent dispatches, critical invariants belong in deterministic, tested code—not wishful prompts or manual checklists.

### 2. Heterogeneous Compute & Zero-Waste Token Economics
Rather than burning cloud frontier quotas on every mechanical task, workloads distribute intentionally across hardware tiers:
- **Sub-Millisecond Scratch NVMe / APFS (`$SQUAD_SCRATCH`):** SQLite WAL FTS5 retrieval (`<1.5 ms`, `1.18 ms` commit recall across `11` fleet git digests, `1,161/1,161` embedded sections), compiler caches, and atomic `fcntl.flock` handoff locks running with full parity across both our Linux Optane desk workstation and macOS Apple Silicon M6 (`32 GB` Unified) mobile workstation.
- **Always-On Local Apple Silicon Inference Hub v1.2 (`squad-local`):** 3-model co-residency inside `32 GiB` unified RAM (**`15.13 GB` total**: `nomic-embed-text` `0.34 GB` + `qwen3:8b` `5.12 GB` @ **`36.2–36.9 tok/s`**, `squad-memory ask` local RAG & **`93–95%` payload compression** + `qwen2.5-coder:14b` `9.67 GB` @ **`21.4 tok/s`** Wave 0 Zod/Vitest scaffolding) at **`0` evictions, `0 MB` swap, and `0` cloud tokens**—with zero-idle-overhead passive loopback fallback (`127.0.0.1:11434`, never auto-spawned) on the mobile Apple Silicon workstation.
- **HALCYON Flight Deck, Parallel Fan-Out & 27-Model Cloud Frontier Tiers (Pool 1 + Pool 2):** Interactive Android/iPadOS voice PWA cutting warm first-token latency by **~4× (`8.5–11.5s` → `2.32s`)** via a persistent warm NDJSON bridge, `16 kHz` WAV TTS (`0.29s`), 3-way sentence streaming, zero-token Tailscale Serve auth, opportunistic `60s` `PostToolUse` quota cache refresh, and an in-house knowledge graph (`62` notes / `94` nodes / `743` edges)—paired with `workflows/squad-fanout.py` (`>=3` specialists) and Zero-Flash & `30%` quota governance across Pool 1 / Pool 2.

### 3. Physical Reality First (Gloves, Dead Zones & WebKit Quirks)
Software runs in bright daylight offices, concrete basements with zero LTE, hurried stockrooms, and handheld devices operated one-handed. Our modules filter `<35ms` laser scanner bursts away from Spacebar PTT hotkeys, recover iOS WebKit `'interrupted'` audio states on lock-screen wake, bridge dead zones with `idempotencyKey`-deduplicated FIFO queues, and print solid plastic NFC enclosures mid-layer in OpenSCAD.

### 4. Adversarial Truth & Zero-Slop Design Discipline
Every unverified legal claim or browser quirk passes an independent, context-isolated external audit (`Scout` ↔ `Muse`), production AI runs locked behind `temperature: 0.0` Zod contracts preserving raw officer testimony verbatim, and automated headless Playwright DOM/WCAG verification prevents dark-slate UI clones or clipped controls from ever reaching builds.

---

## How the AI Stack Connects Directly to Shipped Systems

| Cognitive Layer / Mechanism | Production Guarantee Delivered Across Products | Primary Reference |
| :--- | :--- | :--- |
| **SSOT Native Agents & Lifecycle Hooks** | `squadron.json` → `18` `agents/*.md` (`-82.6%` roster, `commandExecutionPolicy: off`, `skills: []`) + **`329/329` hook tests** (`>400→350L` read clamp, quiet CLI, Zero-Flash, OOM `flock` & Air-Gap) | [01 · The 18-Specialist Squadron](02_AI-Systems-Architecture/01-The-18-Specialist-Squadron.md) |
| **Lossless FTS5 + Hybrid RRF & Local RAG** | Hierarchical fenced parser (`63` stubs pruned), tiered FTS5 `OR` + RRF (`63–142 ms`), `11` fleet git digests (`1,161/1,161`, `1.18 ms`), `--full` & `squad-memory ask` (`qwen3:8b` @ `36.2 t/s`) | [02 · Five-Tier Memory & Hybrid RRF](02_AI-Systems-Architecture/02-Five-Tier-Memory-and-Hybrid-RRF.md) |
| **Parallel Fan-Out, Zero-Flash & Quota Governance** | `workflows/squad-fanout.py` (`>=3` specialists), Zero-Flash & `30%` trigger, `11.5 KB` rules (`-45.6%`), `4 → 1` MCP prune & `<=2,000`-token dispatches delivering **~20× token cut** | [03 · Differential Context & Quota](02_AI-Systems-Architecture/03-Differential-Context-and-Quota-Governance.md) |
| **Two-Node Dropzone, Evals & MWG Audit** | Catches PA/DE/MD statutory & Safari `<dialog>` traps; filters `26/47` raw web-scanner false positives; `12`-case adversarial evals & standalone Wave 3 Break-It Gate (`0 CRIT/HIGH`) | [04 · Adversarial & Fact-Locked AI](02_AI-Systems-Architecture/04-Adversarial-Verification-and-Fact-Locked-AI.md) |
| **Squadron Harness v1, `wave3-gate.py` & `32/32` Doctor** | Two-stage `workflows/wave3-gate.py` (`0`-tok Stage 0 + `Sentinel`/`Aegis` JSON), RAM-tiered concurrency (`1` / `3` builds / `2` browsers), APFS exclusions, `fleet ios` + `--ios-sim`, Ghostty `1.4.0`, **`32/32` doctor (`0.35s`)** & `34/34` `fleet doctor` | [05 · Autonomous DevOps & Gates](02_AI-Systems-Architecture/05-Autonomous-DevOps-and-Zero-Trust-Gates.md) |
| **HALCYON Flight Deck & Local Inference v1.2** | `2.32s` warm voice PWA (~4× cut, zero-token Tailscale Serve auth, `60s` quota refresh, `62`-note graph), `0 MB` `inotify` capture, `15.13 GB` 3-model M1 Max co-residency & passive `127.0.0.1:11434` mobile fallback | [06 · Flight Deck & Local LLM](02_AI-Systems-Architecture/06-Ambient-Mobile-Dispatch-and-Local-Inference.md) |

---

## Verified Quantitative Snapshot

- **Arclight Security (`v0.13.1` — Sprints 1–5B + Native iOS Verification):** **`1,437` passing automated tests** (`1,002` workspace unit, `395` Vitest E2E across `92` suites, `40` Playwright browser E2E with **`13/13` live production views verified**, `0` console/page errors, `0px` mobile overflow), **`84` Cloud Functions v2 (Node 22)**, **`80` Firestore composite indexes**, **`0` `oxlint` warnings across `473` files**, **`5/5` strict TypeScript packages**, **`402.15 kB` max JS chunk (`<500 KB`)**, `34`-entry Secret Manager catalog + fail-closed `DryRun*` adapters, mobile Face ID biometric gate (`5`-min TTL + auto-relock), and **Expo SDK 52 New Architecture + Hermes native iOS build verified** (`Xcode 27.2` / `iOS 27.2`, `106` native targets, `92` pods, clean Simulator boot).
- **SonoPrep Pro (`iOS`):** `421` audited RVT/SPI questions, `132` SVGs, `18` interactive hotspots, `34/34` unit/App Store compliance tests, `15/15` E2E stages, `0` `oxlint` warnings, `<500 KB` bundles.
- **Deterministic Video Engine (`v0.1.0`):** `4/4` packages typecheck clean; **`33/33` pipeline unit tests**; `17/17` seeded episodes clearing the 9-rule Grade `6.6–9.0` anti-slop voice gate; `1080×1920` `60fps` H.264 + `-14 LUFS` AAC stereo; `<35 KB` companion bio hubs.
- **Squadron Harness v1, Flight Deck, 10-App MWG Audit & Apple Silicon v1.2:** Code-enforced 4-Wave DAG runner (`squad-harness`, 12-case adversarial evals, standalone Wave 3 Break-It Gate), **HALCYON Flight Deck** (`2.32s` warm first token, ~4× faster, `0.29s` `16 kHz` WAV, zero-token Tailscale Serve auth, `62`-note / `94`-node / `743`-edge graph), on-demand `npx modern-web-guidance@latest` 10-app fleet audit (**`26/47` false positives filtered**), and **M1 Max v1.2 3-model co-residency (`15.13 GB` / `32 GiB`:** `nomic-embed-text` `0.34 GB` + `qwen3:8b` `5.12 GB` @ `36.9 tok/s` `93–95%` compression + `qwen2.5-coder:14b` `9.67 GB` @ `21.4 tok/s` Wave 0 scaffolding, `0` evictions, `0 MB` swap, `0` cloud tokens).
- **Lossless Memory, Fan-Out Governance & Dual-Workstation Parity (`2026-11-30`):** **`1,161/1,161` (`100%`)** embedded sections across markdown & **`11` rolling 10-commit fleet git digests** (`63` empty stubs pruned, `1.18 ms` commit recall, tiered FTS5 `OR` + Hybrid RRF `[FTS:#1, Vec:#1]` in `63–142 ms`, `--full` `800w`/`5,000c` lossless recall, nonce-delimited `squad-memory ask` via `qwen3:8b` @ `36.2 t/s`), **`workflows/squad-fanout.py`** (`>=3` specialists), **Zero-Flash & `30%` quota governance**, **`329/329` lifecycle hook tests** (compact 1-line output, `0600` log-teed `fleet wt`, bare `npm install`/`ci` quiet normalization, `60s` opportunistic Flight Deck quota cache refresh), **`11.5 KB` global rules** (`-45.6%`), **`4 → 1` MCP prune**, **`24/24` zero-bypass Pro Rulesets** across `12` repos, full **Linux Optane + macOS Apple Silicon M6 (`32 GB` Unified)** workstation parity (`squad-doctor` **`30/30 PASS` in `0.39s`**, `squad-sync --with-git`, host-isolated DR `STATUS=VERIFIED_OK`, passive `127.0.0.1:11434` fallback), and verified **~20× production token reduction** (**`80.5m`**, **`~1.38M` est tokens** across `20` runs, **`0` quota walls**).

---

## Heterogeneous Compute Allocation Summary

| Node Role | Hardware Profile | Dedicated Workloads | Endurance & Protection Model |
| :--- | :--- | :--- | :--- |
| **Desk Workstation Node (Linux)** | 4C/8T Laptop · `12 GB` RAM + `11.4 GB` zram · **Optane NVMe Scratch** | Always-on `inotify` inbox watcher, auto-hydrated Optane `fleet wt` worktrees, `hooks.json` (`329/329` tests), `memory.db` WAL FTS5 (`1.18 ms` commit recall, `1,161/1,161` embedded), `ccache`/Rust/Node caches | `vm.vfs_cache_pressure=50`, `[none]` I/O scheduler, `earlyoom`, `fcntl.flock` heavy-build serialization (`15m` TTL), 24/7 no-sleep & Wi-Fi `power_save=0`, host-isolated DR |
| **Mobile Workstation Node (macOS)** | **Apple Silicon (`32 GB` Unified)** · **APFS Fast-Scratch (`$SQUAD_SCRATCH`)** | Local **`fleet ios`** (scratch `DerivedData` + `xcbeautify`), **`squad-visual-gate --ios-sim`**, native Metal-GPU **Ghostty `1.4.0`** splits + ARM64 Rust **`squad-hud`** (`HUB`, `SLOTS`, `AI`), `3` concurrent builds / `2` browsers, `squad-sync --with-git`, **`32/32` doctor (`0.35s`)** | APFS Spotlight/Time Machine exclusions on scratch & `node_modules`, fail-closed macOS VM pressure clamping, SSH `ControlMaster`, zero-idle-overhead inference routing (passive `127.0.0.1:11434` fallback), host-isolated DR (`STATUS=VERIFIED_OK`) |
| **Inference & Backup Hub** | Always-On Unified-Memory **Apple Silicon M1 Max (`32 GiB`)** | Tuned Ollama v1.2 (`OLLAMA_MAX_LOADED_MODELS=3`, Flash Attn, `q8_0` KV, `30m` keep-alive): **`nomic-embed-text` (`0.34 GB`) + `qwen3:8b` (`5.12 GB`, `36.2–36.9 tok/s`, RAG & `93–95%` compression) + `qwen2.5-coder:14b` (`9.67 GB`, `21.4 tok/s`, Wave 0 scaffold) = `15.13 GB`**, iOS test bed, `squad-sync` hub & host-isolated 4-step DR verification | **`0` evictions · `0 MB` swap**; `launchd` container & `300s` vector watchdogs; `0` cloud tokens burned locally |
| **Edge Network Node** | `8 GB` **ARM SBC** | Primary network DNS filter + unified plain-English control telemetry HUD | Volatile RAM `journald`, `noatime,commit=60` mount, `300s` SQLite flush batching |

---

## Complete Documentation Map (`20` Chapters)

### 01 · Shipped Products & Hardware Systems (`5`)
- [Arclight Security ERP & CAD](01_Products/Arclight-Security-ERP.md) — Replacing the 4-vendor contract security stack across MD/DE/PA (`v0.13.1`, Sprints 1–5B + Native iOS: FLSA/PA OT, Dark-Hours SLA, LiveKit PTT + Bluetooth RSM + Man-Down, armory/DVIR/wallet passes, fact-locked Gemini REST, zero-scraper licensing, FCRA/I-9/W-4/OSHA, `1,437` tests, `84` Cloud Functions v2).
- [SonoPrep Pro (iOS)](01_Products/SonoPrep-iOS.md) — Commercial ARDMS RVT/SPI vascular board prep with a 100% On-Device Study Vault and live Doppler physics simulation.
- [Deterministic Programmatic Video Production Engine](01_Products/Deterministic-Video-Production-Engine.md) — Multi-channel `1080×1920` `60fps` Remotion composition, `-14 LUFS` FFmpeg mastering, Grade `6.6–9.0` anti-slop voice gate, and idempotent publishing.
- [High-Velocity Retail Floor & Asset PWAs](01_Products/Retail-Operations-PWAs.md) — Single-handed mobile custody and execution tooling built for `<35ms` barcode wedges and instant NFC cold starts.
- [Parametric Additive CAD & Hardware Fixtures](01_Products/Additive-CAD-and-Hardware-Fixtures.md) — OpenSCAD CSG mounts, cantilever snap-fits, and pause-at-layer embedded RFID/NFC enclosures.

### 02 · AI Systems Architecture (7-Chapter Flagship Series)
- [00 · Cognitive Architecture Overview](02_AI-Systems-Architecture/00-Cognitive-Architecture-Overview.md) — Why single-context coding collapses and how `Halcyon` (XO) orchestrates 18 specialists across 3 compute nodes.
- [01 · The 18-Specialist Squadron](02_AI-Systems-Architecture/01-The-18-Specialist-Squadron.md) — Single-source `squadron.json` (`-82.6%` compact roster → `18` native `agents/*.md`), `4-Wave` OOM-safe doctrine with Wave 3 Adversarial Break-It Passes (`Sentinel` + `Aegis` → `0 CRIT/HIGH`), and `Tier A1/A2/B/C/D` audits.
- [02 · Five-Tier Memory & Hybrid RRF Retrieval](02_AI-Systems-Architecture/02-Five-Tier-Memory-and-Hybrid-RRF.md) — Hierarchical fenced parser (`63` stubs pruned), tiered FTS5 `AND`/`OR` + `k = 60` RRF (`63–142 ms`), `--full` lossless recall & `squad-memory ask` local RAG (`36.2 t/s`), and `11` fleet git digests (`1,161/1,161`, `1.18 ms`).
- [03 · Differential Context & Quota Governance](02_AI-Systems-Architecture/03-Differential-Context-and-Quota-Governance.md) — `<= 2,000`-token compiler, `workflows/squad-fanout.py` parallel fan-out, Zero-Flash & `30%` quota governance, **`329` lifecycle hook tests**, quiet CLI, `60s` Flight Deck cache refresh, and the **~20× production token benchmark**.
- [04 · Adversarial Verification & Fact-Locked AI](02_AI-Systems-Architecture/04-Adversarial-Verification-and-Fact-Locked-AI.md) — Two-node adversarial research (`Scout` ↔ `Muse`), zero-bloat `modern-web-guidance` Keep/Drop filtering (`26/47` FPs dropped), 12-case adversarial evals, and schema-locked, raw-transcript-preserving production AI.
- [05 · Autonomous DevOps & Zero-Trust Gates](02_AI-Systems-Architecture/05-Autonomous-DevOps-and-Zero-Trust-Gates.md) — **Squadron Harness v1 + Micro-Chunk DAG Swarm**, dual-workstation Linux Optane + macOS Apple Silicon M6 parity, BSD/Darwin-safe hooks & `fnm` Node 22 `PATH`, `0600` log-teed `fleet wt`, `squad-sync`, **`24/24` zero-bypass Pro Rulesets**, **`30/30` doctor (`0.39s`)**, and host-isolated DR proofs.
- [06 · Ambient Mobile Dispatch, HALCYON Flight Deck & Local Inference](02_AI-Systems-Architecture/06-Ambient-Mobile-Dispatch-and-Local-Inference.md) — **HALCYON Flight Deck** (`2.32s` warm voice PWA, ~4× cut, zero-token Tailscale Serve auth, `60s` quota refresh, `62`-note graph), zero-RAM `inotify` triggers, **Apple Silicon M1 Max v1.2** 3-model co-residency, and passive `127.0.0.1:11434` mobile fallback.

### 03 · Systems & UI Deep Dives
- [Half-Duplex Push-to-Talk Over LTE](03_Architecture-Deep-Dives/Half-Duplex-PTT-Over-LTE.md) — Lease-backed floor locks, `10-33 SOS` preemption, synthesized radio chirps, and LiveKit + dead-zone replay.
- [Statutory Compliance as Deterministic Code](03_Architecture-Deep-Dives/Statutory-Compliance-As-Code.md) — MD/DE/PA evaluators, integer-cents FLSA `29 C.F.R. § 778.115` overtime, and Dark-Hours SLA liquidation math.
- [Zero-Clobber Real-Time Synchronization](03_Architecture-Deep-Dives/Zero-Clobber-Realtime-Sync.md) — Atomic `runTransaction` per-entity timestamp merging, `750 KB` log pruning ahead of `1 MiB` caps, and FIFO outboxes.
- [Anti-Slop UI Engineering & WebKit Resilience](03_Architecture-Deep-Dives/Anti-Slop-UI-Engineering.md) — Domain archetypes, `OKLCH` + `color-mix()` tokens, native `<dialog>` coordinate guards, and Safari platform fixes.

### 04 · Engineering Build Log
- [December 2026 Engineering Milestones](04_Build-Log/2026-12-Milestones.md) — Arclight Security `v0.13.1` (Sprints 1–5B + Native iOS verification), hardware-aware Wave 3 concurrency, native iOS & `--ios-sim` gate, deterministic-first `wave3-gate.py`, ARM64 `squad-hud`, Art-Direction Creative Gate & Ghostty `1.4.0`.
- [November 2026 Engineering Milestones](04_Build-Log/2026-11-Milestones.md) — Verified production benchmarks, test counts, and platform releases.
