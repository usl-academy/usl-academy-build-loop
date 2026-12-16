# Repository context

This is the USL Academy build loop: the orchestrator, the eight stages and three optional skills.
Before changing it, read context/state.md.
Keep client, product and personal details out of skill files; this repository is shared outside USL.
Installed skills should link to the source packages in this repository.

**Every commit updates the record.** A git hook blocks a commit unless it includes:
- `context/state.md`, true as of that commit. Edit what changed; do not append a log.
- `context/decisions.md`, with a dated entry and the reason, if a choice was made, changed
  or reversed. If none was, put `Decision: none` on its own line in the commit message.
  Never use it to skip a real decision, and never invent a reason: ask.
- The message names who did the work, one line each: `Agent: Claude Code`, `Agent: Codex`,
  `Agent: Antigravity` or `Agent: none`.

The hook runs only where it is turned on. At the start of a session, if
`git config core.hooksPath` prints nothing, run `git config core.hooksPath .githooks`.
