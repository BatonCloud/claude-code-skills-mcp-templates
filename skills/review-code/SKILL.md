---
name: review-code
description: Reviews uncommitted changes or a branch diff against a fixed checklist (correctness, error handling, security, tests, readability) and reports findings by severity. Use when the user asks for a code review, asks to check a diff or pull request before merging, or asks what could break.
---

# Review code with a checklist

## Inputs

- Default: uncommitted changes in the current repository.
- If the user names a branch, review that branch against its base branch (ask for the base branch if it isn't `main`).

## Steps

1. Collect the diff.

   For uncommitted changes:

   ```bash
   git status --short
   git diff HEAD
   ```

   For a branch:

   ```bash
   git diff <base-branch>...<branch>
   ```

   If the diff is empty, say so and stop.

2. For every changed file, read enough of the surrounding code to understand how the changed functions are called. Don't review a hunk in isolation.

3. Check each item below. Record a finding only when you can point at a specific line.

   **Correctness**
   - Off-by-one errors, wrong comparison operators, inverted conditions.
   - Null, empty, or missing values that are not handled.
   - Changed function signatures whose callers were not updated.

   **Error handling**
   - Errors that are caught and ignored.
   - Resources (files, connections, locks) that are not released on the error path.

   **Security**
   - User input passed to a shell, SQL query, file path, or HTML without escaping or validation.
   - Secrets, tokens, or credentials added to the code or to committed config files.
   - Permission or authentication checks that were removed or weakened.

   **Tests**
   - New behaviour without a test.
   - Tests that were deleted or skipped without an explanation.

   **Readability**
   - Names that no longer match what the code does.
   - Dead code, leftover debug output, or commented-out blocks.

4. If the project has a test or lint command (look in `package.json`, `Makefile`, `pyproject.toml`, or the README), ask before running it, then include the result.

## Output

Group findings by severity, most severe first:

```markdown
### Must fix
- `src/auth.ts:42`: the token expiry check uses `<` instead of `<=`, so a token is accepted for one extra second.

### Should fix
- `src/api/users.ts:88`: the database error is caught and ignored; the caller gets an empty list instead of an error.

### Nits
- `src/utils.ts:12`: `data2` could be named `filteredUsers`.
```

End with one line that says whether you would merge the change as is. Don't edit files unless the user asks you to apply the fixes.
