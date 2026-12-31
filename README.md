# software-engineer

An agent skill that sets up a software engineering team in your AI coding tool. It works with OpenCode V2 and Claude Code. For other tools, the skill tells the agent to follow that tool's own docs.

## What it creates

- **Global instructions:** rules for task size, security, approvals, testing, issues and reporting
- **11 agents:**
  - Read-only: `business-analyst`, `project-manager`, `architect`, `ui-ux-designer`, `reviewer`, `explore`
  - Can edit: `frontend`, `mobile`, `backend`, `qa`, `devops`
- **Project `AGENTS.md`:** real facts and check commands from your repository

Your main agent becomes the team lead. It picks the roles, so you never need to name one.

## Install

With the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add <owner>/<repo> --skill software-engineer -g
```

Or copy this folder, keeping the name `software-engineer`, to one of these:

- OpenCode: `~/.config/opencode/skills/`
- Claude Code: `~/.claude/skills/`

## Use

Open your project and ask:

> Set up my software engineering agent team.

The skill lists every file it wants to create or change, then waits for your approval. It backs up existing files and merges with them.

## Undo

Each changed file has a backup beside it, named `<file>.bak-<date>-<time>`. Restore the backups and delete the files that the report lists as new.
