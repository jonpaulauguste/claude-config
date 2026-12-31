---
name: testing
description: How to write, run and fix tests in any language. Use when adding tests, checking coverage gaps, fixing failing or flaky tests, or testing a finished feature.
---

# Testing

## 1. Read the project first

- Find how tests already run: README, build files, CI config.
- Read a few existing tests and match their style.
- Open the matching reference:

| You find | Read |
|---|---|
| `pom.xml`, `build.gradle`, `build.gradle.kts` | [references/java.md](references/java.md) |
| `pyproject.toml`, `requirements.txt` | [references/python.md](references/python.md) |
| `package.json` with `react` | [references/react.md](references/react.md) |

- No matching reference: use the language's standard test tool and tell me what you chose.
- The project's existing setup beats the reference files.

## 2. Decide what to test

In this order:

1. The main thing the feature is meant to do.
2. Edge cases: empty, missing, zero, very large, duplicate.
3. Failures: bad input, a service that's down, no permission.
4. Any bug being fixed.

Prefer fast unit tests for logic. Use integration tests where parts meet (database, API, files). Keep end-to-end tests for a few important user flows.

Don't test the framework, third-party libraries or trivial getters.

## 3. Write

- Test behaviour through public interfaces, not private details.
- One behaviour per test, with a name that says what should happen.
- Arrange, act, assert.
- Tests must not depend on each other, on run order, the real clock or the live network.
- Mock only what you don't control or can't run quickly.
- Take expected values from the requirements, not from what the code currently returns.

## 4. Run

- Run the new tests, then the whole suite.
- For a bug fix, see the test fail before the fix and pass after.
- Never make a test pass by weakening, skipping or deleting it. If a test looks wrong, explain why and ask.
- If the code is wrong, report it. Don't change the test to agree with it.
- A flaky test is a bug. Find the cause instead of retrying.

## 5. Report

- What's covered and what isn't.
- The command you ran and the pass and fail counts.
- Any bugs the tests found.
