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
/foreman:flow <idea or issue>
  grill, approve once ──> spec, tickets ──> build ──> review, proof ──> pull request
  └── you decide here      └──────────────── runs on its own ────────────────┘
```

To carry on in a fresh session, run `/foreman:flow <spec issue number>`. The pull request stays a draft while anything is
unproven. Your own skills, agents, files and MCP servers go in the `Load` table that setup writes.

`flow` and `anguka-nayo` also need [Matt Pocock's skills](https://github.com/mattpocock/skills).

## What is here

| Part | What it does |
|---|---|
| [`principles.md`](principles.md) | Short rules loaded into each project that runs setup |
| `/foreman:setup` | Records a project's users, proof and testing rules |
| `/foreman:flow` | Grills an idea, then takes it to a pull request with one approval |
| `/foreman:anguka-nayo` | Takes one issue from plan to commit, with your approval |
| `/foreman:trim` | Reports needless complexity and comments, without editing |
| `/foreman:wantam` | Turns a repeated mistake into a check |
| `builder`, `prover` | Subagents that build tickets and prove the result |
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
- Unattended mode for `anguka-nayo`: no approval stops, ends at a PR it never merges.

## Credit

Built with ideas from [pstack](https://github.com/cursor/plugins/tree/main/pstack) by poteto and
[Matt Pocock's skills](https://github.com/mattpocock/skills). Adapted parts are listed in
[`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md). MIT licence.
