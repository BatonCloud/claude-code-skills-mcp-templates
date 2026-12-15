---
name: write-release-notes
description: Drafts user-facing release notes from the git commits since the last tag. Use when the user asks for release notes, a changelog entry, or a summary of what changed since the previous release. Skip it for a single commit message or for a code review.
---

# Write release notes

## Inputs

- The git repository in the current working directory.
- Optional: the new version number. If the user didn't give one, ask for it, or write `vNEXT` as a placeholder.
- Optional: a starting point other than the latest tag (a tag, branch, or commit).

## Steps

1. Find the previous release tag:

   ```bash
   git describe --tags --abbrev=0
   ```

   If the command fails because the repository has no tags, tell the user and ask which commit to start from.

2. List the commits since that tag, without merge commits:

   ```bash
   git log <previous-tag>..HEAD --no-merges --pretty=format:'%h %s'
   ```

3. For any commit whose subject line is unclear, read its full message and changed files:

   ```bash
   git show --stat <hash>
   ```

4. Sort every user-visible change into one of these groups. Leave out a group that has no entries:
   - **Breaking changes**: anything that requires users to change their code, configuration, or workflow.
   - **New features**
   - **Improvements**
   - **Bug fixes**

5. Leave out changes that users can't see, such as CI configuration, internal refactors, test-only changes, and formatting. If you are not sure whether a change is visible to users, keep it and mark it with `(check)`.

6. Write one line per change, in plain language for users of the project. Start with a verb ("Add", "Fix", "Remove"). End the line with the short commit hash in parentheses.

7. For every breaking change, add one sentence that says what users need to do.

## Output

Return Markdown in this shape:

```markdown
## <version> (<YYYY-MM-DD>)

### Breaking changes
- Remove the `--legacy` flag. Use `--mode=compat` instead. (a1b2c3d)

### New features
- Add CSV export to the report page. (d4e5f6a)

### Bug fixes
- Fix a crash when the config file is empty. (b7c8d9e)
```

If the repository already keeps a changelog file (for example `CHANGELOG.md`), match its existing heading style and ask before writing to the file. Don't create tags, commit, or push.
