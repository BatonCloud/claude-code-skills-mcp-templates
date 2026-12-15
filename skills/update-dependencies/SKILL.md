---
name: update-dependencies
description: Finds outdated dependencies, groups them by risk (patch, minor, major), reads changelogs for major upgrades, and updates them in small, tested batches. Use when the user asks to update, upgrade, or bump dependencies, or to check which packages are out of date.
---

# Update dependencies

## Inputs

- The project in the current working directory.
- Optional: which packages to update, or "patch and minor only".

## Steps

1. Identify the package manager from the lockfile in the repository (for example `package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`, `poetry.lock`, `uv.lock`, `Cargo.lock`, or `go.sum`), and use only that one. If there is more than one lockfile, ask which one is in use.

   Find that package manager's command for listing outdated packages in its own help output or documentation, for the version installed in this project. Tell the user which command you used. Don't guess flags.

2. Check that the working tree is clean and the tests pass before changing anything:

   ```bash
   git status --short
   ```

   Then run the project's test command. If the tests already fail, stop and report that first.

3. Sort the outdated packages into three groups by version change:
   - **Patch** (1.2.3 → 1.2.4)
   - **Minor** (1.2.3 → 1.3.0)
   - **Major** (1.2.3 → 2.0.0), and any `0.x` minor bump, which can also break things.

4. Show the grouped list to the user and confirm which groups to update.

5. Update one group at a time, patch first. After each group:
   - Update the lockfile with the package manager, not by hand.
   - Run the build and the tests.
   - If something fails, find the package that caused it by updating the group's packages one at a time, then leave that package at its old version and report it.

6. For each major upgrade, read the package's changelog or release notes for the versions you are skipping over. List the breaking changes that affect this project, with the file paths where the project uses the changed API. Update one major package at a time.

7. Don't change version ranges in the manifest beyond what the update requires, and don't remove packages.

## Output

```markdown
| Package | From | To | Group | Result |
|---|---|---|---|---|
| example-lib | 1.2.3 | 1.2.4 | patch | updated, tests pass |
| other-lib | 2.4.0 | 3.0.0 | major | held back: `Client.connect()` was removed; used in `src/db.ts:14` |
```

Then list the commands you ran and any manual follow-up the user needs to do. Don't commit unless the user asks.
