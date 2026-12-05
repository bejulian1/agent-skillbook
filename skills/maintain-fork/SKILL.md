---
name: maintain-fork
description: Keep a Git fork up to date with upstream on a dedicated update branch by reapplying local patches, checking protected paths and project tests, and reporting without merging to main. Use when syncing or rebasing a maintained fork against upstream.
license: Apache-2.0
---

# Maintain a Git fork

Keep a maintained fork current with upstream while preserving its intentional patches and protected boundaries. Never merge, push, or force-push to the default branch without explicit user approval.

## Read `FORK.md` first

Read `FORK.md` in the repository root before changing branches or Git state. It must specify:

- Upstream URL (or remote) and target branch (for example `owner/repo`, `main`)
- The fork's intentional patches or commits and the files or areas they touch
- Protected paths or invariants that must never be modified
- Build, typecheck, and test commands if non-standard

If `FORK.md` is missing or lacks upstream, patch, or protected-area details, stop and ask the user to fill it in rather than guessing. Treat license files and auth/security code as protected by default unless `FORK.md` explicitly authorizes changes there.

## Preflight and sync

1. Run `git status`, `git branch --show-current`, and `git remote -v`. Stop if the working tree or index has uncommitted changes, or if `upstream` is missing or does not match `FORK.md` (never rewrite remotes silently).
2. Fetch upstream: `git fetch upstream`.
3. Summarize what changed in upstream since the fork's current base (`git log --oneline <base>..upstream/<branch>`).
4. Create a fresh branch from upstream: `git switch -c update/<YYYY-MM-DD> upstream/<branch>` (use `-2` or ask if it already exists; never modify `main` in place).
5. Enable local rerere: `git config --local rerere.enabled true`.
6. Reapply the fork's patches one by one with `git cherry-pick` (or replay an isolated copy of the fork's patch commits onto `upstream/<branch>`). If a patch is already included or superseded in upstream, skip it on the update branch and mark it as a proposed drop.
7. On conflicts:
   - Preserve upstream's behavior first and layer the fork's change on top.
   - Note the file, what collided, and how it was resolved.
   - Never delete or weaken a fork patch to clear a conflict. If unsure, stop and ask rather than guessing.
8. Run install, build, typecheck, and test commands from `FORK.md` or project manifests; report any check that could not run and why.
9. Verify protected paths are untouched relative to upstream: `git diff --stat upstream/<branch>..HEAD -- <protected-paths>`. Flag any unexpected diff prominently.

## Report

- **Upstream changes:** 3–8 concise bullets on notable commits or breaking changes.
- **Patches:** each patch marked `applied cleanly`, `conflict resolved` (file, collision, resolution), or `proposed drop` (reason).
- **Protected paths:** exact diff command and result.
- **Build and checks:** commands run, pass/fail status, and exact error output on failure.
- **Recommendation:** ready to merge, or specific items to inspect first.

## Rules

- Never merge, push, or force-push to `main` (or the default branch) without explicit approval.
- Never silently drop or strip a fork patch to avoid a conflict; ask first.
- Never add unrelated features, dependencies, refactors, or cosmetic edits during a sync.
