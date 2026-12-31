---
name: git-workflow
description: My Git and GitHub habits for branches, commits, pull requests, merge conflicts and undoing mistakes. Use whenever committing, branching, pushing, opening a pull request or fixing Git problems.
---

# Git workflow

The repo's own conventions (`CLAUDE.md`, `CONTRIBUTING.md`, recent `git log`) beat this file.

## Permission

- Only commit, push, open a pull request or merge when I ask.
- Before anything that can lose work (`reset --hard`, `clean`, force push, deleting a branch, rewriting pushed history), say what would be lost and wait for my yes.

## Before starting

- Run `git status` and check the current branch.
- Fetch, and check whether the branch is behind. Scheduled jobs may commit to `main`.
- Leave changes you didn't make alone. Ask about them.

## Branches

- Don't work directly on `main`. Branch first.
- Name them `type/short-description`, such as `feat/motion-layer`.

## Commits

- One logical change per commit.
- Review the diff and stage files by name. No `git add .` without checking.
- Never commit secrets, `.env` files, data dumps or large model files.
- Run the tests first. Say if they fail or weren't run.
- Use conventional commits: `type: summary` in the imperative, under 72 characters.
- Types: `feat`, `fix`, `docs`, `test`, `refactor`, `chore`, plus any the project adds.
- Add a body when the reason isn't obvious. Explain why, not what.

## Pull requests

- Keep them small enough to review in one sitting.
- Describe what changed, why, how it was tested and any risks.
- Add screenshots for visual changes.
- Check CI, and report failures.

## Conflicts and mistakes

- Read both sides of a conflict and explain them before resolving. Test afterwards.
- For pushed commits, prefer `git revert`.
- If a secret was committed, tell me to revoke it straight away. Removing the commit isn't enough.

## Teach

Explain any Git command I might not know in one line.
