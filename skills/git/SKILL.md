---
name: git
description: "Branch names, commit messages and safe history changes. Read before creating a branch, committing or rewriting history."
---

# Git

A project's own written rules win over this file.

## Branches

`<prefix>/<short-description>` in lowercase with hyphens. Prefixes: `feat/`, `fix/`, `hotfix/`, `release/`, `chore/`.
For an issue: `feat/issue-12-export-report`. No username.

## Commits

One logical change per commit, and each one passes the checks. If the subject needs "and", split it.

```text
type(scope): what it does

Why the change is needed, when the diff does not show it.

BREAKING CHANGE: what breaks and what to do instead
```

- Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.
- Scope is optional.
- Subject: imperative ("add", not "added"), aim for 50 characters, no full stop.
- A breaking change takes `!` before the colon or the `BREAKING CHANGE:` footer.

Pull request titles follow the subject rules.

## Changing history

Rewrite only commits you have not pushed. After a push, add a new commit.

- Fix an earlier commit: `git commit --fixup <sha>`, then
  `GIT_SEQUENCE_EDITOR=: git rebase -i --autosquash <base>`. The variable stops an editor from opening.
- Before a rebase or reset, mark the spot: `git branch backup/<name>`.
- If a force push is asked for, use `git push --force-with-lease`, so it fails when someone else has pushed.
- `git reset --hard` destroys uncommitted work. Run `git status` first.
- Lost a commit or branch: find it in `git reflog`, then `git branch <name> <sha>`.
- Set work aside with a commit. The stash is shared by every worktree.

## Finding the commit that broke something

`git bisect start <bad> <good>`, then `git bisect run <test command>`, then `git bisect reset`. The command exits 0 for
good, 1 for bad and 125 to skip.
