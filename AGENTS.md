# Project Agent Instructions

## Git & Worktree Policy

- `main` is stable; `integration` accumulates verified changes.
- All agent worktrees live in `.worktrees/<task-name>` on `agent/<task-name>` branches.
- Start from the latest appropriate **local** branch (`main`, `integration`, or a dependent task branch). Preserve uncommitted changes.
- **One active workstream, one worktree.** Inspect `git worktree list`, branch history and handover notes first. Use a stable workstream ID for all related implementation, integration, validation, fixes and subsequent chats. Resume only after confirming exclusive writer ownership; never silently take over an active writer. Consolidate dependent work into an existing canonical branch. A separate worktree is allowed only for genuinely independent parallel work or pinned release isolation; record the reason, owner, base and retirement condition. Fetch and compare local and remote main before integrating; land verified changes promptly, synchronize clean local main, and remove clean remotely-contained worktrees. One writing agent per worktree.
- Serialize merges into `integration`; resolve conflicts and revalidate before merging.
- Promote `integration` to `main` only after required tests and review pass.
- Automatically clean up merged branches/worktrees; preserve dirty, unfinished, or failed work for recovery.
- Never discard changes, force-push, bypass checks, or overwrite another agent's work.
- Manage Git lifecycle autonomously without user intervention.
