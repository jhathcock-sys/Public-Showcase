---
title: Five-Tier Memory & Hybrid RRF Retrieval
description: Eliminating AI context rot with <1.5 KB structural repo maps, POSIX fcntl.flock rolling blackboards, hierarchical fenced-block markdown chunking, tiered FTS5 AND/OR + 768d Hybrid RRF (k=60), 1-shot lossless --full & squad-memory ask local RAG (36.2 t/s, 0 cloud tokens), and atomic rolling 10-commit fleet git digests (1,161/1,161 embedded).
tags:
  - ai-architecture
  - memory
  - sqlite-fts5
  - vector-search
  - rrf
  - local-rag
  - concurrency
updated: 2026-11-30
---

# 02 · Five-Tier Memory & Hybrid RRF Retrieval

Long-running engineering ecosystems accumulate huge volumes of operational memory: hardware scanner timing quirks, state statutory exceptions, Safari WebKit defects, and daily mission handoffs. Naive AI workflows hit a costly dilemma between two bad options:
- **Stuff Everything Into Context:** Reading flat 50,000-token archives on every turn exhausts context capacity, triggers lost-in-the-middle degradation, and burns rolling quota windows rapidly.
- **Start Every Session Cold:** Dropping institutional history forces engineers to re-explain solved failure modes week after week.

Hathcock Labs solves this via a **5-Tier Hierarchical Memory & Lossless Hybrid Retrieval Engine (`squad-memory`)** anchored on dedicated **fast NVMe scratch storage** (Intel Optane NVMe on our Linux desk workstation and APFS fast-scratch on our Apple Silicon mobile workstation via host-agnostic `$SQUAD_SCRATCH`) and coupled asynchronously to **local `768`-dimensional semantic vectors** and **`qwen3:8b` local RAG synthesis** on our LAN Apple Silicon node. Exact lexical searches and rolling fleet commit lookups resolve in **`0.6 ms – 1.5 ms`** (`1.18 ms` commit recall), returning **`<300` tokens** of grounded architectural snippets—over a **99% context reduction** compared to reading raw flat files—while `--full` mode and `squad-memory ask` deliver one-shot lossless recall and synthesized answers at **`0` cloud tokens**.

---

## Five-Tier Memory Hierarchy

```mermaid
flowchart TB
    T1["Tier 1 · 11.5 KB Rules, REPO_MAP & Symbol Maps\n-45.6% Rules + <100ms Sharded <=4 KB Symbol Maps"] --> T2["Tier 2 · Rolling Operational Blackboard\nCapped at <=3.5 KB (6 Entries) · POSIX fcntl.flock Protected"]
    T2 --> T3["Tier 3 · Progressive-Disclosure Runbooks\nSplit Core SKILL.md + On-Demand Reference Modules"]
    T3 --> T4["Tier 4 · Optane NVMe FTS5 + Hybrid RRF Engine\nSQLite WAL BM25 (<1.5ms) + 768d Cosine Fusion (k=60)"]
    T4 --> T5["Tier 5 · Institutional Knowledge Vault\nLossless Blackboard Archive · Playbooks · 5-Part Session Learnings"]
    T5 -.->|"Auto-Indexed on Append & Post-Commit"| T4
```

### Tier 1: `11.5 KB` Constitutional Ground Truth, `REPO_MAP.md` & `<100 ms` Sharded Symbol Maps
At startup, the Mission Controller loads strictly compact constitutional bounds (`11.5 KB`, cut `-45.6%` from `21.0 KB` with an `-82.6%` compact roster): physical node profiles, strict isolation walls, and specialist delegation contracts.

Every repository pairs an auto-generated **`REPO_MAP.md`** (`<1.5 KB`) with **`<100 ms` workspace-sharded `<= 4 KB` symbol maps**—allowing specialists to jump directly to exact function/component line numbers rather than executing unbounded multi-thousand-line file reads (which `PreToolUse` read guards auto-clamp from `>400` lines down to a `350`-line window). Inside monorepos, maps parse `apps/`, `packages/`, and `services/` workspaces alongside pages, state slices, core services, and exact verification commands:

```markdown
# REPO MAP // sample-monorepo
> Role: Regulated Multi-Tenant Operations Platform
> Stack: pnpm Monorepo + React 19 + Expo React Native + Cloud Functions v2

### Workspace Packages & Apps
- `packages/domain`: Core Zod schemas, payroll math & shared enums
- `packages/compliance-engine`: Deterministic shift & armory eligibility evaluators
- `apps/web-command`: Daylight Operations Console & Client Portal
- `apps/mobile-guard`: Offline-first field client with FIFO outbox
- `services/functions`: Cloud Functions v2 callable guards & watchdogs

### Verification Commands
- Typecheck: `pnpm run typecheck` | Test: `pnpm run test` | Build: `pnpm run build`
```

Reading `REPO_MAP.md` replaces 5–8 blind `fd`/`rg` directory scans with direct symbol navigation—and pre-commit hooks refresh it automatically inside the same commit whenever tracked source files change.

### Tier 2: Rolling `<= 3.5 KB` (`6`-Entry) Blackboard & Re-Entrant `fcntl.flock` Locking
Live cross-agent mission handoffs sit in a compact operational blackboard strictly capped at **`<= 3.5 KB` (`6` active entries)**—down from an earlier `8`-slot `~30 KB` cap and an unbounded `~112,000`-token flat log (`>96%` initialization token savings).

When four parallel specialists finish within milliseconds of each other, naive file appends interleave markdown blocks or lose updates. Every handoff invokes `squad-memory append`, protected at the OS kernel boundary by a **re-entrant POSIX advisory file lock (`fcntl.flock`)**:

```python
@contextmanager
def atomic_lock(lock_path=LOCK_PATH, timeout=10.0):
    global _LOCK_DEPTH, _LOCK_FILE
    if lock_path == LOCK_PATH and _LOCK_DEPTH > 0:
        _LOCK_DEPTH += 1  # Prevents self-deadlock during nested sync -> compact calls
        try:
            yield _LOCK_FILE
        finally:
            _LOCK_DEPTH -= 1
        return

    lf = open(lock_path, "a+")
    t0 = time.time()
    while True:
        try:
            fcntl.flock(lf.fileno(), fcntl.LOCK_EX | fcntl.LOCK_NB)
            break
        except (IOError, BlockingIOError):
            if time.time() - t0 > timeout:
                lf.close()
                raise TimeoutError(f"Lock timeout on {lock_path}")
            time.sleep(0.01)
    ...
```

Inside that exclusive lock, `append_mission()` completes four steps atomically:
1. Creates a `.bak` backup, prepends the new timestamped block (`### [YYYY-MM-DD HH:MM] — Agent: <Name>`), keeps only the newest `8` active entries, and moves overflow entries (deduplicated by exact header line) losslessly into cold archives.
2. Computes `SHA-256(header + body)` and executes `INSERT OR IGNORE` directly into SQLite FTS5 in **`<5 ms`**, making the new handoff immediately searchable.
3. Spawns a detached background embedding subprocess (`start_new_session=True`, `/dev/null` stdio) so foreground agents finish in ~5–16 ms with zero LAN HTTP blocking.

### Tier 3: Progressive-Disclosure `SKILL.md` Procedural Runbooks
Eighteen specialist manuals—covering clinical ARDMS validation, OpenSCAD snap-fit tolerances, iOS Safari `<dialog>` rules, and scanner burst testing—are split into progressive-disclosure core `SKILL.md` entrypoints plus on-demand `references/` modules, staying out of default prompts and loading lazily strictly when a specialist executes inside that domain.

---

## Tier 4: Optane NVMe SQLite FTS5 + Hybrid Reciprocal Rank Fusion (`k = 60`)

All Markdown knowledge—living engineering playbooks, domain skills, archived blackboards, adversarial dropzone reports, and daily session retrospectives—is chunked by `##` / `###` headings (extracting YAML frontmatter `title`, `date`, `tags`, and inline `#tags`) into a single SQLite database residing on Optane NVMe scratch storage.

### SQLite WAL Schema, Triggers & Memory-Mapped Tuning
```sql
PRAGMA journal_mode = WAL;
PRAGMA synchronous = NORMAL;
PRAGMA busy_timeout = 5000;
PRAGMA mmap_size = 268435456; -- 256 MB memory-mapped I/O window
PRAGMA temp_store = MEMORY;

CREATE TABLE sections (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    source_path TEXT NOT NULL,
    title TEXT NOT NULL,
    date TEXT,
    tags TEXT,
    content TEXT NOT NULL,
    content_hash TEXT UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE VIRTUAL TABLE sections_fts USING fts5(
    title, tags, content,
    content='sections',
    content_rowid='id',
    tokenize='porter unicode61'
);

CREATE TABLE section_embeddings (
    content_hash TEXT PRIMARY KEY,
    model TEXT NOT NULL,
    dims INTEGER NOT NULL,
    norm REAL NOT NULL,
    vector BLOB NOT NULL, -- Little-endian IEEE-754 float32 (<768f)
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TRIGGER sections_ai AFTER INSERT ON sections BEGIN
    INSERT INTO sections_fts(rowid, title, tags, content)
    VALUES (new.id, new.title, new.tags, new.content);
END;

CREATE TRIGGER sections_ad AFTER DELETE ON sections BEGIN
    INSERT INTO sections_fts(sections_fts, rowid, title, tags, content)
    VALUES ('delete', old.id, old.title, old.tags, old.content);
END;

CREATE TRIGGER sections_au AFTER UPDATE ON sections BEGIN
    INSERT INTO sections_fts(sections_fts, rowid, title, tags, content)
    VALUES ('delete', old.id, old.title, old.tags, old.content);
    INSERT INTO sections_fts(rowid, title, tags, content)
    VALUES (new.id, new.title, new.tags, new.content);
END;
```

### Why Embedded SQLite BLOBs Beat Running a Separate Vector Daemon?
Running Qdrant, Chroma, or Pinecone on a `12 GB` RAM workstation adds constant background RAM overhead, socket serialization latency, and split backup states. Storing `768d` vectors as packed little-endian `float32` BLOBs (`3,072` bytes per chunk) keyed by **`SHA-256(title + content)` (`content_hash`)** yields three decisive engineering advantages:
1. **Hash-Keyed Cache Survival Across Rebuilds:** Because embeddings join on `content_hash` rather than ephemeral integer `rowid`s, full `sync` runs can clear and rebuild `sections` cleanly while unchanged chunks retain 100% of their pre-computed vectors—and orphaned vectors prune in one `DELETE WHERE content_hash NOT IN (...)` statement.
2. **Zero-Copy Single-File Disaster Recovery:** One online `sqlite3.Connection.backup()` snapshot captures both full-text indexes and semantic embeddings atomically.
3. **C-Accelerated Exact Cosine Scans:** Over ~750–1,500 structured knowledge chunks (~2.5–4.5 MB total vector data), Python's C-level `math.sumprod` computes **exact** cosine similarity across every row with zero approximate-nearest-neighbor recall loss.

### Markdown Parsing, Query Sanitization & Exact C-Level Cosine Kernels

Indexing raw `.md` files carelessly corrupts search signals—UTF-8 BOM prefixes break frontmatter detection, multi-line YAML tag lists drop metadata, heading-only stub sections flood candidate pools with empty cards, nested `###` subsections lose their parent `##` context, inline `#comments` inside shell scripts look like hashtags, and FTS5 treats punctuation like `-`, `.`, or `/` in code identifiers (`ERR-403` or `firestore.rules`) as boolean syntax errors.

1. **Hierarchical, Fenced-Code-Block-Aware Markdown Parser:** Strips leading UTF-8 BOMs (`\ufeff`), parses top-level both inline (`tags: [a, b]`) and multi-line YAML frontmatter tag lists, extracts ISO filename dates cleanly (`YYYY-MM-DD_*`), and tracks fenced code blocks (` ``` ` / `~~~`) so `#` comments inside Python or Bash never become phantom tags or false headings. Crucially, the chunker **eliminates empty heading-only stub chunks** (**`63` empty stubs pruned** across our corpus) and **propagates hierarchical context**—injecting parent `##` heading titles into child `###` sections and preserving document-title context inside every chunk before hashing `(normalized_title + "\n" + body)` with SHA-256 (`content_hash`).
2. **Tiered FTS5 Punctuation Firewall (`sanitize_query` + Stopword-Filtered `OR` Fallback):** Unquoted hyphens (`auto-hybrid`), bare hyphen-only tokens (`-`, `--`), or colons (`title:foo`) crash SQLite `MATCH` queries with `fts5: syntax error`. The primary strict-`AND` sanitizer strips FTS boolean operators unless explicitly quoted, preserves alphanumeric tokens cleanly (`r"[A-Za-z0-9_]+"`), wraps dashed identifiers safely (`"auto-hybrid"`), and strips hyphen-only tokens before touching disk. When natural-language questions miss strict-`AND`, a secondary **stopword-filtered FTS5 `OR` fallback** (capped at **`24` terms**, hyphen-only tokens stripped) generates a clean disjunctive query so BM25 still ranks relevant lexical candidates instead of dropping out.
3. **Zero-Dependency C-Level Vector Scan:** Instead of shipping NumPy or native vector extensions inside hot CLI queries, `vector_search()` unpacks `<768f` binary BLOBs directly into Python tuples and runs C-level `math.sumprod` dot products:

```python
import math, struct

def cosine_scan(rows, q_vec, q_norm, recency_fn):
    scored = []
    for content_hash, dims, norm, blob, sec_date in rows:
        if norm <= 0.0 or dims != len(q_vec):
            continue
        v = struct.unpack(f"<{dims}f", blob)
        cos = math.sumprod(q_vec, v) / (q_norm * norm)
        # Subtle +0.02 tie-breaker for trailing 14-day entries without distorting semantics
        score = cos + 0.02 * recency_fn(sec_date)
        scored.append((score, cos, content_hash))
    scored.sort(reverse=True)
    return scored
```

Over `~1,000` archived sections (`~3.1 MB` of contiguous vector BLOBs inside Optane-backed page cache), this scan evaluates **100% exact cosine similarity** across the entire corpus in a few milliseconds without approximate index rebuilds.

### Two-Stage CTE Lexical Query + 14-Day Recency Scoring (`<1.5 ms`)
Read queries open SQLite via read-only URI (`?mode=ro`), sanitize punctuation safely (`sanitize_query`), and evaluate weighted BM25 inside a top-K Common Table Expression so SQLite touches full `sections` rows **strictly** for top hits:

```sql
WITH fts_hits AS (
    SELECT rowid, bm25(sections_fts, 5.0, 2.0, 1.0) AS rank
    FROM sections_fts
    WHERE sections_fts MATCH ?
    ORDER BY rank ASC
    LIMIT ?
)
SELECT s.id, s.title, s.source_path, s.date, s.tags, s.content, fts_hits.rank
FROM fts_hits
JOIN sections s ON s.id = fts_hits.rowid;
```

- **Weighted BM25 Field Priority:** Titles weigh **`5.0x`**, tags **`2.0x`**, and body prose **`1.0x`**.
- **Gentle 14-Day Recency Tie-Breaker:** Sections dated within the trailing `14` days earn a bounded boost (`0.20 * ((14.0 - days_old) / 14.0)`) subtracted from negative BM25 rank (`adj = raw_bm25 - bonus`), gently prioritizing fresh bugfixes over stale notes during ties without overriding strong lexical matches.
- **Hard Output Cap:** Formatted snippets cap at **`<= 120` words** (`<300` tokens across results).

### Tiered FTS5 + Hybrid Reciprocal Rank Fusion (`k = 60`) & `--auto-hybrid` Rescue

Exact strict-`AND` keyword search resolves symbol queries in `<1.5 ms`, but natural-language queries (e.g., `"how did we fix underground parking garage voice queue?"` when the note reads `"dead-zone store-and-forward Opus capture"`) previously returned `0` lexical hits and fell back to vector-only ranking (`[FTS:—]`), forfeiting exact BM25 signals on shared technical terms.

Our tiered pipeline preserves the `<1.5 ms` strict-`AND` fast path while keeping true bimodal fusion active on natural-language prompts:

```mermaid
flowchart LR
    Q["Query Terms"] --> FTSAnd["Tier A · Strict-AND FTS5 BM25 + 14d\n(<1.5 ms Fast Path)"]
    FTSAnd --> Dec{"Hits > 0 and\nnot --hybrid?"}
    Dec -->|"Yes (Fast Path)"| Out1["Return <=120w Snippets\n(or --full <=800w / 5,000c)\n0.6-1.5 ms"]
    Dec -->|"0 Hits (--auto-hybrid) or --hybrid"| FTSOr["Tier B · Stopword-Filtered FTS5 OR\n(<=24 Terms · Hyphen-Only Stripped)\nFeeds Real BM25 Ranks"]
    Dec -->|"0 Hits (--auto-hybrid) or --hybrid"| Emb["Embed Query Locally\nnomic-embed-text (768d · 1.5s Timeout)"]
    Emb -->|"Available"| Vec["C-Level sumprod Cosine Scan\n(+ 0.02 * recency_bonus)"]
    Emb -->|"Node Offline"| FTSOr
    FTSOr --> RRF["Reciprocal Rank Fusion (k = 60)\nReal FTS + Vector Ranks ([FTS:#1, Vec:#1])"]
    Vec --> RRF
    RRF --> Out2["Return Top-K Fused Cards (63-142 ms)\nOptional: squad-memory ask (qwen3:8b Local RAG)"]
```

- **Strict-`AND` Fast Path (`<1.5 ms`):** When exact conjunction matches exist and `--hybrid` is not requested, results return immediately from local NVMe SQLite with zero network RPC.
- **Stopword-Filtered FTS5 `OR` Fallback (`<= 24` Terms):** Whenever strict-`AND` returns `0` hits on conversational or multi-clause queries, `squad-memory` strips English stopwords and bare hyphen-only tokens, caps the disjunctive clause at **`24` terms**, and runs weighted BM25 `OR` retrieval. That feeds real lexical ranks straight into Hybrid RRF alongside `nomic-embed-text` cosine ranks—producing genuine dual-signal consensus (`[FTS:#1, Vec:#1]` in **`63–142 ms`**) instead of degraded vector-only `[FTS:—]` matches.
- **Graceful Offline Degradation:** If the LAN Apple Silicon inference endpoint is unreachable past `1.5s` (and no user-started passive loopback Ollama is running), execution falls back cleanly to local NVMe FTS5 without blocking work.

#### Worked Numerical Example (`k = 60`)
Suppose Candidate **A** explains dead-zone store-and-forward queuing (`FTS rank #3`, `Vector rank #2`), whereas Candidate **B** merely repeats a superficial phrase (`FTS rank #1`, absent from top semantic results):

$$\text{RRF}(A) = \frac{1}{60 + 3} + \frac{1}{60 + 2} = 0.01587 + 0.01613 = \mathbf{0.03200}$$

$$\text{RRF}(B) = \frac{1}{60 + 1} + 0 = \mathbf{0.01639}$$

Candidate **A** scores nearly double **B**, with deterministic tie-breaking on raw cosine similarity. By default (`--auto-hybrid`), zero-hit lexical queries fall back automatically to Hybrid RRF without adding network latency to normal lexical hits—and if the Apple Silicon inference endpoint is unreachable past `1.5s`, execution falls back cleanly to pure Optane FTS5.

```python
def reciprocal_rank_fusion(fts_hits, vec_hits, k=60, limit=5):
    rrf_scores, fts_rank_map, vec_rank_map, cos_map = {}, {}, {}, {}
    for rank, row in enumerate(fts_hits, start=1):
        ch = row["content_hash"]
        fts_rank_map[ch] = rank
        rrf_scores[ch] = rrf_scores.get(ch, 0.0) + 1.0 / (k + rank)

    for rank, (score, cos, ch) in enumerate(vec_hits, start=1):
        vec_rank_map[ch] = rank
        cos_map[ch] = cos
        rrf_scores[ch] = rrf_scores.get(ch, 0.0) + 1.0 / (k + rank)

    # Deterministic tie-breaking: highest RRF -> highest cosine -> alphabetical hash
    ranked = sorted(
        rrf_scores.keys(),
        key=lambda ch: (rrf_scores[ch], cos_map.get(ch, -1.0), ch),
        reverse=True,
    )
    return [
        {
            "content_hash": ch,
            "rrf": rrf_scores[ch],
            "fts_rank": fts_rank_map.get(ch),
            "vec_rank": vec_rank_map.get(ch),
            "cosine": cos_map.get(ch),
        }
        for ch in ranked[:limit]
    ]
```

Two practical engineering properties make `k = 60` durable in daily use:
1. **Normalized Pool Sizing:** Rather than fusing only top-`5` from each branch, retrieval expands candidate pools to `max(limit * 4, 24)` (or `max(limit * 8, 60)` under explicit `--hybrid`) so domain hits ranking #12 lexically and #7 semantically still combine into the final top 3.
2. **Transparent Provenance Per Result:** Every returned card echoes exact diagnostics (`[FTS:#1, Vec:#1] · rrf=0.03279 · cos=0.81`), allowing engineers and specialists to tell immediately whether a match arrived from exact symbol syntax, disjunctive BM25 fallback, or dual-channel conceptual consensus.

---

## 1-Shot Lossless Recall (`--full`) & Local RAG Synthesis (`squad-memory ask`)

Terse `<= 120`-word snippets are ideal for subagent dispatch injection, but deep architectural investigations or exact config lookups frequently need the full procedure in one round trip—or a synthesized answer grounded across multiple historical notes without spending cloud frontier tokens.

### 1. Lossless `--full` Section Retrieval (`<= 800` Words / `5,000` Chars)
Passing `--full` to `squad-memory query` switches output formatting from `<= 120`-word snippets to **lossless section bodies capped at `800` words / `5,000` characters per section**—preserving complete code blocks, SQL pragmas, command flags, and statutory citations in a single lookup without forcing follow-up file reads.

### 2. Local RAG Synthesis (`squad-memory ask` · `qwen3:8b` @ `36.2 t/s` · `0` Cloud Tokens)
Running `squad-memory ask "<question>"` executes Tiered FTS5 + Hybrid RRF (`k = 60`) locally, assembles retrieved sections into a **`14,000`-character context budget**, and invokes **`qwen3:8b`** on the LAN Apple Silicon inference node (**`36.2 t/s`**, **`0` cloud tokens**) to synthesize a cited answer. Because indexed markdown can originate from external logs, commit messages, or third-party reports, the RAG prompt and HTTP transport enforce four explicit security invariants:

| Security / Reliability Control | Concrete Implementation | Threat / Failure Neutralized |
| :--- | :--- | :--- |
| **Per-Request Random Nonce XML Delimiters** | Wraps retrieved context in `<retrieved_memory_<hex>> ... </retrieved_memory_<hex>>` using a fresh per-call random hex nonce | Prevents untrusted corpus text from closing delimiter tags and injecting forged system instructions |
| **`<source>` Tag Neutralization** | Escapes/neutralizes embedded `<source>` / `</source>` markup inside retrieved chunks prior to prompt assembly | Stops spoofed provenance citations or forged multi-chunk boundaries |
| **Bounded Context & Response Caps** | Strict **`14,000`-character** input context budget and **`10 MB`** HTTP response body cap | Prevents KV-cache overflow on `qwen3:8b` and bounds client RAM under malformed responses |
| **Redirect-Disabled Private-Network URL Validator** | Validates the configured Ollama endpoint strictly against permitted private-network / loopback targets with HTTP `3xx` redirects disabled | Blocks SSRF redirection to public hosts or metadata endpoints via misconfigured environment variables |

---

## Rolling 10-Commit Fleet Git Digests & Atomic Sync

Playbooks and retrospectives explain *why* standards exist, while recent Git commits record *what actually changed across the fleet yesterday*. `squad-memory sync` automatically generates and indexes **rolling 10-commit Git digests** across all **`11` active engineering repositories** alongside markdown knowledge—bringing the embedded corpus to **`1,161 / 1,161` sections (`100%` vector coverage)** with **`1.18 ms` commit recall**.

1. **Single `BEGIN IMMEDIATE` Atomic Transaction:** All section replacements and digest updates execute inside one `BEGIN IMMEDIATE` SQLite transaction so concurrent readers (`?mode=ro`) never observe half-populated tables or dropped sections mid-sync.
2. **Empty-Table Orphan-Prune Guard (`embed_sections`):** Before pruning stale `content_hash` rows from `section_embeddings`, `embed_sections` verifies that `sections` is non-empty—preventing a transient read/parse failure from ever wiping the entire precomputed `768d` embedding cache.
3. **`GIT_*` Environment Stripping for Worktree Hook Isolation:** When a `post-commit` hook fires inside a `fleet wt` worktree, Git exports `GIT_DIR`, `GIT_WORK_TREE`, `GIT_INDEX_FILE`, and related `GIT_*` repo-override variables into child processes. Digest generation explicitly strips all `GIT_*` override variables before invoking `git -C <repo> log` so a worktree commit in Repo A can never cross-contaminate the commit digests of Repos B–K.
4. **NUL-Delimited Ingestion & Control/BIDI Stripping:** Commit records parse strictly via NUL (`\x00`) field/record separators rather than fragile newlines, stripping ASCII control characters and Unicode BIDI override code points before indexing into FTS5.

---

## Compaction Safety, Crash Resilience & Cold-Archive Deduplication

Rolling blackboards only inspire trust if archival never loses a handoff during a crash or duplicate write:

1. **Pre-Mutation Snapshot (`.bak`):** Before trimming any active entry, `compact_blackboard()` writes an atomic sibling backup so aborted writes leave complete pre-compaction state intact.
2. **Header-Keyed Archive Deduplication:** Overflow entries move out of the rolling active buffer (`<= 3.5 KB`, `6` active entries) and append strictly once to the monthly/yearly archive Markdown ledger, checking exact `### [YYYY-MM-DD HH:MM] — Agent: ...` header strings so repeated compaction sweeps stay idempotent.
3. **Orphan & Unembedded Repair Loop:** Full `sync` scans execute atomically inside `BEGIN IMMEDIATE` transactions against tracked Markdown paths and rolling 10-commit fleet digests—leaving unchanged `section_embeddings` cached untouched by `content_hash` and pruning stale hashes only after the non-empty `sections` table guard clears.

---

## Measured Operational Performance & Benchmarks

| Operation | Execution Path | Measured Wall-Clock Latency | Output / Token Impact |
| :--- | :--- | :---: | :--- |
| **`squad-memory query` (Strict-`AND` / Commit Recall)** | Local NVMe SQLite WAL FTS5 CTE | **`0.63 ms – 1.50 ms`** (`1.18 ms` commit recall) | `<300` tokens (`<=120w`) or lossless `--full` (`<=800w` / `5,000c`) |
| **`squad-memory query --hybrid`** | Tiered FTS5 (`AND`/`OR` `<=24` terms) + LAN `768d` Cosine RRF | **`63 ms – 142 ms`** (`[FTS:#1, Vec:#1]`) | True dual-signal RRF; zero cloud API tokens spent |
| **`squad-memory ask`** | Hybrid RRF + LAN `qwen3:8b` Local RAG (`14K` char cap) | **`36.2 tok/s`** generation | Grounded cited synthesis; **`0` cloud tokens** |
| **`squad-memory sync` (Corpus + `11` Fleet Digests)** | Single `BEGIN IMMEDIATE` + hierarchical parser (`63` stubs pruned) | **`1,161 / 1,161` (`100%`) embedded** | Rolling `10`-commit digests per repo; `GIT_*`-isolated |
| **`squad-memory append`** | `fcntl.flock` + compaction + FTS5 insert | **`5.85 ms – 16.16 ms`** | Keeps active blackboard at `<= 3.5 KB` (`6` entries) |
| **Background Vector Spawn** | Detached `start_new_session` subprocess | **`4.75 ms` non-blocking** | `0 ms` UI/agent stall |
| **`squad-memory map`** | Structural `<1.5 KB` `REPO_MAP.md` gen | **`<50 ms` across all repos** | `~100–350` tokens per repo |

---

## Tier 5: Institutional Vault & Mandatory 5-Part Session Retrospectives

At the close of every major milestone, `Scout` and `Hermes` compile a structured retrospective (`YYYY-MM-DD_Session_Learnings.md`) enforcing five concrete sections:
1. **What Broke & Permanent Fixes:** Exact root causes and durable code/config resolutions (including exact error codes and schema migrations).
2. **Architectural Standards Established:** Conventions, security rules, and domain schemas ratified across teams.
3. **Silicon & Build Optimizations:** Measured kernel, bundler, and Optane/flash caching deltas verified empirically.
4. **Git Commits & Verification Status:** Exact commit hashes, remote sync state, and passing test/benchmark counts.
5. **Actionable Next-Session Handoffs:** Concrete open work and non-obvious edge cases ready for subsequent sprints.

Post-commit hooks and background sync immediately feed every section back into Tier 4's FTS5 + `768d` index, converting transient session debugging into permanent sub-millisecond recall.

> [!TIP]
> The payoff compounds week over week: fixing a subtle Safari WebKit modal bug or `pnpm` native-build quirk once makes the lesson retrievable across every future repository in under `1.5 ms` for the life of the platform.
