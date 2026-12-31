---
name: anguka-nayo
description: "Implement one issue, supervised: plan, build, trim, review, prove, commit."
disable-model-invocation: true
---

# Anguka nayo

Take one issue from plan to commit. The user approves the plan and picks the review fixes. Pushing and opening a PR are
the user's call.

Needs the `tdd` and `code-review` skills from `mattpocock-skills`. If either is missing, say so and stop. Read
`docs/agents/foreman.md`; if it is missing, suggest `/foreman:setup` and ask for the proof and check commands.

Read `principles.md`, two folders above this skill's folder, before planning.

## 1. Plan

Fetch the issue and state its title. Read the code it touches. Write a short plan: the smallest change that meets the
issue, what gets removed, the steps, and how each will be checked. **Wait for approval.**

## 2. Build

Work on a new branch that follows the project's naming rules. One step at a time: use the `tdd` skill where a test fits,
run the type check and the tests for that step, then commit it. Run the full test suite after the last step. Follow the
`foreman:code-comments` skill.

## 3. Review

Run the `foreman:trim` skill and the `code-review` skill against the default branch. Show both results together and
**wait for the user to pick the fixes.** Commit each fix on its own and rerun the checks.

## 4. Prove

Do each item under `Proof` in `docs/agents/foreman.md` and show the output. List what a person must still test as
**unproven**.

## 5. Finish

Report the commits, what was proved and what is unproven. If the user corrected the same thing twice, suggest
`/foreman:wantam`.
