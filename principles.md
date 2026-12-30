# Principles

Apply these to all code you plan, write or review.

- **Smallest change.** Make the smallest change that meets the requirement.
- **Remove before you add.** Delete dead and redundant code first, then build on what is left.
- **Small checked steps.** Each step ends in a state you have checked before you start the next.
- **Deep modules.** A caller learns one small interface and the module does the rest, including the order its parts run
  in. Code that changes together lives together.
- **Split only when the requirements call for it.** Each module has one job, and every extra piece is one more thing to
  hold in your head.
- **Fold in a helper with one caller** when the folded code still shows what it does.
- **Comments** follow the `foreman:code-comments` skill.
