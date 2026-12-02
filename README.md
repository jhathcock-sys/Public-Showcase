---
title: Hathcock Labs — Public Engineering & Product Documentation
description: Authoritative public documentation book covering Hathcock Labs' AI multi-agent engineering architecture, Squadron Harness v1, deterministic-first wave3-gate.py, Five-Tier lossless memory & local RAG, HALCYON Flight Deck voice PWA, RAM-tiered Apple Silicon + Linux parity (32/32 doctor in 0.35s), native iOS Simulator visual gates, regulated security ERP, iOS clinical exam preparation, retail hardware PWAs, and parametric CAD systems.
tags:
  - documentation
  - architecture
  - ai-systems
  - portfolio
  - hathcock-labs
updated: 2026-12-02
---

# Hathcock Labs — Engineering & Product Documentation Showcase

Welcome to the public engineering knowledgebase for **Hathcock Labs** (**20 chapters** across products, AI cognitive infrastructure, systems deep dives, and milestone logs). This repository serves as a deep architectural manual covering how we design, verify, and ship production software for high-consequence environments—anchored by our flagship **7-part AI Systems Architecture series** detailing how **`Halcyon` (XO & Flight Director)**, **18 domain-specialized engineering agents**, external auditor **`Muse`**, sub-millisecond hybrid memory, **18-upgrade context-efficiency engineering (~20× token reduction)**, **deterministic-first `workflows/wave3-gate.py`**, and **`24/24` zero-bypass rulesets** work in concert under human architectural control.

> [!NOTE]
> **Universal Format:** Browse directly on **GitHub**, open the folder as a standalone **Obsidian** vault, or publish as a static documentation site with **Quartz v4**. Every cross-reference uses standard relative Markdown links.

---

## Engineering Highlights at a Glance

- **`Halcyon` XO, Squadron Harness v1, Deterministic Wave 3 & 18 Native Specialists (`02_AI-Systems-Architecture/`):** Driven by a single-source-of-truth **`squadron.json`** registry (`18` natively discovered `agents/*.md`, **`-82.6%` compact roster**) and executed via **`squad-harness`** (code-enforced 4-Wave Mission Runner + Micro-Chunk DAG Swarm, reusable **`workflows/squad-fanout.py`** for `>=3` specialists, two-stage **`workflows/wave3-gate.py`** running `py_compile`/top-level-`await`, tests, lint, **`62`-rule zero-token `impeccable detect`**, and `1` real smoke run at `0` LLM tokens before parallel `Sentinel` + `Aegis` structured-JSON audits, **RAM-tiered heavy-build semaphores** (`1` slot `<=16 GB`; `3` builds / `2` browsers `>=24 GB` Apple Silicon with VM-pressure clamping), smart **`0.55x` CLI default-model wrapper**, and **`329/329` lifecycle hook tests**).
- **Five-Tier Lossless Memory & Local RAG (`02-Five-Tier-Memory-and-Hybrid-RRF.md`):** Hierarchical fenced-code parser (**`63` stubs pruned**), rolling 10-commit Git digests across **`11` engineering repos** (**`1,161 / 1,161` embedded at `100%`**, **`1.18 ms`** commit recall, single `BEGIN IMMEDIATE` transaction + `GIT_*` env stripping), tiered FTS5 strict-`AND` / `<=24`-term stopword-filtered `OR` fallback feeding Hybrid RRF (**`[FTS:#1, Vec:#1]` in `63–142 ms`**), 1-shot lossless **`--full`** (`800w`/`5,000c`), and nonce-delimited **`squad-memory ask`** local RAG synthesis (**`qwen3:8b` @ `36.2 t/s`**, **`0` cloud tokens**).
- **HALCYON Flight Deck Voice PWA & Local Apple Silicon M1 Max v1.2 (`06-Ambient-Mobile-Dispatch-and-Local-Inference.md`):** Local FastAPI + persistent warm NDJSON bridge + installable Android/iPadOS PWA delivering **~4× lower latency (`8.5–11.5s` → `2.32s` warm first token)**, `16 kHz` WAV TTS (`0.29s`), 3-way sentence streaming, `scribe_v1` Push-to-Talk (`audio/mp4` Safari fallback), dual-channel `---` voice framing, `76px` 64-bar visualizer, zero-token Tailscale Serve auth (`--no-proxy-headers`, W3C Fetch Metadata, `/assets/*`-only `sw.js`), opportunistic **`60s` `PostToolUse` quota cache refresh**, and an in-house zero-token knowledge graph (`62` notes / `94` nodes / `743` edges). Backed by **3-model M1 Max co-residency (`15.13 GB` / `32 GiB`):** `nomic-embed-text` (`0.34 GB`) + `qwen3:8b` (`5.12 GB` @ **`36.2–36.9 tok/s`**, local RAG & **`93–95%` payload compression**) + `qwen2.5-coder:14b` (`9.67 GB` @ **`21.4 tok/s`** Wave 0 Zod/Vitest scaffolding) at **`0` evictions, `0 MB` swap, `0` cloud tokens**, plus zero-idle-overhead passive loopback fallback (`127.0.0.1:11434`) on mobile Apple Silicon.
- **18-Upgrade Engineering ROI (~20× Token Cut), Art-Direction Creative Gate & Zero-Bloat `modern-web-guidance` Audit:** Slashed static prompt tax (`11.5 KB` rules, `4 → 1` MCP prune, `<= 3.5 KB` blackboard, auto-refreshing local-excluded `.agents/SYMBOL_MAP.md`), added the **Art-Direction Creative Gate (`art-direction-and-motion`)**, **62-rule zero-token `impeccable detect`**, Pre-Code/Wave-1-Contract/Smoke loop, and `0600` log-teed worktree output—proven end-to-end on Arclight Wave 0 + Sprint 2.5 (**`80.5m`**, **`~1.38M` est tok**, **`0` quota walls**) alongside 10-app `modern-web-guidance` Keep/Drop hardening (**`26/47` false positives filtered**).
- **Dual-Workstation Parity, Native iOS Pipeline, Ghostty `1.4.0` & `32/32` Doctor (`0.35s`):** Runs identically across our secondary Linux workstation and Apple Silicon mobile workstation (`32 GB` Unified, APFS Spotlight/Time Machine exclusions on scratch & `node_modules`) with native Metal-GPU **Ghostty `1.4.0`** splits (`pj <repo>` skipping Zellij), ARM64 Rust **`squad-hud`** Continuity strip (`HUB`, `SLOTS`, `AI`) + `60s` `live_anchored: true` `/usage` JSON, local **`fleet ios`** (`DerivedData` scratch + `xcbeautify` log teeing) + **`squad-visual-gate --ios-sim`**, SSH **`ControlMaster`** multiplexing cutting **`squad-doctor`** `~2.2×` to **`0.35s` (`32/32 PASS`)** & **`fleet doctor` `34/34`**, **`24/24` zero-bypass GitHub Pro Rulesets**, and host-isolated DR proofs (`STATUS=VERIFIED_OK`).
- **Production Systems Across Regulated & Media Domains:** Tri-State security ERP + live PTT (**Arclight `v0.13.1` (Sprints 1–5B + Native iOS)**: **`1,437` tests** [`1,002` unit · `395` Vitest E2E · `40` Playwright], **`84` Cloud Functions v2 (Node 22)**, **`80` Firestore composite indexes**, **`402.15 kB` max chunk**, `0` `oxlint` across `473` files, `5/5` strict TS packages, `13/13` live prod views verified, Expo SDK 52 New Architecture + Hermes iOS verified), App Store-ready iOS vascular board prep (`421` items, `34/34` unit + `15/15` E2E), programmatic `1080×1920` `60fps` `-14 LUFS` video engine (`33/33` unit, Grade `6.6–9.0`), `<35ms` floor hardware PWAs, and parametric OpenSCAD NFC enclosures.

---

## Recommended Reading Tracks

### Track A · AI & Systems Engineers (Start Here for Multi-Agent Architecture)
If you came for how we avoid LLM context rot, hallucinations, and runaway token burn across real multi-package production repositories:
1. [00 · Cognitive Architecture Overview](02_AI-Systems-Architecture/00-Cognitive-Architecture-Overview.md) — Why single-context chat coding collapses and how our 3-node heterogeneous topology separates compute cleanly.
2. [01 · The 18-Specialist Squadron](02_AI-Systems-Architecture/01-The-18-Specialist-Squadron.md) — Profiles of all 18 domain roles, `-82.6%` compact roster, inter-agent seams, progressive-disclosure `SKILL.md` loading, and Wave 3 Adversarial Break-It Passes.
3. [02 · Five-Tier Memory & Hybrid RRF Retrieval](02_AI-Systems-Architecture/02-Five-Tier-Memory-and-Hybrid-RRF.md) — Hierarchical fenced-code parser (`63` stubs pruned), tiered FTS5 `AND`/`OR` + `k = 60` Hybrid RRF (`63–142 ms`), `--full` lossless recall & `squad-memory ask` local RAG (`36.2 t/s`, `0` cloud tokens), and `11` rolling 10-commit fleet git digests (`1,161/1,161` embedded, `1.18 ms` commit recall).
4. [03 · Differential Context & Quota Governance](02_AI-Systems-Architecture/03-Differential-Context-and-Quota-Governance.md) — `<= 2,000`-token compiler, `workflows/squad-fanout.py` parallel fan-out, Zero-Flash & `30%` quota governance, `329` lifecycle hook tests, quiet CLI normalization, opportunistic `60s` Flight Deck cache refresh, and the **~20× production token benchmark** (`80.5m`, `~1.38M` est tok, `0` quota walls).
5. [04 · Adversarial Verification & Fact-Locked AI](02_AI-Systems-Architecture/04-Adversarial-Verification-and-Fact-Locked-AI.md) — Two-node adversarial research (`Scout` ↔ `Muse`), zero-bloat `modern-web-guidance` Keep/Drop filtering (`26/47` false positives dropped), 12-case adversarial evals, and temperature-zero schema-locked production AI.
6. [05 · Autonomous DevOps & Zero-Trust Gates](02_AI-Systems-Architecture/05-Autonomous-DevOps-and-Zero-Trust-Gates.md) — **Squadron Harness v1 + Micro-Chunk DAG Swarm**, dual-workstation Linux Optane + macOS Apple Silicon M6 parity, BSD/Darwin-safe hooks & `fnm` Node 22 `PATH`, `0600` log-teed `fleet wt`, `squad-sync --with-git`, **`24/24` zero-bypass Pro Rulesets**, **`30/30` doctor (`0.39s`)**, and host-isolated DR proofs.
7. [06 · Ambient Mobile Dispatch, HALCYON Flight Deck & Local Inference](02_AI-Systems-Architecture/06-Ambient-Mobile-Dispatch-and-Local-Inference.md) — **HALCYON Flight Deck** (`2.32s` warm voice PWA, ~4× cut, zero-token Tailscale Serve auth, `60s` quota refresh, `62`-note graph), zero-RAM `inotify` triggers, **Apple Silicon M1 Max v1.2** 3-model co-residency (`15.13 GB` / `32 GiB`), and zero-idle-overhead mobile passive loopback routing (`127.0.0.1:11434`).

### Track B · Product & Enterprise Architecture Reviewers
Explore the real-world systems built with this toolchain:
- [Arclight Security ERP & CAD](01_Products/Arclight-Security-ERP.md) — Multi-tenant Tri-State (`MD`, `DE`, `PA`) security guard ERP + live PTT (`v0.13.1`, Sprints 1–5B + Native iOS: `1,437` tests, `84` Cloud Functions v2, `80` composite indexes, `402.15 kB` max chunk, fact-locked Gemini REST, FCRA/I-9/W-4/OSHA, Face ID gate, Expo SDK 52 Hermes iOS).
- [SonoPrep Pro (iOS)](01_Products/SonoPrep-iOS.md) — Commercial ARDMS RVT/SPI vascular board prep with a 100% On-Device Study Vault and real-time Doppler simulation.
- [Deterministic Programmatic Video Production Engine](01_Products/Deterministic-Video-Production-Engine.md) — Multi-channel `1080×1920` `60fps` Remotion + `-14 LUFS` FFmpeg pipeline with Grade `6.6–9.0` anti-slop voiceover verification.
- [High-Velocity Retail Floor & Asset PWAs](01_Products/Retail-Operations-PWAs.md) — Phone-first hardware custody & execution tooling engineered for `<35ms` laser scanner wedges and flaky stockrooms.
- [Parametric Additive CAD & Hardware Fixtures](01_Products/Additive-CAD-and-Hardware-Fixtures.md) — OpenSCAD CSG mounts, compliant cantilever snap-fits, and pause-at-layer embedded RFID/NFC enclosures.

### Track C · Systems Deep Dives & Release History
- [Half-Duplex Push-to-Talk Over LTE](03_Architecture-Deep-Dives/Half-Duplex-PTT-Over-LTE.md)
- [Statutory Compliance as Deterministic Code](03_Architecture-Deep-Dives/Statutory-Compliance-As-Code.md)
- [Zero-Clobber Real-Time Synchronization](03_Architecture-Deep-Dives/Zero-Clobber-Realtime-Sync.md)
- [Anti-Slop UI Engineering & WebKit Resilience](03_Architecture-Deep-Dives/Anti-Slop-UI-Engineering.md)
- [December 2026 Engineering Milestones](04_Build-Log/2026-12-Milestones.md)
- [November 2026 Engineering Milestones](04_Build-Log/2026-11-Milestones.md)

---

## Complete Vault Index (`20` Chapters)

| Section | Chapters | Focus |
| :--- | :---: | :--- |
| **Root** | `2` | [README](README.md) · [Vault Home (`index.md`)](index.md) |
| **01 · Products** | `5` | [Arclight Security ERP](01_Products/Arclight-Security-ERP.md) · [SonoPrep iOS](01_Products/SonoPrep-iOS.md) · [Video Production Engine](01_Products/Deterministic-Video-Production-Engine.md) · [Retail Operations PWAs](01_Products/Retail-Operations-PWAs.md) · [Additive CAD & Fixtures](01_Products/Additive-CAD-and-Hardware-Fixtures.md) |
| **02 · AI Systems Architecture** | `7` | [Overview](02_AI-Systems-Architecture/00-Cognitive-Architecture-Overview.md) · [Halcyon & 18 Specialists](02_AI-Systems-Architecture/01-The-18-Specialist-Squadron.md) · [5-Tier Memory & RRF](02_AI-Systems-Architecture/02-Five-Tier-Memory-and-Hybrid-RRF.md) · [Context & Quota](02_AI-Systems-Architecture/03-Differential-Context-and-Quota-Governance.md) · [Adversarial & Fact-Locked AI](02_AI-Systems-Architecture/04-Adversarial-Verification-and-Fact-Locked-AI.md) · [DevOps & Pro Rulesets](02_AI-Systems-Architecture/05-Autonomous-DevOps-and-Zero-Trust-Gates.md) · [Mobile Dispatch & Local LLM](02_AI-Systems-Architecture/06-Ambient-Mobile-Dispatch-and-Local-Inference.md) |
| **03 · Architecture Deep Dives** | `4` | [Half-Duplex PTT](03_Architecture-Deep-Dives/Half-Duplex-PTT-Over-LTE.md) · [Statutory Compliance](03_Architecture-Deep-Dives/Statutory-Compliance-As-Code.md) · [Zero-Clobber Sync](03_Architecture-Deep-Dives/Zero-Clobber-Realtime-Sync.md) · [Anti-Slop UI & WebKit](03_Architecture-Deep-Dives/Anti-Slop-UI-Engineering.md) |
| **04 · Build Log** | `2` | [December 2026 Milestones](04_Build-Log/2026-12-Milestones.md) · [November 2026 Milestones](04_Build-Log/2026-11-Milestones.md) |

---

## Target Audience Guide

| Reader Focus | Suggested Path | What You Will Find |
| :--- | :--- | :--- |
| **AI Systems Architects & Tool Builders** | `02_AI-Systems-Architecture/00` through `06` | `Halcyon` XO + `squadron.json` native agents (`-82.6%` roster), `workflows/squad-fanout.py`, Zero-Flash & `30%` quota governance, `11.5 KB` rules, `4 → 1` MCP prune, **`329` hook tests**, **`1,161/1,161`** embedded memory + local RAG (`36.2 t/s`), **~20× token benchmark (`80.5m` / `~1.38M` tok / `0` quota walls)**, dual-workstation Linux + Apple Silicon M6 parity, **`30/30` doctor (`0.39s`)** & `24/24` Pro rulesets. |
| **Enterprise & Regulated Product Engineers** | `01_Products/Arclight-Security-ERP.md` + `03_Architecture-Deep-Dives/*` | Multi-tenant Firestore boundaries, FLSA / `34 Pa. Code § 231.43(d)(2)` integer-cents math, SHA-256 license checks, and live WebRTC PTT with wiretap carve-outs. |
| **Mobile, Media, Clinical & Hardware Developers** | `SonoPrep-iOS.md`, `Deterministic-Video-Production-Engine.md`, `Retail-Operations-PWAs.md`, `Additive-CAD-and-Hardware-Fixtures.md` | App Store StoreKit 2 manifests, `-14 LUFS` Remotion rendering, `<35ms` HID scanner isolation, iOS WebKit audio lock recovery, and pause-print CAD tolerances. |

---

## Public Release & Sanitization Guarantees

- **Viewing Options:** Open directly inside GitHub's native Markdown & Mermaid viewer, mount this directory locally as a standalone Obsidian vault, or deploy via Quartz v4 (`index.md` landing page).
- **Strict Air-Gap Sanitization:** This showcase contains zero proprietary credentials, API keys, RFC-1918 LAN IP ranges, local mDNS suffixes, workstation filesystem paths, personal/employee names, channel handles, or private store identifiers. A standalone pre-commit air-gap firewall validates every added diff line prior to staging and release.

---

## Core Engineering Benchmarks Summary

| System Pillar | Benchmark / Constraint | Mechanism Behind Guarantee |
| :--- | :--- | :--- |
| **Production Sprint Token ROI** | **`~1.38M` est tokens · `80.5m` · `0` quota walls (~20× cut)** | Wave 0 (`16.5K` LOC) + Sprint 2.5 + 3 Break-It Audits (`22` bugs killed) vs `~29.6M` raw read tokens across `2` resets |
| **Static Prompt Tax & Blackboard** | **`11.5 KB` rules (`-45.6%`) · `-82.6%` roster · `<= 3.5 KB` blackboard** | Global MCP prune (`4 → 1`), progressive-disclosure skills, `<100 ms` `<= 4 KB` sharded symbol maps |
| **Specialist Dispatch, Fan-Out & Hooks** | `<= 2,000` tokens · `>400 → 350L` clamp · Zero-Flash & `30%` trigger | `squad-context`, `workflows/squad-fanout.py`, quiet CLI & **`329/329` lifecycle hook tests** (`hooks.json`) |
| **Lossless Knowledge & Git Recall** | `1.18 ms` commit recall · `63–142 ms` RRF · `1,161/1,161` (`100%`) | Tiered FTS5 (`AND`/`OR` `<=24` terms) + `k=60` RRF, `11` fleet git digests, `--full` & `ask` (`qwen3:8b` @ `36.2 t/s`) |
| **27-Model Routing & Telemetry** | `32.5M` 5h / `325M` 7d est · `Cld:XX%/XdXXh` · `60s` cache refresh | Zero-Flash (`flash` → `inherit`, `flash_lite` deny), `30%` auto-downgrade, `/swarm` pinning & child-transcript `/usage` lock |
| **Local Apple Silicon Co-Residency v1.2** | **`15.13 GB` / `32 GiB` (`3` models) · `36.2–36.9` / `21.4 tok/s`** | `nomic-embed-text` (`0.34 GB`) + `qwen3:8b` (`5.12 GB`, RAG & `93–95%` compression) + `qwen2.5-coder:14b` (`9.67 GB`, Wave 0 scaffold), `0` evictions, passive `127.0.0.1:11434` mobile fallback |
| **HALCYON Flight Deck Voice PWA** | **`2.32s` warm first token (~4× cut) · `0.29s` `16 kHz` WAV** | Warm NDJSON bridge, 3-way sentence queue, `scribe_v1` PTT, zero-token Tailscale Serve auth, `60s` quota refresh, `62`-note graph |
| **Squadron Harness v1 & MWG Audit** | **4-Wave DAG + 12-case evals · `26/47` FPs filtered** | Code-enforced mission runner, standalone Wave 3 Break-It Gate (`0 CRIT/HIGH`), on-demand `npx modern-web-guidance@latest` across 10 apps |
| **Pre-Commit, Stamps & Rulesets** | `< 5 ms` hook · `HEAD^{tree}` `0700` `60s` stamps · `24/24` Rulesets | BSD/Darwin-safe hooks + `fnm` Node 22 `PATH`, `0600` log-teed `fleet wt`, consume-once tree stamps |
| **Cross-Platform Parity & Health** | **`32/32 PASS` (`0.35s`, `~2.2×` cut) · `fleet doctor` `34/34`** | SSH `ControlMaster`, RAM-tiered concurrency, APFS exclusions, ARM64 `squad-hud`, `fleet ios` / `--ios-sim`, Ghostty `1.4.0` & host-isolated DR |
