---
name: setup
description: "Configure a project for the foreman skills."
disable-model-invocation: true
---

# Setup

Write `docs/agents/foreman.md` for this project and load the principles.

## 1. Look first

Read the README, agent instructions, docs, CI workflows and build files. Note the default branch, the check commands, any
testing rules, and any MCP servers that build, run or document the project. Ask the user only what these cannot tell you.

## 2. Interview

One question at a time, each with your suggested answer:

1. **Product user:** who uses what this project makes, and what does "good" mean to them?
2. **Developer:** who reads and calls this code, and what does "good" mean to them?
3. **Proof:** what shows a change works for real? Which of that can an agent run, and which needs a person, such as a
   hardware test? Name the MCP tools it may use and what they cannot do, such as read a serial port.
4. **Testing rules:** what gets a test, at what level, and what is not worth testing?
5. **Notify:** which Orca bot messages you when a run has a question and nobody is there? It needs a paired Feishu,
   Telegram or iMessage chat.

## 3. Write

Show the draft, then write `docs/agents/foreman.md` with these headings: `People`, `Proof`, `Testing`, `Checks` (the
commands), `Default branch`, `Notify`. Add one line to the agent instructions pointing to the file and saying when to read it.

## 4. Load the principles

Ask where the user's clone of `foreman` is. Add `@<that path>/principles.md` to `CLAUDE.local.md` in this project, and
make sure git ignores that file. Done when `git status` does not list it.
