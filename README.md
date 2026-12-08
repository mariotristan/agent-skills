# agent-skills

Reusable [Agent Skills](https://agentskills.io) for coding agents. Each skill is a folder with a `SKILL.md`, so the same skill installs into GitHub Copilot, Claude Code, OpenAI Codex, Cursor, Gemini CLI and other agents that support the open format.

## Skills

| Skill | What it does |
|---|---|
| [`repository-badges`](skills/repository-badges/SKILL.md) | Reviews and updates README badges from verified project evidence: add, audit, fix, or adapt badges, including from a reference repository. |

## Install

The [`skills`](https://github.com/vercel-labs/skills) CLI (Node.js 22.20+) copies a skill into the folder each agent reads:

```bash
# interactive: choose skills and agents
npx skills add mariotristan/agent-skills

# repository-badges for your user account (all projects), in all five agents
npx skills add mariotristan/agent-skills --skill repository-badges -g -y \
  -a github-copilot -a claude-code -a codex -a cursor -a gemini-cli

# same, for the current project only (drop -g)
npx skills add mariotristan/agent-skills --skill repository-badges -y \
  -a github-copilot -a claude-code -a codex -a cursor -a gemini-cli
```

A user install writes one copy to `~/.agents/skills/repository-badges/` (read by Copilot, Codex, Cursor and Gemini CLI) and links it from `~/.claude/skills/` for Claude Code. A project install does the same under `.agents/skills/` and `.claude/skills/`, and adds a `skills-lock.json`.

Start a new agent session afterwards. `copilot skill list` and `gemini skills list` show what each CLI discovered (Gemini CLI loads project-level skills only from a [trusted folder](https://geminicli.com/docs/cli/trusted-folders/)). Set `DISABLE_TELEMETRY=1` to opt out of the installer's usage telemetry.

## Manual install

Copy `skills/<name>/` into a folder your agent reads:

| Agent | Personal (all projects) | Project |
|---|---|---|
| [GitHub Copilot](https://docs.github.com/en/copilot/concepts/customizations/agent-skills) (CLI, app) | `~/.copilot/skills/` or `~/.agents/skills/` | `.github/skills/`, `.claude/skills/` or `.agents/skills/` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills/` | `.claude/skills/` |
| [OpenAI Codex](https://developers.openai.com/codex/skills) | `~/.agents/skills/` | `.agents/skills/` |
| [Cursor](https://cursor.com/docs/context/skills) | `~/.cursor/skills/` or `~/.agents/skills/` | `.cursor/skills/` or `.agents/skills/` |
| [Gemini CLI](https://geminicli.com/docs/cli/skills/) | `~/.gemini/skills/` or `~/.agents/skills/` | `.gemini/skills/` or `.agents/skills/` |

```bash
git clone https://github.com/mariotristan/agent-skills.git
mkdir -p ~/.agents/skills && cp -R agent-skills/skills/repository-badges ~/.agents/skills/  # Copilot, Codex, Cursor, Gemini CLI
mkdir -p ~/.claude/skills && cp -R agent-skills/skills/repository-badges ~/.claude/skills/  # Claude Code
```

Gemini CLI can also install straight from Git:

```bash
gemini skills install https://github.com/mariotristan/agent-skills.git --path skills/repository-badges --scope user --consent
```

## Layout

```text
skills/<skill-name>/SKILL.md
```

The folder name matches the `name` in the `SKILL.md` frontmatter, as the [Agent Skills specification](https://agentskills.io/specification) requires.
