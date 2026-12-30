---
name: code-comments
description: "How to handle comments in code. Read before writing, editing or reviewing code in any language."
user-invocable: false
---

# Code comments

**The code carries the meaning.** A comment is the last resort, for what the code cannot say.

A project's own written comment rules win over this file. Follow them where they speak, such as required doc comments, and
use this file for the rest.

## Before writing a comment

Try to make the code say it, in this order:

1. A better name.
2. A smaller function with a clear name.
3. A type that makes the wrong value impossible.
4. A test, an assertion or a lint rule. Use this for warnings such as "do not change this".

```cpp
int fade;            // before: ms, must not be negative
FadeDuration fade;   // after: the type says it
```

## Comments that stay

Write or keep a comment only when it is one of these:

- **Forced from outside:** behaviour caused by hardware, a vendor, a platform or a protocol that we cannot change.
  `// The sensor ignores commands for 10 ms after power-up`
- **Public API promise:** what a caller must know and the signature cannot show, such as units, ownership, blocking or
  thread safety.
- **Link:** the issue or spec behind a limit the code cannot express.
- **Required by law or tools:** licence headers, and linter exceptions with their reason.

When unsure whether a comment belongs, delete it.

## Surprises in our own code

A comment that explains why our own code is odd goes. Fix the code so the reason shows: rename, extract, retype or
reshape it. When that is outside the task, delete the comment and report the symbol to the user as needing that fix.

## Outside claims you cannot check

A comment may claim a rule of something outside our code. Delete it only when that thing's docs or source show the claim
is false. When you cannot check it, keep it, add `REVIEW:` in front and tell the user which claim is unchecked.

## Wording

- One or two short lines, in simple words.
- It stands on its own beside the code it explains. Give the reason itself, not "same as in library X".
- Describe the code as it is now. The story of the change goes in the commit message.

## Existing code

Apply these rules to every comment on or inside each function or type you change, including comments that were there
before. Delete commented-out code there; git keeps it. Leave other files alone unless asked for a clean-up.

## Before you finish

Go through every comment in your diff and in each function or type you changed. Each one matches an entry in "Comments
that stay", a project rule, or is marked `REVIEW:`. Delete the rest.
