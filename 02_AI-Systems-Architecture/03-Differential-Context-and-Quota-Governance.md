---
title: Differential Context & Quota Governance
description: Deterministic <=2,000-token differential context compilation, auto-refreshing local-excluded SYMBOL_MAP.md, smart CLI default-model wrapper (0.55x), RAM-tiered build semaphores, ARM64 Rust squad-hud Continuity strip & 60s live /usage JSON anchoring, Zero-Flash & 30% quota governance, and verified ~20x production token reduction.
tags:
  - ai-architecture
  - context-engineering
  - token-budgets
  - telemetry
  - model-routing
  - fan-out
updated: 2026-12-01
---

# 03 · Differential Context & Quota Governance

Even with sub-millisecond memory retrieval, multi-agent pipelines waste huge token budgets and suffer accuracy regressions if the Mission Controller pastes raw 600-line source files and multi-turn conversation logs into every subagent call. Bloated prompts push parallel waves against provider rate ceilings prematurely while burying the exact 20 lines of code that actually need work.

Hathcock Labs enforces lean dispatches, safety-locked model routing, and real-time quota visibility mechanically via two tools: our **Differential Context Compiler (`squad-context`)** and our **Dual-Window Telemetry HUD (`squad-live-telemetry`)**.

---

## 1. The `<= 2,000`-Token Differential Context Compiler

Every subagent invocation compiles deterministically under a strict **`MAX_TOKENS = 2000`** budget (conservatively estimated via `math.ceil(len(text) / 3.8)`).

### Five-Part Structure of a Compiled Subagent Dispatch
```markdown
### Subagent Mission Dispatch — `Vault`
- **Recommended Model:** `pro [MANDATORY]` — *Vault security rules / atomic transaction guardrail*
- **Workspace:** `<repo_root>`

#### 1. Task Brief & Acceptance Criteria
Enforce CLIENT_VIEWER exclusion on radio channels and prevent draft invoice reads.

**Acceptance Criteria:**
- Reject CLIENT_VIEWER in RadioChannelSchema.superRefine and firestore.rules
- Preserve existing tenant isolation tests and log completion via squad-memory append

**Scoped Targets:**
- firestore.rules (612 lines)
- packages/domain/src/schemas/radio.ts (248 lines)

#### 2. Structural Repo Map
- `packages/domain` (`@arclight/domain`): Zod schemas & shared enums ...

#### 3. Squadron Memory & Blackboard State Diff
- Latest Handoff: [2026-11-15 18:50] — Agent: Chronos ...
- **[Client Viewer Isolation Verification]** (2026-11-15): Multi-layer filter blocks...

#### 4. Targeted Symbol Slices (`<=35` lines/symbol)
#### [radio.ts#L36-L70] — `RadioChannelSchema`
```ts
export const RadioChannelSchema = z.object({ ... })
```
<!-- squad-context: 642/2000 est. tokens | model=pro [MANDATORY] -->
```

Notice what is **missing**: zero 600-line raw files, zero multi-turn conversational history, and zero unrelated workspace listings—yet `Vault` receives exact routing rationale, line-counted targets, repo structure, latest blackboard diff, memory context, and exact symbol lines in **`642` tokens**.

### AST-Heuristic Symbol Slicing (`<= 35` Lines)
Instead of reading whole source files into prompts, `extract_symbol_snippet` resolves explicit `file:symbol` paths, candidate target files, or scoped `ripgrep` fallbacks (excluding `node_modules`, `.git`, `dist`, `build`, and lockfiles). Once it matches a declaration line:

```python
def_pat = re.compile(
    rf"^\s*(?:export\s+)?(?:default\s+)?(?:async\s+)?"
    rf"(?:def|class|function|const|let|var|interface|type|enum|fn|pub\s+fn|struct)\s+{esc}\b"
)
top_decl = re.compile(r"^(?:def |class |export (?:default )?(?:async )?(?:function|class|interface|type) )")
```

It captures up to **`35` lines**, stops early the moment an unrelated top-level declaration begins, trims blank tail lines, and formats an exact line-ranged slice (`file#Lstart-Lend`).

### Eight-Step Progressive Trimming Ladder
When complex dispatches combine multiple symbol slices, memory snippets, repo maps, and git diffs exceeding `2,000` tokens, `build_context()` never arbitrarily chops off acceptance criteria. Instead, it iterates cleanly through **8 deterministic trim profiles**, shedding lower-priority context while protecting the core mission brief:

| Trim Step | Repo Map | Memory Snippets | Max Symbols | Lines / Symbol | Git Diff Hunks |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **0 (Full)** | `16` lines | Top `2` + Diff | `6` | `35` | `36` hunk lines |
| **1** | `16` lines | Top `2` + Diff | `5` | `28` | `16` hunk lines |
| **2** | `7` lines | Top `2` + Diff | `4` | `22` | `0` (`--stat` only) |
| **3** | `7` lines | Top `1` + Diff | `3` | `16` | Disabled |
| **4** | `7` lines | Top `1` + Diff | `2` | `12` | Disabled |
| **5** | `7` lines | Diff Only | `1` | `10` | Disabled |
| **6** | Disabled | Diff Only | `0` | `0` | Disabled |
| **7** | Disabled | Disabled | `0` | `0` | Disabled |

### Anti-Dump Static Validation & JSONL Audit Trail
Running `squad-context validate` acts as an automated pre-dispatch firewall exiting `1` on four explicit violations:
1. **`EMPTY_PROMPT`:** Empty payload.
2. **`TOKEN_BUDGET_EXCEEDED`:** Estimated tokens strictly `> 2,000`.
3. **`RAW_FILE_DUMP_DETECTED`:** Detects **both** fenced code blocks AND unfenced raw code blocks exceeding **`80` contiguous code lines** (scanned via line-start heuristics matching `import`, `export`, `const`, `def`, `class`, control flow, and block braces).
4. **`UNPRUNED_CHAT_LOG_DETECTED`:** Rejects raw multi-turn transcript markers (`User:` / `Assistant:` `>= 4`, `[Message] timestamp=` `>= 3`, or `"role":` JSON turns `>= 4`) instead of concise 2-line state diffs.

Every validation appends an atomic `fcntl.flock`-guarded record into `dispatch_audit.jsonl`:

```json
{"timestamp": "2026-11-17T08:05:12Z", "agent": "Vault", "recommended_model": "pro [MANDATORY]", "chars": 2438, "est_tokens": 642, "max_code_lines": 34, "chat_markers": 0, "passed": true, "violations": []}
```

Engineers inspect fleet compliance rates, max/average prompt tokens, and blocked violations directly via `squad-context stats`.

### Catching Unfenced Code Dumps & Raw Transcript Loops
Polite instructions telling an orchestrator *"never paste whole files"* break silently whenever an agent pastes raw code *without* Markdown triple-backtick fences, or embeds serialized JSON chat transcripts inside prose. The validator closes both loopholes heuristically:

```python
_CODE_LINE_RE = re.compile(
    r"^\s*(?:import |from |export |const |let |var |function |async |def |class |"
    r"return |if\s*\(|for\s*\(|while\s*\(|try\s*\{|catch\s*\(|switch\s*\(|"
    r"interface |type |enum |public |private |protected |fn |pub fn |struct |"
    r"//|/\*|\*/|@[A-Za-z_]|[\}\]]+;?\s*$)"
)

def detect_code_dumps(prompt_text: str) -> tuple[int, list[str]]:
    in_fence, fence_len, unfenced_run, max_block = False, 0, 0, 0
    for line in prompt_text.splitlines():
        if line.strip().startswith("```"):
            if in_fence:
                max_block = max(max_block, fence_len)
                in_fence, fence_len = False, 0
            else:
                in_fence, fence_len, unfenced_run = True, 0, 0
        elif in_fence:
            fence_len += 1
        elif _CODE_LINE_RE.match(line):
            unfenced_run += 1
            max_block = max(max_block, unfenced_run)
        elif not line.strip() and unfenced_run > 0:
            unfenced_run += 1  # Keep contiguous across single blank formatting lines
        else:
            unfenced_run = 0
    return max_block, (["RAW_FILE_DUMP_DETECTED"] if max_block > 80 else [])
```

### Worked Progressive Trim Convergence (`3,410 -> 1,690` Tokens)
Consider dispatching `Apex` to lock down a Cloud Function billing webhook using `6` symbol slices, top `2` memory snippets, a `16`-line repo map, and an active `36`-line `git diff` hunk:

| Attempt | Active Trim Profile | Est. Payload | Decision | What Got Shed First |
| :---: | :--- | :---: | :---: | :--- |
| **1** | **Step 0** (`6` syms × `35L`, `36L` diff, `16L` map) | `3,410` tokens | Too heavy | Nothing dropped yet; `3,410 > 2,000` triggers Step 1 |
| **2** | **Step 1** (`5` syms × `28L`, `16L` diff, `16L` map) | `2,645` tokens | Too heavy | Lowest-priority `6th` symbol & trailing diff context |
| **3** | **Step 2** (`4` syms × `22L`, `--stat` diff, `7L` map) | `2,085` tokens | Near cap | Full hunk replaced with file line-change `--stat` |
| **4** | **Step 3** (`3` syms × `16L`, Top `1` memory, `7L` map) | **`1,690` tokens** | **`PASS`** | **Task brief, criteria, targets & top 3 symbols 100% intact** |

Even on a tight multi-file patch, critical acceptance criteria (`Section 1`) and targeted line ranges (`file#Lstart-Lend`) are **never truncated**—only secondary surrounding context steps back cleanly.

### 18-Upgrade Static Prompt Tax Reduction (`21.0 KB` → `11.5 KB` Rules · `4 → 1` MCP Prune)
Subagent dispatch budgets mean nothing if every turn pays a massive static system-prompt tax or silently truncates rules on session boot. Many agentic runtimes enforce a hard per-file rule injection cap (`< 24 KB`), and every always-mounted MCP server schema injects thousands of tool-definition tokens on every turn—even when unused.

Through an **18-upgrade Engineering ROI & Context Efficiency overhaul**, Hathcock Labs stripped static per-turn overhead down to deterministic minimums:
- **Global Constitution Cut (`21.0 KB` → `11.5 KB`, `-45.6%`):** Compacted global rules cleanly below half the `<24 KB` ceiling (down from `40.7 KB` initially, then `21.0 KB` → **`11.5 KB`**), leaving zero risk of silent boot truncation and recovering thousands of cached tokens on every specialist turn.
- **Compact Roster Table (`-82.6%`) & Single-Source Registry (`squadron.json` → `agents/*.md`):** Compressed the 18-agent routing table by **`-82.6%`** while generating all 18 natively discovered `agents/*.md` specs from one canonical manifest (`fleet sync-roster`), eliminating 4-way configuration drift.
- **Progressive-Disclosure Skill Splits & `<= 3.5 KB` Active Blackboard Cap:** Split dense specialist runbooks into compact core `SKILL.md` entrypoints with on-demand reference sheets, and tightened the active rolling blackboard from `8` entries down to a strict **`<= 3.5 KB` (`6`-entry) cap** backed by lossless Optane FTS5/vector archives (`<1.5 ms` recall).
- **Global MCP Prune (`4 → 1`):** Pruned globally injected MCP servers from **`4` down to `1`**, closing tool-hook bypass paths where generic filesystem/shell MCP tools sidestepped `PreToolUse` guards, and moved heavy browser automation MCP into an **on-demand disabled plugin** enabled strictly during browser verification passes.

### Deterministic Runtime Guardrails (`hooks.json` · `329/329` Lifecycle Hook Tests) & Quiet CLI Output
Advisory prompt rules fail under sprint fatigue or parallel fan-out. Every critical runtime boundary executes deterministically via native lifecycle hooks (**`hooks.json`**), verified by **`329/329` automated lifecycle hook tests** running in compact 1-line summary output at sub-30ms overhead:

| Lifecycle Hook / Guardrail | Enforced Runtime Invariant | Failure Mode Eliminated |
| :--- | :--- | :--- |
| **`SessionStart` Hygiene** | Verifies global rule file byte ceiling (`11.5 KB`), active blackboard budget (`<= 3.5 KB`), and flags stale worktrees exceeding `<24h` TTL. | Silent boot truncation, prompt tax drift & forgotten worktrees. |
| **`PreToolUse` Auto-Clamping Code Read Guard** | Intercepts unbounded source reads **`> 400` lines** and auto-clamps them to a **`350`-line window**, nudging specialists toward `<100 ms` workspace-sharded `<= 4 KB` auto-refreshing local-excluded `.agents/SYMBOL_MAP.md` maps across private repos. | Single giant file reads blowing subagent context budgets. |
| **`PreToolUse` Quiet CLI & Package/Test Normalization** | Normalizes single-command test invocations (`vitest`, `playwright`) to terse **`--reporter=dot` / `--reporter=line`** and automatically appends **`--no-audit --no-fund --loglevel=error`** onto bare `npm install` / `npm ci` calls. | Verbose passing test logs and npm advisory banners flooding model context with noise. |
| **`PreToolUse` (Isolation, Shell & Write Air-Gap)** | Blocks cross-project contamination, destructive shell commands & force-pushes, and runs write-time Tier-D 5-Category Air-Gap leak scans on public repos. | Cross-repo bleed, destructive trunk resets & public leaks pre-write. |
| **`PreToolUse` + `PostToolUse` (RAM-Tiered Heavy-Build Semaphore)** | Acquires a kernel **`fcntl.flock`** slot semaphore (`15m` auto-TTL, released on `PostToolUse`): **`<= 16 GB`** workstations serialize heavy builds (`vite build`, Playwright, Metro) at **`1` slot**, while **`>= 24 GB`** Apple Silicon workstations unlock **`3` concurrent builds / `2` browsers** with fail-closed macOS VM pressure clamping. | Concurrent bundler/browser swap thrash on `12 GB` RAM without artificially throttling `32 GB` Apple Silicon hardware. |
| **`PreToolUse` (`invoke_subagent`)** | Enforces `<= 2,000`-token / `<= 80`-line anti-dump ceilings, **Zero-Flash & `30%` quota governance** (unconditional `flash` → `inherit` rewrite + `flash_lite` hard-deny on coding/engineering/safety specialists), and mandatory safety-tier floors. | Prompt bloat, `1.00x` `flash` cost mirage & accidental downgrade of critical audits. |
| **`PostToolUse` Opportunistic Flight Deck Quota Refresh** | Refreshes the Flight Deck quota telemetry cache at most once every **`60s`** opportunistically during active tool executions. | Stale mobile HUD quota gauges without spawning any background polling daemon. |
| **`Pre-Commit`, `Pre-Push` & `0600` Log-Teed Fleet Output** | Runs scoped Anti-Slop pre-commit gates, consume-once verified tree stamps (**`HEAD^{tree}`**, `0700`, `60s` TTL), and **`0600` log-teed compact CLI output** for `fleet wt` worktree/land flows (printing concise status on success and dumping the last **`40` lines** on failure). | Placeholder slop, double test execution, forged skip flags & noisy multi-hundred-line terminal dumps. |

### Parallel Fan-Out Workflow Runner (`workflows/squad-fanout.py`)
Spawning `4–9` independent specialists individually through sequential parent turns forces the orchestrator to re-read its growing conversation prefix `N` times—burning `N×` cached input tokens and adding `N` extra wakeup cycles. Whenever a mission dispatches **`>= 3` independent specialists** (multi-repo sweeps, Tier A/B/C/D release audits, or parallel checks), the orchestrator routes execution through our reusable **`workflows/squad-fanout.py`** runner under `run_workflow`:

- **Single Orchestrator Wakeup (`1` Turn Instead of `N`):** Dispatches all independent specialist payloads concurrently and collects their structured results into one consolidated handoff, waking the parent coordinator **once** after the entire wave settles.
- **Trusted-Root Path Allowlisting:** Validates every manifest, context file, and workspace target strictly against canonical trusted roots before spawning child workers—blocking path-traversal or arbitrary-directory dispatch payloads.
- **Fail-Closed Dispatch-Policy Enforcement:** Evaluates the exact same anti-dump token bounds, Zero-Flash rewrite rules, `flash_lite` coding/safety hard-denies, and mandatory frontier safety locks inside the workflow runner itself—failing closed before any worker starts if a dispatch specification violates policy.

---

## 2. Dynamic Task-Tier Routing, Zero-Flash & `30%` Quota Governance

Throwing deep frontier reasoning at `git status` or spacing adjustments wastes quota; routing database rules, statutory vetoes, or clinical fact-checking through lightweight models invites dangerous regressions. Even subtler: transcript audits revealed a **`1.00x` cost mirage** where invoking the abstract `flash` subagent enum actually resolved to `1.00x`-billed `Gemini 4 Hydrogen (tiered-high)`—paying full frontier quota without gaining `inherit` (`0.55x` Neon Medium) efficiency.

`recommend_model()`, `PreToolUse` (`invoke_subagent`), `workflows/squad-fanout.py`, and explicit `/swarm` orchestration now enforce **Zero-Flash & `30%` Quota Governance** deterministically across our **27-model dual-pool catalog**:
- **Unconditional `flash` → `inherit` Rewrite:** Every `flash` subagent request is mechanically rewritten to `inherit` (`0.55x` parent tier), permanently eliminating the `1.00x` cost mirage.
- **Smart CLI Default-Model Wrapper (`0.55x` Default + Transparent Passthrough):** Interactive CLI launches route through a lightweight wrapper pinning **`gemini-4-neon-medium` (`0.55x`)** as the baseline coordinator tier while preserving explicit **`--model`** overrides and transparent subcommand passthrough—preventing accidental `1.00x` frontier burn on routine sessions without restricting manual escalation.
- **Hard-Deny `flash_lite` on All Coding, Engineering & Safety Specialists:** `flash_lite` (`0.08x`) is hard-denied across every coding, engineering, and safety-critical specialist so cheap models can never corrupt production diffs or verification passes.
- **Proactive `30%` Automatic Quota Downgrade Trigger:** Lowered the automatic quota-preservation trigger from `15%` remaining to **`30%` remaining**—shifting non-mandatory sweeps smoothly onto lower-cost tiers or local Apple Silicon inference well before hitting burst ceilings.

```mermaid
flowchart TD
    Req["Dispatch Inputs\nAgent · Task · Criteria · Files · Symbols"] --> ZeroFlash{"Zero-Flash Policy\nflash or flash_lite?"}
    ZeroFlash -->|"flash requested"| Rewrite["Auto-Rewrite flash -> inherit (0.55x)\nEliminates 1.00x Cost Mirage"]
    ZeroFlash -->|"flash_lite on coding/eng/safety"| Deny["FAIL CLOSED (Hard Deny)\nBlocked by PreToolUse & squad-fanout.py"]
    ZeroFlash -->|"Clean Tier"| Mand{"Safety-Critical\nDomain Match?"}
    Rewrite --> Mand
    Mand -->|"Echo / Scout / Sentinel / Synapse / Scribe"| Neon["inherit (Coordinator Tier)\nor /swarm: gemini-4-neon-xhigh (1.00x)"]
    Mand -->|"Vault / Apex / Nexus / Cipher (Code & Rules)"| Lock["pro [MANDATORY] (Hydrogen tiered-xhigh)\n+ Neon xhigh / Pool 2 Release Audit"]
    Mand -->|"No"| Quota{"5h Quota <= 30%?\n(Auto-Downgrade Trigger)"}
    Quota -->|"Yes"| Low["inherit (0.55x) / /swarm: G4-low (0.35x)\nor Local Apple Silicon Offload (0 Cloud Tok)"]
    Quota -->|"No"| Arch{"Architectural Complexity Trigger?"}
    Arch -->|"Yes (Design System, Kernel, CSG, Packaging, RFC)"| Pro["pro (1.0x — Gemini 4 Hydrogen tiered-xhigh)\nHigh-Velocity Deep Coding"]
    Arch -->|"No"| Inh["inherit (0.55x Default)\nRoutine Execution & Clean Sweeps"]
```

### Programmatic Routing Triggers Across All Specialists

| Specialist / Rule | Mandatory / Deep-Tier (`1.0x`) Triggers | Fast / Lightweight Bypass |
| :--- | :--- | :--- |
| **`Echo`** *(Mandatory)* | **`inherit` (Neon High) / `pro [MANDATORY]`** + `/swarm: gemini-4-neon-xhigh` (selective Pool 2 on Tier A1 clinical gates) unless pure JSON formatting | Syntax-only JSON prettification |
| **`Cipher`** *(Mandatory)* | **`pro [MANDATORY]`** on `payroll`, `invoice`, `overtime`, `flsa`, `pa act`, `tax`, `qbo`, `gl`, `journal`, `sla`, `arbitrage` + `inherit`/`gemini-4-neon-xhigh` verification | Routine non-financial formatting (`inherit`, `0.55x`; `flash_lite` hard-denied) |
| **`Vault`** *(Mandatory)* | **`pro [MANDATORY]`** on `firestore.rules`, `security`, `permission`, `auth`, `iam`, `transaction`, `atomic`, `rollback`, `batch`, `composite cost` + `gemini-4-neon-xhigh` audit | Mock seed JSON or routine field stubs |
| **`Apex`** *(Mandatory)* | **`pro [MANDATORY]`** on `auth`, `crypto`, `hmac`, `signature`, `webhook`, `idempoten`, `jwt`, `oauth`, `kms`, `wiretap` + `gemini-4-neon-xhigh` auth audit | Routine status/env endpoint boilerplate |
| **`Nexus`** *(Mandatory)* | **`pro [MANDATORY]`** on `race`, `sync`, `clobber`, `merge`, `hydration`, `indexeddb`, `offline`, `conflict`, `multi-device`, `onsnapshot`, `outbox` | Basic listener shape audit |
| **`Scout`** *(Mandatory)* | **`inherit` (Neon High) [MANDATORY]** + `/swarm: gemini-4-neon-xhigh` for primary statutes, RFCs, and `Muse` adversarial audits | Quick version or syntax lookup |
| **`Sentinel`** *(Mandatory)* | **`inherit` (Neon High) [MANDATORY]** + `/swarm: gemini-4-neon-xhigh` on IAM, KMS, App Attest, data lifecycles, and air-gap boundaries (selective Pool 2 `claude-opus-5-5-high` on Tier A1/A2/D gates) | Regex secret sweeps, `0600` & `dist/` scans |
| **Architectural & Publication Triggers** | `Aegis` (`circular`, `refactor`, `react 19 compiler`), `Prism` (`design system`, `shader`; selective Pool 2 `claude-sonnet-5-5-high` for flagship UI overhauls), `Forge` (`manualchunks`, `rollup`, `100dvh`, `expo`, `capacitor`), `Beacon` (`ndef`, `lookahead`, `man-down`, `ptt`, `wedge`), `Torque` (`kernel`, `sysctl`, `udev`, `deadlock`), `Vanguard` (`scanner burst`, `partition`; cross-model `@verifier`), `Synapse` (`inherit` Neon High for evidentiary AI/telemetry), `Scribe` (`inherit` Neon High for public architecture docs), `Vulcan` (`csg`, `cantilever`, `pause-at-layer`) | Standard component edits, lint fixes, tests, commits |

### 27-Model Dual-Pool Catalog & Verified Runtime Delegation Architecture
Auditing live subscription rosters and actual child-subagent transcripts established both our **27-model dual-pool inventory** and the exact runtime mapping between abstract subagent tier enums and concrete executed models:

| Pool / Delegation Layer | Live Model Inventory (`27` Models) | Verified Runtime Role & Governance Policy |
| :--- | :--- | :--- |
| **Pool 1 · Gemini Family (`20` Models, Fixed 5h Bucket)** | **`Gemini 4 Neon`** (`low`, `medium`, `high`, `xhigh`), **`Orchestrator`** (`neon`, `argon`, default), **`Gemini 4 Hydrogen`**, **`Carbon`**, **`Argon`**, **`Gemini 3.8 Flash`** (`flash`, `flash-lite`) | Carries **`>95%`** of daily engineering load. `Halcyon` coordinates on `gemini-4-neon-high` and runs solo coding on `gemini-pro-orchestrator-neon`. |
| **Pool 2 · Cross-Vendor (`7` Models, Multi-Day Reset)** | **`Claude 5.5`** (`opus` / `sonnet` × `low`, `medium`, `high`) + sunsetting **`GPT-OSS 120B`** (`gpt-oss-120b-medium`, sunsets `2026-11-30` — **excluded from routing**) | Tracked via isolated **`Cld:XX%/XdXXh`** anchor. Reserved strictly for cross-vendor Tier A1/A2/D release gates, flagship `Prism` UI overhauls, cross-model `@verifier` checks, stalled refactors, or Pool 1 exhaustion. |
| **Subagent Tier Enum (`inherit \| pro`)** | `pro` → **`Gemini 4 Hydrogen` (`tiered-xhigh`, `1.00x`)** · `inherit` → **Coordinator's active tier (`0.55x` default)** · `flash` → **Unconditionally rewritten to `inherit`** · `flash_lite` → **Hard-denied on coding/engineering/safety specialists** | Eliminates the `1.00x` `flash` cost mirage (`Hydrogen tiered-high`) while preserving `pro` for deep code/rules and `inherit` for balanced execution; explicit `/swarm` pins exact `0.35x` (`G4-low`) or `1.00x` (`neon-high`/`xhigh`) IDs. |
| **Explicit `/swarm` Model Pinning** | **`gemini-4-neon-xhigh`** (Pool 1 deep verification) · **`claude-opus-5-5-high`** / **`claude-sonnet-5-5-high`** (selective Pool 2 cross-checks) | Used whenever exact model IDs are mandatory—pinning `gemini-4-neon-xhigh` for high-consequence security, statutory, clinical, and financial verification or engaging cross-vendor review on release gates. |
| **Child-Transcript Classifier (`_classify_model_tier`)** | Normalizes concrete executed model IDs (`neon-*`, `hydrogen-*`, `argon-*`, `carbon-*`, `low`, `medium`, `3.8-flash`, `flash-lite`) directly from child transcripts | Eliminates alias distortion when `flash` or `inherit` resolves to different backend models across tiers, ensuring every token bills into its exact weight bucket. |

---

## 3. Fixed-Bucket Dual-Pool Telemetry Calibration & Live HUD

Earlier telemetry assumed a simple sliding 5-hour window (`oldest + 5h`) and inferred model weights from parent dispatch labels. Analyzing wake-window boundary traces (`15:15:13 -> 20:15:13`) and inspecting actual child subagent transcripts proved two structural truths: Pool 1 enforces a **fixed 5-hour bucket** initiated by the first request after the previous bucket expires (`bucket_end = bucket_start + 5h`), while Pool 2 runs on a completely separate **multi-day rolling reset** (`Cld:XX%/XdXXh`) that must never dilute Pool 1 totals.

### Unified Weighted Token Formula & Calibrated Pool Constants
`squad-live-telemetry` parses **actual executed model IDs from both parent and child subagent transcripts**, isolates Pool 1 Gemini turns from Pool 2 cross-vendor sessions, reads uncached `input_tokens`, `output_tokens`, and `cache_read_tokens` directly (using `0.15 / 0.85` fallback splitting strictly on legacy rows), and applies empirically calibrated tier weights:

$$\text{Weighted Tokens} = \sum_{\text{tier}} w_{\text{tier}} \times \Big(\text{Input}_{\text{uncached}} + (4.0 \times \text{Output}) + (0.025 \times \text{Cache}_{\text{read}})\Big)$$

where $w_{\text{tier}} \in \{1.0_{\text{pro/high/xhigh}},\, 0.55_{\text{medium}},\, 0.35_{\text{gemini4-low}},\, 0.20_{\text{3.8-flash}},\, 0.08_{\text{flash-lite}}\}$.

- **Separate `Gemini 4 Low` (`0.35x`) Tier:** Distinct from `0.55x` medium and `0.20x` `Gemini 3.8 Flash`, preventing Gemini 4 low-tier bursts from skewing empirical 5-hour burn curves.
- **Fixed 5-Hour Pool 1 Bucket (`SQUAD_5H_QUOTA = 32,500,000`):** Calibrated empirically against live platform remaining-percentage headers (`27.36M / 0.84 = 32.57M`). A bucket initiates cleanly on the first post-expiry request and resets deterministically at `bucket_start + 5h` (`Rst: XhXXm` or `Ready`).
- **7-Day Rolling Heuristic (`SQUAD_WEEKLY_QUOTA = 325,000,000`, `~7d est`):** Recalibrated from earlier `195M` estimates to reflect observed multi-day throughput across the 27-model catalog. Crucially, the HUD implements **false-alarm suppression**: whenever live server headers confirm Pool 1 is unthrottled, spurious `[CRIT]` red banners are suppressed so operators see real status (`~7d est`) instead of alert fatigue.
- **Zero-Token Live `/usage` JSON Quota Anchoring (`60s` TTL · `live_anchored: true`):** Invoking zero-worker model roster introspection writes exact server-side `quota_remaining` and `quota_resets` payloads into a structured local JSON anchor cached on a **`60s` TTL** (`live_anchored: true`)—locking both Pool 1 (`84% LIVE`) and the Pool 2 multi-day countdown (`Cld:100%/4d18h`) across the entire `0%–100%` range at `0` LLM tokens.

### Native ARM64 Rust `squad-hud` Continuity Strip & Terminal Systems Engineering
On our Apple Silicon mobile workstation, the Python telemetry view is paired with a **native ARM64 Rust `squad-hud`** binary running inside native Metal-GPU **Ghostty 1.4.0** splits (alongside Zellij / COSMIC Terminal on our secondary Linux workstation). The Rust HUD adds a single-line **Continuity Strip (`HUB`, `SLOTS`, `AI`)** surfacing live LAN hub reachability, RAM-tiered heavy-build semaphore slot utilization, and active local/cloud AI routing state alongside the `60s`-TTL `live_anchored: true` quota cache—avoiding the alignment traps that shatter naive Python `len()` layouts inside split terminal panes:

```python
def _grapheme_width(s, idx):
    """Account for zero-width ANSI sequences, combining marks, variation selectors & 2-col emoji."""
    ch = s[idx]
    nxt = idx + 1
    has_vs16 = False
    while nxt < len(s):
        c2 = s[nxt]
        if c2 == '\ufe0f':
            has_vs16 = True
            nxt += 1
        elif unicodedata.category(c2) in ('Mn', 'Me', 'Cf') and c2 != '\u200d':
            nxt += 1
        else:
            break
    cp = ord(ch)
    if cp < 32 or cp == 0x7F:
        return 0, nxt
    if has_vs16 or (0x1F300 <= cp <= 0x1FAFF) or unicodedata.east_asian_width(ch) in ('W', 'F'):
        return 2, nxt
    if unicodedata.category(ch) in ('Mn', 'Me', 'Cf'):
        return 0, nxt
    return 1, nxt
```

1. **Zero Color Bleed (`fit_line`):** Tracks whether ANSI escapes were opened on a truncated line and emits `\033[0m` cleanly before `\033[K\r\n`, preventing runaway background colors from spilling across adjacent multiplexer panes.
2. **Responsive Multi-Breakpoint Grid:** Reads live `shutil.get_terminal_size()` on every 2-second frame, adapting the 18-specialist grid dynamically across `3` columns (`>= 88` cols), `2` columns (`>= 58` cols), or `1` column vertically—computing `text_budget = max(8, cell_w - 4 - badge_w)` and selecting full, short, or compact role descriptors alongside live `<45s` subagent tool summaries and fleet Git clean/dirty badges.
3. **Syntax-Guarded `os.execv()` Hot-Reload:** Monitors its own script `mtime`; when modified, validates syntax in memory via `compile(source, script_path, 'exec')` *before* calling `os.execv()`, guaranteeing an in-progress edit never kills the live monitoring pane.

```python
_ANSI_RE = re.compile(r"\x1b\[[0-9;?]*[ -/]*[@-~]")

def fit_line(s: str, max_w: int) -> str:
    """Truncate ANSI-styled text strictly by rendered display columns without slicing escape bytes."""
    out, col, idx, has_ansi = [], 0, 0, False
    n = len(s)
    while idx < n:
        if s[idx] == "\x1b":
            m = _ANSI_RE.match(s, idx)
            if m:
                out.append(m.group(0))
                has_ansi = True
                idx = m.end()
                continue
        w, nxt = _grapheme_width(s, idx)
        if col + w > max_w:
            break
        out.append(s[idx:nxt])
        col += w
        idx = nxt
    rendered = "".join(out)
    if has_ansi:
        rendered += "\033[0m"
    return rendered + ("\033[0K" if max_w > 0 else "")
```

### Live Telemetry HUD Operator View
In production inside a side-by-side terminal workspace split, the HUD distills system telemetry into a single non-scrolling dashboard frame every 2 seconds:

```text
 SQUADRON LIVE TELEMETRY · 5h: 84% LIVE (27.3M / 32.5M) · Cld:100%/4d18h · Rst: 3h11m · [~7d est: 28% OK] · Cache: 88.4%
───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 ◈ Aegis     [IDLE] Clean TS/Lint       ◈ Vault     [PRO]  Rules & Schema    ◈ Apex     [PRO]  Guards & HMAC
 ◈ Nexus     [PRO]  Sync & IndexedDB    ◈ Cipher    [PRO]  Ledger & ETL      ◈ Prism    [ACTV] Tokens OKLCH
 ◈ Forge     [IDLE] 100dvh & Native     ◈ Beacon    [IDLE] <35ms & RTC       ◈ Vulcan   [IDLE] CSG Fixtures
 ◈ Echo      [NEON] Clinical Read-Only  ◈ Scout     [NEON] Veto & Dropzone   ◈ Scribe   [ACTV] Air-Gap Docs
 ◈ Hermes    [IDLE] Private Vault Only  ◈ Torque    [IDLE] 30/30 & Kernel    ◈ Synapse  [IDLE] RRF & Compiler
 ◈ Vanguard  [ACTV] E2E Visual Gate     ◈ Sentinel  [NEON] IAM & Air-Gap     ◈ Chronos  [IDLE] 24/24 Rulesets
───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 WORKSPACE FLEET (12): arclight [clean] · sonoprep [clean] · video-engine [clean] · docs [worktree]
```

### Automated Action Thresholds on Dual-Pool Quota Gauges

| Gauge Threshold | Operational State Transition |
| :--- | :--- |
| **`5h > 30% remaining` and `~7d est < 70%`** | Standard Pool 1 routing (`>95%` volume): `Halcyon` on `gemini-4-neon-medium` (`0.55x`; `neon-high` for multi-repo arch), solo coding on `gemini-pro-orchestrator-neon`, `inherit` (`0.55x`) for Wave 2 (with `flash` unconditionally rewritten to `inherit` and `flash_lite` hard-denied on coding/engineering/safety), `pro` (`1.00x`) for mandatory code/rules, and `/swarm` `G4-low` (`0.35x`) for routine sweeps. |
| **`5h <= 30% remaining`** *(Automatic Downgrade Trigger, lowered from `15%`)* | Automatically downgrades non-mandatory work onto `inherit` / `/swarm` `G4-low` (`0.35x`) or local Apple Silicon offload; pauses optional docs sweeps and reserves remaining Pool 1 or selective Pool 2 Claude 5.5 (`Cld:XX%/XdXXh`) capacity for open verification gates (`Vanguard`, `Sentinel`, `Chronos`). |
| **`~7d est >= 70%`** *(Elevated Heuristic)* | Disable optional deep formatting sweeps; offload triage, digests, local RAG (`squad-memory ask`), compression, and boilerplate scaffolding strictly to the LAN Apple Silicon node via `squad-local` (`qwen3:8b`, `qwen2.5-coder:14b`). |
| **Live Pool 1 Throttled or `~7d est >= 90%` Confirmed** | **Emergency Freeze on Exploratory Sweeps** *(false `[CRIT]` alarms suppressed while Pool 1 remains unthrottled on live `/usage` headers)*: Allow strictly mandatory verification gates (`Echo`, `Scout`, `Cipher`, `Vault`, `Apex`, `Nexus`, `Sentinel`) and final `Chronos` releases. |

---

## 4. Measured Token & Velocity Benchmark (Real Production Proof)

Theory around prompt hygiene only matters if it holds up under an end-to-end production release. Immediately following the 18-upgrade Engineering ROI overhaul, we executed a full multi-package milestone on [Arclight Security (`v0.6.1` → `v0.7.1`)](../01_Products/Arclight-Security-ERP.md):

- **Scope Executed:** **Wave 0 (`16.5K` LOC modular state decomposition** across `10,895 → 421` LOC web command context + 12 slices and `5,583 → 384` LOC mobile field store + 7 slices) **+ Full Sprint 2.5** (clean production org provisioning, `orgMode` immutability rules, 5-step Agency Onboarding + atomic `<=400`-row CSV importer, 3-step Client Portal wizard, 17-topic `HelpPopover` + lazy-split `QuickStartDrawer`) **+ 3 Independent Rounds of Adversarial Break-It Audits (`Sentinel` + `Aegis`)** looping until **`0 CRITICAL / 0 HIGH`**.
- **Defects Caught & Killed Live:** The adversarial break-it loop caught and eliminated **`22` real security and edge-case defects** prior to tag release—including privileged CSV role escalation paths, `orgMode` mutation surfaces, viewport popover overflows, and a **React 19 StrictMode `<dialog>` double-invocation race**.

| Measured Production Metric | Pre-Upgrade Monolithic Orchestration | Post-Upgrade 18-ROI Stack (Wave 0 + Sprint 2.5 + 3 Audit Rounds) | Verified Delta |
| :--- | :---: | :---: | :---: |
| **Total Token Consumption** | `~29.6M` raw read tokens | **`~1.38M` est tokens** across `20` specialist runs | **~20× token reduction** |
| **Provider Quota Interruptions** | `2` forced quota resets | **`0` quota walls** | **Zero sprint stalls** |
| **End-to-End Wall-Clock Time** | Multi-window stalled sprint | **`80.5 minutes`** (refactor + feature sprint + 3 audit rounds) | Single uninterrupted flow |
| **Adversarial Verification Depth** | Single-pass self-check | **`3` independent `Sentinel` + `Aegis` break-it rounds (`22` bugs killed → `0 CRIT/HIGH`)** | Higher rigor at `~1/20th` token cost |

By stripping static prompt tax (`21.0 KB → 11.5 KB` rules, `-82.6%` roster, `<= 3.5 KB` blackboard, `4 → 1` MCP prune), auto-clamping reads (`>400` → `350` lines), normalizing test reporters, and routing via `<100 ms` `<= 4 KB` symbol maps, the platform delivered **more adversarial verification passes at roughly one-twentieth the token burn**—preserving deep reasoning headroom strictly for high-consequence security, synchronization, and clinical verification passes.
