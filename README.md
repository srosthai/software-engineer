# Software Engineer

[![skills.sh](https://skills.sh/b/srosthai/software-engineer)](https://skills.sh/srosthai/software-engineer)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Turn your AI coding tool into a software engineering team. This skill sets up 11 role agents and one set of engineering rules. Your main agent becomes the team lead: it picks the roles, delegates the work and checks the results.

## Install

```bash
npx skills add srosthai/software-engineer -g
```

`-g` installs the skill for all your projects. To choose the tool yourself, add `-a opencode`, `-a claude-code`, `-a codex` or `-a cursor`.

<details>
<summary>Install without the CLI</summary>

Copy the [`skills/software-engineer`](skills/software-engineer) folder to one of these:

- **OpenCode:** `~/.config/opencode/skills/`
- **Claude Code:** `~/.claude/skills/`
- **Codex and Cursor:** `~/.agents/skills/`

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

## Smart skill suggestions

Before a task, the team lead detects your stack from your prompt and project files. If a helpful skill is missing, it explains why and asks **"Install it? Yes or no"**. Nothing is installed without your yes, and the work continues if you say no.

For example, in a Laravel project it suggests `laravel-best-practices` and `laravel-specialist`.

<details>
<summary>Skills by stack</summary>

| Stack | Skills |
| :--- | :--- |
| Laravel | [`laravel-best-practices`](https://skills.sh/laravel/boost/laravel-best-practices), [`laravel-specialist`](https://skills.sh/jeffallan/claude-skills/laravel-specialist) |
| React, Next.js | [`vercel-react-best-practices`](https://skills.sh/vercel-labs/agent-skills/vercel-react-best-practices) |
| Vue | [`vue-best-practices`](https://skills.sh/vuejs-ai/skills/vue-best-practices) |
| Nuxt | [`nuxt`](https://skills.sh/onmax/nuxt-skills/nuxt) |
| Angular | [`angular-developer`](https://skills.sh/angular/angular/angular-developer) |
| Svelte | [`svelte-core-bestpractices`](https://skills.sh/sveltejs/ai-tools/svelte-core-bestpractices) |
| Node.js API | [`nodejs-backend-patterns`](https://skills.sh/wshobson/agents/nodejs-backend-patterns) |
| NestJS | [`nestjs-best-practices`](https://skills.sh/kadajett/agent-nestjs-skills/nestjs-best-practices) |
| Django | [`django-patterns`](https://skills.sh/affaan-m/ecc/django-patterns) |
| FastAPI | [`fastapi`](https://skills.sh/fastapi/fastapi/fastapi) |
| Rails | [`rails-expert`](https://skills.sh/jeffallan/claude-skills/rails-expert) |
| Spring Boot | [`java-springboot`](https://skills.sh/github/awesome-copilot/java-springboot) |
| .NET | [`dotnet-best-practices`](https://skills.sh/github/awesome-copilot/dotnet-best-practices) |
| Go | [`golang-code-style`](https://skills.sh/samber/cc-skills-golang/golang-code-style) |
| Rust | [`rust-best-practices`](https://skills.sh/apollographql/skills/rust-best-practices) |
| React Native | [`vercel-react-native-skills`](https://skills.sh/vercel-labs/agent-skills/vercel-react-native-skills) |
| Expo | [`expo-native-ui`](https://skills.sh/expo/skills/expo-native-ui) |
| Flutter | [`flutter-apply-architecture-best-practices`](https://skills.sh/flutter/agent-plugins/flutter-apply-architecture-best-practices) |
| SwiftUI | [`swiftui-pro`](https://skills.sh/twostraws/swiftui-agent-skill/swiftui-pro) |
| Jetpack Compose | [`jetpack-compose-performance`](https://skills.sh/android/skills/jetpack-compose-performance) |
| Postgres | [`supabase-postgres-best-practices`](https://skills.sh/supabase/agent-skills/supabase-postgres-best-practices) |
| MongoDB | [`mongodb-query-optimizer`](https://skills.sh/mongodb/agent-skills/mongodb-query-optimizer) |
| Prisma | [`prisma-client-api`](https://skills.sh/prisma/skills/prisma-client-api) |
| Docker | [`docker-build-strategies`](https://skills.sh/docker/skills/docker-build-strategies) |
| Terraform | [`terraform-style-guide`](https://skills.sh/hashicorp/agent-skills/terraform-style-guide) |

For other stacks, it searches [skills.sh](https://skills.sh).

</details>

<details>
<summary>Skills by role</summary>

| Role | Skills |
| :--- | :--- |
| `business-analyst` | [`spec-driven-development`](https://skills.sh/addyosmani/agent-skills/spec-driven-development) |
| `project-manager` | [`planning-and-task-breakdown`](https://skills.sh/addyosmani/agent-skills/planning-and-task-breakdown) |
| `architect` | [`codebase-design`](https://skills.sh/mattpocock/skills/codebase-design), [`systematic-debugging`](https://skills.sh/obra/superpowers/systematic-debugging) |
| `ui-ux-designer` | [`frontend-design`](https://skills.sh/anthropics/skills/frontend-design), [`accessibility`](https://skills.sh/addyosmani/web-quality-skills/accessibility) |
| `reviewer` | [`code-review-and-quality`](https://skills.sh/addyosmani/agent-skills/code-review-and-quality) |
| `frontend` | [`frontend-design`](https://skills.sh/anthropics/skills/frontend-design) |
| `backend` | [`api-and-interface-design`](https://skills.sh/addyosmani/agent-skills/api-and-interface-design) |
| `qa` | [`playwright-cli`](https://skills.sh/microsoft/playwright-cli/playwright-cli), [`systematic-debugging`](https://skills.sh/obra/superpowers/systematic-debugging) |
| `devops` | [`ci-cd-and-automation`](https://skills.sh/addyosmani/agent-skills/ci-cd-and-automation) |

</details>

These skills belong to their own authors and are not part of this repo. Check the security audits on each page before you install one.

## Supported tools

| Tool | Support |
| :--- | :--- |
| OpenCode V2 | Full. Loading of all 11 agents tested on 2.4.6 |
| Claude Code | Full. Loading of all 11 agents tested on 2.1.358 |
| Codex | Loading of all 11 agents tested on CLI 0.175.0, but not a full run. Read-only roles are instructions only, not enforced. Setup needs Python 3 |
| Cursor | Not tested yet, written from its docs. Global rules must be pasted into User Rules, and the CLI needs the agents inside the project |
| Others | Not tested. The skill follows the tool's own docs, and installs only the rules if the tool has no custom agents |

## Safety

- The skill contains only Markdown. It has no script files. For Codex, the agent runs a short Python snippet from the docs in this repo to convert the agents.
- The rules tell agents to ask before they commit, push, deploy, delete data, or install dependencies or skills.
- In OpenCode and Claude Code, read-only agents get no edit or shell tools. Codex does not enforce this.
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
