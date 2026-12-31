# foreman

Skills that keep agent-written code no more complex than the requirements need. They are for Claude Code.

## Install

```
/plugin marketplace add MwangiGregory/foreman
/plugin install foreman@foreman
```

Then run `/foreman:setup` in each project.

`anguka-nayo` also needs [Matt Pocock's skills](https://github.com/mattpocock/skills).

## What is here

| Part | What it does |
|---|---|
| [`principles.md`](principles.md) | Short rules loaded into each project that runs setup |
| `/foreman:setup` | Records a project's users, proof and testing rules |
| `/foreman:anguka-nayo` | Takes one issue from plan to commit, with your approval |
| `/foreman:trim` | Reports needless complexity and comments, without editing |
| `/foreman:wantam` | Turns a repeated mistake into a check |
| `code-comments` | Comment rules, loaded by the agent when it works on code |
| `/foreman:cpp-conventions` | Reviews C++ against its conventions, which the agent also loads when it works on C++ |
| `github-writing` | Rules for issues, pull requests and comments, loaded by the agent before it writes them |

## Planned

- `safisha-rada`: scan a folder, group recurring smells and fix one pattern at a time.
- Spec mode for `anguka-nayo`: several tickets at once.
- Unattended mode for `anguka-nayo`: no approval stops, ends at a PR it never merges.

## Credit

Written from scratch, with ideas from [pstack](https://github.com/cursor/plugins/tree/main/pstack) by poteto and
[Matt Pocock's skills](https://github.com/mattpocock/skills). MIT licence.
