# Tool reference

Checked against OpenCode 2.4.6, Claude Code 2.1.358 and Codex CLI 0.175.0. The Cursor section comes from its docs and is not tested yet. Tools change, so confirm with the linked docs before writing.

## Shared agent format

The bundled agents carry the fields of OpenCode, Claude Code and Cursor. Each tool ignores the fields it does not know. Codex needs a conversion, shown in its section.

| Field | Read by |
| :--- | :--- |
| `name`, `description` | All |
| `tools` | Claude Code. OpenCode V2 ignores it when `permissions` is present, and logs a harmless warning |
| `mode`, `permissions` | OpenCode V2 |
| `readonly` | Cursor |

Keep all fields, so the same file works if the user switches tools.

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

## Codex

Docs: <https://developers.openai.com/codex/subagents>, <https://learn.chatgpt.com/docs/agent-configuration/agents-md>

| Item | Location |
| :--- | :--- |
| Global instructions | `~/.codex/AGENTS.md` |
| Global agents | `~/.codex/agents/<name>.toml` |
| Project instructions | `AGENTS.md` in the project root |

If `CODEX_HOME` is set, use it instead of `~/.codex`.

- **Format:** one TOML file per agent, with `name`, `description` and `developer_instructions`. Convert the bundled files with Python 3 and do not rewrite the text by hand. Write to a temporary folder first, then copy the approved files:

  ```bash
  python3 - <skill folder>/assets/agents <temporary folder> <<'PY'
  import json, pathlib, sys
  src, out = map(pathlib.Path, sys.argv[1:])
  out.mkdir(parents=True, exist_ok=True)
  for f in sorted(src.glob("*.md")):
      _, head, body = f.read_text(encoding="utf-8").split("---\n", 2)
      meta = dict(l.split(": ", 1) for l in head.splitlines() if l.startswith(("name: ", "description: ")))
      assert "'''" not in body, f
      (out / f"{f.stem}.toml").write_text(
          f"name = {json.dumps(meta['name'])}\ndescription = {json.dumps(meta['description'])}\n"
          f"developer_instructions = '''\n{body.strip()}\n'''\n", encoding="utf-8")
  PY
  ```

- **Read-only is not enforced:** agents inherit the main session's sandbox and approvals. The 6 read-only agents are told not to edit, but nothing blocks them. Tell the user this in the proposal and in the report. To enforce it, run the main session in a read-only sandbox for that work.
- **Project agents need trust:** files in a project's `.codex/agents/` load only when the project is trusted in the Codex config. Global agents do not need this.
- **Silent fallback:** if the custom agents are not loaded, Codex can start a generic agent and only name its task `explore`. The answer may look right. In the team test, confirm that `spawn_agent` was called with `agent_type` set to `explore`.
- **Override file:** if `~/.codex/AGENTS.override.md` exists and is not empty, Codex ignores the global `AGENTS.md`. Report it.
- **Size limit:** by default, Codex stops adding project instruction files at 32 KiB in total.

Validate with `codex debug prompt-input "hi"`, which prints what the model sees, including the available agents. Do not rely on asking the model for the list, because it can leave names out. Then start a new session to use the agents.

## Cursor

Docs: <https://cursor.com/docs/subagents>, <https://cursor.com/docs/rules>. They may open under the name Grok Build.

| Item | Location |
| :--- | :--- |
| Global instructions | No documented file. User Rules, in **Customize > Rules** |
| Global agents | `~/.cursor/agents/<name>.md` |
| Project agents | `.cursor/agents/<name>.md` |
| Project instructions | `AGENTS.md` in the project root |

- **Global rules:** you cannot install them as a file. Give the user the text of `assets/global-instructions.md` to paste into User Rules, or offer to add it to the project's `AGENTS.md`.
- **CLI:** `cursor-agent` and hosted Cloud Agents do not read global agents. For those, offer to put the agents in the project's `.cursor/agents/`.
- **Read-only:** `readonly: true` blocks file edits and shell commands that change state. Other shell commands still work.
- **Duplicates:** Cursor also reads `.claude/agents/`. For the same name, `.cursor/` wins.

Validate by asking a new session which custom subagents are available.

## Other tools

1. Find the official docs for global instructions and custom agents. Do not guess a path or a field.
2. If the tool supports custom agents, keep each agent's body and convert the frontmatter. Read-only agents must not be able to edit files or run a shell.
3. If it does not, install only the instructions file. Tell the user that the roles are then guidance, without separate agents or enforced permissions.
