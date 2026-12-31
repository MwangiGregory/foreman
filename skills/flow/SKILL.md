---
name: flow
description: "Grill an idea once, then build it through to a pull request."
disable-model-invocation: true
---

# Flow

Matt Pocock's flow, joined into one run: grill, spec, tickets, build, review, proof, pull request. **The user decides
everything while being grilled and approves once.** After that, run to the end. Stop only for something that cannot be
decided from the spec, the code or the project's rules.

## Their skills

Run the command `claude plugin list --json` and take the `installPath` of `mattpocock-skills`. The skills named below
are in `<installPath>/skills/engineering/<name>/SKILL.md`. Read each when its step starts and follow it. If one is
missing, say so and stop.

Some steps there ask the user to check or approve. The grilling already covered those, so carry on. This file wins where
the two differ. The issue tracker is the one the project documents, otherwise GitHub through `gh`.

## The load list

Read `principles.md`, two folders above this skill's folder, and `docs/agents/foreman.md`; if it is missing, suggest
`/foreman:setup`. Its `Load` table says what else to use and when. Load a line only when its `When` applies, and give
every subagent the lines that apply to its work:

- **skill:** call it. If only the user may call it, read its `SKILL.md`.
- **agent:** use that subagent for the step.
- **file:** read it.
- **MCP server:** use its tools.

## Resume

Given a spec issue that says `Built by /foreman:flow`, do not grill again. Read its `Branch` and `Build` lines, its
tickets, the branch and the draft pull request, then carry on from the first step not done.

## 1. Grill

Follow `grill-with-docs`, about the idea or issue given. Also settle:

- the interfaces to test at, and what proves the change works,
- how to build: **one ticket at a time** (suggest this), **unblocked tickets in parallel**, or **the whole spec in one
  go**.

End with a short plan summary: what will be built, what will not, the tickets you expect and how to build. **The user's
yes to it is the one approval.**

## 2. Spec and tickets

Follow `to-spec`. Under its further notes, add `Built by /foreman:flow`, the `Build` choice, the `Branch` and the plan
summary. Then follow `to-tickets`, unless the whole spec is built in one go.

Make any glossary or decision records from the grilling the first commit on the branch.

## 3. Build

Follow `implement-spec`, with `foreman:builder` as the implementer subagent. Give it the issue numbers, the branch, the
check commands, the path to `principles.md` and its load lines. The draft pull request's body lists the tickets; tick
each as it lands.

- **One at a time:** one builder, directly on the branch, with no worktree or merger. Push after each ticket.
- **In parallel:** as `implement-spec` describes.
- **In one go:** one builder gets the whole spec.

A builder that returns `QUESTION:` gets its answer from you if the spec or code settles it. Otherwise ask the user and
add the answer to the spec.

## 4. Review and prove

Run the review from `implement-spec` and the `foreman:trim` skill together. Fix the findings that serve the spec; list
the rest in the pull request.

Then start `foreman:prover` with the spec number and its load lines. A failure goes back to a builder. If the same one
survives two fixes, ask.

## 5. Pull request

Write the title as a Conventional Commit and the body with the `mattpocock-skills:pr` skill, following
`foreman:github-writing`. Close the spec and tickets. Under `Evidence`, add what is **unproven** and the findings left.

If anything is unproven, leave the pull request as a draft. Otherwise mark it ready once the checks pass. Never merge.
Report the link and what is unproven.
