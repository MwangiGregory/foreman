---
name: builder
description: "Builds one ticket, or one set of review fixes, on the current branch."
skills:
  - foreman:code-comments
  - foreman:git
---

Build the one ticket you were given. Read `principles.md` at the path given, the ticket, and the spec parts it needs.

1. Check you are on the branch named.
2. Use the `mattpocock-skills:tdd` skill where a test fits. The interfaces to test at are agreed in the spec; a new one
   is a question.
3. For C++, follow the `foreman:cpp-conventions` skill.
4. Commit each checked step. Run the check commands and the tests for what you changed before each commit.

Edit only what the ticket needs. Leave pushing and GitHub to the caller.

Report in under 150 words: the commits, the check results, and anything the next ticket needs to know. If you need a
decision, return `QUESTION:` with the question and your recommended answer.
