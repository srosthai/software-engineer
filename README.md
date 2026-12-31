# Software Engineer

[![skills.sh](https://skills.sh/b/srosthai/software-engineer-skill)](https://skills.sh/srosthai/software-engineer-skill)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Turn your AI coding tool into a software engineering team. This skill sets up 11 role agents and one set of engineering rules. Your main agent becomes the team lead: it picks the roles, delegates the work and checks the results.

## Install

```bash
npx skills add srosthai/software-engineer-skill -g
```

`-g` installs the skill for all your projects. To choose the tool yourself, add `-a opencode` or `-a claude-code`.

<details>
<summary>Install without the CLI</summary>

Copy the [`skills/software-engineer`](skills/software-engineer) folder to one of these:

- **OpenCode:** `~/.config/opencode/skills/`
- **Claude Code:** `~/.claude/skills/`

</details>

## Use

Installing adds only the skill. To create the team, open a project and ask:

> Set up my software engineering agent team.

The skill then:

1. Reads your current instructions, agents and project files.
2. Lists every file it wants to create or change, and **waits for your approval**.
3. Backs up existing files and merges with them.
4. Checks that every agent loads, then tests the team with a small read-only task.

After that, work as usual. You never need to name a role.

## The team

| Agent | Use for | Edits files |
| :--- | :--- | :---: |
| [`business-analyst`](skills/software-engineer/assets/agents/business-analyst.md) | Requirements, workflows, business rules | No |
| [`project-manager`](skills/software-engineer/assets/agents/project-manager.md) | Scope, milestones, task breakdown | No |
| [`architect`](skills/software-engineer/assets/agents/architect.md) | System design, feasibility, unclear root causes | No |
| [`ui-ux-designer`](skills/software-engineer/assets/agents/ui-ux-designer.md) | User flows, layout, accessibility specs | No |
| [`reviewer`](skills/software-engineer/assets/agents/reviewer.md) | Independent review for defects and security risks | No |
| [`explore`](skills/software-engineer/assets/agents/explore.md) | Fast code search | No |
| [`frontend`](skills/software-engineer/assets/agents/frontend.md) | Web and desktop interfaces | Yes |
| [`mobile`](skills/software-engineer/assets/agents/mobile.md) | Flutter, React Native, Expo, Kotlin, Swift | Yes |
| [`backend`](skills/software-engineer/assets/agents/backend.md) | APIs, business logic, databases, auth | Yes |
| [`qa`](skills/software-engineer/assets/agents/qa.md) | Reproducing bugs, tests, checks in the real app | Yes |
| [`devops`](skills/software-engineer/assets/agents/devops.md) | Docker, CI/CD, deployment, monitoring | Yes |

It also creates:

- **[Global rules](skills/software-engineer/assets/global-instructions.md)** for task size, security, approvals, testing, issues and reporting
- **A project `AGENTS.md`** with real facts and check commands from your repository

## Supported tools

| Tool | Support |
| :--- | :--- |
| OpenCode V2 | Full. Loading of all 11 agents tested on 2.4.6 |
| Claude Code | Full. Loading of all 11 agents tested on 2.1.358 |
| Others | Not tested. The skill follows the tool's own docs, and installs only the rules if the tool has no custom agents |

## Safety

- The skill contains only Markdown. It has no scripts.
- The rules tell agents to ask before they commit, push, deploy, delete data or install dependencies.
- Read-only agents get no edit or shell tools.
- Rules guide an agent but cannot guarantee its behavior. Keep your tool's own permission prompts on.

## Update or remove

```bash
npx skills update software-engineer -g
npx skills remove software-engineer -g
```

After an update, ask for the setup again to apply the new version.

Removing the skill does not remove the team. To undo the setup, restore the backups named `<file>.bak-<date>-<time>` and delete the files that the setup report lists as new.

## Contributing

Issues and pull requests are welcome. Keep each agent under 60 lines, and test your change in at least one supported tool.

## License

[MIT](LICENSE)
