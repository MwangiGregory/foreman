# Intent

Why these skills exist and what was decided. Read this before adding, changing or removing a skill, and update it in the
same pull request.

## Problem

Agents write code that is more complex than needed. The clearest case is splitting work into many small pieces that the
caller has to remember and assemble.

## Goal

Code that is no more complex than the requirements need: deep, cohesive modules, split only when a requirement calls for
it. The skills are reusable across projects, with each project recording its own users, proof and testing rules.

## How we judge a skill

Try it on past changes that felt too complex, then on live issues across several projects, more than five in all. Keep a
skill that catches a real problem or saves a correction. Change or remove the rest.

## Decisions

| Decision | Reason |
|---|---|
| Write our own skills. pstack and Matt Pocock's skills are inspiration only. | They fit our problem, and we can change them freely. |
| Matt Pocock's skills stay the main workflow and stay unedited. | Plugin updates would overwrite edits. |
| `trim` reports and changes nothing. | The user picks the fixes until the review has earned trust. |
| A comment explaining our own "why" goes, and the code is reshaped. An outside claim that cannot be checked stays, marked `REVIEW:`. | pstack's approach, on trial. Watch for deliberate choices that someone later "simplifies". |
| A helper with one caller is folded in when the code still shows what it does. | pstack's approach, on trial. |
| `anguka-nayo` has its own steps. | A skill cannot call `implement`, which only runs when the user types it. |
| `anguka-nayo` commits after each step. | `code-review` only sees committed changes. |
| One `principles.md`, loaded through each project's `CLAUDE.local.md`. | Easy to try and switch off. It does not reach cloud agents. |
| `setup` writes `docs/agents/foreman.md`. | A starting point, not settled. |
| Bots propose changes by pull request. | These files steer every project. |

## Next

Second batch, after a few supervised runs:

- **`safisha-rada`** scans a folder. Linters and searches run first, then subagents return recurring smells with a count,
  places and one short sample each. The user picks one pattern, and it is fixed in small checked steps.
- **Spec mode for `anguka-nayo`:** several tickets at once, one plan approval at the start, one `trim` and `code-review`
  at the end. Until then: `implement-spec`, then `trim`.
- **Unattended mode for `anguka-nayo`**, only when the caller asks:
  - State "done" as something checkable before starting, and never lower it.
  - Post the plan on the issue and start.
  - Never ask. Make choices that can be undone and report them. Stop only for what cannot be undone.
  - Fix review findings that change no behaviour or interface, one commit each. A bug inside the issue's own work is
    fixed too. List every finding in the pull request, fixed or left, with possible bugs at the top.
  - Mark what could not be proved as **unproven**.
  - Keep a short decision log. If stuck, commit and leave a resume note.
  - Open a pull request and never merge it. The calling system handles timing.

## Wanted later

- **Principles:** outcome-oriented execution, encode lessons in structure, build the lever, experience first (the better
  experience over the easier build, with "user" and "good" defined per project), test behaviour not implementation, prove
  it works.
- **Skills:** how, why, teach, unslop, technical writing, reflect (improves these skills only, while `retro` improves a
  project), no-prose, automate-me, help, verification skills, blast radius.
