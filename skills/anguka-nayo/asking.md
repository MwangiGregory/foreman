# Asking

Ask instead of guessing when the answer changes what the user gets, or the step cannot be undone. Look facts up
yourself. Send all the questions you can ask now in one go, each with your recommended answer.

Use the first way that fits:

1. **You are an Orca worker** (your prompt has a task ID and a coordinator): use the `orca-ide orchestration ask`
   command from your prompt, then end your turn. The answer wakes you.
2. **A person is in the chat:** ask there and wait.
3. **Nobody is there:** comment the question on the issue, then stop. GitHub does not notify people about comments from
   their own account, so also report it through whatever started you, such as a bot's message to its owner.

Before you end your turn, put the question under `Open question` in the run note, if there is one. When the answer
comes, move it to `Decisions`. A fresh session reads the note and the issue comments, so it never asks twice.

A subagent cannot ask. It commits what works and returns `QUESTION:` with the question and its recommended answer.
