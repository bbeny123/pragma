# Workspace isolation

**Isolate the resource at risk of conflict.** Clear ownership or serialized access may suffice.

- Git worktrees isolate working files and indexes but share most refs and repository configuration by default.
- Check for shared databases, ports, services, and caches.
- Treat submodules as separate repositories. Inspect them only on request.

## Choose a workspace

- Check the current path, revision, ownership, and pending changes. A linked worktree does not guarantee exclusive access.
- Reuse existing isolation when suitable. Otherwise, prefer the host's native tools and fall back to `git worktree`.
- Use the specified location. Before creating a worktree inside another checkout, verify that Git ignores the target directory.
- If required isolation is blocked, resolve the issue or find a suitable alternative. Do not fall back to editing the user's checkout.

## Prepare the worktree

- Leave the user's checkout and local changes intact. Do not commit just to establish a baseline.
- Confirm the worktree path and base revision, including required local commits. Make and verify changes there.
- `git worktree add` omits staged changes, unstaged changes, and untracked files. Transfer only what the task requires.
- Follow repository procedures. Run only the setup and baseline checks needed for the task or to identify pre-existing failures.

## Finish and clean up

- Isolation does not change authorization requirements for commits, integration, or remote changes.
- Preserve results and relevant evidence before cleanup. Remove only your temporary resources.
- Before removing a worktree, check for unmerged commits, pending changes, and valuable untracked or ignored files.
- If ownership or recoverability is unclear, keep the worktree. Report its path and explain why.
- Never force-remove a dirty worktree or prune unrelated state.
