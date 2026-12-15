# Claude Code and Codex: Skills and MCP Templates

Copy-ready Skills and MCP server configurations for Claude Code and OpenAI Codex. Each Skill is a single `SKILL.md` file that works in both tools, and each MCP example uses only the install commands and config fields published in the Claude Code and Codex documentation and in the server's own repository. Every section links to the source it was checked against.

> Configuration formats change between versions. Before you rely on a field or command, check the linked documentation page for your version.

## Contents

- [What Skills are](#what-skills-are)
- [What MCP is](#what-mcp-is)
- [Templates](#templates)
- [Install a Skill](#install-a-skill)
- [Add the MCP servers](#add-the-mcp-servers)
- [Claude Code and Codex side by side](#claude-code-and-codex-side-by-side)
- [Disclosure](#disclosure)
- [License](#license)

## What Skills are

A Skill is a folder with a `SKILL.md` file: YAML frontmatter that says what the Skill does and when to use it, followed by Markdown instructions the agent follows. The agent starts from a list of available Skills and reads a Skill's full instructions only when it uses that Skill, so rarely used procedures don't take up context in every session. Claude Code and Codex both build on the [Agent Skills](https://agentskills.io) open standard.

Sources: [Claude Code: Extend Claude with skills](https://code.claude.com/docs/en/skills) · [Codex: Build skills](https://developers.openai.com/codex/skills) · [Agent Skills specification](https://agentskills.io/specification)

## What MCP is

The [Model Context Protocol (MCP)](https://modelcontextprotocol.io/introduction) is an open source standard for AI-tool integrations. An MCP server exposes tools, such as browser control or GitHub issue lookups, that the agent can call. Skills tell the agent *how* to do a task; MCP servers give it more *tools* to do it with.

Sources: [Claude Code: Connect Claude Code to tools via MCP](https://code.claude.com/docs/en/mcp) · [Codex: Model Context Protocol](https://developers.openai.com/codex/mcp)

## Templates

### Skills

| Skill | What it does | Copy to (Claude Code) | Copy to (Codex) |
|---|---|---|---|
| [`write-release-notes`](skills/write-release-notes/SKILL.md) | Drafts user-facing release notes from the commits since the last git tag, grouped into breaking changes, features, improvements, and fixes. | `.claude/skills/write-release-notes/` | `.agents/skills/write-release-notes/` |
| [`review-code`](skills/review-code/SKILL.md) | Reviews uncommitted changes or a branch diff against a checklist (correctness, error handling, security, tests, readability) and reports findings by severity. | `.claude/skills/review-code/` | `.agents/skills/review-code/` |
| [`write-tests`](skills/write-tests/SKILL.md) | Writes tests with the project's existing framework and conventions, then runs them. | `.claude/skills/write-tests/` | `.agents/skills/write-tests/` |
| [`write-commit-message`](skills/write-commit-message/SKILL.md) | Writes a commit message for the staged changes in the repository's existing style. | `.claude/skills/write-commit-message/` | `.agents/skills/write-commit-message/` |
| [`explain-codebase`](skills/explain-codebase/SKILL.md) | Produces a read-only overview of a repository: layout, stack, how to run it, and how one request flows through the code. | `.claude/skills/explain-codebase/` | `.agents/skills/explain-codebase/` |
| [`update-dependencies`](skills/update-dependencies/SKILL.md) | Lists outdated dependencies, groups them by patch / minor / major, and updates them in tested batches. | `.claude/skills/update-dependencies/` | `.agents/skills/update-dependencies/` |

The paths above are project-level. For personal Skills that load in every project, use `~/.claude/skills/<name>/` (Claude Code) or `~/.agents/skills/<name>/` (Codex).

### MCP configurations

| File | What it contains | Where its contents go |
|---|---|---|
| [`mcp/claude-code/.mcp.json.example`](mcp/claude-code/.mcp.json.example) | Playwright MCP (local, stdio) and GitHub's remote MCP server (HTTP) | `.mcp.json` at your project root |
| [`mcp/codex/config.toml.example`](mcp/codex/config.toml.example) | The same two servers in Codex's TOML format | `~/.codex/config.toml`, or `.codex/config.toml` in a trusted project |

## Install a Skill

Clone this repository, then copy the Skill folders you want. Run these commands from the root of the project where you want to use the Skills, and replace `/path/to/claude-code-skills-mcp-templates` with where you cloned this repository.

```bash
git clone https://github.com/BatonCloud/claude-code-skills-mcp-templates.git
```

### Claude Code

Project Skill (shared with everyone who clones the project once you commit it):

```bash
mkdir -p .claude/skills
cp -r /path/to/claude-code-skills-mcp-templates/skills/write-release-notes .claude/skills/
```

Personal Skill (all your projects on this machine):

```bash
mkdir -p ~/.claude/skills
cp -r /path/to/claude-code-skills-mcp-templates/skills/write-release-notes ~/.claude/skills/
```

Claude Code uses a Skill on its own when your request matches its `description`. To run it directly, type its name after a slash:

```text
/write-release-notes
```

Source: [Claude Code: Choose where skills load](https://code.claude.com/docs/en/skills#where-skills-live)

### Codex

Repository Skill (Codex scans `.agents/skills` in every directory from where you start Codex up to the repository root):

```bash
mkdir -p .agents/skills
cp -r /path/to/claude-code-skills-mcp-templates/skills/write-release-notes .agents/skills/
```

Personal Skill:

```bash
mkdir -p ~/.agents/skills
cp -r /path/to/claude-code-skills-mcp-templates/skills/write-release-notes ~/.agents/skills/
```

In the Codex CLI or IDE extension, run `/skills` or mention the Skill with `$`:

```text
$write-release-notes
```

Codex detects new Skills automatically. If one doesn't appear, restart Codex.

Source: [Codex: Where Codex loads local skills](https://developers.openai.com/codex/skills#where-to-save-skills)

### Using one copy for both tools

The two tools read Skills from different folders, but both follow symlinked Skill folders. To keep a single copy in a repository, put the Skill under `.agents/skills/` and link it from `.claude/skills/`:

```bash
mkdir -p .agents/skills .claude/skills
cp -r /path/to/claude-code-skills-mcp-templates/skills/write-release-notes .agents/skills/
ln -s ../../.agents/skills/write-release-notes .claude/skills/write-release-notes
```

Sources: Claude Code ("a `<skill-name>` entry in the enterprise, personal, or project location can be a symlink to a directory elsewhere on disk") in [Where skills live](https://code.claude.com/docs/en/skills); Codex ("Codex supports symlinked skill folders and follows the symlink target when scanning these locations") in [Build skills](https://developers.openai.com/codex/skills).

### Why the Skills in this repository work in both tools

The `SKILL.md` format is the same in both tools, but the rules differ slightly. The templates are written to satisfy both:

- **Frontmatter has only `name` and `description`.** Codex requires both fields. Claude Code treats `name` as optional (it defaults to the folder name) and `description` as recommended. Claude Code accepts more fields, such as `allowed-tools` or `disable-model-invocation`, that are Claude Code extensions; the templates don't use them.
- **`name` matches the folder name** and uses only lowercase letters, numbers, and hyphens, as the Agent Skills specification requires.
- **Names describe the task** (`write-release-notes` rather than `release`). Starting with Codex CLI 0.176.0, the initial Skill list that Codex gives the model contains only names and locations, not descriptions, so a descriptive name helps Codex pick the right Skill.
- **No Claude Code-only body syntax.** Claude Code can run a shell command and inline its output with `` !`command` `` (dynamic context injection). Codex's documentation doesn't describe this syntax, so the templates instead tell the agent which commands to run.

Sources: [Claude Code: Frontmatter reference](https://code.claude.com/docs/en/skills#frontmatter-reference) · [Codex: Skill descriptions in Codex CLI](https://developers.openai.com/codex/skills#skill-descriptions-in-codex-cli) · [Agent Skills specification: `name` field](https://agentskills.io/specification)

## Add the MCP servers

Both example files configure the same two servers:

- **Playwright MCP** ([microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp)): runs locally with `npx` and lets the agent control and inspect a browser.
- **GitHub MCP server** ([github/github-mcp-server](https://github.com/github/github-mcp-server)): GitHub's hosted server at `https://api.githubcopilot.com/mcp/`, authenticated with a GitHub personal access token.

Only connect MCP servers from sources you trust, give tokens the narrowest access that works, and keep tokens out of files you commit.

### Claude Code

Add a server from the command line. Without `--scope`, Claude Code stores the server in local scope: only you, only in the current project.

```bash
# Playwright MCP (stdio). Everything after -- is the command that starts the server.
claude mcp add playwright -- npx @playwright/mcp@latest

# GitHub's remote MCP server (HTTP) with a personal access token
claude mcp add --transport http github https://api.githubcopilot.com/mcp/ \
  --header "Authorization: Bearer YOUR_GITHUB_PAT"
```

Manage servers:

```bash
claude mcp list
claude mcp get github
claude mcp remove github
```

Inside a Claude Code session, run `/mcp` to check server status.

**Scopes.** Add `--scope local`, `--scope project`, or `--scope user` to choose where the configuration is stored:

| Scope | Loads in | Stored in |
|---|---|---|
| `local` (default) | Current project, only for you | `~/.claude.json` |
| `project` | Current project, for everyone who uses the repository | `.mcp.json` at the project root |
| `user` | All your projects | `~/.claude.json` |

**Sharing with a team through `.mcp.json`.** Copy [`mcp/claude-code/.mcp.json.example`](mcp/claude-code/.mcp.json.example) to `.mcp.json` at your project root and commit it:

```bash
cp /path/to/claude-code-skills-mcp-templates/mcp/claude-code/.mcp.json.example .mcp.json
```

The file uses the `mcpServers` format from the Claude Code documentation. A remote server needs `"type": "http"` next to its `url`; an entry with no `type` is read as a stdio server. The GitHub entry reads the token from the `GITHUB_PAT_TOKEN` environment variable through `${GITHUB_PAT_TOKEN}` expansion, so each person sets the variable in their own shell and the token never goes into the repository:

```bash
export GITHUB_PAT_TOKEN="your-token"
```

Claude Code asks for approval before it uses project-scoped servers from `.mcp.json` in an interactive session.

Sources: [Claude Code: Connect Claude Code to tools via MCP](https://code.claude.com/docs/en/mcp) (sections "Installing MCP servers", "MCP installation scopes", "Environment variable expansion in `.mcp.json`", "Example: Connect to GitHub for code reviews") · [Playwright MCP README](https://github.com/microsoft/playwright-mcp#getting-started) · [GitHub MCP server: Claude install guide](https://github.com/github/github-mcp-server/blob/main/docs/installation-guides/install-claude.md)

### Codex

Add a server from the command line:

```bash
# Playwright MCP (stdio)
codex mcp add playwright -- npx @playwright/mcp@latest

# GitHub's remote MCP server; Codex sends the value of GITHUB_PAT_TOKEN as a bearer token
codex mcp add github --url https://api.githubcopilot.com/mcp/ --bearer-token-env-var GITHUB_PAT_TOKEN
```

Manage servers:

```bash
codex mcp list
codex mcp get github
codex mcp remove github
```

Inside the Codex TUI, run `/mcp` to see your active MCP servers.

**Editing `config.toml` directly.** Codex stores MCP configuration in `~/.codex/config.toml`. You can also put it in `.codex/config.toml` inside a project, which Codex loads only for trusted projects. Each server is a `[mcp_servers.<server-name>]` table. Copy the tables you need from [`mcp/codex/config.toml.example`](mcp/codex/config.toml.example):

```toml
[mcp_servers.playwright]
command = "npx"
args = ["@playwright/mcp@latest"]

[mcp_servers.github]
url = "https://api.githubcopilot.com/mcp/"
bearer_token_env_var = "GITHUB_PAT_TOKEN"
```

The Codex CLI, the IDE extension, and the ChatGPT desktop app share this configuration on the same machine.

Sources: [Codex: Model Context Protocol](https://developers.openai.com/codex/mcp) · [Codex: Command line options (`codex mcp`)](https://developers.openai.com/codex/cli/reference) · [Codex: Config basics](https://developers.openai.com/codex/config-basic) · [Playwright MCP README](https://github.com/microsoft/playwright-mcp#getting-started) · [GitHub MCP server: Codex install guide](https://github.com/github/github-mcp-server/blob/main/docs/installation-guides/install-codex.md)

## Claude Code and Codex side by side

| | Claude Code | Codex |
|---|---|---|
| Project Skill | `.claude/skills/<name>/SKILL.md` | `.agents/skills/<name>/SKILL.md` (scanned from the current directory up to the repository root) |
| Personal Skill | `~/.claude/skills/<name>/SKILL.md` | `~/.agents/skills/<name>/SKILL.md` |
| Required frontmatter | None; `description` recommended, `name` defaults to the folder name | `name` and `description` |
| Run a Skill directly | `/<name>` | `$<name>`, or pick it from `/skills` |
| Project-level MCP config | `.mcp.json` at the project root (JSON, `mcpServers`) | `.codex/config.toml` in a trusted project (TOML, `[mcp_servers.<name>]`) |
| MCP config for you only | `~/.claude.json` (local and user scopes) | `~/.codex/config.toml` |
| Add a stdio MCP server | `claude mcp add <name> -- <command> [args...]` | `codex mcp add <name> -- <command>` |
| Add a remote HTTP MCP server | `claude mcp add --transport http <name> <url>` | `codex mcp add <name> --url <url>` |
| List servers | `claude mcp list` | `codex mcp list` |
| Show one server | `claude mcp get <name>` | `codex mcp get <name>` |
| Remove a server | `claude mcp remove <name>` | `codex mcp remove <name>` |
| Check servers in a session | `/mcp` | `/mcp` |

Sources: [Claude Code: skills](https://code.claude.com/docs/en/skills) · [Claude Code: MCP](https://code.claude.com/docs/en/mcp) · [Codex: Build skills](https://developers.openai.com/codex/skills) · [Codex: MCP](https://developers.openai.com/codex/mcp) · [Codex: Command line options](https://developers.openai.com/codex/cli/reference)

## Disclosure

> **Disclosure:** maintained by [BatonCloud](https://batoncloud.org/?utm_source=github&utm_medium=referral&utm_campaign=skills-mcp-templates&utm_content=en), a cloud server service for coding agents. The templates work anywhere Claude Code or Codex runs; you don't need BatonCloud to use them.

## License

- Documentation text (this README): [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- Template files (everything under `skills/` and `mcp/`): MIT

See [LICENSE](LICENSE) for the full terms.

Claude and Claude Code are trademarks of Anthropic, PBC. Codex is a trademark of OpenAI. This repository is not affiliated with or endorsed by Anthropic or OpenAI.
