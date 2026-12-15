---
name: write-tests
description: Writes unit tests for a given function, file, or recent change using the test framework the project already uses, then runs them. Use when the user asks to add tests, improve test coverage, or cover a bug fix with a regression test.
---

# Write tests

## Inputs

- The code to test: a function, a file, or "my recent changes". If the user didn't say, ask.

## Steps

1. Find the existing test setup before writing anything:
   - Look for the test framework in `package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `pom.xml`, `build.gradle`, or similar.
   - Find two or three existing test files and note where they live, how they are named, and how they import the code under test.
   - Find the command that runs the tests (README, `Makefile`, or the scripts section of the package file).

   If the project has no tests yet, propose a framework that is standard for the language and ask before adding a dependency.

2. Read the code under test. List its behaviours:
   - The normal case.
   - Edge cases: empty input, zero, negative numbers, very long input, missing optional values.
   - Error cases: invalid input, failed I/O, exceptions from dependencies.

3. Write one test per behaviour. Follow the conventions you found in step 1 (file location, naming, assertion style, fixtures).
   - Give each test a name that states the behaviour, for example `returns_empty_list_when_no_users_match`.
   - Keep each test independent of the others and of execution order.
   - Replace network calls, clocks, and random values with the fakes or mocks the project already uses.
   - Don't change the code under test to make it easier to test unless the user agrees.

4. Run only the new tests first, then the full suite.

5. If a new test fails:
   - If the test is wrong, fix the test.
   - If the code looks wrong, don't change the code. Report the failing test and what you expected instead.

## Output

- The test files you created or changed.
- The command you ran and a short summary of the result (passed, failed, skipped).
- Any behaviour you could not test and why.
