---
name: coding
description: How to build, change, debug and refactor code in any language. Use for new features, bug fixes, refactors and new projects. Not for questions that only need an explanation.
---

# Coding

General standards live in CLAUDE.md. This skill is the method for applying them.

## 1. Read the project first

- Read `README.md`, `CLAUDE.md` and the files you're about to change.
- Identify the stack and open the matching reference:

| You find | Read |
|---|---|
| `pom.xml`, `build.gradle`, `build.gradle.kts` | [references/java.md](references/java.md) |
| `pyproject.toml`, `requirements.txt` | [references/python.md](references/python.md) |
| `package.json` with `react` | [references/react.md](references/react.md) |

- A project can use more than one. Read only the ones your change touches.
- No matching reference: check the official docs, use the language's standard tools and tell me what you chose.
- The project's existing conventions beat the reference files.

## 2. Plan

Skip this for small, obvious changes.

- State the goal, the files you'll change and how you'll check it works.
- Ask up to three questions if something important is unclear.
- Explain any new dependency or architecture change, and wait for my go-ahead.

## 3. Build

- Work in small steps that each leave the project runnable.
- Write the simplest code that solves the problem. No features I didn't ask for.
- Validate input where it enters the system (user input, APIs, files).
- Handle errors where you can do something useful. Never swallow them silently.
- Keep secrets out of code and logs. Use environment variables.
- Check unfamiliar APIs against the installed version. Don't guess.

## 4. Debug

1. Reproduce the problem.
2. Find the root cause, and show the evidence.
3. Fix the cause, not the symptom.
4. Add a test that fails without the fix.

## 5. Verify

- Run the build, tests and linter. Read the output.
- Run the changed feature itself where possible.
- Review your own diff for leftover debug code and unrelated edits.

## 6. Report

- What changed and why.
- What you ran and the results. Say what you didn't check.
- One thing worth learning from this change, explained simply.
- Don't commit or push unless I ask.
