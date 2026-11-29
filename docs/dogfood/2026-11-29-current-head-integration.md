# Off-by-One dogfood run — 2026-11-29

Verdict: PROMISING-BUT-ROUGH for the complete delivery/install path; the current core catalog workflow worked locally, while the fresh-machine install leg was not proven because the detached battery launch timed out and its collector could not pull the agent ledger.

Promise under test: a user can build the Go binary, seed a fresh catalog, serve it, discover a verified answer, browse/search the catalog, inspect stats and OpenAPI, and receive honest errors for unknown classes and unavailable solving.

Target identity: /home/kara/off-by-one, HEAD a4cd52d583a3cc5ea93e3e3443ad5f285751760c, branch master, origin/master matched at the start. The running systemd service is a separate surface: its process is PID 1628923, active since 2026-11-23, and /proc/<pid>/exe resolves to a deleted inode, so the live service is not claimed as proof of the current checkout. The local scratch server did serve the tested HEAD artifact.

Real-use result

1. make build passed in 1.34s and produced off-by-one v0.3.0-158-ga4cd52d5. make check-binary-fresh passed.
2. A fresh scratch SQLite database seeded successfully in 6.58s: 3249 files, 3242 classes created, 4876 answers created, and 15016 edges created.
3. A scratch server on port 18854 returned /health HTTP 200 with a fresh 17s uptime and the tested HEAD version. Stats returned 3242 problems, 4876 answers, 4876 verified answers, queue depth 0, solver_available=true and hit_rate=1.
4. POST discover for so-nil-pointer-deref returned found=true with an answer. An unknown class returned not_found with the expected message. Search returned 3 rows from a total of 107 for q=sqlite&limit=3. The OpenAPI document reported 17 paths.
5. A submit request using the scratch database returned HTTP 200 with a submission id and existing_solutions=3. No solver completion was claimed because this was a fresh queued tuple and the scratch server was stopped after the read-path checks.

Performance

The headline discover command measured 8.2ms +/- 0.7ms warm over 20 runs (min 6.9ms, max 9.9ms), including curl. A controlled cold OS-cache measurement was not performed because shared-host cache eviction is out of scope. This is below a user-noticeable threshold, so no PERF row was filed. The run's evidence is docs/dogfood/evidence/2026-11-29-off-by-one-dogfood/install-bunker.txt.

Ephemeral bunker install leg

The required bunker leg was attempted with bunker-qa.sh on bunker-mvp. Launch printed agent 690e4b3b and the fresh-install start, then timed out at 120s with rc=124 and no launch record at the initially generated path. The recovered launch metadata was /tmp/bunker-qa-evidence-20261129T191125Z-238830.jsonl.meta. Collection adopted the tick-death orphan but failed to pull ~/qa-evidence.jsonl (rc=1), recorded 15 NOT-COLLECTED cells, and returned rc=2 with missing per-cell logs. The run-owned agent was still listed as running at close, so teardown is unverified. This is the explicit SKIPPED-install-bunker outcome required by the lane contract, not a silent pass and not evidence that the product failed to install.

Value judgment

The core catalog value is real: build, seed, serve, discover, browse, stats and OpenAPI inspection worked from a fresh local database and the current artifact. Usability is reasonable for the API path. The complete promise remains unproven until a fresh-machine install battery reaches a terminal collected result; the install row records the exact blocker and closure condition.

Artifacts left in the repo: this report, the evidence transcript, the board row INSTALL-OFF-BY-ONE-3, the diagnostics addendum, the usage-skill addendum, and the dogfood-log entry. No product source code was changed. Existing board rows were not closed or rewritten.

ch:trace
run: off-by-one-dogfood-2026-11-29-18-54-15
repo-head: a4cd52d583a3cc5ea93e3e3443ad5f285751760c
witness: live:local-build+scratch-api+hyperfine+bunker-qa-attempt
verdict: PROMISING-BUT-ROUGH
install: SKIPPED/UNVERIFIED; agent 690e4b3b collector could not pull ledger
performance: discover 8.2ms +/- 0.7ms warm, n=20; no PERF row
