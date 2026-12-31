# Tool reference

Checked against OpenCode 2.4.6 and Claude Code 2.1.358. Tools change, so confirm with the linked docs before writing.

## Shared agent format

The bundled agents carry the fields of both tools. Each tool ignores the fields it does not know:

| Field | Read by |
| :--- | :--- |
| `name`, `description` | Both |
| `tools` | Claude Code. OpenCode V2 ignores it when `permissions` is present, and logs a harmless warning |
| `mode`, `permissions` | OpenCode V2 |

Keep both sets, so the same file works if the user switches tools.

## OpenCode (V2)

Docs: <https://opencode.ai/docs/agents/>, <https://opencode.ai/docs/instructions/>, <https://opencode.ai/docs/permissions/>

| Item | Location |
| :--- | :--- |
| Global instructions | `~/.config/opencode/AGENTS.md` |
| Global agents | `~/.config/opencode/agents/<name>.md` |
| Project instructions | `AGENTS.md` in the project root |

If `XDG_CONFIG_HOME` is set, use `$XDG_CONFIG_HOME/opencode` instead.

- **Permissions:** the last matching rule wins. Put broad rules before exceptions.
- **Global fallback:** without a global `AGENTS.md`, OpenCode reads `~/.claude/CLAUDE.md`. Creating `AGENTS.md` stops that. If the user relies on it, carry those rules over and say so in the proposal.
- **Project fallback:** in the same way, a new project `AGENTS.md` hides a `CLAUDE.md` in the same folder. Propose moving its content to `AGENTS.md` and leaving only the line `@AGENTS.md` in `CLAUDE.md`, so both tools read one source.
- **Explore:** the bundled `explore` replaces the built-in one and removes its shell and web access.
- **Secrets:** `read` rules block `.env` and key files, but `grep` rules match the search pattern, not the file. Do not present these rules as full protection.
- **Primary agent:** if the user's default agent restricts `subagent` permissions, it must allow all 11 agents. Include that change in the proposal.
- **V1:** the `permissions` list needs V2. Check `opencode --version`. On V1, convert the frontmatter using <https://opencode.ai/v1/docs/>.

Validate with `opencode debug agents`, which prints each agent's prompt and final permissions. If the background service does not respond, add `--standalone`. Changes load without a restart.

## Claude Code

Docs: <https://code.claude.com/docs/en/sub-agents.md>, <https://code.claude.com/docs/en/memory.md>

| Item | Location |
| :--- | :--- |
| Global instructions | `~/.claude/CLAUDE.md` |
| Global agents | `~/.claude/agents/<name>.md` |
| Project instructions | `AGENTS.md` in the project root |

If `CLAUDE_CONFIG_DIR` is set, use it instead of `~/.claude`.

- **Explore:** Claude Code has a built-in `Explore` agent. In the copied `explore.md`, set `name: Explore` so it replaces the built-in one, and use that name in the roles table.
- **Project file:** Claude Code skips `AGENTS.md` when a `CLAUDE.md` or `CLAUDE.local.md` exists in the project or above it. In that case, add the line `@AGENTS.md` to the project's `CLAUDE.md`. Versions before 2.1.277 always need this import.
- **Browser tools:** `tools` is an allowlist, so it also blocks MCP tools. If the user has a browser MCP server, offer to add `mcp__<server>__*` to `qa` and `frontend`.
- **Secrets:** `tools` cannot block single files. The rule against opening secrets is an instruction only. For enforcement, offer `permissions.deny` rules in `settings.json`.

Validate with `claude plugin validate <agents folder>`. It finds frontmatter that does not parse, but not a missing `name`, so check that too. New agents normally load within seconds. Restart if they do not appear.

## Other tools

1. Find the official docs for global instructions and custom agents. Do not guess a path or a field.
2. If the tool supports custom agents, keep each agent's body and convert the frontmatter. Read-only agents must not be able to edit files or run a shell.
3. If it does not, install only the instructions file. Tell the user that the roles are then guidance, without separate agents or enforced permissions.
