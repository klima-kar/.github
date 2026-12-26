# PROJECT

<What it does, for whom, where it runs. `<main command>` runs it.>

- <Project invariant, the reason and what enforces it.>
- <What not to touch, or what needs the owner's explicit yes.>
- Work on a branch `agent/<topic>` from `origin/main`. `bin/verify` is the proof and all of CI (`bin/verify format` fixes the layout). The owner merges the PR.
- No comments in code, except tool directives, `TODO(#N)` and `WHY: <reason>` for a trap the code cannot show. The test of a fix fails on the old code.
- A lesson learned becomes a check in `tests/`, not a sentence here.
