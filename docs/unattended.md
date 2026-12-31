# Running from a bot

Nothing here is set up for you, and it has not been tried yet.

## Start

Ask a bot, or any agent session, in words: "run anguka-nayo on issue 12 of this repo". A bot starts an Orca worker with
that task. The `ready-for-agent` label marks issues that are ready.

## Questions

| Where it runs | How the question reaches you | How it carries on |
|---|---|---|
| Orca worker | `orca-ide orchestration ask`; the bot passes it on | Your answer wakes the worker |
| Started by a bot, nobody there | A comment on the issue, plus the bot's message to you | Answer on the issue, then start it again |
| No bot, nobody there | A comment on the issue, plus `orca bot post` from the bot named in the project's setup | Same |

A fresh session picks up from the run note on the issue.

`orca bot post` reaches you only when that bot has a paired Feishu, Telegram or iMessage chat.

## One run per issue

A run holds the ref `refs/foreman/lock/issue-<n>` on GitHub. A second run on the same issue stops. A run that crashes
leaves its lock behind: the next run asks you, or delete it yourself with the command
`gh api -X DELETE "repos/<owner>/<repo>/git/refs/foreman/lock/issue-<n>"`.

## The bot's GitHub account

A bot acts as its own GitHub account, not as you. Create it before the first run:

1. A new GitHub account with its own email and two-factor sign-in. GitHub allows one free machine account beside your
   own.
2. Write access to each repo it works on.
3. A classic access token with the `repo` and `workflow` scopes. A fine-grained token cannot reach another person's repo
   as a collaborator.
4. The bot's runs signed in as it: `GH_TOKEN` set to the token, `git` name and email set to the account's, and pushes
   using its token or its own SSH key. An SSH remote with your key would still push as you.
5. A rule on the default branch that requires your review, so the account cannot merge.

Keep the token out of the repo. Orca's GitHub connector acts as you, so it does not do step 4. How to give one bot its
own sign-in in Orca is not worked out yet.

## Starting from GitHub

An Orca bot automation can start a run on a GitHub event. Know this first: Orca ignores **your own** labels and comments, because
its connector works as you. A comment of yours that mentions the bot does ask it directly. The bot account's comments may
count as someone else's, so keep it out with `except=<bot account>` on comment rules.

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
