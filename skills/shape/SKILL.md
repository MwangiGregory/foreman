---
name: shape
description: "Turn an idea into an agreed spec and tickets on GitHub. Use when asked to shape or grill an idea before it is built."
---

# Shape

Take an idea to a spec and tickets that can be built without more questions. All the deciding happens here, with the
user. Ask the way [asking.md](../anguka-nayo/asking.md) says.

Specs and tickets are GitHub issues, handled with `gh`. Read `docs/agents/foreman.md`; if it is missing, suggest
`/foreman:setup`. Given an existing draft spec issue, read it and carry on from what it leaves open.

## 1. Grill

Call the Skill tool with `mattpocock-skills:grilling` and `mattpocock-skills:domain-modeling`. Send the built-in
`Explore` subagent to look up facts in the code.

Once the goal is clear, create the spec issue with `Status: draft` at the top. After each round, edit it with what was
decided and what is still open, so a fresh session can carry on.

Done when nothing is open and the user confirms you understand each other.

## 2. Spec

Finish the issue body. Keep file paths and code out, because they go stale.

```markdown
## Problem
## Solution
## Stories
## Decisions
## Tests
## Done when
## Out of scope
```

- `Stories`: numbered, "As a <who>, I want <what>, so that <why>". Only what was agreed.
- `Tests`: the public interfaces to test at. Prefer one that already exists, as high up as possible.
- `Done when`: checks anyone can run or see.

**Wait for the user to agree**, then remove `Status: draft`.

## 3. Tickets

Skip this when one builder can do the whole spec in one fresh context; the spec is then the ticket.

Cut the spec into thin end-to-end slices, each checkable on its own and small enough for one fresh context. Do any
tidy-up that makes the change easier first. A wide rename or retype goes: add the new form, move callers in batches,
remove the old form.

Show the list with what each delivers and what blocks it. **Wait for the user to agree.** Then create each ticket as a
sub-issue of the spec (`gh issue create --parent`), with `What to build`, `Done when` and `Blocked by`.

## 4. Hand over

1. If the grilling changed the glossary or added decision records, commit them on the feature branch and push it, so the
   build finds them. Branch names follow the `foreman:git` skill.
2. Add the label `ready-for-agent` to the spec, creating the label if needed.
3. Offer to build it: `/foreman:anguka-nayo <spec number>` in a fresh session.
