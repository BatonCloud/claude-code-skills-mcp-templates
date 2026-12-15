---
name: write-commit-message
description: Writes a commit message for the currently staged changes, following the repository's existing commit style. Use when the user asks for a commit message or asks to commit their staged work. Skip it for release notes that cover many commits.
---

# Write a commit message

## Steps

1. Look at what is staged:

   ```bash
   git diff --cached --stat
   git diff --cached
   ```

   If nothing is staged, show the output of `git status --short` and ask which files to stage. Don't stage files yourself unless the user asks.

2. Learn the repository's style from recent history:

   ```bash
   git log -n 20 --pretty=format:'%s'
   ```

   Note whether the project uses a prefix format such as `feat:` / `fix:` (Conventional Commits), a component prefix such as `parser:`, or plain sentences. Follow what you find.

3. If the staged changes do several unrelated things, say so and suggest splitting them into separate commits before writing a message.

4. Write the message:
   - **Subject line**: imperative mood ("Add", not "Added"), 72 characters or fewer, no period at the end. Use the prefix style from step 2.
   - **Blank line.**
   - **Body** (skip it for trivial changes): explain *why* the change was made and anything a reviewer can't see from the diff, such as a trade-off, a follow-up, or a linked issue. Wrap lines at 72 characters.
   - If the change breaks existing behaviour, say so in the body.

5. Check the message against the diff: every statement in it must be true of the staged changes.

## Output

Show the message in a code block. Commit only if the user asked you to, using:

```bash
git commit -F <file-containing-the-message>
```

Don't amend existing commits or push.
