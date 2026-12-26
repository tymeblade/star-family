# AGENTS.md

## Sign your own work

The owner (`tymeblade`), 2026-12-25, for all his repositories: whoever does the work signs it as themselves, never as the owner. He stays the owner of the work. Details: by claude.

- Your full name is `NAME (MODEL, HARNESS VERSION)`, such as `claude (Claude Opus 5.6, Claude Code 2.1.358)`. Unknown part: write `unknown`.
- Be author and committer of your commits. Set `git config user.name "FULL NAME"` and `user.email` to your vendor's address, never the owner's or a guess. `git log -1 --format='%an %ae | %cn %ce'` must show both twice.
- End each commit and merge message with:
  `Author: NAME (VENDOR). Not the owner.`
  `Agent: FULL NAME`
  `Co-Authored-By: FULL NAME <ADDRESS>` for each other agent
- `gh pr merge` names the owner: use `git merge --no-ff` and push. If that is refused, add all three lines for you with `gh pr merge --body`.
- Start each pull request, issue and comment with the `Agent:` line.
- If a tool or API commits as the owner, give it your name. If it takes none, stop and tell him.

## Merge

The owner, 2026-12-25: if GitHub cannot run the checks, the agent does the same checks that GitHub would do, for real, before it merges. Details: by claude.

- If the repository has checks, merge or push to the default branch only after all have passed.
- If GitHub cannot run them, run each pull-request job yourself, in a clean checkout merged with the default branch, with the same tools and versions. `act` can do this. Run no step that pushes, releases or deploys. Your own judgement is not a check.
- If a check fails, or if you cannot run it, do not merge. Tell the owner.
- Write in the merge message what you ran, and the result. Sign it with your full name, as when GitHub works: it must stay clear who did the work.
- A merge commit keeps every name. Squash only your own work, where one clean commit is needed. If the owner's login opened the pull request, squash with git: pull OLD, branch from `origin/HEAD`, `git merge --squash OLD`, commit, new pull request.
