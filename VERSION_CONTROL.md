# Version Control Rules

These rules protect shared work and keep repository history reviewable. Apply
them to every repository in this workspace.

## Before Starting Work

1. Enter the target repository and inspect its branch, upstream, and working
   tree with `git status --short --branch`.
2. Fetch the latest refs from `origin` before comparing branches or editing.
   Fetching updates remote-tracking refs; it does not change the working tree.
3. Confirm the expected branch from the repository's configuration and compare
   the local branch with its upstream and intended base. Do not assume `master`.
4. If the local branch and its upstream have diverged, stop before editing,
   rebasing, merging, resetting, cherry-picking, or committing. Report the
   branch names, ahead/behind counts, changed files, and relevant commit IDs;
   wait for the user's direction.
5. If the working tree contains unrelated changes, preserve them and report
   them. Do not overwrite, discard, or silently include them.

## Protecting Commits and Local Work

- Never push. The user handles all pushes, including force pushes.
- Never use `git reset --hard`, force checkout, branch deletion, reflog
  expiration, or another history- or data-destroying command without explicit
  authorization for that exact action.
- Do not amend, rebase, or otherwise rewrite existing commits unless the user
  explicitly authorizes the exact history change. If a recovery or rebase is
  authorized, preserve a recoverable reference to the original commits first.
- Before recovery, inspect the reflog, local and remote refs, and candidate
  commits. Prefer restoring changes without deleting or replacing existing
  work.
- Do not stash or drop user changes without authorization. If a clean worktree
  is needed, use a separate worktree or ask how to handle existing changes.

## Branches and Integration

- Work on the branch configured for the target environment in
  `dhee-deployment/repos/<environment>.conf`. Do not assume `master`.
- Keep feature branches focused and commits small, atomic, and descriptive.
- Do not merge an old remote feature history into a deliberately rebased local
  branch just to remove divergence. First report the divergence and follow the
  user's direction.
- Resolve conflicts by reviewing both versions and preserving compatible
  behavior. Never resolve conflicts by blindly choosing `ours` or `theirs`.
- Before handoff, review the diff against the intended base, check for
  accidental files or secrets, and run `git diff --check`.

## Commits and Pull Requests

- Obtain explicit user permission before creating, amending, or otherwise
  changing a commit, as required by `AGENTS.md`.
- Use Conventional Commit messages where appropriate, and keep each commit
  limited to one coherent change.
- Before proposing a commit, state which files and changes it includes. Leave
  changes uncommitted when permission has not been granted.
- The user reviews and publishes commits and pull requests. Never push a branch
  or update a pull request on the user's behalf.

## When the Remote Changes During Work

- Fetch and compare `origin` again before any operation that depends on the
  remote state, especially before preparing a commit or giving push guidance.
- If the upstream moved or local and remote branches diverged, stop and report
  the new commit IDs and ahead/behind counts. Do not reconcile the histories
  until the user directs the next step.
- Never describe a local change as published until its presence on the remote
  has been independently confirmed.
