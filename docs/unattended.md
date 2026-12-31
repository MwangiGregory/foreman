# Running from a bot

Nothing here is set up for you, and it has not been tried yet.

## Start

Ask a bot, or any agent session, in words: "run anguka-nayo on issue 12 of this repo". A bot starts an Orca worker with
that task. The `ready-for-agent` label marks issues that are ready.

## Questions

| Where it runs | How the question reaches you | How it carries on |
|---|---|---|
| Orca worker | `orca-ide orchestration ask`; the bot passes it on | Your answer wakes the worker |
| Session with nobody there | A comment on the issue, plus the bot's message to you | Answer on the issue, then start it again |

A fresh session picks up from the run note on the issue.

## Starting from GitHub

An Orca bot automation can start a run on a GitHub event. Know this first: the bot works as you, so **your own** labels
and comments start nothing. A comment of yours that mentions the bot does ask it directly.

| You want | Use |
|---|---|
| Someone else, or an app, marks an issue ready | `--on "github.labeled in=<owner>/<repo> label=ready-for-agent from=<people you trust>"` |
| You mark it ready yourself | A schedule (`--trigger`) with a `--precheck` command that succeeds only when a labelled issue has no pull request |
| You answer a question | Mention the bot in your comment |

An example, for you to edit and run:

```sh
orca-ide automations create --bot <bot> --name "Build ready issues" --results-to owner \
  --on "github.labeled in=<owner>/<repo> label=ready-for-agent from=<people you trust>" \
  --prompt "Start a worker to run anguka-nayo on the issue in this event. Pass its questions to me."
```

Keep `from=` on a public repo, so a stranger cannot start a build. The automation needs the Orca GitHub app on the repo.
