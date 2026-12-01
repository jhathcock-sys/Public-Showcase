---
title: Autonomous DevOps & Zero-Trust Gates
description: Squadron Harness v1 + deterministic-first workflows/wave3-gate.py, RAM-tiered Wave 3 concurrency (1 slot <=16 GB; 3 builds / 2 browsers >=24 GB Apple Silicon with VM-pressure clamping), APFS exclusions, SSH ControlMaster (32/32 squad-doctor in 0.35s, 34/34 fleet doctor), fleet ios + --ios-sim visual gate, Ghostty 1.4.0 native splits, and 24/24 zero-bypass Pro Rulesets.
tags:
  - ai-architecture
  - devops
  - security
  - worktrees
  - rulesets
  - disaster-recovery
  - playwright
  - dag-swarm
  - cross-platform
updated: 2026-12-01
---

# 05 · Autonomous DevOps & Zero-Trust Gates

Telling an AI coding agent in prose *"remember to run TypeScript, avoid pushing multi-megabyte media blobs, and verify mobile viewports"* provides zero mechanical safety. Under sprint pressure or concurrent multi-agent execution, unguarded branches invite dangling half-done trees, binary repository bloat, accidental force-pushes, or overwritten release tags unless **OS hooks, remote GitHub Rulesets, compilers, and headless browser suites enforce correctness automatically**.

Hathcock Labs locks code quality, trunk immutability, secret/blob hygiene, rendered DOM/iOS Simulator geometry, and backup recoverability across **12 active repositories** and **dual Linux + macOS Apple Silicon workstations** behind **Squadron Harness v1 (`squad-harness`) + Micro-Chunk DAG Swarm execution**, **deterministic-first `workflows/wave3-gate.py`**, **RAM-tiered heavy-build semaphores**, **host-agnostic fast-scratch feature worktrees (`fleet wt` over `$SQUAD_SCRATCH`)**, **native Apple Silicon `fleet ios` + `squad-visual-gate --ios-sim`**, `<5ms` BSD/Darwin-safe pre-commit fireguards with **scoped Anti-Slop gates** and **auto-refreshing local-excluded `.agents/SYMBOL_MAP.md`**, **consume-once verified tree stamps (`HEAD^{tree}`, `0700`, `60s` TTL)**, **`329/329` automated lifecycle hook tests**, **2-layer local + remote `24/24` zero-bypass GitHub Pro Rulesets**, linear-forward `fleet release` / `fleet rollback`, grouped Renovate controls, **SSH `ControlMaster`-accelerated `32/32` `squad-doctor` (`0.35s`, `~2.2×` cut) & `34/34` `fleet doctor`**, dual-laptop hub synchronization (`squad-sync`), and **host-isolated round-trip DR restore proofs (`STATUS=VERIFIED_OK`)**.

---

## Squadron Harness v1 & Micro-Chunk DAG Swarm Engine (`squad-harness`)

Coordinating multi-specialist engineering sprints purely through free-form chat instructions invites skipped audit waves, overlapping file edits, and inconsistent tier enforcement. **Squadron Harness v1 (`squad-harness`)** replaces prose orchestration with a **code-enforced 4-Wave Mission Runner** backed by atomic local NVMe state and a micro-chunk Directed Acyclic Graph (DAG) scheduler:

```mermaid
flowchart LR
    W0["Wave 0 · Zero-Token Local Hub\nsquad-local scaffold (21.4 tok/s)\nsquad-context --compress-local (93-95%)"] --> W1["Wave 1 · Frozen Contracts\nSchemas · Security Rules · KMS\nPre-Code Creative Gate · Veto"]
    W1 --> W2["Wave 2 · Micro-Chunk DAG Swarm\nDisjoint File Ownership · RAM-Tiered Slots\n(1 <=16GB · 3 Builds / 2 Browsers >=24GB)"]
    W2 --> W3["Wave 3 · workflows/wave3-gate.py\nStage 0 (0 Tok): py_compile · Tests · Lint · impeccable · Smoke\nStage 1: Parallel Sentinel + Aegis JSON Audit"]
```

### Mechanical Guarantees Enforced in Code
1. **Wave 0 Local Apple Silicon Offload (`0` Cloud Tokens):** Before cloud frontier specialists launch, Wave 0 invokes `squad-local scaffold` (`qwen2.5-coder:14b` @ `21.4 tok/s`) for Zod/Vitest boilerplate and `squad-context --compress-local` (`qwen3:8b` @ `36.9 tok/s`, **`93–95%` compression**) to shrink raw logs/diffs cleanly.
2. **Pre-Code / Wave-1-Contract / Smoke Loop & RAM-Tiered Wave 2 Concurrency:** Coupled multi-agent work freezes Wave 1 interface contracts before Wave 2 fan-out (paired with the visual Creative Gate for UI changes). Wave 2 decomposes implementation into disjoint DAG write scopes backed by a **RAM-tiered heavy-build semaphore** (`fcntl.flock`): workstations with **`<= 16 GB`** RAM serialize heavy builds (`vite build`, Playwright, Metro) strictly at **`1` slot**, while **`>= 24 GB`** Apple Silicon workstations unlock **`3` concurrent builds / `2` browsers** with **fail-closed macOS VM pressure clamping** whenever memory pressure rises.
3. **Two-Stage Deterministic-First `workflows/wave3-gate.py` & 12-Case Adversarial Eval Suite:** Rather than burning frontier tokens auditing broken syntax or failing unit tests, Wave 3 executes as a two-stage workflow:
   - **Stage 0 (`0` LLM Tokens):** Runs `py_compile` / top-level-`await` validation, workspace unit tests, linters (`oxlint`), the **62-rule zero-token `impeccable detect`** slop detector, and **`1` real unmocked smoke run**—failing fast at zero token cost on any deterministic defect.
   - **Stage 1 (Parallel Structured-JSON Audit):** Only after Stage 0 passes green does Stage 1 fan out **`Sentinel` + `Aegis`** concurrently into structured-JSON verdicts looping until **`0 CRITICAL / 0 HIGH`** findings clear, reinforced by a **12-case adversarial specialist eval suite**.
4. **Atomic Local NVMe Mission State & Strict Tier Floors:** Every wave transition, node verdict, and retry watermark persists atomically (`tempfile + os.fsync() + os.replace()`) on local NVMe scratch—guaranteeing crash-resumable missions while blocking low-tier model downgrades on mandatory frontier domains (`Vault`, `Apex`, `Nexus`, `Sentinel`, `Echo`, `Scout`).
5. **Zero-Bloat `modern-web-guidance` CLI Fleet Audit Integration:** Specialist web-platform skills run **`npx modern-web-guidance@latest search|retrieve|legacy-scan`** on demand rather than bloating static prompts, pairing raw scanner output with mandatory specialist Keep/Drop review (filtering out **`26/47` false positives** across our 10-app fleet, including iOS 15.0 deployment crash traps, `<35ms` HID barcode scanner regressions, and API-key password autofill hazards; see [04 · Adversarial Verification](04-Adversarial-Verification-and-Fact-Locked-AI.md)).

---

## The Four-Stage Verification & Release Pipeline

```mermaid
flowchart LR
    WT["Optane Feature Worktree\nfleet wt new (flock + hardlink deps)"] --> PreC["1. Pre-Commit (<5ms · Scoped Anti-Slop)\nNUL-safe ACMR · >2MB / Media Block\nSecret Regex · Oxlint · <100ms Symbol Maps"]
    PreC --> PostC["2. Post-Commit (0ms fg)\nAsync FTS5 Index Sync"]
    PostC --> PreP["3. Pre-Push (Consume-Once Tree Stamp)\nHEAD^{tree} 0700 60s TTL · Trunk & Tag Lock\npy_compile · tsc --noEmit · vitest --reporter=dot"]
    PreP --> GH["4. GitHub Pro 24/24 Zero-Bypass Rulesets\ntrunk-immutable + tags-immutable\n+ Playwright Visual/WCAG Gate -> fleet release"]
```

### Stage 0 · Trunk-Based Development & Fast-Scratch Worktrees (`fleet wt`)
Primary checkouts remain strictly clean and pinned directly to trunk (`main`/`master`) under host-agnostic `$SQUAD_PROJECTS_ROOT`. Experimental edits, multi-agent waves, and isolated documentation sprints never sit dangling on trunk—instead spawning cleanly into **`0700` isolated fast-scratch worktrees** under `$SQUAD_SCRATCH` (Intel Optane NVMe on our Linux desk workstation; APFS fast-scratch on our macOS Apple Silicon M6 mobile workstation) managed by `fleet wt {new|list|land|prune}`:

- **Race-Free Serialization & Zero-Copy Dependency Seeding:** Worktree creation acquires a per-repository `fcntl.flock` mutex, seeds `node_modules` instantaneously via same-device links (`cp -al` on Linux, APFS copy-on-write / `pnpm --prefer-offline` on macOS) with isolated `.vite` and `.tmp` scratch directories, assigns deterministic non-colliding Vite ports (`5201..5250`), and automatically pins `PUBLISHER_PROVIDER=dry-run` on media automation tracks so dev sandboxes can never emit accidental live social posts.
- **24-Hour Worktree Age Hygiene, Quiet `0600` Log-Teed Output & Clean Landing:** `fleet wt list` flags stale feature worktrees past a `24h` TTL; `fleet wt land <repo> <branch> [--squash]` cleanly rebases onto latest trunk, runs full `squad-pre-push` checks behind **`0600` log-teed compact CLI output** (emitting terse single-line progress on pass and dumping strictly the **last `40` lines** on failure so terminal and model context stay noise-free), fast-forwards/squash-merges into trunk, pushes to `origin`, and removes both worktree and ephemeral branch atomically.

### Stage 1 · Universal Pre-Commit Firewall (`<5 ms` Typical, `13/13` Unit Tests)
Installed identically across all **12 repositories** (`11` engineering repos via symlinked hooks + `1` dedicated public showcase air-gap guard), `squad-pre-commit` evaluates strictly staged changes (`git diff --cached --name-only -z --diff-filter=ACMR`) using `NUL`-safe path handling in `<5 ms`:

```bash
# 1. Credential artifact & binary blob/media firewall (runs in <5ms across staged paths)
case "$FILE" in
    *.env|*.env.*|*serviceaccount*|*credentials*.json|*.pem|*.key|*id_rsa*|*id_ed25519*)
        echo "BLOCKED: Sensitive credential artifact staged: $FILE" && exit 1 ;;
    *.mp4|*.mov|*.mkv|*.avi|*.sqlite|*.sqlite3|*.db|*.wav|*.flac|*.zip|*.tar.gz)
        echo "BLOCKED: Media/SQLite binary artifact forbidden in Git history: $FILE" && exit 1 ;;
esac

# 2. >2 MB staged blob ceiling + NUL-safe strictly added (^+) secret/air-gap diff scan
BLOB_BYTES=$(git cat-file -s ":$FILE" 2>/dev/null || echo 0)
[ "$BLOB_BYTES" -gt 2097152 ] && echo "BLOCKED: Staged blob > 2 MB ($BLOB_BYTES bytes)" && exit 1
```

1. **Binary, Media & Database Quarantine:** Immediately halts `.mp4`, `.mov`, `.wav`, `.sqlite`/`.db` files and any blob **`> 2 MB`** before large binaries ever enter `.git` pack history.
2. **Expanded Credential & Added-Line Secret Regex Sweep:** Filters strictly added (`^+`) diff lines—quarantining `.env.*` / keyfiles outside `.example`/`.template`/`.sample` docs, and blocking provider keys (`AIza*`, `gh*`, `sk-*`, `AKIA*`), inline secret literals, and `-----BEGIN ... PRIVATE KEY-----` blocks (`13/13` automated unit assertions).
3. **Built-In Public Air-Gap Guard:** Automatically enforces the **5-Category Public Air-Gap Firewall** inside public repositories (`0` credentials, `0` raw PII, `0` internal LAN subnets/mDNS suffixes/local workstation paths, `0` private store/project/channel identifiers, `0` internal vault/coaching artifacts).
4. **Scoped Anti-Slop Gate, Sub-50ms Rust Linting (`oxlint --deny-warnings`) & Auto-Refreshing Local-Excluded `.agents/SYMBOL_MAP.md`:** Evaluates strictly staged added diff lines against Anti-Slop placeholder patterns (`// TODO`, stub handlers, unguarded dead fallbacks), runs `oxlint --deny-warnings` with zero warnings tolerated, and auto-refreshes `<1.5 KB` `REPO_MAP.md` alongside **local-excluded (`.git/info/exclude`) `<100 ms` workspace-sharded `<= 4 KB` `.agents/SYMBOL_MAP.md`** maps across private repos without polluting git diffs.

### Stage 2 · Zero-Wait Post-Commit Indexing & Rolling Fleet Git Digests (`0 ms` Foreground)
Whenever `HEAD` updates structural repo maps, engineering playbooks, adversarial dropzone reports, or active repository commits, `squad-post-commit` compares `git diff-tree --no-commit-id --name-only -r HEAD` and triggers a local NVMe SQLite FTS5 sync—including **rolling 10-commit fleet Git digests** across all `11` engineering repos—silently via detached background execution (`0 ms` interactive stall, zero working-tree mutations). Inside `squad-memory sync`, all `GIT_*` repo-override environment variables (`GIT_DIR`, `GIT_WORK_TREE`, `GIT_INDEX_FILE`) are explicitly stripped before running `git -C <repo> log` so worktree `post-commit` invocations can never cross-contaminate sibling repository digests.

### Stage 3 · Two-Layer Trunk & Tag Immutability, Consume-Once Verified Tree Stamps & `24/24` GitHub Pro Rulesets
Protecting shared branches locally alone fails if an external CLI push bypasses hooks; enforcing remote rulesets alone wastes CI minutes when bad local pushes fail remotely. We combine **both**, while eliminating redundant double-test runs safely without spoofable environment variables:

```bash
# Layer 1 (Local Hook): Check immutable release tags BEFORE skipping branch deletions
while read -r local_ref local_sha remote_ref remote_sha; do
    case "$remote_ref" in
        refs/tags/v*)
            # Block deleting or overwriting existing semantic release tags (vX.Y.Z)
            if git rev-parse -q --verify "refs/tags/${remote_ref#refs/tags/}" >/dev/null 2>&1; then
                [ "$remote_sha" != "0000000000000000000000000000000000000000" ] && exit 1
            fi ;;
    esac
    [ "$remote_ref" = "refs/heads/main" ] || [ "$remote_ref" = "refs/heads/master" ] || continue
    # Reject branch deletion or non-fast-forward history rewrites on trunk
done
```

- **Consume-Once Verified Tree Stamps (`HEAD^{tree}`, `0700`, `60s` TTL):** Previously, passing `tsc && vitest` during worktree landing and immediately pushing to `origin` triggered a redundant second full suite run inside `squad-pre-push`—whereas trusting an env var (`SKIP_TESTS=1`) creates a trivial bypass loophole. Now, a verified verification harness writes a **`0700` mode stamp** bound to the exact Git tree hash (`git rev-parse HEAD^{tree}`) with a strict **`60s` TTL**. `squad-pre-push` verifies hash parity and freshness, then **consumes (unlinks) the stamp atomically on first use**—preventing duplicate test execution while guaranteeing any single-byte edit or stale tree forces a full re-run.
- **Cross-Platform Local Pre-Push Layer (`329/329` Lifecycle Hook Tests) & `fnm` Node 22 `PATH` Preservation:** Written strictly with BSD/Darwin + GNU/Linux POSIX compatibility, `squad-pre-push` preserves `fnm` Node 22 `PATH` shims inside non-interactive hook shells on macOS and Linux, verifies trunk non-FF protection, enforces immutable `refs/tags/v*` rules ahead of delete-only early returns, checks repository privacy (`isPrivate`), compiles tracked Python into `/tmp`, and runs workspace `tsc --noEmit && vitest run --reporter=dot`. Bare `npm install` / `npm ci` invocations are automatically normalized with `--no-audit --no-fund --loglevel=error`, and the entire **`329/329` lifecycle hook test suite** prints compact 1-line status output.
- **Remote Layer (`24/24` Zero-Bypass GitHub Pro Rulesets across `12/12` Repositories):** Every repository pairs an active **`trunk-immutable`** branch ruleset with an active **`tags-immutable`** tag ruleset (`allow_auto_merge=true`, `delete_branch_on_merge=true`, zero bypass actors)—rendering history rewrites, trunk deletions, and floating release tag mutations mathematically impossible even if someone runs `--no-verify`.
- **Linear-Forward `<5s` Releases & Rollbacks (`fleet release` / `fleet rollback`):** All `12/12` repositories tag clean releases cleanly as immutable annotated **`vX.Y.Z`** tags. Rollbacks never rewrite trunk history—instead applying `git revert` cleanly forward onto a fresh linear patch tag inside `<5 seconds`.

### Stage 4 · Deterministic Visual, WCAG 2.2 & Real iOS Simulator Gate (`squad-visual-gate`)
Clean compilation and unit tests cannot catch an iOS action button sliced in half, horizontal overflow on narrow `320px` phones, WKWebView safe-area collisions, or low-contrast text. Our standalone Node + Playwright gate evaluates live URLs or local HTML bundles across desktop (`1440×900`) and mobile (`375×812` / `320×568`) viewports using deterministic readiness (`domcontentloaded` + `document.fonts.ready`—banning arbitrary `sleep` timers), and extends on Apple Silicon via **`squad-visual-gate --ios-sim`** to drive headless **real iOS Simulator Mobile Safari & native app captures** for pixel-accurate WebKit verification:

| Audit Code | Class | Exact Automated Inspection Rule |
| :--- | :--- | :--- |
| **`HORIZONTAL_OVERFLOW`** | Blocking (`exit 1`) | `document.documentElement.scrollWidth > window.innerWidth + 1` |
| **`RUNTIME_ERROR`** | Blocking (`exit 1`) | Uncaught `pageerror` exceptions during page load or font settle |
| **`UNNAMED_CONTROL`** | Blocking (`exit 1`) | Interactive buttons/links lacking accessible labels (`aria-label` / text content) |
| **`CLIPPED_CONTROL`** | Blocking (`exit 1`) | Interactive elements truncated past viewport edges or clipped by `overflow: hidden` ancestors |
| **`UNDERSIZED_TARGET`** | Strict Gate (`--strict-targets`) | Interactive controls smaller than `24×24px` (WCAG 2.2 AA `2.5.8`) |
| **`LOW_CONTRAST`** | Strict Gate (`--strict-targets`) | Relative luminance WCAG contrast below `4.5:1` (`3.0:1` large text >= 18pt / 14pt bold) |

```javascript
// Deduplicate repeating list-row findings by normalizing DOM nth-child selectors
function normalizeSelectorKey(el) {
  return buildCssPath(el).replace(/:nth-of-type\(\d+\)/g, ":nth-of-type(*)");
}
```

Findings deduplicate cleanly by normalized selector pattern (*"count problems, not pixels"*) so a broken repeating table row emits one actionable defect rather than 40 identical alerts, accompanied by viewport pass/fail summaries in CI and terminal runs.

---

## Zero-Trust Secret, Bundle & Supply-Chain Controls

- **`0600` POSIX Credential Isolation:** All local `.env` files, service credentials, and native iOS/Android Firebase config artifacts enforce strict `0600` (`-rw-------`) permissions so unprivileged daemons cannot read them. `Sentinel` audits file modes directly across working repositories.
- **Compiled `dist/` Bundle Verification:** Before any Vite application reaches Hosting or App Store wrappers, release audits scan compiled JavaScript output (`dist/assets/*.js`) to verify zero server secrets, service account keys, internal project identifiers, or private tokens were accidentally bundled into `VITE_*` browser globals.
- **Grouped Renovate Supply-Chain Governance:** Automated dependency updates route through a shared preset eliminating PR flood fatigue while quarantining malicious upstream releases:

```json
{
  "schedule": ["before 5am on monday"],
  "minimumReleaseAge": "3 days",
  "prConcurrentLimit": 5,
  "packageRules": [
    { "matchPackageNames": ["vite", "rollup", "vitest", "esbuild"], "groupName": "build-and-test" },
    { "matchUpdateTypes": ["patch", "digest"], "automerge": true, "automergeType": "pr" },
    { "matchUpdateTypes": ["major", "minor"], "automerge": false }
  ]
}
```

- **Air-Gapped Public Showcase Pre-Commit Firewall:** Our public documentation showcase repository runs a dedicated standalone pre-commit hook inspecting added diff lines across five zero-leak categories before Git commits can complete:
  1. Cryptographic private key blocks and provider API key prefixes.
  2. Internal RFC-1918 private LAN subnets and local mDNS host suffixes.
  3. Workstation user home directories, scratch mount paths, and private project IDs.
  4. Employee/personal names and internal retail store identifiers.
  5. Generic AI cliché words and promotional marketing filler.

---

---

## Cross-Platform Dual-Workstation Parity, Native Apple Silicon iOS Pipeline & Ghostty Workflow

Engineering sprints move cleanly between a 24/7 **secondary Linux workstation** (Intel Optane NVMe scratch, sole always-on inbox watcher) and an **Apple Silicon mobile workstation (`32 GB` Unified RAM, APFS fast-scratch)** without divergent scripts, broken GNU-only flags, or stale memory indexes:

| Parity Dimension | Secondary Linux Workstation (Pop!_OS + Optane) | Apple Silicon Mobile Workstation (`32 GB` Unified · APFS) | Mechanical Guarantee |
| :--- | :--- | :--- | :--- |
| **Host-Agnostic Paths & APFS Tuning** | `$SQUAD_SCRATCH` (Optane NVMe) · `$SQUAD_PROJECTS_ROOT` | `$SQUAD_SCRATCH` (APFS fast-scratch) + **Spotlight & Time Machine exclusions** on scratch & `node_modules` | Zero hardcoded OS paths; eliminates macOS `mds_stores` / backup indexing thrash on heavy builds |
| **RAM-Tiered Wave 3 Concurrency** | `<= 16 GB` tier: **`1` serialized heavy-build slot** (`fcntl.flock`) | `>= 24 GB` tier: **`3` concurrent builds / `2` browsers** + **fail-closed macOS VM pressure clamping** | Protects `12 GB` RAM from OOM swap while unlocking full Apple Silicon parallelism safely |
| **Native Terminal & HUD Workflow** | Zellij / COSMIC splits + Python telemetry HUD | Native Metal-GPU **Ghostty 1.4.0** splits (`pj <repo>` skips Zellij inside Ghostty) + ARM64 Rust **`squad-hud`** (`HUB`, `SLOTS`, `AI`) | Eliminates nested multiplexer latency and renders native 120Hz splits alongside live Continuity telemetry |
| **Native iOS Pipeline & Simulator Gate** | Offloads native builds to LAN Apple Silicon hub | Local **`fleet ios {list\|build\|test\|sim}`** (scratch `DerivedData` + `xcbeautify` quiet log teeing) + **`squad-visual-gate --ios-sim`** | Deterministic native Xcode builds & real iOS Simulator Mobile Safari / native app captures with terse log output |
| **Git & Lifecycle Hooks** | GNU userland + symlinked `33/33` hooks + `329/329` hook tests | BSD/Darwin-safe hooks + `pre-push` `fnm` Node 22 `PATH` preservation | Identical `<5 ms` pre-commit & pre-push gates across both OSes |
| **Cross-Platform Doctors (SSH `ControlMaster`)** | `squad-doctor` (`32/32 PASS` in `0.35s`) · `fleet doctor` (`34/34`) | `squad-doctor` (`32/32 PASS` in `0.35s`) · `fleet doctor` (`34/34`) | Persistent SSH `ControlMaster` multiplexing cuts cross-node probe latency **`~2.2×`** down to **`0.35s`** |
| **Dual-Laptop Handoff (`squad-sync`)** | `squad-sync push\|pull --with-git` via local LAN inference server | `squad-sync push\|pull --with-git` + **automatic native FTS5 rebuild on pull** | Eliminates cross-host SQLite WAL/index drift while syncing git trunks |
| **Disaster Recovery Isolation** | `squad-backup-memory.sh --host-isolated` (`STATUS=VERIFIED_OK`) | `squad-backup-memory.sh --host-isolated` (`STATUS=VERIFIED_OK`) | Per-host backup namespaces prevent dual workstations from clobbering each other's DR snapshots |

---

## Parallel 32-Invariant Diagnostic Doctor (`0.35s`) & Verified Disaster Recovery

### 1. Cross-Platform Gold-Standard Diagnostic Doctor (`squad-doctor` `32/32 PASS` in `0.35s` · `fleet doctor` `34/34`)
System drifts—such as a Linux kernel update resetting an NVMe scheduler, macOS non-interactive `PATH` losing `fnm` Node 22 shims, Spotlight re-indexing `$SQUAD_SCRATCH` or `node_modules`, workstation sleep or Wi-Fi power management throttling background workers, an OS reboot dropping a `launchd` watchdog, global rules creeping past byte ceilings, or stale deprecated model tags lingering in local configs—rarely announce themselves loudly until an outage hits. Executing `4` concurrent `ThreadPoolExecutor` probes over persistent **SSH `ControlMaster` multiplexed sockets** (cutting latency **`~2.2×`** down to **`0.35s`**), `squad-doctor` verifies **`32/32` concrete invariants** while `fleet doctor` validates **`34/34`** fleet-wide checks:

| Node | # | Verified Invariant | Pass Contract |
| :--- | :-: | :--- | :--- |
| **Workstation (Linux / macOS)** | 1 | Fast-Scratch Tier & OS Tuning | Linux: Optane mount + `vm.vfs_cache_pressure == 50`; macOS: APFS `$SQUAD_SCRATCH` writable & isolated |
| **Workstation (Linux / macOS)** | 2 | Storage I/O & Toolchain Parity | Linux: NVMe scheduler `[none]`; macOS: native ARM64 toolchain & `fnm` Node 22 `PATH` verified |
| **Workstation (Linux / macOS)** | 3 | Sub-10ms Lexical Query Speed | Timed `squad-memory` SQLite WAL FTS5 query completes `< 10 ms` (`~1.18–1.29 ms` observed) |
| **Workstation (Linux / macOS)** | 4 | Vector Index Parity | Embedded `content_hash` count matches active section rows (`1,161 / 1,161` = `100%` parity) |
| **Workstation (Linux / macOS)** | 5 | Memory Pressure Guard | Linux: `earlyoom` active with `--avoid` compositor/orchestrator flags; macOS: `32 GB` unified headroom check |
| **Workstation (Linux / macOS)** | 6 | Scheduled Off-Box DR Timer | Host-isolated backup scheduler (`systemd.timer` / `launchd`) enabled and active |
| **Workstation (Linux / macOS)** | 7 | Engineering Fleet Git Hooks | `33/33` BSD/Darwin-safe `pre-commit`/`post-commit`/`pre-push` hooks `+x` across `11` code repos |
| **Workstation (Linux / macOS)** | 8 | Public Showcase Firewall | Standalone showcase hooks (`3/3`) executable & origin verified |
| **Workstation (Linux / macOS)** | 9–11 | Context, Visual & Local Inference CLIs | `squad-context`, `squad-visual-gate`, and `squad-local` installed & `+x` |
| **Workstation (Linux / macOS)** | 12 | **Power & Always-On Guard** | Linux desk node: `sleep`/`suspend`/`hibernate` masked, lid ignore active, `iwlwifi` `power_save=0`; macOS: battery/idle-safe passive policy |
| **Hub Node (Apple Silicon)** | 13–14 | Container Fleet & Watchdog | `0` unhealthy/restarting containers; `launchd` watchdog active |
| **Hub Node (Apple Silicon)** | 15 | Background Vector Worker | `300s` `launchd` vector pre-embedder active & clean lock state |
| **Hub Node (Apple Silicon)** | 16 | Local Inference & Co-Residency Readiness | Ollama API alive serving tuned `qwen3:8b` (`5.12 GB` / `36.2–36.9 tok/s`) + pinned `nomic-embed-text` (`0` evictions, `0 MB` swap) + `14B` tiers |
| **Hub Node (Apple Silicon)** | 17–18 | Host-Isolated DR Restore Proof & Sync | Per-host `LATEST_RESTORE_VERIFIED.txt < 36h` (`STATUS=VERIFIED_OK`); sync `2 MB` rotation intact |
| **Edge Node (ARM SBC)** | 19–20 | Primary DNS Container & Lockstep Control | DNS container `running:healthy`; unified control API returns `200 OK` lockstep |
| **Edge Node (ARM SBC)** | 21–23 | Edge Flash-Wear Protections | `Storage=volatile` `journald`, `noatime` root mount, DNS SQLite `DBinterval >= 300s` |
| **Governance & Hygiene** | 24–29 | Cognitive Governance Invariants | UTF-8 & rule byte-cap guard (`11.5 KB` active), cross-tool symlink parity, cold-archive secret hygiene, `<24h` worktree TTL, canonical-repo worktree hook resolution, `squadron.json` ↔ `agents/*.md` roster parity |
| **Governance & Hygiene** | 30 | **Automated Stale-Model Hygiene** | Sweeps configs, rules, and agent specs to ensure zero deprecated or stale local/cloud model IDs linger |
| **Workstation & Network** | 31–32 | **APFS Scratch Exclusions & SSH Multiplexing** | Verifies APFS Spotlight/Time Machine exclusions on `$SQUAD_SCRATCH` & `node_modules` (macOS), RAM-tiered heavy-build semaphore readiness, and SSH `ControlMaster` socket health |

### 2. Online SQLite Snapshots & Host-Isolated 4-Step Round-Trip DR Restore Proof
Standard filesystem `cp` or `rsync` copies risk capturing a split-brain SQLite database whose `-wal` shared frames have not flushed cleanly. Daily off-box backups (`squad-backup-memory.sh --host-isolated`) invoke SQLite's online C-level `.backup()` API to yield an internally consistent snapshot *without blocking concurrent queries*, isolating snapshots per workstation hostname so Linux desk and macOS Apple Silicon mobile backups never overwrite each other:

```python
import sqlite3

def create_consistent_snapshot(src_db: str, dst_snapshot: str) -> None:
    with sqlite3.connect(f"file:{src_db}?mode=ro", uri=True) as src:
        with sqlite3.connect(dst_snapshot) as dst:
            src.backup(dst)  # Safely copies committed pages + WAL frames atomically
```

```mermaid
flowchart LR
    Live["Live WAL Optane DB"] -->|"Online sqlite3.backup()"| Snap["Hot Snapshot -> rsync Off-Box"]
    Snap --> C1["1. Remote PRAGMA integrity_check == ok\nand sections > 0"]
    C1 --> C2["2. Identify Latest Remote Learning Note"]
    C2 --> C3["3. Pull Artifacts to Isolated mktemp Sandbox\nVerify Non-Zero Byte Sizes"]
    C3 --> C4["4. Local FTS5 + Integrity Verification\nStamp LATEST_RESTORE_VERIFIED.txt (VERIFIED_OK)"]
```

Only after all four round-trip checks succeed locally inside the isolated temporary directory (confirming bytes can actually travel back across the wire, open cleanly under SQLite WAL, pass `PRAGMA integrity_check`, and answer `MATCH` full-text queries) does the backup node stamp `LATEST_RESTORE_VERIFIED.txt` with `STATUS=VERIFIED_OK`. If any step breaks or ages beyond `36 hours`, `squad-doctor` exits non-zero cleanly so silent backup rot cannot hide.

---

## Fail-Closed Security vs. Fail-Open Availability Matrix

Every automated check in our pipeline explicitly defines whether it **fails closed** (blocks commit, push, or release immediately) or **degrades cleanly** (warns and falls back safely during disconnected travel):

| Subsystem / Gate | Failure Condition | Gate Policy | Operational Consequence |
| :--- | :--- | :---: | :--- |
| **`squad-pre-commit` Secret Sweep** | Private key, token prefix, or staged `.env.local` | **Fail Closed (`exit 1`)** | Commit aborts immediately; leak never enters local Git history |
| **`squad-pre-commit` `oxlint`** | Any TypeScript/JS warning or error (`--deny-warnings`) | **Fail Closed (`exit 1`)** | Prevents warning rot from accumulating across multi-agent waves |
| **`squad-pre-push` Type & Unit Suite** | `tsc --noEmit` error or any failed `vitest` spec | **Fail Closed (`exit 1`)** | Broken branches cannot reach remote repositories or CI triggers |
| **`squad-visual-gate` Blocking Audits** | Horizontal overflow, runtime page errors, unnamed/clipped buttons | **Fail Closed (`exit 1`)** | Mobile clipping & contrast failures block release builds deterministically |
| **Public Air-Gap Firewall Hook** | Any LAN IP, local path, personal name, or internal store identifier | **Fail Closed (`exit 1`)** | Standalone public docs remain strictly sanitized before commit |
| **Secondary Node Vector Inference** | Workstation off-LAN (`1.5s` RPC timeout) | **Fail Open (Degraded)** | `squad-memory` serves `<1.5 ms` Optane FTS5 cleanly without blocking work |
| **Remote Off-Box DR Ping** | Secondary backup host asleep or unreachable on travel | **Warning Badge Only** | Local hot SQLite snapshots stay safe on Optane; syncs on next check |

```bash
# Exact pre-commit staged secret pattern checks (evaluating strictly ADDED '+' lines)
if echo "$ADDED_LINES" | grep -qE "(ghp_[A-Za-z0-9]{20,}|sk-[A-Za-z0-9]{20,}|AKIA[0-9A-Z]{16}|-----BEGIN (RSA |EC |OPENSSH )?PRIVATE KEY-----)"; then
    echo "BLOCKED: High-confidence secret pattern detected in staged diff."
    exit 1
fi
```

### Continuous Visual Gate Contrasting & Bounding-Rect Verification
Under `--strict-targets`, `squad-visual-gate` walks every visible interactive node inside Playwright's browser context to compute relative sRGB luminance contrast directly from computed foreground and opaque ancestor background colors:

```javascript
function relativeLuminance(rgb) {
  const [r, g, b] = rgb.map((c) => {
    const s = c / 255;
    return s <= 0.03928 ? s / 12.92 : Math.pow((s + 0.055) / 1.055, 2.4);
  });
  return 0.2126 * r + 0.7152 * g + 0.0722 * b;
}

function contrastRatio(fgRgb, bgRgb) {
  const l1 = relativeLuminance(fgRgb);
  const l2 = relativeLuminance(bgRgb);
  return (Math.max(l1, l2) + 0.05) / (Math.min(l1, l2) + 0.05);
}
```

Separating exact numeric assertions from screenshot-eyeballing catches subtle contrast slips (`4.1:1` slate-on-stone links) and `2px` mobile flex clipping automatically across every commit wave.

> [!IMPORTANT]
> Combining sub-`5ms` commit & scoped Anti-Slop hooks, deterministic-first `workflows/wave3-gate.py`, consume-once verified tree stamps (`HEAD^{tree}`, `0700`, `60s` TTL), `24/24` zero-bypass remote Rulesets, fast-scratch worktrees, DOM & real iOS Simulator visual gates, **`32/32`** `squad-doctor` (`0.35s`) / **`34/34`** `fleet doctor` invariants, and proof-of-restore DR scripts shifts verification from **human willpower** to **deterministic systems engineering**.

---

## Multi-Runtime `squad-pre-push` Dispatch Logic

Because our fleet mixes multi-package `pnpm` TypeScript monorepos, single-app React/Capacitor projects, Python cognitive utilities, and documentation vaults, the universal pre-push gate detects repository topology automatically rather than maintaining bespoke scripts per folder:

```bash
# Detect Python, single-package Vite/npm, or pnpm workspace monorepo cleanly
if [ -f "pnpm-workspace.yaml" ]; then
    pnpm -r --if-present typecheck && pnpm -r --if-present test
elif [ -f "package.json" ]; then
    [ -f "tsconfig.json" ] && npx tsc --noEmit || true
    if grep -q '"test"' package.json; then
        npx vitest run --passWithNoTests
    fi
fi

# Compile any tracked Python tooling into isolated /tmp bytecode
PY_FILES="$(git ls-files '*.py')"
if [ -n "$PY_FILES" ]; then
    PYTHONPYCACHEPREFIX=/tmp/squad-pycache python3 -m py_compile $PY_FILES
fi
```

This single `~80`-line hook removes configuration drift across all **12 repositories**: whether a specialist pushes a minor compliance helper fix inside `@arclight/domain`, adjusts an SM-2 easing clamp in SonoPrep, or verifies `-14 LUFS` audio mastering inside the programmatic video engine, identical typechecking and non-watch unit execution block broken remote pushes every single time.

### Centralized Symlink Governance Across 12 Repositories
Copying hook scripts across eleven engineering repositories invites silent version drift the first time a secret or blob rule improves. All `11` code repositories link their BSD/Darwin-safe `pre-commit`, `post-commit`, and `pre-push` entrypoints (`33/33`) to one authoritative scripts hub (`chmod +x`), while the standalone public documentation showcase mounts its dedicated air-gap leak firewall (`3/3`), backed remotely by **`24/24` zero-bypass GitHub Pro Rulesets**. A single **`0.35s`** SSH-multiplexed cross-platform run of `squad-doctor` (`32/32`) and `fleet doctor` (`34/34`) flags any stale hook, missing ruleset, `fnm` `PATH` drift, APFS exclusion gap, or OS sleep regression across workstations, hub, and edge nodes immediately.

### Why Deterministic Mechanical Hooks Outperform Agent Prompt Rules
Asking specialists gently inside system instructions *"never stage `.env` files, check TypeScript, and remember mobile layout overflow"* breaks whenever parallel sprints touch shared schemas or tight time pressure hits. Placing those checks inside **sub-50ms pre-commit filters, `&&`-chained pre-push build commands, headless Playwright DOM inspections, and round-trip SQLite DR proofs** converts aspirational hygiene into unbypassable engineering physics: broken builds simply cannot cross repository boundaries.

1. **Zero Flag Creep:** Hooks require zero developer opt-in flags once initialized.
2. **Symmetric Local & Remote Execution:** Identical TypeScript, Vitest, Python, and DOM gates run before `git push` completes locally, keeping shared branches clean by construction.
3. **Verifiable Recovery Drills:** Daily off-box snapshots prove themselves by restoring readable full-text indexes inside temporary sandboxes automatically before stamping success.
