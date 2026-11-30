OPS tick off-by-one-ops-2026-11-30-00-06-00 — FIRE 1

Scope: RELEASE-OB-022, exactly one owned operational row. Published base was origin/master at abd9de67f0dbcefb9cbeb7ee6b103900c7e7cee8; the tick slug was absent from the published events ledger before this annotation. The canonical checkout was clean; this evidence and board event are being prepared in a detached worktree at the published tip.

Scheduler safety:
- Read-only schema probe: `sqlite3 -readonly ~/.hermes/coding-hermes/scheduler.db 'PRAGMA table_info(ticks);'` -> ticks schema returned columns including id, project_name, status, spawned_at, completed_at, heartbeat_at, selected_row_ids.
- Read-only tick probe: `sqlite3 -readonly ~/.hermes/coding-hermes/scheduler.db "SELECT id,project_name,status,spawned_at,heartbeat_at,completed_at FROM ticks WHERE project_name='off-by-one' AND status='running' ORDER BY spawned_at DESC;"` -> empty output, exit 0. No relevant in-flight tick was observed. No restart or service mutation was attempted.

Row state at published tip:
- `git show origin/master:.coding-hermes/board/tasks.jsonl | grep '"id":"RELEASE-OB-022"' | jq -c '{id,status,foreman_note,blocked_reason}'` -> id RELEASE-OB-022, status blocked; blocked_reason is the owner-authorization gate for a v0.4.0 cut. The row remains blocked and was not re-statused.

Live service probes:
- `curl -sS -i --max-time 5 http://127.0.0.1:8766/health` -> HTTP/1.1 200; `{"status":"ok","uptime":"155h26m4s","version":"v0.3.0-103-g7a6f9624"}`.
- `ss -ltnp | grep ':8766'` -> `LISTEN 0 4096 127.0.0.1:8766 0.0.0.0:* users:(("off-by-one",pid=1628923,fd=4))`.
- `ps -o pid,lstart,cmd -p 1628923` -> pid 1628923 started Mon Nov 23 08:08:40 2026; `~/off-by-one/off-by-one --port 8766 -load-threshold 4 -cron-interval 60s -pi-agent ~/.local/bin/pi-agent -bwrap /usr/bin/bwrap -solve-mem-mb 12288`.
- `go version -m /proc/1628923/exe` -> go1.26.11; vcs.revision 7a6f9624438738fc6dd713d7a9ad146439f144f7; vcs.modified=true; ldflags `v0.3.0-103-g7a6f9624`. This is a dirty-tree build and does not satisfy the clean release-artifact arm.

Release-readiness probes at abd9de67:
- `git show origin/master:CHANGELOG.md | grep -E '0\\.4\\.0|Known issues'` -> no output, rc=1. No v0.4.0/Known issues section.
- `git show origin/master:cmd/off-by-one/main.go | grep 'var version'` -> `var version = "0.3.0-dev"`.
- `git ls-remote --tags origin | sort -V` -> tags through v0.3.0 only; newest peeled v0.3.0 is 031733b7e62e13f87b22df7ca10f94c7c8b425f8. No v0.4.0 tag.
- `gh run list --repo totalwindupflightsystems/off-by-one --branch master --limit 3 --json databaseId,status,conclusion,headSha,createdAt,workflowName` -> CI 46323363482 and pages-build-deployment 46323363316 completed/success on head abd9de67; the third listed Pages run is older head 41dea449.
- `gh release view v0.3.0 --repo totalwindupflightsystems/off-by-one --json tagName,isDraft,isPrerelease,assets` -> v0.3.0 published, not draft/prerelease, with five uploaded assets. No v0.4.0 release.

Verdict: RELEASE-OB-022 remains blocked. Health and CI are green, but version-prep, exact-candidate GitReins/dogfood evidence, clean release-artifact deployment provenance, and owner authorization for tag/release are still absent. No tag, release, restart, cleanup, or code change was performed. The current service is healthy and continuous, so restarting it would be unjustified.

Next-fire contract: re-check this row's blocked state and only the literal arms above. Do not attempt a v0.4.0 mutation unless the owner authorization gate is removed; then the row's acceptance requires version-prep, exact-candidate evidence, clean-artifact deployment, dry-run and real release targets, tag/release creation, and post-release verification.
