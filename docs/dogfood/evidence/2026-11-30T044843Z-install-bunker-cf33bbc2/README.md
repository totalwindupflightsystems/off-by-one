# INT-CI-OB-001 — fresh battery at published HEAD 0fb223cc (bunker-mvp)

Collected 2026-11-30T04:56Z. Follow-up battery for INT-CI-OB-001 (filed by the
INSTALL-OFF-BY-ONE-3 close at 03:44Z): re-prove the ci-pass act leg at a
published SHA with an honest product/harness split.

## Run identity

- Tested commit: `0fb223cc21ccd79abc507f88fd393c1a28298a65` = published
  origin/master HEAD; hosted CI green on it (run "chore(board): file ci-pass
  battery follow-up", success, 2026-11-30T03:46Z).
- Source: clean scratch clone pinned at that SHA (qa_repo_sanity refuses
  worktree sources; the canonical checkout was also service-fd-locked this
  tick, so no worktree or canonical-tree launch).
- Harness: `bash /home/kara/.hermes/scripts/bunker-qa.sh launch <clone> --keep`
  (phase A detached), then short collect polls (phase B) until terminal.
- Agent: `cf33bbc2` on `bunker-mvp`, ttl 4h, cpu 4.0, script_bytes 207514.
- Evidence (launch): `/tmp/bunker-qa-evidence-20261130T043658Z-227085.jsonl`.
- Terminal ledger digest: `sha256(evidence.jsonl) =
  30cbffd90d31c12c69864aba6fb3f89f22ad5795dd9b8fe9eaf22a0729edfeb4`, 28 rows.

## Verdicts (evidence.jsonl, 28 rows)

- `fresh-install` OK; `lint` OK (make lint rc=0); `tests` OK
  (`go test ./... -count=1` rc=0); `upgrade` OK (v0.2.1 → HEAD clean);
  `chaos-resource` PASS; `chaos-disconnect`/`chaos-corruption` INFO;
  `chaos-errorpath` OK. No product red anywhere in the native cells.
- `ci-pass` FAIL (harness-graded): act rc=1 — 6 of 8 act jobs green
  (README release pin, Corpus bulk artifact rebuild, Transport retry,
  Corpus host-path hygiene, golangci-lint, Binary seed probe); 2 red:
  `ci-act` UNVERIFIED (same cause).

## INT-CI-OB-001 acceptance arms

- **The ci-pass act Go 1.26.11 setup leg COMPLETED successfully in this
  battery** (AC's first arm): matrix job `Go 1.26.11` — Set up Go ✅
  (695 ms, cached toolchain), Checkout ✅, Build ✅ (1m31s — all stdlib
  packages resolved), Vet ✅, bubblewrap install/lift steps ✅. The prior
  battery's cold-cache run had ALSO completed the download+extract+cache
  steps before racing on the post-setup probe; see classification below.
- **Remaining act reds, classified, neither a Go-download failure nor a
  product red:**
  1. `Deploy gate self-test` — died at Set up Go with
     `/bin/sh: 1: version: not found` → the setup-go post-setup version
     probe race (setup itself succeeded: "Successfully set up Go version
     1.26.11", ::add-path fired). Same mechanism QA-OFF-BY-ONE-62/65
     classify; intermittent (the Binary seed probe job's identical setup
     step passed in this same run). Owner: coding-hermes-tools
     classifier (lanes owner-paused, QA-OFF-BY-ONE-65).
  2. `Go 1.26.11` — Test (short) ❌: only internal/sandbox +
     internal/solver bwrap tests fail with "bwrap: No permissions to
     create a new namespace" — the act container cannot lift the
     AppArmor knob (sysctl read-only inside act); this is
     QA-OFF-BY-ONE-66's owned userns defect, already owner-gated there.
  3. Prior battery's additional arm (recorded for the mechanism):
     cold-toolcache run cached an incomplete GOROOT missing src/ —
     "package io/fs is not in std (/opt/hostedtoolcache/go/1.26.11/x64/src/io/fs)"
     and dozens of siblings — while setup-go reported success. A
     complete extraction (this run) builds green; the row's original
     "Go 1.26.11 download failed" wording was a mislabel: the download
     succeeded both runs.
- Product is NOT red: hosted CI at the tested SHA is success, and the
  native fresh-install/lint/tests/upgrade cells are all OK.

## Teardown proof

- `bunker destroy cf33bbc2 --server bunker-mvp` — succeeded.
- `bunker list --server bunker-mvp --status all` after destroy: `cf33bbc2`
  absent; remaining agents are exactly the baseline (`ci-e2e-01`,
  `cf-node`).

## Trim disclosure

`logs/qa-logs-2521745/corr-torn/` and `corr-mal/` (22 MB each) are
chaos-corruption cell scratch state (SQLite db + app snapshot + seed
data), not per-cell logs; the durable copy at
`~/.hermes/qa/evidence/off-by-one/qa-20261130T044843Z/` retains them.
Every per-cell log file is included. The digest covers `evidence.jsonl`
only.

## Files

- `evidence.jsonl` — terminal ledger (28 rows).
- `manifest.json` — harness manifest (digest, rows, bytes, logs).
- `launch.log` — phase A transcript (agent id, evidence path, digest).
- `logs/qa-logs-2521745/` — per-cell logs pulled before destroy (ci.log
  mirrored at `.coding-hermes/board/evidence/2026-11-30-intci-ob-001/ci.log`).
