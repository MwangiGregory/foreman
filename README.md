# foreman

Skills that keep agent-written code no more complex than the requirements need. They are for Claude Code.

## Install

```
/plugin marketplace add MwangiGregory/foreman
/plugin install foreman@foreman
```

Then run `/foreman:setup` in each project.

## The flow

```
idea ──> shape ──> spec + tickets ──┐
           you decide here          ├──> anguka-nayo ──> pull request ──> you merge
issue that is ready ────────────────┘    build, review, prove
```

After the start, you are asked only when a decision is missing. Work is saved on GitHub (issues, branch, pull request and
one run note on the issue), so a fresh session can carry on. To run it from a bot, see
[`docs/unattended.md`](docs/unattended.md).

`shape` and `anguka-nayo` also need [Matt Pocock's skills](https://github.com/mattpocock/skills).

## What is here

| Part | What it does |
|---|---|
| [`principles.md`](principles.md) | Short rules loaded into each project that runs setup |
| `/foreman:setup` | Records a project's users, proof and testing rules |
| `/foreman:shape` | Grills an idea into a spec and tickets |
| `/foreman:anguka-nayo` | Takes an issue or spec to a reviewed pull request, which you merge |
| `/foreman:trim` | Reports needless complexity and comments, without editing |
| `/foreman:wantam` | Turns a repeated mistake into a check |
| `builder`, `prover` | Subagents that build one ticket and prove the result |
| `git` | Branch, commit and history rules, loaded by the agent before it uses them |
| `code-comments` | Comment rules, loaded by the agent when it works on code |
| `/foreman:cpp-conventions` | Reviews C++ against its conventions, which the agent also loads when it works on C++ |
| `github-writing` | Rules for issues, pull requests and comments, loaded by the agent before it writes them |

## Adding your own

| To add | Do this |
|---|---|
| A skill | Create `skills/<name>/SKILL.md`, starting with `name` and `description` between `---` lines. The description tells the agent when to use it. |
| A command you type | Create the same file and add `disable-model-invocation: true` to those lines. It runs as `/foreman:<name>`. The older `commands/<name>.md` also works. |
| A guiding principle | Add a bullet to [`principles.md`](principles.md). The plugin does not load this file by itself: a project's `CLAUDE.local.md`, or your `~/.claude/CLAUDE.md`, needs the line `@<path to your clone>/principles.md`. |
| A tool | Put a script in `bin/` and make it executable with the command `chmod +x`. The agent can then run it by name. |
| A hook | Add it to `hooks/hooks.json`. |

A hook file looks like this. This one will run a script of yours after each file edit:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [{ "type": "command", "command": "\"${CLAUDE_PLUGIN_ROOT}/scripts/format.sh\"" }]
      }
    ]
  }
}
```

## Local folder or GitHub

To change these files yourself, install from your clone instead of from GitHub:

```
/plugin marketplace add <path to your clone>
/plugin install foreman@foreman
```

If you already added it from GitHub, first run the command `/plugin marketplace remove foreman`.

| Installed from | What Claude Code reads | How to get changes |
|---|---|---|
| Local folder | The folder itself, including uncommitted edits and whichever branch is checked out | Run `/reload-plugins` or start a new session. Start a new session for changes to `principles.md` or `bin/`. |
| GitHub | A copy of the last version you installed | Run `/plugin marketplace update foreman`, then the shell command `claude plugin update foreman@foreman`, then start a new session. |

## Planned

- `safisha-rada`: scan a folder, group recurring smells and fix one pattern at a time.

## Credit

Built with ideas from [pstack](https://github.com/cursor/plugins/tree/main/pstack) by poteto and
[Matt Pocock's skills](https://github.com/mattpocock/skills). Adapted parts are listed in
[`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md). MIT licence.
