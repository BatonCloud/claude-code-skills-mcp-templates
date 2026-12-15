---
name: explain-codebase
description: Produces a guided overview of an unfamiliar repository - what it does, how it is laid out, how to build and run it, and how a request or command flows through the code. Use when the user is new to a codebase, asks how a project is structured, or asks where to start reading.
---

# Explain a codebase

Work read-only. Don't install packages, run builds, or change files unless the user asks.

## Steps

1. Get the shape of the repository:

   ```bash
   git ls-files | head -200
   git log -n 10 --pretty=format:'%h %ad %s' --date=short
   ```

   If the repository has many files, list the top-level directories first and go one level deeper only where needed.

2. Read the files that describe the project, if they exist: `README*`, `CONTRIBUTING*`, `docs/`, and agent instruction files such as `CLAUDE.md` or `AGENTS.md`.

3. Identify the stack from the manifest files (`package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `pom.xml`, `Gemfile`, and so on): language, framework, main dependencies.

4. Find the entry points: `main` functions, CLI definitions, server startup files, route tables, or the `bin` / `scripts` entries in the manifest.

5. Pick one representative path (one HTTP request, one CLI command, or one job) and trace it from the entry point to where it returns, naming each file and function it passes through.

6. Find how to build, test, and run the project. Prefer commands written in the README, `Makefile`, or manifest scripts over guesses, and mark any command you inferred rather than found.

## Output

Use these sections:

```markdown
## What it is
One paragraph.

## Layout
| Path | What lives there |
|---|---|

## Stack
Language, framework, key dependencies.

## How to run it
Build, test, and run commands, each marked "from README", "from Makefile", or "inferred".

## How a request flows
Numbered steps with file paths and function names.

## Where to start reading
Three to five files, in order, with one line each on why.
```

Cite file paths for every claim. If something is unclear from the code, say so instead of guessing.
