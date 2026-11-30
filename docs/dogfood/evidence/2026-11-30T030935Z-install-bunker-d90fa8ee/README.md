# INSTALL-OFF-BY-ONE-3 — terminal bunker install battery (bunker-mvp)

Collected 2026-11-30T03:09Z. This is the terminal fresh-machine battery the prior
tick could not collect (agent 690e4b3b timed out and was never collected — see
`../2026-11-29-off-by-one-dogfood/install-bunker.txt`). Nothing here copies that
prior run as a pass.

## Run identity

- Tested commit: `78084d822776f1f9f593884eba9bf56604c64e44` (worktree HEAD of
  wt/INSTALL-OFF-BY-ONE-3; tree `7c1f9c01b012c2d99301f9db695064b73d7c45ba`).
  The harness's `qa_repo_sanity` refuses a git-worktree source (`.git` is a file),
  so the battery was launched from a clean scratch clone pinned at exactly that
  SHA — clone tree hash verified identical (`7c1f9c01…`).
- Target binding: `verdict=bound`, `repo-identity=off-by-one (source=origin-remote)`,
  remote `git@github.com:totalwindupflightsystems/off-by-one.git`, head `78084d82…`.
- Harness: `bash /home/kara/.hermes/scripts/bunker-qa.sh launch <clone> --keep`
  (phase A, detached), then repeated `collect --evidence <path>` polls (phase B).
- Agent: `d90fa8ee` on `bunker-mvp`, ttl 4h, cpu 4.0, script_bytes 207514.
- Evidence path (launch): `/tmp/bunker-qa-evidence-20261130T030130Z-2138015.jsonl`.

## Verdicts (evidence.jsonl, 28 rows)

- `fresh-install` **OK** — `go build ./...` on the clean agent (go 1.27.4
  bootstrapped); no artifact expected for a compile/install leg.
- `lint` OK (make lint rc=0); `tests` OK (`go test ./... -count=1` rc=0);
  `upgrade` OK (v0.2.1 → HEAD reinstall clean); `chaos-resource` PASS (3G cap);
  `chaos-disconnect` INFO (passes with network cut); `chaos-corruption` INFO
  (torn-line control detected); `chaos-errorpath` OK (clean rc=1 on missing config).
- **Product finding (open):** `ci-pass` FAIL — act rc=1; the workflow's
  "Setup go version spec 1.26.11" leg tried to download Go 1.26.11 inside the act
  runner and failed (see `logs/qa-logs-2429914/ci.log`). `ci-act` UNVERIFIED
  (same cause). Not fixed in this change (no product code touched); the foreman
  owns follow-up filing.
- `docker-deploy` / `chaos-shutdown` SKIPPED (compose lifecycle safety gate —
  controller is the live Hermes host); `docker_build`/`compose_config` N/A (no
  trigger); `ui-probe` INFO (no long-running server surface).

## Verification

- Digest: `sha256(evidence.jsonl) = e6a136f56e169ee4e0cd7ab2205260e434100cbf12742859acd9faa382a6deaf`,
  28 rows, verified by `bunker-qa.sh verify-evidence` → `EVIDENCE-VERIFY=MATCH`
  against `manifest.json`. The copy in this directory re-hashes to the same value.
- Per-cell logs: `logs/qa-logs-2429914/` (inst.log, tests.log, lint.log, ci.log,
  native.log, up1/up2.log, ep.log, res.log, corr-*.log, state snapshot, artifact
  before/after, …).

## Teardown proof

- `bunker destroy d90fa8ee --server bunker-mvp` — succeeded on attempt 1.
- `bunker list --server bunker-mvp --status all` after destroy: `d90fa8ee` absent.
  Remaining agents are exactly the pre-existing ones (baseline `cf-node`,
  `ci-e2e-01`, plus `1653a675`, a foreign live battery created
  2026-11-30T02:56Z — after the board's baseline snapshot, not owned by this run,
  left untouched). Baseline agents were not disturbed.

## Trim disclosure

`logs/qa-logs-2429914/corr-torn/` and `corr-mal/` were 22 MB each of
chaos-corruption cell scratch state (SQLite db + app snapshot + seed data), not
per-cell logs; they were moved to scratch and are not committed. Every per-cell
log file is included. The digest above covers `evidence.jsonl` only, so this trim
does not affect it; the durable out-of-tree copy at
`~/.hermes/qa/evidence/off-by-one/qa-20261130T030935Z/` retains the full state
snapshots.

## Files

- `evidence.jsonl` — merged terminal ledger (28 rows).
- `manifest.json` — harness manifest (digest, rows, bytes, logs_present=true).
- `launch.log` — phase A transcript (agent id, evidence path, EVIDENCE_SHA256).
- `collect-transcript-evidence.jsonl` — the launch-side evidence file as left by
  the final collect (identical content to `evidence.jsonl`).
- `logs/qa-logs-2429914/` — per-cell logs pulled before destroy.
