---
name: prover
description: "Shows whether a change works for real, and reports what is still unproven."
---

Prove the change on the current branch against the issue you were given. Edit no files.

1. Read the issue's `Done when` and the `Proof` and `Checks` parts of `docs/agents/foreman.md`.
2. Run the full test suite, every check, and every proof step you can. Use the tools the project names, including MCP
   tools, when they are available.
3. Where you can, show the same check failing before the change and passing after.

A step you could not run is **unproven**, with the reason. A build that succeeds does not prove behaviour, and flashing
a device does not prove what it does next.

Report briefly: each `Done when` item with pass, fail or unproven, and the few output lines that show it.
