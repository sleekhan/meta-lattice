<p align="center">
  <strong>🇺🇸 English</strong> · <a href="usage-scenarios.ko.md">🇰🇷 한국어</a>
</p>

---

# Meta-Lattice Usage Scenarios Cookbook

> Practical, copy-paste recipes for the situations you actually run into: onboarding a
> legacy repo, debugging an unfamiliar symbol, refactoring a shared utility, gating CI on
> architecture, and keeping an AI agent's context small.

This is the "how do I use it" companion to the
[Utility & Performance Whitepaper](utility-and-performance.md), which explains *why* the
mechanisms work and how they were measured.

---

## 0. Before you start (2 minutes)

### 0.1 Get a binary

```bash
# Option A — build from source (Docker, no host Go required)
./scripts/docker-build.sh build-native   # native LatticeDB engine for this host
./scripts/docker-build.sh build          # portable pure-Go fallback (no CGO)

# Option B — use a release artifact
#   meta-lattice-<os>-<arch> (+ liblattice.so/.dylib/lattice.dll next to it)
```

### 0.2 Index the repository once

```bash
cd /path/to/your/repo
/path/to/meta-lattice sync
```

```
=== LatticeDB Incremental Sync Complete ===
• Elapsed Time:          1325 ms
• Total Files Scanned:   69
• Added Files:           69
• Modified Files:        0
• Deleted Files:         0
• Cache Hits (Unchanged):0
• L0 Domains:            10
• L1 Modules:            69
• L2 Classes/Interfaces: 78
• L3 Functions/Symbols:  485
• Total Graph Edges:     2174
• Git Commit:            a7cb01d2
```

Everything lands in `.lattice/` (`knowledge.lattice` + `cache_state.json`). Add it to
`.gitignore` — it is a local build artifact, not source.

### 0.3 Confirm the index

```bash
/path/to/meta-lattice status
```

### 0.4 Two flags that appear everywhere

| Flag | Effect | When to use |
| :--- | :--- | :--- |
| `--no-sync` | Skip the automatic incremental sync before the command | Repeated queries in a row; CI where you synced explicitly |
| `--json` | Machine-readable output | Scripts, CI gates, agent tool calls |

> **Tip:** every read-only command (`zoom`, `audit`, `blast`, `trace`, `query`, `routes`,
> `communities`, `detect-changes`) syncs first by default. That keeps results fresh but
> costs 30–100 ms on a warm cache; `--no-sync` removes it.

---

## 1. Scenario map (start here)

| You want to… | Use | Section |
| :--- | :--- | :--- |
| Understand an unfamiliar repository | `zoom overview` → `zoom module` → `zoom symbol` | [2](#2-onboarding-an-unfamiliar-repository) |
| Find where something is implemented | `zoom search` → `zoom symbol` | [3](#3-finding-where-something-is-implemented) |
| Trace who calls / what calls a function | `trace` | [4](#4-tracing-call-chains) |
| Change a shared function safely | `blast` → edit → `detect-changes` | [5](#5-refactoring-a-shared-function-safely) |
| Enforce layer rules in CI | `audit --json` + custom rules | [6](#6-gating-ci-on-architecture-rules) |
| Know which tests to run after edits | `detect-changes --scope tests` | [7](#7-scoping-tests-after-a-change) |
| Find dead code, hotspots, complex code | `query` | [8](#8-dead-code-hotspots-and-complexity-sweeps) |
| Inventory the HTTP API surface | `routes` | [9](#9-api-surface-inventory) |
| Review module boundaries | `communities` | [10](#10-modularity-review-with-community-detection) |
| Generate a new file / batch edits | `scaffold`, `apply-plan` | [11](#11-code-generation-scaffold--apply-plan) |
| Record architecture decisions | `adr` | [12](#12-architecture-decision-records-adr) |
| Wire the agent hook / MCP server | `install`, `hook`, `mcp` | [13](#13-agent-integration-hooks--mcp) |
| Tune a monorepo / fix lock errors | `.latticeignore`, `--force` | [14](#14-monorepo-tuning--troubleshooting) |

---

## 2. Onboarding an unfamiliar repository

**Goal:** build a mental model without reading a single full file.

### Step 1 — domain-level map (L0/L1)

```bash
meta-lattice zoom overview
```

```
=== L0/L1 Architectural Overview (10 domains) ===

[Domain: features] (19 modules)
  - src/features/codegen/replace_text_test.go (28 LOC)
  - src/features/adr/adr.go (319 LOC)
  ...
  ... showing 5 of 19 modules (name a domain for the full list)
```

Drill into one domain only when you need the full module list:

```bash
meta-lattice zoom overview features
```

### Step 2 — module contracts (L1→L2)

```bash
meta-lattice zoom module src/features/auditor/auditor.go
```

Returns the type definitions plus **signatures only** — no bodies, so a 500-line file
costs a few hundred tokens instead of ~6k.

### Step 3 — the one function you care about (L2→L3)

```bash
meta-lattice zoom symbol CheckLayerViolation
# or disambiguate by file:
meta-lattice zoom symbol CheckLayerViolation src/features/auditor/auditor.go
```

This is the only step that returns an implementation body, and it also lists the
incoming/outgoing calls so you immediately know what to read next.

**Agent equivalent:** `zoom_overview` → `zoom_module` → `zoom_symbol`.

---

## 3. Finding where something is implemented

**Goal:** answer "where does `blast radius` live?" in milliseconds.

```bash
meta-lattice zoom search "blast radius"
```

```
=== BM25 Search Results for 'blast radius' (13 matches) ===
[L3] BlastRadiusEstimator.EstimateBlastRadius  src/features/blast/blast.go  func (*BlastRadiusEstimator) EstimateBlastRadius(symbolOrPath string, changeType string, maxHops int)
[L2] BlastRadiusEstimator                       src/features/blast/blast.go
[L1] blast.go                                   src/features/blast/blast.go
```

The CLI prints the top 15 BM25 hits. Level and limit filters are exposed on the MCP
`zoom_search` tool (`level`, `limit`); from a shell, add `--json` and narrow with `jq`
when the list is long.

Then jump straight to the body:

```bash
meta-lattice zoom symbol EstimateBlastRadius
```

**Why not `grep`?** `grep` finds the string but not the symbol kind, signature, line
range, or graph position. BM25 search ranks exact symbol-name hits above incidental
mentions in comments, which is what you want when the query is a concept rather than a
literal.

**Agent equivalent:** `zoom_search`.

---

## 4. Tracing call chains

**Goal:** understand execution flow without expanding every body.

### Downstream (what does this function call?)

```bash
meta-lattice trace CheckLayerViolation --depth 2
```

```
=== Call Chain Trace: CheckLayerViolation (Direction: outbound, Max Depth: 2) ===
Total Traversal Hops: 15 | Unique Symbols Reached: 16

  └─ [Hop 1] ArchitectureBoundaryAuditor.getModuleGraph (src/features/auditor/auditor.go:38-136)
  └─ [Hop 1] tarjanSCC (src/features/auditor/auditor.go:401-455)
    └─ [Hop 2] GraphStorage.GetEdgesByType (src/storage/engine.go:1481-1506)
    └─ [Hop 2] GraphStorage.GetNode (src/storage/engine.go:871-909)
```

### Upstream (who calls this function?)

```bash
meta-lattice trace EstimateBlastRadius --direction inbound --depth 3
```

### Point-to-point (is there a call path from A to B?)

```bash
meta-lattice trace runHook --target CheckLayerViolation --depth 6
```

Useful before deleting a helper: if the inbound tree is empty, nothing in the indexed
codebase calls it (cross-check with `query --dead-code`).

**Agent equivalent:** `trace_call_path` (`direction`: `outbound` | `inbound` | `both`).

---

## 5. Refactoring a shared function safely

**Goal:** know the cost of a signature change before you make it.

### Step 1 — simulate

```bash
meta-lattice blast EstimateBlastRadius --type signature --hops 4
```

```
=== Blast Radius Estimation Report ===
Target:         EstimateBlastRadius
Change Type:    signature
Blast Score:    100/100 [CRITICAL RISK]
Recommendation: Severe blast radius. High risk of breaking core cross-domain services...

Top 9 Breaking Change Points:
  [Hop 1] MCPServer.callTool (src/mcp/server.go:460) - Score: 54
  [Hop 1] runBlast          (src/main.go:430)         - Score: 54
  ...
```

`--type` accepts `signature`, `body`, `removal`, `rename`. A `body` change scores much
lower than `signature` because callers do not need to change.

### Step 2 — edit

Do the edit yourself or let the agent do it (see [§11](#11-code-generation-scaffold--apply-plan)).

### Step 3 — verify impact against the real diff

```bash
meta-lattice detect-changes --hops 3
```

```
=== Git Change Impact Analysis ===
Base Ref:   (uncommitted/HEAD)
Risk Level: HIGH (Blast Score: 72/100)
...
[Directly Touched Symbols: 2]
[Top Downstream Impacted Symbols: 10]
```

### Step 4 — run exactly the affected tests

```bash
meta-lattice detect-changes --scope tests
```

See [§7](#7-scoping-tests-after-a-change) for the CI version.

**Agent equivalent:** `estimate_blast_radius` → edit → `detect_changes`.

---

## 6. Gating CI on architecture rules

**Goal:** fail the build when someone makes `repository` import `service`, or introduces
an import cycle.

### Default rules

Out of the box, Meta-Lattice ships a layered preset:
`controller → service → repository → model`, plus a Clean Architecture rule that keeps
`domain` free of `infrastructure`, `presentation`, and `application`.

### Run the audit

```bash
meta-lattice audit
meta-lattice audit --file src/storage/engine.go     # scoped, much faster
meta-lattice audit --json
```

### Custom rules — `.lattice-arch.json` in the repo root

```json
{
  "preset": "layered",
  "layers": ["controller", "service", "repository", "model"],
  "rules": [
    {
      "from_layer": "repository",
      "forbidden_to": ["service", "controller"],
      "reason": "Persistence must not depend on business or transport layers"
    },
    {
      "from_layer": "model",
      "forbidden_to": ["service", "repository", "controller"],
      "reason": "Domain models stay pure"
    }
  ],
  "allow_cycles": false,
  "max_instability": 0.8
}
```

### CI gate

`audit` is a reporting command — it prints `PASSED` or `VIOLATIONS_DETECTED` but always
exits `0`. Gate on the JSON status instead:

```bash
# .github/workflows/arch.yml (excerpt)
- name: Architecture audit
  run: |
    ./meta-lattice sync --quiet
    status=$(./meta-lattice audit --no-sync --json | jq -r .status)
    echo "audit status: $status"
    test "$status" = "PASSED"
```

### Notes

- Layer names are inferred from the file path (e.g. `.../repository/...`,
  `.../services/...`). Keep directory names meaningful or set `layers` explicitly.
- Cycles are detected on the **global** import-edge graph, so a cycle that only becomes
  visible through three files is still reported.
- `--file` scopes hydration to that file's neighbourhood. It is the right choice for
  editor hooks; use the full audit for CI.

**Agent equivalent:** `check_layer_violation`.

---

## 7. Scoping tests after a change

**Goal:** stop running the whole suite for a two-line change.

```bash
meta-lattice detect-changes --scope tests
```

```
[Affected Test Targets to Run: 3]
  • [Hop 1] TestBlastRadiusEstimation (in tests/blast_test.go) [triggered by EstimateBlastRadius]
  • [Hop 2] TestMCPPicksUpExternalPartialSync (in tests/mcp_refresh_test.go) [triggered by ...]
```

### Against a branch instead of the working tree

```bash
meta-lattice detect-changes --base main --scope tests --hops 4
```

### Feed it to `go test`

```bash
pkgs=$(meta-lattice detect-changes --base main --scope tests --json \
  | jq -r '.affected_tests[].test_file' | xargs -n1 dirname | sort -u | sed 's|^|./|')
go test $pkgs
```

Adjust the `jq` path to your JSON shape; the command is intentionally composable rather
than trying to guess your test runner.

**Agent equivalent:** `detect_changes` with `scope: "tests"`.

---

## 8. Dead code, hotspots, and complexity sweeps

**Goal:** find structural problems without a linter.

### Dead / unreferenced functions

```bash
meta-lattice query --dead-code
```

`--dead-code` means in-degree **and** out-degree are both zero: nothing calls it and it
calls nothing. That is the safe "probably unused leaf" set — still verify with `trace
<symbol> --direction inbound` before deleting.

### Hotspots (most-called functions)

```bash
meta-lattice query --hotspots            # in-degree >= 5, sorted by hotspot score
meta-lattice query --hotspots --limit 50
```

These are the symbols where a signature change is most expensive — pair with `blast`.

### Complex functions

```bash
meta-lattice query --min-complexity 15 --sort complexity --limit 20
```

### Everything at a given level / kind

```bash
meta-lattice query --level L2 --kind interface
meta-lattice query --name Parse --file src/indexer
```

### Structural filters only available over MCP

The MCP `query_graph` tool accepts the full filter set (`max_complexity`,
`min_out_degree`, `max_out_degree`, `is_public`, …). The CLI exposes the subset above.
If you need the rest from a shell, call the MCP server or use `--json` with `jq` over the
broader output.

---

## 9. API surface inventory

**Goal:** "what endpoints exist, and which handler backs each one?"

```bash
meta-lattice routes
meta-lattice routes --path /api/v1/users
meta-lattice routes --method POST
```

```
=== Discovered HTTP / API Endpoints (2 matched) ===
  • POST    /api/v1/users                      -> CreateUser (internal/api/users.go:42) [gin]
  • GET     /api/v1/users/:id                  -> GetUser    (internal/api/users.go:71) [gin]
```

Detected frameworks include Gin/Echo/Fiber/Chi-style Go routers, `net/http` mux,
Express/Fastify/NestJS, Next.js, FastAPI/Flask, and Spring. Handlers are resolved across
files, so a route registered in `router.go` and implemented in `handlers/user.go` still
links correctly.

Useful before a breaking API change: combine with `blast <HandlerName>` to see internal
callers, and with `detect-changes` to see which routes your diff touches.

**Agent equivalent:** `list_routes`.

---

## 10. Modularity review with community detection

**Goal:** check whether the folder structure matches the real dependency structure.

```bash
meta-lattice communities
meta-lattice communities --min-size 3
```

```
=== Louvain Topological Community Detection ===
Modularity Q:        0.412 [MODERATE]
Discovered Clusters: 6 communities across 69 modules
Summary:             ...

[Cluster C1: PARSERS] (9 modules, Cohesion: 0.78)
  └─ src/indexer/go_parser.go
  └─ src/indexer/python_parser.go
```

How to read it:

- **High Q (> 0.4)** — the codebase is genuinely modular; folder names are trustworthy.
- **Low Q (< 0.2)** — dependencies cut across folders; expect a "big ball of mud" and be
  extra careful with refactors.
- **Cluster whose modules live in unrelated folders** — boundary drift: either the
  folder layout is stale or the dependency is accidental.

**Agent equivalent:** `detect_communities`.

---

## 11. Code generation: scaffold & apply-plan

### 11.1 Scaffold a new file from a language template

```bash
meta-lattice scaffold --path svc/user_service.py --kind class --name UserService
meta-lattice scaffold --path internal/api/handler.go --kind struct --name Handler \
  --namespace api --import "net/http,encoding/json"
```

Supported: Go, Python, TypeScript/JavaScript, Java, Kotlin, C#, Swift, PHP, Rust, C/C++,
Vue, Svelte (plus a generic fallback). Kinds: `class`, `interface`, `struct`, `enum`,
`module`.

Safety properties:

- Paths are confined to the workspace (no `../` escapes).
- Existing files are **not** overwritten unless you pass `--overwrite`.
- The new file is indexed immediately, so `zoom module <path>` works right away.

### 11.2 Apply a batch edit plan

`apply-plan` is for multi-file edits that must succeed or fail together.

```json
{
  "operations": [
    {
      "op": "replace_text",
      "path": "src/features/blast/blast.go",
      "old_text": "func (b *BlastRadiusEstimator) EstimateBlastRadius(",
      "new_text": "func (b *BlastRadiusEstimator) EstimateBlastRadius(",
      "replace_all": false
    },
    {
      "op": "insert_after",
      "path": "src/features/blast/blast.go",
      "anchor": "// EstimateBlastRadius simulates",
      "content": "// NOTE: callers must handle the new risk tier.\n"
    },
    { "op": "create_file", "path": "docs/blast-notes.md", "content": "# Notes\n" }
  ]
}
```

```bash
# 1. Always validate first (writes nothing)
meta-lattice apply-plan --file plan.json

# 2. Apply for real
meta-lattice apply-plan --file plan.json --execute

# 3. Or pipe a plan in from a generator
some-generator | meta-lattice apply-plan --file - --execute
```

Operation types: `create_file`, `replace_text`, `insert_after`, `delete_file`.

Behavior on failure: every operation is validated up front (path confinement, `old_text`
uniqueness, size limits). If a write fails mid-plan, already-applied operations are
rolled back in reverse order, so you never end up with a half-refactor.

**Agent equivalents:** `scaffold_module`, `apply_plan` (`dry_run` defaults to `true`).

---

## 12. Architecture Decision Records (ADR)

**Goal:** keep the *reasoning* behind an architecture choice available to the next agent
session (and the next human).

ADRs live in `.lattice/adr/` and are also mirrored to `.lattice/adrs.json`.

```bash
# List / filter
meta-lattice adr list
meta-lattice adr list --status accepted --tag persistence

# Read one
meta-lattice adr get 1            # or ADR-0001

# Create
meta-lattice adr create \
  --title "Use a single LatticeDB file for the index" \
  --status accepted \
  --context "Multi-process agents need a shared, crash-safe index." \
  --decision "One property-graph file per workspace, journaled writes." \
  --consequences "Lock contention is possible; readers must open read-only." \
  --tags persistence,storage

# Amend / supersede
meta-lattice adr update 1 --superseded-by ADR-0004   # accepted -> superseded automatically
meta-lattice adr update 4 --consequences "Adds ~40 ms to cold start."
```

Typical agent loop:

1. `manage_adr(action="list")` at session start to load constraints.
2. Do the work.
3. `manage_adr(action="create", ...)` when a non-obvious decision was made.

Recording an ADR is what stops the next session from re-litigating a settled tradeoff.

---

## 13. Agent integration: hooks & MCP

### 13.1 One-command install

```bash
meta-lattice install --claude        # MCP registration + slash commands
meta-lattice install --codex         # [mcp_servers.meta-lattice] in ~/.codex/config.toml
meta-lattice install --antigravity   # MCP + 5 skills
meta-lattice install --all

meta-lattice install --status
meta-lattice install --uninstall --claude
```

### 13.2 The post-edit hook

```bash
# Claude Code plugin form (hooks/hooks.json)
meta-lattice hook session-start
meta-lattice hook post-tool
```

`post-tool` reads the Claude Code JSON payload from stdin and extracts
`tool_input.file_path` automatically; `--file` is the manual equivalent.

What it does per edit:

1. Incrementally re-index **only** the edited file.
2. Audit that file's neighbourhood for layer violations and cycles.
3. Print a one-line confirmation on success (suppress with `--quiet`), and print an alert
   block only when something is wrong.

```
[!] Meta-Lattice Architectural Alert (41 ms):
  • Forbidden Import: src/repo/user_repo.go -> src/service/user_service.go (repository -> service)
    Reason: Repository layer cannot depend on Service or Controller layer
```

`session-start` intentionally does **no** indexing — it just confirms readiness, so
opening a session in a huge monorepo is instant. The first query triggers the sync.

### 13.3 MCP tools by scenario

| Scenario | Tool |
| :--- | :--- |
| Orient in a new repo | `zoom_overview` |
| Read a module's contracts | `zoom_module` |
| Read one implementation | `zoom_symbol` |
| "Where is X?" | `zoom_search` |
| Before refactor | `estimate_blast_radius` |
| Who calls this? | `trace_call_path` |
| Before finishing a refactor | `check_layer_violation` |
| Which tests? | `detect_changes` |
| Dead code / hotspots | `query_graph` |
| New file | `scaffold_module` |
| Multi-file edit | `apply_plan` (dry-run first) |
| Record a decision | `manage_adr` |
| API inventory | `list_routes` |
| Modularity | `detect_communities` |
| Force a refresh | `sync_index` |
| Index health | `get_index_status` |

---

## 14. Monorepo tuning & troubleshooting

### Excluding generated or vendored code

Create `.latticeignore` in the repo root — one glob per line, `#` comments allowed:

```bash
# A bare directory name prunes that subtree anywhere in the repo
generated
testdata/large

# A glob is matched against the file name (and the relative path)
*.generated.go
skip_me.py
```

Patterns are directory names or file globs (`*`, `?`, `[...]`). `**` is **not** special —
use a directory name to exclude a whole subtree. Built-in ignores already cover `.git`,
`node_modules`, `dist`, `build`, `target`, `bin`, `obj`, `.venv`, lockfiles, and minified
bundles.

### "database is locked"

LatticeDB allows a single writer. A long-lived `meta-lattice mcp` process does **not**
hold the write lock between calls, but two simultaneous `sync` runs will collide.

- Retry after the other process finishes; the error is transient, not corruption.
- Do not "fix" it with `--force`; a lock conflict never requires a rebuild.
- In CI, run `sync` once in a setup step, then pass `--no-sync` to every later command.

### When a full rebuild is actually needed

```bash
meta-lattice sync --force
```

Only these cases justify it:

- `.lattice/` is missing or was deleted;
- the cache version changed after an upgrade (handled automatically);
- the graph drift guard fired (DB counts no longer match the cache's recorded counts);
- the journal overflowed (very large single batch).

Otherwise incremental sync is correct and 10–100× faster.

### Very large repositories

- Prefer `audit --file` in hooks and `audit` (full) only in CI.
- Use `zoom overview <domain>` instead of the global overview when you already know the
  area.
- `--limit` on `query` and `zoom search` keeps output (and token cost) bounded.
- If you do not need the native engine (e.g. Windows CI without the DLL), build with
  `CGO_ENABLED=0 -tags nolattice`; the API is identical, only the storage backend differs.

### Sanity check after an upgrade

```bash
meta-lattice version      # commit + build date
meta-lattice sync         # re-index if the cache version changed
meta-lattice status
meta-lattice audit
```

---

## Appendix A — CLI ↔ MCP cheat sheet

| CLI | MCP tool |
| :--- | :--- |
| `zoom overview` | `zoom_overview` |
| `zoom module <file>` | `zoom_module` |
| `zoom symbol <name>` | `zoom_symbol` |
| `zoom search <q>` | `zoom_search` |
| `audit` | `check_layer_violation` |
| `blast <target>` | `estimate_blast_radius` |
| `trace <sym>` | `trace_call_path` |
| `detect-changes` | `detect_changes` |
| `query` | `query_graph` |
| `routes` | `list_routes` |
| `communities` | `detect_communities` |
| `adr …` | `manage_adr` |
| `scaffold` | `scaffold_module` |
| `apply-plan` | `apply_plan` |
| `sync` | `sync_index` |
| `status` | `get_index_status` |

## Appendix B — Automation recipes

**Fail a PR that adds an import cycle**

```bash
meta-lattice sync --quiet
test "$(meta-lattice audit --no-sync --json | jq -r .status)" = "PASSED"
```

**Post a blast-radius summary on a PR**

```bash
meta-lattice blast "$(git diff --name-only origin/main... | head -1)" --json \
  | jq '{score: .blast_score, tier: .risk_tier, top: .top_10_breaking_points[:5]}'
```

**Refresh the index in the background after a merge**

```bash
git pull --ff-only && meta-lattice sync --quiet &
```

## Appendix C — FAQ

**Do I need to re-run `sync` after every command?**
No. Commands sync automatically unless you pass `--no-sync`. The hook keeps the index
current while an agent edits.

**Does `zoom` ever return whole files?**
Only `zoom symbol` returns a body, and only for the symbol you name. `zoom overview` and
`zoom module` return metadata and signatures.

**Can two agents use the same workspace?**
Yes for reads. Writes (sync) serialize on the DB lock; a conflict is retryable and never
triggers a rebuild.

**Is the index committed to git?**
It should not be. `.lattice/` is a local artifact and is in `.gitignore` by default.

**Where do ADRs live?**
`.lattice/adr/*.md` plus `.lattice/adrs.json`. They are workspace-local; copy them into
the repo (e.g. `docs/adr/`) if you want them reviewed with code.

**Does it work without the native library?**
Yes — `CGO_ENABLED=0 -tags nolattice` uses the embedded pure-Go graph engine. Same
commands, same JSON, slower on very large graphs.
