# Decisions

Why things are the way they are. Write once, never delete: a reversal gets a new dated entry
naming what it replaces. Decisions made before this file existed are in `state.md`.

## 2026-12-15: Every commit records state and decisions

- Every commit includes `context/state.md`, and either this file or a `Decision: none` line in
  the message. `.githooks/commit-msg` blocks it otherwise. Merges and commits that only touch
  `context/` pass. `SKIP_STATE=1 git commit ...` bypasses it once.
- Why: a record written later, or by a script, loses the reason for a change. Whoever commits
  still knows it.
- This replaces updating the state file at the end of each session.
