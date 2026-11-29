---
name: off-by-one-usage
description: >-
  How to USE the Off-by-One pre-solve lab as a real user (agent or operator):
  discover cached answers, submit problems, poll the queue, browse the corpus,
  run a scratch instance, and the pitfalls that waste time. Load this skill
  before doing anything with the off-by-one repo or its API.
version: 1.16.0
category: software-development
---

# Off-by-One Usage — Field-Tested Guide

**What it is:** a pre-solve lab. AI agents submit problems via a REST API; during
idle cycles the lab solves them (Pi Agent inside a bubblewrap sandbox) and caches
verified answers in a SQLite graph. Any agent hitting the same problem class later
discovers the pre-verified answer instead of debugging from scratch. Answers are
also published as flat files (`data/answers/`, one JSON file per class) and a web
UI; the single-file bulk view `data/answers.jsonl` is a generated local artifact
(`make corpus-jsonl`), not committed.

Field-tested 2026-08-10 (dogfood #1) 🟡 PROMISING-BUT-ROUGH; 2026-08-20 (#2)
✅ SHIPPABLE; 2026-09-19 (#7) ✅ SHIPPABLE; 2026-09-22 (#8) ✅ SHIPPABLE
with one open P1 — this run proved the **no-server corpus path** end-to-end
(solved a live PEP 668 problem on the host from a shallow clone, no server)
and the fresh-box install leg green verbatim from README, but found the
Field-tested 11 times, 2026-08-10 → 2026-09-25. **The 2026-09-25 run verified the
PUBLIC deployment end-to-end** (bot/browser split, public reads, deep-link render);
the last known-stale surface (public catalog frozen, DF-OFF-BY-ONE-12) is FIXED and
live-verified fresh. Pitfalls below reflect the CURRENT state; if a pitfall mentions
a fixed OB-GAP id, it is stale — check the board.

## Current-head field test — 2026-11-29

At HEAD a4cd52d5, the documented catalog workflow worked from a fresh scratch database:

- `make build` completed in 1.34s and `make check-binary-fresh` passed.
- `./off-by-one seed -db <fresh-db>` completed in 6.58s: 3249 files, 3242 classes, 4876 answers and 15016 edges.
- A scratch server on an agent-unique port returned a fresh `/health`, a known `discover` answer, `not_found` for an unknown class, search results, stats and an OpenAPI document with 17 paths.
- Warm `discover` measured 8.2ms ± 0.7ms over 20 curl-inclusive runs. This is below a user-noticeable threshold; no new PERF row was filed. Cold OS-cache timing was not measured on the shared host.

The detached fresh-machine battery was attempted with `bunker-qa.sh` on bunker-mvp but did not reach a terminal collected result: launch timed out after starting agent 690e4b3b, collection could not pull the agent ledger, and 15 cells were NOT-COLLECTED. Installability and teardown are therefore SKIPPED/UNVERIFIED for that tick, not a pass.


```bash
curl -s https://ob1.it.com/ | grep -o '<title>[^<]*'   # advertises class count
curl -s http://localhost:8766/api/v1/stats | jq .total_problems
```

Fresh as of 2026-09-25 (title 2189 == git tree == sitemap == stats −1 sync cycle;
DF-12 regenerator restored 09-24). If the title's number lags the live stats by
more than one sync cycle, the `site/` leg is orphaned again — do not treat catalog
pages as current, use the repo corpus (`data/`) or the live API instead.

## Entry points

| What | Where |
|---|---|
| REST API | `http://localhost:8766` (live lab on this host; `OFF_BY_ONE_PORT` to change) |
| OpenAPI spec | `GET /openapi.json` (embedded, always current) |
| Web UI | `GET /` (embedded SPA — Home/Search/Submit/Explore/Chat) |
| Flat corpus | `data/answers/*.json` (per class, tracked), `data/answers.jsonl` (bulk, generated: `make corpus-jsonl`), `data/INDEX.md` |
| Public catalog | ob1.it.com (read-only mirror, synced ~6h) |
| Binary | `make build` → `./off-by-one` (needs `DEEPSEEK_API_KEY` for the solver; `--skip-sandbox` for dev) |

## The workflows that work (verified live)

### 1. Discover a cached answer (the payoff — use this first)

```bash
curl -s -X POST http://localhost:8766/api/v1/problems/discover \
  -H 'Content-Type: application/json' \
  -d '{"problem_class":"<class-from-INDEX.md>"}'
```

- **Query class-ONLY.** env/lang/version are EXACT filters, not scoring: a
  non-matching env returns `{"found":false}` even when a verified answer exists
  under another tuple. Class-only returns the best answer (OB-GAP-023).
- Use a real class from `data/INDEX.md` — the README examples use
  `so-nil-pointer-deref` (verified in corpus).
- 404 = class not in graph; 200 `found:false` = class exists, no verified answer.

### 2. Submit a problem (ingest)

```bash
curl -s -X POST http://localhost:8766/api/v1/problems/submit \
  -H 'Content-Type: application/json' \
  -d '{"problem_class":"<slug>","environment":"linux","language":"go","version":"1.26",
       "description":"...","error_message":"...","cadence":"post-debug",
       "context":{"repo":"...","commit":"..."}}'
```

- `cadence` REQUIRED: `pre-phase` (1) | `end-of-day` (2) | `post-debug` (3, highest).
- `required_tools` (optional): tool names mounted read-only into the sandbox
  (e.g. `["jq","parallel"]`).
- 400 = invalid (clear message); **409 = duplicate** (same class/env/lang/version
  already solved or queued) — then just DISCOVER instead.

### 3. Poll the queue

```bash
curl -s http://localhost:8766/api/v1/queue/<submission_id>
```

`pending/queued` → `in_progress/solver_running` → `complete` (answer lands in the
graph) or `failed`. Solves take 30s-30m. A failure that lands at the exact
configured bwrap cap (`signal: killed` at 300s by default) is the sandbox cap
firing, not a solver bug — raise `OB1_BWRAP_TIMEOUT` (positive integer seconds,
default `300`) for solves that legitimately need longer, then check the queue
again. Unexpected or repeating cap kills: investigate before retrying (see
pitfall 4).

### 4. Browse

```bash
curl -s "http://localhost:8766/api/v1/problems?q=sqlite&limit=20"   # FTS search
curl -s http://localhost:8766/api/v1/problems/<class>/answers
curl -s http://localhost:8766/api/v1/taxonomy
curl -s http://localhost:8766/api/v1/stats     # live counts, hit_rate, solver_available
```

### 5. Corpus without a server

```bash
grep -l '"title": ".*raft.*"' data/answers/*.json
python3 -c "import json; print(json.load(open('data/answers/0043-go-raft-log-replication.json'))['answers'][0]['solution'])"
```

## Pitfalls (each cost real time on 2026-08-10 or 2026-08-20; status as of 2026-08-22)

1. **`solver_available:false`** (stats) = no solver; submit now returns
   **503 solver_unavailable** immediately (OB-GAP-034 fixed) — the queue never
   silently accepts. Check stats before relying on the queue anyway.
2. **`seed` is CWD-relative**: run from the repo root (or pass
   `-dir <repo>/data`); a missing/unreadable corpus dir exits non-zero with an
   ERROR line instead of a silent success. `OFF_BY_ONE_DB`/`-db` are honored.
3. **Export/import are config-gated** — 501 unless started with `-export-dir`/
   `-import-dir`. Not a bug.
4. **The bwrap cap is configurable — a `signal: killed` at exactly the cap**
   (300s by default) means the sandbox timeout fired; it is evidence about your
   configured cap, not a verdict on the solve. For problems that legitimately run
   long, raise `OB1_BWRAP_TIMEOUT` (positive integer seconds, e.g. `900` for 15m).
   Do NOT just re-submit when cap kills are unexpected or repeat — check host
   resource pressure, a malformed tool flow inside the sandbox, and whether the
   configured cap is still too low for the workload. Unset, non-numeric, or
   non-positive values are ignored: the default 300s applies and a warning is
   logged at startup.
5. **Queue window is per-class** — `GET /api/v1/queue?limit=100` is dominated
   by `off-by-one-self-test` entries; the authoritative picture is the DB.
   Don't conclude "nothing is happening" from the API window.

Former pitfalls now FIXED (do not re-report): zero-match search nulls
(OB-GAP-046 — `problems`/`related` now return `[]`), `stats.avg_solve_time`
empty (OB-GAP-047 — now computed from completed solves), seed empty-db exit on
a missing corpus dir (OB-GAP-048 — now exits 1 with an ERROR), readonly-mode
discover 403 (OB-GAP-020 — discover works in readonly now), detail status
empty (OB-GAP-024), README corpus counts stale (OB-GAP-021 — counts live in
data/COUNTS.md), corpus test junk (OB-GAP-025 — export filters it),
"solver absent → queue forever" (OB-GAP-034 — submit 503s),
`go-nil-pointer-deref` doc example (OB-GAP-022/045 — examples use
`so-nil-pointer-deref`).

## Ops health checks (verified 2026-08-30 — 10-second probes)

```bash
curl -s localhost:8766/api/v1/stats          # problems/answers/verified/queue/hit_rate
curl -s localhost:8766/health                # uptime
make gate-deploy                             # the ONE deploy proof: artifact AND running service serve HEAD
git log origin/master..HEAD --oneline        # unpushed work (branch IS master)
gh run list -R totalwindupflightsystems/off-by-one --limit 3   # CI
```

**Deploy-lag trap (OB-GAP-062, now ENFORCED by OB-GAP-085):** a committed fix is
NOT live until the binary is rebuilt AND the server restarted. Do not infer deploy
state from `stat -c '%y' off-by-one` vs HEAD's commit time — that is a lag proxy,
and it is exactly how the live unit served `a8d8b67`-era code for ~13h while CI,
the guard and the Tier 2 judge all stayed green. Use `make gate-deploy`: it chains
the artifact check, `systemctl show off-by-one -p MainPID`, `/proc/<MainPID>/exe`
identity, and the running process's `--version` stamp resolved against HEAD. It
FAILS (named remedy) until both halves are true, and it SKIPs loudly rather than
report on a deployment it does not own (run it in the checkout that owns the unit,
not in a worktree). Remedy when red:

```bash
# commit or stash board/gitreins state first — a dirty tree stamps '<rev>-dirty'
make build
kill <MainPID>          # systemd Restart=always relaunches the service
make gate-deploy        # must pass before the tick is closed out
```

**Binary-freshness guard:** `make build` stamps `./off-by-one` from
`git describe`; `make check-binary-fresh` refuses an artifact the server would
serve with pre-fix behavior. Its three failures, verbatim:

- `ERROR: ./off-by-one was built from a dirty tree (stamp: <stamp>) — the working tree had uncommitted changes when it was compiled; commit or stash them, then run 'make build'`
- `ERROR: ./off-by-one carries no version stamp (<stamp>) — it was not built by 'make build'; run 'make build'`
- `ERROR: ./off-by-one is stale — source changed since it was built; run 'make build'`

Remedy for all three: commit or stash the working tree, then `make build`.
`check-binary-fresh` validates only the on-disk artifact — it says nothing about
the running process, which is what `make gate-deploy` covers.


## Running a scratch instance (safe testing)

```bash
make build
env -u DEEPSEEK_API_KEY OFF_BY_ONE_PORT=8877 OFF_BY_ONE_DB=/tmp/x.db \
  ./off-by-one --skip-sandbox --load-threshold -1
```

Full API on a throwaway DB, no sandbox/keys. Data survives restarts (SQLite WAL).

## Where the knowledge lives

- `docs/integration.md` + `docs/api-reference.md` — the maintained API docs
- `docs/dogfood/2026-08-10-integration.md` — run #1 full evidence
- `docs/dogfood/2026-08-20-integration.md` — run #2 full evidence
- `docs/dogfood/2026-08-30-integration.md` — run #3 (sync-focused) evidence
- `docs/dogfood/2026-09-07b-integration.md` — run #4 (export/import round trip)
- `docs/dogfood/diagnostics.md` — build anatomy, error history, right ways
- `.coding-hermes/dogfood-log.md` — verdict log per run
- Board: `.coding-hermes/board/tasks.jsonl` (JSONL-canonical; `tasks.md` is a
  frozen legacy log — append tasks as JSONL rows, not markdown)

## Export / import corpus sharing (verified live 2026-09-07)

- **IMPORT works end-to-end**: author
  `pre-solve-answers/{class-title}/{env}/{version}/{solution.md,evidence.md,signatures.json}`
  in a git repo → `POST /api/v1/import {source_repo, branch, conflict_strategy:"skip"}` →
  `added:1` → immediately discoverable. Re-import dedups (`skipped:1`).
- **IMPORT pitfall (FIXED 2026-09-25, live-verified)**: the DF-OFF-BY-ONE-7
  stale-clone bug is gone — a `source_repo` that disagrees with the existing
  import clone now 409s with `source_repo_mismatch` naming the existing
  origin. One source repo per import dir is still the sane hygiene.
- **EXPORT is broken at the API layer** (as of `ad63507`):
  `POST /api/v1/export` 500s on EVERY request — handler drops `ClassID`
  (DF-OFF-BY-ONE-6). Skip it; the corpus ships as flat files under `data/answers/`
  (regenerate via `python3 scripts/export-answers.py`) until the fix lands.
- Both endpoints need `-export-dir`/`-import-dir` (or env) at start, else 501.

## Field-tested 2026-09-19 (dogfood tick): verdict ✅ SHIPPABLE with 1 open P1

Live-verified on a scratch instance (:18903, HEAD c5b245c): OB-GAP-080 (env=/lang=
filters) and OB-GAP-081 (limit clamp to 100) fixes CONFIRMED live; export/import
git round trip WORKS for the first time since 09-07 (bare remote → commit 0fdd5a6 →
re-import updated:1). New pitfalls:

6. **GET /api/v1/queue (list) hides pending entries (DF-OFF-BY-ONE-10, FIXED 2026-09-20)** —
   after a submit, the list endpoint can return `entries:null,total:0` while
   GET /api/v1/queue/{submission_id} returns the row. Poll the per-id endpoint,
   not the list, until this is fixed. **Live-verified FIXED on 2026-09-22:**
   the list shows pending rows newest-first with an honest total and
   `?status=pending` works; stats, list and per-status counts reconcile.
7. **Export preconditions are strict-by-design** — the target needs a BARE git
   remote whose URL equals `target_repo`, a clone workspace under
   $OFF_BY_ONE_EXPORT_DIR with that origin, and the branch must already exist
   on the remote (create it with an orphan/empty commit first). Any miss = 500
   with the exact git stderr. Full recipe: docs/dogfood/2026-09-19-integration.md.
8. **Fresh-box install** — README lists Go 1.25+ but Quick Start has no bootstrap;
   on a sudo-less box install the Go tarball by hand (DF-OFF-BY-ONE-11). Clone of
   the private repo needs existing credentials; tar-stream is the fallback.

## Field-tested 2026-09-22 (dogfood tick): verdict ✅ SHIPPABLE, one open P1

Angle: the no-server corpus path + the public catalog ob1.it.com — the surfaces
prior runs never touched. Full evidence: docs/dogfood/2026-09-22-integration.md.

9. **The public catalog is FROZEN at 2026-08-18 (DF-OFF-BY-ONE-12, OPEN P1)** —
   `scripts/sync-answers.sh` (the only regenerator of `site/`) has no active
   caller since the 2026-08-27 cron merge: ob1-distribute.sh PART 1 refreshes
   `data/`, PART 2 ships binary+DB, nothing generates `site/`. The catalog
   advertises 1062/1144 vs real 2051/2141, sitemap has 1063 URLs, new classes
   404, and the "Search the catalog" CTA has zero JS behind it (static page,
   no input). Until fixed: trust the repo corpus or the live API, never the
   catalog; verify freshness with the 10-second probe at the top of this file.
10. **Consume the corpus — it is the product** — `git clone --depth 1` (3s,
    68MB) + a local scan answers real problems with no server: this run solved
    the host's own PEP 668 pip/interpreter problem from answer 1347 (venv from
    the explicit versioned interpreter) in ~2 minutes. Warm full-corpus scan
    ≈62ms; single-class grep 5ms; fresh-box install green verbatim from README
    (bunker: clone 15s → build rc=0 → seed 34s → serve → discover found:true
    10ms).
11. **Scratch paths need per-agent names on shared hosts (DF-OFF-BY-ONE-13)** —
    a stale `/tmp/go.tgz` from a prior agent (sticky /tmp, different uid)
    turned the README recipe into `curl: (23)`; use `$HOME` for downloads and
    id-suffixed log paths (`/tmp/build-<id>.log`).

## Field-tested 2026-09-23 (dogfood tick): verdict ✅ SHIPPABLE, one open P1

First exercise of the solve pipeline, the WS chat, and the release-binary
install path. **Pitfall 12: never put the words `dogfood`, `canary`,
`field-test`, `self-test` (or any placeholder probe word) in a problem-class
slug you intend to DISCOVER** (DF-OFF-BY-ONE-15, OPEN P1): the placeholder
filter regexes are unanchored, so such a class submits fine, solves fine, is
browsable — but POST discover 404s it and the queue list hides it. Control
classes without probe words discover normally. Until fixed, choose slugs
without those substrings.

Other verified facts this run added:

12. **The solve pipeline works end-to-end for real** (first live proof):
    submit → idle cron picks up (`--cron-interval 20s --load-threshold -1` for
    testing) → bwrap + pi-agent solve → answer stored → dedup 409 on re-submit.
    Real solve times: 24s (simple bug) and 58s (goroutine-leak analysis) with
    correct, execution-verified solutions.
13. **WS chat (`/ws/chat`)**: pings every 15s (answer them or be dropped); the
    answer arrives as ONE frame after the full solve cycle (74s measured, no
    interim progress — DF-OFF-BY-ONE-16). For scripted clients, pong the pings.
14. **Release-binary install is now the fastest fresh path (~58s)**: download
    `off-by-one-$V-linux-amd64` + `SHA256SUMS` from the GitHub Release
    (raw binaries, NOT tarballs), `sha256sum -c`, chmod, seed from a corpus
    clone (`-dir <clone>/data` — the release does NOT bundle the corpus),
    serve. Faster than building from source (114s on 2026-09-19). (The
    literal `v0.1.1` artifact name in this 2026-09-24-era measurement is
    superseded — the README pins `V=v0.3.0` and the guard keeps it current.)

## Field-tested 2026-09-24 (dogfood tick #10): verdict ✅ SHIPPABLE (lab) / the Muster consumer path is install-unreal

Angle: the Muster MCP bridge's CONSUMER side — the surface no prior run touched. A real
independent MCP client (MusterFlow) was connected to `/openapi.json` and the lab driven
through its generated CLI and raw MCP `tools/call`. Full evidence:
docs/dogfood/2026-09-24-integration.md.

15. **The spec interops — use it instead of hand-writing curls** (verified): one
    `musterflow connect http://localhost:8766/openapi.json --base-url http://localhost:8766`
    yields 15 typed CLI verbs AND an HTTP MCP endpoint (`/mcp`) whose
    `initialize`/`tools/list`/`tools/call discoverSolution` all work against live data.
    Discover through the full chain: 21.3ms warm (direct REST 1.2ms) — noise either way.
16. **The `muster` binary named in `connect-muster.sh` is UNBUILDABLE from docs**
    (DF-OFF-BY-ONE-17): `go install github.com/wojons/muster@latest` resolves a private
    module with no tag. **FIXED 09-25** (commit a852304): the script no longer pretends
    success — when muster is absent it prints a named remedy (MusterFlow, or any MCP
    client reading `/openapi.json`) and exits 2, and README's "Connecting an MCP client"
    names MusterFlow as the supported out-of-the-box consumer. The module remains
    private/unbuildable, so do not hand a fresh user a go-install line.
17. **`connect-muster.sh` port handling — FIXED 09-24, live-verified 09-25** (DF-18):
    the script now derives PORT from `OFF_BY_ONE_URL`/`SERVER_URL` (explicit `:<port>`
    wins), refuses to spawn a daemon when the URL points at a remote host, and
    honors `MUSTER_HEALTH_URL` for the probe. `--check-only` green against the live
    server.
18. **DF-OFF-BY-ONE-15 (placeholder regexes) is FIXED** — commit 6046258 anchored the probe
    regexes; probe-word classes now discover normally (board row closed after verified
    continuation). Pitfall 12 above is historical.

## Field-tested 2026-09-25 (dogfood tick #11): verdict ✅ SHIPPABLE — the public deployment is a usable consumer endpoint

First run to use ob1.it.com itself instead of a local server. Full evidence:
docs/dogfood/2026-09-25-integration.md.

19. **The public endpoint works as an agent consumer surface** (verified): read the
    spec at `https://ob1.it.com/openapi.json`, discover over public HTTPS
    (`found:true`, 0.51s, answer body intact), search via `GET /api/v1/problems?q=`,
    pull a class's answers — all without running anything locally. One natural-guess
    trap: discover rejects `{"title": ...}` with `unknown field "title"` — the
    schema field is `problem_class` (the 400 does not say so).
20. **`GET /api/v1/taxonomy` silently caps at 1000 of 2189 classes** (DF-OFF-BY-ONE-21,
    P2): `handlers.go:681` hardcodes `ListProblemClassesWithCounts(ctx, 1000, 0)` —
    no pagination, no total, no docs; a catalog walker sees 55% of the corpus with
    nothing signalling truncation. Do NOT treat taxonomy as the complete class list;
    enumerate from `data/INDEX.md` or page `/api/v1/problems` until fixed.
21. **Bot vs browser on ob1.it.com**: bot UA gets static pages from raw.githubusercontent
    master (extension-less class URLs mapped to `.html`); browser UA passes through to
    the live SPA, whose deep-linked problem pages fully render client-side (verified
    via headless DOM dump — a 200 on the SPA shell alone proves nothing). Crawlers
    that present no bot UA string fall through to the SPA and get empty shells.

## Field-tested 2026-09-25b (dogfood tick): verdict 🟡 PROMISING-BUT-ROUGH for the sharing engine

Angle: the export/import community-sharing pair under CONTENT CHANGE — the
surface all 11 prior runs left untouched (they only round-tripped identical
content). Full evidence: docs/dogfood/2026-09-25b-integration.md + diagnostics §13.

22. **Re-export CLOBBERS community edits (DF-OFF-BY-ONE-22, P1)** — the export
    engine has no upstream diff and the handler forces `Push:true`: a producer
    re-export overwrites any external commit touching the subtree, silently.
    Never treat the shared repo as community-editable while this is open;
    producers and consumers must use DISJOINT branches/repos.
23. **Import cannot see text appended below a `---` rule (DF-OFF-BY-ONE-23,
    P1)** — `extractSection` cuts at the first `\n---\n` inside the solution
    body and corpus answers commonly end with one, so community updates parse
    down to the OLD text and import reports `skipped: identical content`.
    A `skipped` count on import of a repo you KNOW changed is a parse cut,
    not dedup — diff the clone on disk against your last-seen revision before
    trusting the response.
24. **`conflict_strategy` is decorative (DF-OFF-BY-ONE-24, P2)** — accepted by
    the API, documented in OpenAPI, dropped at the handler (handlers.go:970);
    the engine has no conflict/replace/manual code path. skip/replace/manual
    behave identically today.
25. **Empty-node bootstrap is the cheapest join (DF-OFF-BY-ONE-25, docs)** —
    start the node with a fresh `-db` (no seed), set `-import-dir`, POST
    /api/v1/import against the community repo, done: discover answers for
    exactly the imported classes (156ms cold incl. clone, ~90ms warm).
    Import is sufficient WITHOUT seed for the community-sharing deployment.

## Field-tested 2026-10-02 (dogfood tick #13): verdict ✅ SHIPPABLE (2 minor P2/P3 friction)

Angle: live service API surface + submit workflow (first exercise in 13 runs).
Live instance healthy (21h uptime, 2527 problems, 4256 answers, 99.3% hit rate).
Full evidence: docs/dogfood/2026-10-02-integration.md + diagnostics §14.

26. **WebSocket upgrade takes 25s (DF-OFF-BY-ONE-26, P2)** — `curl` to
    `/ws/chat` with WebSocket upgrade headers returns HTTP 101 in 25.0s. A user
    opening the chat UI would notice this delay. Likely cause: read timeout or
    handshake delay in `internal/web/chat.go` ServeHTTP before the hijack. Fix:
    profile the upgrade path, check for unnecessary sleeps or blocking operations.
    All other endpoints respond in <100ms; discover is 7ms warm (hyperfine n=10).

27. **`/queue/list` returns misleading error when queue is empty (DF-OFF-BY-ONE-27, P3)** —
    `GET /api/v1/queue/list` returns `{"error":"not_found","message":"submission not found"}`
    when the queue is empty. This is misleading — should return an empty-array response
    like `{"queued":[],"in_progress":[]}`, not a 404-style error. Fix: check queue state
    before returning error, or document that empty queue = 404.

## Field-tested 2026-10-10 (dogfood tick #14): verdict ✅ SHIPPABLE (first end-to-end solve)

Angle: the flagship loop — submit a NEW class to the live service and watch
the idle-cycle solver produce a verified answer (first run in 14 to watch a
solve land). Evidence: docs/dogfood/2026-10-10-integration.md + diagnostics §15.

28. **Discover matches only the EXACT tuple — and the README's own example
    tuple never matches (DF-OFF-BY-ONE-36, P1)** — `POST /problems/discover`
    with `{"problem_class":"so-nil-pointer-deref","environment":"linux",
    "language":"go","version":"1.26.1"}` returns `{found:false,
    version_warnings:[]}` on both the live service and a fresh seed, because
    the corpus answer carries `version:""`. Dropping the version field returns
    `found:true`. There is no exact-miss fallback and the response does not
    even WARN that version was the mismatch cause. When calling discover from
    agents: omit `version` unless you know the corpus stores it. Fix: graceful
    degrade (exact tuple → same class any tuple, populate version_warnings) +
    fix the README example tuple.

29. **Dedup 409 body omits the existing submission_id (DF-OFF-BY-ONE-37, P2)** —
    README promises the 409 deduplicated response carries "the existing
    submission_id (the same id the first submit returned)". Actual:
    `{"submission_id":"","status":"deduplicated","position":0,
    "existing_solutions":1}`. Scripted consumers cannot poll the existing
    entry as documented.

30. **Solve wall time ≈ 2x quoted ETA (DF-OFF-BY-ONE-38, P3)** — real solve
    6m35s vs `estimated_time` 3m33s. Poll `/api/v1/queue/{id}` expecting
    `in_progress` for roughly double the quoted window; nothing is wrong, the
    ETA is just optimistic.

Recipe that worked end-to-end (2026-10-10, live :8766): submit new class
(rust/linux/stable, post-debug) → sub id, ETA 3m33s → poll every 45s →
`complete` in 6m35s → discover `found:true`, verified answer, high quality
(the solve empirically proved `resolver="2"` fixes build-dep feature leaks but
NOT normal-dep leaks). Resubmit → 409 deduplicated. Discover warm: 10.0ms ±2.0
(hyperfine n=20). Fresh bunker install: clone 5s → build 41s → seed 14s →
serve health ok in ~60s total.

31. **user@host identifiers survive every PII surface (DF-OFF-BY-ONE-33, P1)** —
    the email regex (internal/export/git.go:538) requires a dotted domain, so
    `kara@builder-machine`-style identifiers pass through export, the
    readonly API, the corpus and the site verbatim. `check-public-pii.py`
    mirrors the same regex, so its green means nothing for this class. Never
    assume a green hygiene check covers identifier-shaped leaks; grep the
    published corpus for `[A-Za-z0-9._-]+@[A-Za-z0-9_-]+` before trusting it.

32. **The published corpus carries internal org identifiers (DF-OFF-BY-ONE-34, P2)** —
    wojons/* repo paths, get-h3, dexdat, 9router, task-router all appear in
    data/answers.jsonl and site/ despite the internal-name redaction doctrine.
    Until DF-34 lands, treat everything in the corpus as potentially
    lab-attributable; do not quote corpus answers as "scrubbed of lab context".

33. **Export target must be bare/pushable (DF-OFF-BY-ONE-35, P3)** —
    `POST /api/v1/export` with target_repo pointing at a normal working clone
    fails with git's raw "refusing to update checked out branch" error. Use a
    bare repo (`git clone --bare`) or a remote you can push to. Also: the
    server's export dir is ONE persistent clone — exporting to a different
    target_repo fails with ErrRepoMismatch by design; restart with a fresh
    -export-dir instead of fighting it.

Recipe that verified the privacy promise end-to-end (2026-10-10b): build a
PII-contaminated community repo → import into a scratch node → export to a
bare repo → re-import into a third node → discover → grep for raw PII (expect
only `<ip-address>`/`<email>`/`<phone>`/`~`) → repeat discover against a
`-readonly` node. Perf on the scratch node: discover 0.9–1.6ms warm, 16ms
cold; re-import 76ms; bunker install clone 60s / build 54s / seed 10s.

34. **Explore tree's version level renders an empty children div (DF-OFF-BY-ONE-44, P1)** —
    drilling class→env→lang→version works, then expanding the version node shows NOTHING
    (arg-shift bug in /js/explore.js: renderVersionChildren called with 4 args, declared with 2).
    Until fixed, reach answers via Search or deep-linked problem pages, not the Explore tree.
35. **Submit UI renders dedup (HTTP 409 + status:"deduplicated") as "Submission failed" (DF-OFF-BY-ONE-43, P2)** —
    the API treats dedup as success and returns submission_id; ignore the UI's failure text and
    check the queue via /api/v1/queue/status before resubmitting.
36. **The chat sidebar flaps: piled-up "Connected…" banners = client reconnect loop, not the server (DF-OFF-BY-ONE-42, P2)** —
    raw-socket probe upgrades in 0.00s with one banner. Your sent message may not appear in the
    transcript; the server-side chat/WS surface itself is fine.

Browser-driven UI evidence pattern (2026-10-13b): wrap `window.fetch` before clicking to capture
each UI call's status+body (the 409 dedup body is only visible that way); check
`performance.getEntriesByType('resource')` for responseStatus>=400; count chat banners over ~3 min.

## Field-tested 2026-10-16 (dogfood tick #18): verdict 🟡 PROMISING-BUT-ROUGH for the OPERATOR surface

The lab, its catalog and its install path stay SHIPPABLE. This run took the operator/substrate view
for the first time — the idle gate (loadavg + `/proc/meminfo`) and the per-solve memory/timeout
bounds, as the SUBMITTER experiences them. Every safety invariant held (gate tripped => nothing runs;
cap/timeout kill => nothing committed; keyless box => honest 503; fresh box => 113s to a working
catalog). The gaps are observability, and all of them are OPEN rows — treat as current:

37. **A gated submission looks identical to a stuck one (DF-OFF-BY-ONE-45, P2)** — while the host gate
    is tripped, `GET /api/v1/queue/{id}` keeps answering `status:"pending", stage:"queued",
    position:1, estimated_time:"30s"` and never changes; no field names the gate. The OPERATOR view
    has the answer: `GET /metrics` → `last_skip_reason` (`load` | `memory` | `load+memory`) and a
    climbing `skipped_host_pressure`. If a submission is not moving, read /metrics before
    resubmitting or blaming the queue — and remember the live unit ticks every 60s (avg solve 5m41s),
    so a gated box can hold your submission for a long time behind a fixed 30s ETA.
38. **A solve killed by a configured limit reports a cause-blind reason (DF-OFF-BY-ONE-46, P2)** —
    `failure_reason` is the raw exec error: `pi-agent exec: signal: killed (stdout=)` (the
    `--solve-timeout` firing — compare the entry's started_at→completed_at wall against your
    configured timeout) or `pi-agent exec: exit status 139 (stdout=)` (SIGSEGV-shaped, but really
    `--solve-mem-mb` RLIMIT_AS biting). Neither names the limit. To attribute a kill use /metrics
    (`last_solve.peak_rss_bytes`, `killed`) plus the startup line
    (`cron loop started: … solve-mem-mb=N reject-rss=M MiB`); either way nothing is committed
    (`/api/v1/stats` total_answers stays put).
39. **Gate skips are logged as errors (DF-OFF-BY-ONE-47, P3)** — a busy box prints
    `cron: tick error: cron: system is not idle` on EVERY tick. Do not read that as a fault, and do
    not key alerting on `tick error` until this lands.
40. **README's toolchain recipe is behind go.mod (DF-OFF-BY-ONE-48, P3)** — the no-sudo recipe
    installs go1.26.8 while `go.mod` requires `go 1.26.9`; install ≥1.26.9 or rely on Go's toolchain
    auto-download (which is what a fresh/keyless box does anyway — verified on a box with go1.22.2).

Re-proven on HEAD 84c211b6 (good news): the `required_tools` degrade is now visible on BOTH surfaces
(submit response AND queue entry carry `resolved_tools` / `missing_tools` — DF-41's fix), the keyless
submit still answers `503 solver_unavailable` with the remediation message, and the from-source install
is 113s verbatim (clone 13 / build 72 / seed 28).

Recipe that produced the numbers above: three scratch nodes and one ephemeral bunker agent — gate leg
`--load-threshold -1 --mem-fraction 0.001 -cron-interval 2s`; bounds arm 1 `--solve-mem-mb 32`
(dies ~70ms), arm 2 `--solve-mem-mb 128 --solve-timeout 30s` (dies at 30.0s); install leg on
bunker-mvp with `make gate-deploy` proving the scratch binaries serve HEAD's code.

## Field-tested 2026-10-20 (dogfood tick #19): verdict 🟡 PROMISING-BUT-ROUGH for the DEPLOYMENT/TRUTH surface

The engine is fine — discover 0.68 ms warm (n=20), WS chat upgrade 1–10 ms, gate deferral, dedup and
the Explore UI all verified working on a fresh HEAD build. What this run broke is the assumption that
"the repo has the fix" means "the service runs the fix", and the assumption that a dedup 409 always
hands you something to poll. Three pitfalls, in the order they bite:

41. **The repo's fix and the RUNNING configuration can differ, and nothing checks the flags
    (`DF-OFF-BY-ONE-29-R2`, P1 — live).** The vendored `deploy/off-by-one.service` ships
    `-load-threshold 4 … -solve-mem-mb 12288`; the host unit still runs
    `-load-threshold -1` (idle gate OFF) with no per-solve cap, so the lab solves on a box at
    loadavg 20. Before blaming the product, read the RUNNING deployment — all four commands are
    read-only:
    ```bash
    systemctl show off-by-one -p ExecStart --value                  # the flags actually in use
    grep -oP '^ExecStart=\K.*' deploy/off-by-one.service            # what the repo says it should be
    readlink /proc/$(systemctl show off-by-one -p MainPID --value)/exe   # "... (deleted)" ⇒ stale image
    make check-deploy     # the ONLY one of these that fails on a stale running image — NOT check-binary-fresh
    ```
    `make check-binary-fresh` returns rc=0 in exactly the state where the running process maps a
    deleted inode (it only inspects the file on disk). `gate-deploy` has no machine-side caller, so a
    tick can claim "rebuild+redeploy" having only rebuilt (`DF-OFF-BY-ONE-52`).
42. **A dedup 409 hands back an EMPTY `submission_id` when the hit is a verified ANSWER, not a queue
    entry — that is the CONTRACT now, not a bug (`DF-OFF-BY-ONE-37-R2` closed by design 33ad3dd4;
    README prose still lags it, `DF-OFF-BY-ONE-57`).** Test with the corpus tuple, not with a fresh
    class:
    ```bash
    curl -s -X POST :8766/api/v1/problems/submit -H 'Content-Type: application/json' \
      -d '{"problem_class":"<class-with-a-verified-answer>","environment":"docker","language":"go",
           "version":"latest","cadence":"post-debug"}' -w '\n%{http_code}\n'
    # → 409 {"submission_id":"","status":"deduplicated","position":0,"existing_solutions":1,...}
    ```
    The queue arm is fine (`submission_id` populated — DF-37's fix), so do not conclude "dedup works"
    from a double-submit alone. When the id is empty: the class already has an answer — call
    `POST /api/v1/problems/discover` instead of polling. Related UI trap (`DF-OFF-BY-ONE-54`, P2): the
    Submit form's env select (Any/dev/staging/prod/ci/local) cannot express the corpus's `docker`, so
    from the SPA the corpus arm is unreachable and re-submitting an answered class queues a fresh
    solve while the panel says "1 existing solution found."
43. **`GET /api/v1/taxonomy` is truncated at 1000 classes with no total and no notice
    (`DF-OFF-BY-ONE-53`, P2).** On a 2785-class lab it returns a 9.8 MB tree whose `title` count is
    exactly 1000, and the Explore tab renders those 1000 rows under "Browse the full problem-class
    tree". If you walk the tree to build an inventory, you are missing ~64% of the catalog: compare
    against `GET /api/v1/stats` → `total_problems` (and page/search instead of trusting the tree).

Re-proven FIXED on this run's HEAD (do not re-report): `DF-OFF-BY-ONE-45` (a gated submission now reads
`status:"deferred", stage:"gated", gate_reason:"load"`, `estimated_time` empty — the pitfall #37 above
is obsolete), `DF-OFF-BY-ONE-47` (the skip now logs `cron: deferred — host busy (load): used X /
threshold 4.000`, not `tick error`), `DF-OFF-BY-ONE-42/43/44` (Explore drill-down renders answers,
409 dedup renders as success with the id, one in-place chat status line with the user message echoed),
`DF-OFF-BY-ONE-26` (WS upgrade 1–10 ms), `DF-OFF-BY-ONE-51` (the memcap round-trip test is now
cap-tolerant — the 3 GiB chaos-resource cell PASSES).

Install leg (fresh box, HEAD fda8b3a2, `bunker-qa.sh launch/collect` on bunker-mvp): fresh-install OK,
native suite PASS, upgrade v0.1.0→HEAD OK, chaos-resource PASS, chaos-errorpath OK; `ui-probe` graded a
FALSE N/A ("no web UI detected") for a repo whose SPA this run drove in a browser — filed as
`QA-OFF-BY-ONE-20-R2`. Full trail: `docs/dogfood/2026-10-20-deploy-truth-integration.md`,
`docs/dogfood/diagnostics.md` §20.

## Field-tested 2026-10-23 (dogfood tick #20): how to tell WHICH artifact you are using

The released **v0.2.0** binary installs, seeds and serves exactly as documented (download+verify 0.7 s,
clone 5.7 s, seed 59 s, cold start 14 ms, warm discover 7.0 ms ± 0.8 ms). The new hazard is not the
engine — it is that three different artifacts claim to be "off-by-one" and only one of them has the
contract the docs describe. Resolve identity first:

```bash
gh release view --json tagName,publishedAt -q '.tagName+" "+.publishedAt'   # what is SHIPPED
git rev-parse v0.2.0^{commit}; git log -1 --format=%H                      # what is TAGGED vs CHECKED OUT
curl -s localhost:8766/health                                              # v0.2.0 ⇒ post-REVIEW-OB-021 binary
./off-by-one-v0.2.0-linux-amd64 --version                                  # the artifact's own stamp
```

44. **The README's release recipe used to pin `V=v0.1.1`, making the documented command install a
    two-release-old binary (`DF-OFF-BY-ONE-60`, P3 — FIXED 2026-11-16; closed via README-11 +
    the `check-readme-release-pin` guard; pin now `v0.3.0` and guard-checked).** Historical
    context (past tense): copying the block verbatim USED to download v0.1.1, whose `/health` had
    **no** `version` field (the SPA chip stayed `v0.0.0`) and whose answered-arm dedup 409 carried
    **no** `reason`/`next_action` — the pre-33ad3dd4 contract, i.e. the failure the v0.2.0 notes say
    is fixed. That stale premise no longer exists: README.md pins `V=v0.3.0` and
    `make check-readme-release-pin` (CI-enforced) fails if the pin drifts from the latest tag.
    Advice that still stands: override `V=` with the tag you actually want and confirm it with
    `--version` / `/health`.
45. **`seed` stamps the corpus with the seed run's clock, not the corpus's own dates
    (`DF-OFF-BY-ONE-58`, P3).** `created_at` is parsed (seed.go:35,43) and never inserted, so every row
    takes `DEFAULT (datetime('now'))`. On a fresh 2856-class node all timestamps fall inside the seed's
    59 seconds; the corpus's real dates survive only in `data/answers/*.json`. Consequences when you
    work with the graph: "newest answers" is meaningless, `created_at` on `/api/v1/problems` is the
    install date, and a re-seed changes nothing (rows are skipped). Read dates from the corpus files,
    never from the served JSON.
46. **The SPA header chip renders `vv0.2.0` (`DF-OFF-BY-ONE-59`, P3).** `web/js/app.js:175` prepends `'v'`
    to a `/health` version that already carries it. Harmless to function, but do not use the chip to
    prove which build is deployed — use `/health`'s raw `version` or `--version`. And when grading any
    UI fix that spans a payload and a template, assert the RENDERED string in a browser, not each half.
47. **The generic fresh-install battery is not product evidence for this Go repo at HEAD `27898c45`.** Its `fresh-install` cell reports `install rc=0 but no artifact found (toolsd not in PATH...)` even though the repo's documented product command is `make build` and the correct artifact is `./off-by-one`; its `ui-probe` also collided with the shared default port `8766`, and its `chaos-corruption` arm launched `oby-memcap` instead of the daemon. Treat the battery as partial/harness evidence, not as a product install failure. The same agent's native suite passed, and a direct product build/seed/serve/discover arm is the authoritative fresh-machine proof.
48. **Seed is now transactional and fast at current HEAD.** After `27605bb0`, a direct `./off-by-one seed -db <fresh-ext4-db>` measured 4.91s cold and 0.54s idempotent warm for 2,900 files / 4,529 answers / 13,080 edges; the transaction is opened at `internal/seed/seed.go:146` and committed at `:161`. The old `PERF-OFF-BY-ONE-1` fsync finding is fixed in code; keep its historical evidence, but do not budget the old 45–70s seed wait for current HEAD.

**Historical seed performance note:** `PERF-OFF-BY-ONE-1` measured the released v0.2.0 loader at 44.7-70.5 s on ext4 versus 3.4-3.7 s on `/dev/shm`, caused by per-statement fsync. That finding was addressed by the transactional loader in `27605bb0`; current HEAD measures 4.91 s cold and 0.54 s idempotent warm on the same class of ext4 scratch path. Discover/submit remain in the single-digit-millisecond range; no current performance row is justified.

Install leg for this run: `bunker-qa.sh launch/collect` on bunker-mvp against HEAD `ea5b963a`
(agent auto-destroyed) — see `docs/dogfood/2026-10-23-release-artifact-integration.md` for the cell
verdicts, and `docs/dogfood/diagnostics.md` §21 for the delivery-chain reasoning.
