---
name: wantam
description: "Turn a repeated mistake into a check, so it cannot happen again."
disable-model-invocation: true
---

# Wantam

One term only: a mistake does not get a second.

## 1. Name the mistake

Take the one the user points at. Otherwise search recent commits, reverts, review comments and agent instruction files
for mistakes made at least twice. Done when each mistake has its evidence: commits, comments or chat quotes.

## 2. Pick the strongest fix that works

Try in this order, and take the first that works:

1. **Design it out:** one owner for the data, one way to do the task, the wrong path removed.
2. **Type it out:** the bad value cannot be written.
3. **Check it:** a linter rule, script or CI step whose error message names what to do instead.
4. **Test it:** a test that fails when the behaviour breaks.
5. **Write it down:** a rule in the agent instructions or coding standards, only for judgement calls.

## 3. Propose

Show the mistake, its evidence, the fix and why each stronger level would not work. Wait for approval.

## 4. Fix and prove

Make the fix in its own commit. Prove a new check fails on a real past mistake and passes on the fixed code. Run it the
same way locally and in CI. Done when you have shown both results.

## 5. Record it

Keep a table in the project's agent instructions: each rule, and what enforces it. A rule that is broken again moves up a
level.
