---
name: trim
description: "Report needless complexity and comments in a change, without editing it. Use to check a diff, branch or PR for over-engineering, shallow modules or extra comments."
---

# Trim

A fresh reviewer looks for code that is more complex than the requirements need. It reports and leaves the code as it is.
Bugs and spec mismatches belong to a code review, not here.

## 1. Pin the scope

Use what the user named. Otherwise take everything that differs from the merge base with the default branch, including
uncommitted and untracked files. Done when you have the list of files and it is not empty.

## 2. Find the requirement

Read the issue, spec or request behind the change. If there is none, ask what the change is for. Without it, "not asked
for" cannot be judged.

## 3. Send a fresh reviewer

Spawn one subagent that has not seen how the code was written. Give it:

- the scope and the requirement,
- the path to `principles.md`, two folders above this skill's folder,
- the path to `../code-comments/SKILL.md`,
- the project's `docs/agents/foreman.md`, if it exists,
- the checklist and report format below.

Tell it to read the surrounding code too, and to edit nothing.

### Checklist

Judge every changed file against each line:

- **Not asked for:** features, options, layers or settings the requirement does not call for.
- **Already exists:** new code that repeats a function, type or module in this repo or its libraries.
- **Impossible state:** checks, fallbacks and error handling for things that cannot happen.
- **Bigger than needed:** a smaller change would meet the requirement.
- **Caller must assemble:** a caller has to know several parts or call them in the right order.
- **Scattered:** things that change together live apart.
- **Extra piece:** a pass-through, or a one-caller helper whose folded code would still show what it does.
- **Comments:** anything `code-comments` would delete or mark `REVIEW:`.

### Report format

For each finding: `file:line`, the checklist line, what to change, and whether the change alters behaviour or an
interface (**yes** or **no**). Name the code you read that proves it, such as the existing function or every caller.
"No findings" is a valid result.

## 4. Report

Check each finding against the code yourself and drop those the code does not support. Show the rest, biggest saving
first, then say how many you dropped. Ask which to fix, unless the skill that
called this one decides that.
