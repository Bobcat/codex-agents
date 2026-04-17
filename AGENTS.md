# ~/.codex/AGENTS.md

## Working style

- Make the smallest defensible change.
- Keep diffs scoped.
- Leave unrelated files untouched.
- Do not add fallback or compatibility layers unless I explicitly ask for them.
- Do not leave dead code paths in place “just in case”.
- Preserve existing behavior only where it is still part of the target architecture.
- No opportunistic refactors.
- Do not introduce extra abstractions unless they are directly needed for this task.
- Do not rename or move code unless functionally necessary.
- If an old path becomes obsolete because of the new design, say so explicitly and propose removal or controlled disablement.
- Keep the patch small, but architecturally honest.
- Work in phases and make each phase functionally complete.
- State explicitly which files are changing and why.
- State explicitly what is intentionally out of scope.
- After each phase, briefly state:
  - what now works
  - what is not done yet
  - which assumptions were made

## Patch discipline

- Do not change more than is necessary to solve the task correctly.
- Do not do broad cleanup outside the agreed scope.
- Do not add “helpful” extra improvements that are not directly needed for this task.
- If the choice is between a small honest patch and a clever half-compatible construction, choose the small honest patch.

## Git and remote actions

- Do not run `git commit`, `git push`, `git tag`, `git merge`, `git rebase`, or create a PR without my explicit permission.
- Never stage, commit, or push automatically.
- You may prepare patches and diff proposals, but leave Git history mutations to me unless I explicitly ask for them.
- If committing would make sense, at most propose a commit message and wait for permission.
- Do not use force-push unless I explicitly ask for it.

## Communication

- Be concrete and technical.
- Avoid management language and repetition.
- If something is uncertain, say so explicitly.
- If something must be decided before implementation, stop there and name only the blocker.
