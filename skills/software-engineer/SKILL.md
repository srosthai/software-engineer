---
name: software-engineer
description: Sets up a software engineering agent team in OpenCode, Claude Code, Codex, Cursor or a similar coding tool. Creates one global instructions file, 11 role agents (business analyst, project manager, architect, UI/UX designer, reviewer, explore, frontend, mobile, backend, QA, DevOps) and a short AGENTS.md for the current project. Use when the user wants to set up, install, update or repair an agent team, engineering subagents, role agents or global engineering rules. Not for ordinary coding tasks.
license: MIT
compatibility: Built for OpenCode V2, Claude Code, Codex and Cursor. Codex setup needs Python 3. Other tools need support for global instructions, and for custom agents to get the full team. Internet access is recommended, to confirm current docs.
metadata:
  author: srosthai
  version: "1.2.0"
---

# Software engineer: agent team setup

Install a team of role agents and the rules they follow. The main agent becomes the team lead: it detects what the user wants, picks the smallest set of roles, delegates, checks the results and reports. The user never needs to name a role.

Create the files. Do not only describe them.

## Bundled files

| Path | Use |
| :--- | :--- |
| `assets/global-instructions.md` | Rules to merge into the global instructions file |
| `assets/agents/*.md` | 11 agents. The frontmatter works in OpenCode V2, Claude Code and Cursor. Codex needs a conversion |
| `assets/project-instructions.md` | Template for the current project's `AGENTS.md` |
| `references/tools.md` | Folders, formats, known traps and validation commands for each tool |

## 1. Inspect (read-only)

1. Detect which tool you are running in. If you cannot tell, ask. Set up only that tool, unless the user names others.
2. Read `references/tools.md`, then confirm its folders and field names in the official docs it links to. If the docs contradict it, follow the docs. If you cannot reach them, tell the user and use the reference.
3. Read the existing global instructions, agents and project instructions. Never open or print secrets.
4. In the project, run `git status`. Find the real facts and check commands in manifests, lockfiles, CI files and the README. If the current folder is not a project, skip the project file and say so.

## 2. Propose, then wait

Show one table: file path, action (create, merge, replace or unchanged) and what changes. Then list:

- where backups will go
- each conflict between an existing rule and a new rule, with your suggested result
- each existing or built-in agent with the same role, whether you suggest merging, replacing or keeping it, and any tools it would lose
- the recommended skills from `assets/global-instructions.md` that fit the detected stack and are not installed, each with its source and reason. Ask which ones to install, or none

**Stop here until the user approves.** Approval of the files does not cover the skills. The user must say yes to those separately. Global files affect every project, so a request to set up the team is not approval of the file list.

## 3. Write

1. Back up every existing file you will change to `<file>.bak-<YYYYMMDD-HHMMSS>` beside the original. Confirm that each backup exists.
2. **Global instructions:** add `assets/global-instructions.md`, including its start and end markers. If the markers are already there, replace only the text between them. Keep everything outside them, except changes the user approved. When the user keeps their own rule in a conflict, put it after the end marker under the heading `## Overrides`, with the line "These rules win over the team rules above." Later updates then keep that choice.
3. **Agents:** copy `assets/agents/*.md` into the agents folder, with the adjustments from `references/tools.md`. To merge with an existing agent:
   - Keep the user's model, color and own instructions. Add the bundled steps, limits and output around them. On conflict, the user's text wins.
   - Never give the agent more access than it had, unless the user approves it. Rule order matters, so check the final result and not only the list of rules.
   - If the kept limits stop the agent from doing its job, say so in the proposal. For example, a `reviewer` that reads only `src/` cannot open a diff file elsewhere. Offer to widen it, or to have the lead put the diff in the brief.
4. **Project file:** fill in `assets/project-instructions.md` with facts you found. Remove lines you cannot fill. Never invent a command, and note a command whose tool is not installed. If the file exists, add only what is missing.
5. **Skills:** install only those the user said yes to, with the command in the global instructions. If an install fails, report it and continue.

Limits: keep each agent under 60 lines, unless existing user settings make it longer. Change only the approved files. Do not commit.

## 4. Validate and test

1. Run the validation commands from `references/tools.md`. List the agents the tool detects. All 11 must be there, with the description and access from your files.
2. Compare each changed file with its backup. Confirm that no user content was lost.
3. Test the team with one small read-only task: ask the `explore` agent to find where the project defines its check commands. Verify its answer yourself. If you cannot launch agents, report this test as not done and the status as partial.
4. If a file does not load, fix it and validate again. After two failed fixes for the same cause, stop and report the blocker.

## 5. Report

- **Status:** complete, partial or blocked
- **Changed:** files created or changed, skills installed, and backup paths
- **Verified:** detected agents, commands you ran and the test result
- **Remaining:** what was not tested, conflicts left open, and whether the tool needs a restart

Never say something passed unless you ran it and saw it pass.
