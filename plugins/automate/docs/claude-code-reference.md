# Claude Code Reference Documentation

Last updated: 2026-04-04

This file contains the reference documentation for Claude Code automation mechanisms.
For the authoritative source of valid values, see the schema files in `plugins/automate/schemas/`.

---

## Overview

Claude Code offers several automation mechanisms:

1. **Hooks** - Deterministic script execution at specific lifecycle events
2. **Skills** - Domain knowledge and workflows
3. **Subagents** - Specialized assistants with isolated context
4. **Permissions** - Control what tools Claude can use
5. **CLAUDE.md** - Persistent instructions loaded every session
6. **Custom Commands** - Shortcut aliases for prompts
7. **MCP Servers** - External tool integration via Model Context Protocol
8. **LSP Servers** - Code intelligence via Language Server Protocol
9. **Agent Teams** - Multi-Claude orchestration (experimental)

---

## Hooks

Location: `.claude/settings.json` or `~/.claude/settings.json`

### Structure

```json
{
  "hooks": {
    "EventName": [
      {
        "matcher": "optional_pattern",
        "hooks": [
          {
            "type": "command",
            "command": "your-shell-command"
          }
        ]
      }
    ]
  }
}
```

### Valid Events

| Event | Description | Matcher Values |
|-------|-------------|----------------|
| `SessionStart` | Session begins | `startup`, `resume`, `clear`, `compact` |
| `SessionEnd` | Session ends | `clear`, `resume`, `logout`, `prompt_input_exit`, `bypass_permissions_disabled`, `other` |
| `UserPromptSubmit` | User submits prompt | (no matcher) |
| `PreToolUse` | Before tool executes | Tool names: `Bash`, `Edit`, `Write`, `Edit\|Write`, `mcp__.*` |
| `PostToolUse` | After tool succeeds | Same as PreToolUse |
| `PostToolUseFailure` | After tool fails | Same as PreToolUse |
| `PermissionRequest` | Permission dialog appears | Tool names |
| `Notification` | Claude needs attention | `permission_prompt`, `idle_prompt`, `auth_success`, `elicitation_dialog` |
| `MessageDisplay` | While assistant text streams to the user (display-only) | (no matcher, non-blocking; replace shown text via `hookSpecificOutput.displayContent`, 10s timeout) |
| `Stop` | Claude finishes responding | (no matcher) |
| `StopFailure` | Turn ends due to API error | `rate_limit`, `authentication_failed`, `billing_error`, `invalid_request`, `server_error`, `max_output_tokens`, `unknown` (output ignored) |
| `PreCompact` | Before context compaction | `manual`, `auto` |
| `PostCompact` | After context compaction completes | `manual`, `auto` |
| `PreModelSwitch` | Before a requested model switch is applied (v2.1.251+) | Canonical target model name: `claude-opus-5`, `claude-opus-4-6\|claude-opus-5`, `.*opus.*` |
| `PostModelSwitch` | After the session model changed, including automatic fallback and restore on resume (v2.1.251+) | Same as `PreModelSwitch` (cannot block) |
| `SubagentStart` | Subagent spawned | Agent type (e.g. `code-reviewer`, `general-purpose`) |
| `SubagentStop` | Subagent finished | Agent type (e.g. `code-reviewer`, `general-purpose`) |
| `TeammateIdle` | Teammate about to go idle | Agent name (exit 2 only) |
| `TaskCreated` | Task being created via TaskCreate | (no matcher, exit 2 blocks) |
| `TaskCompleted` | Task being marked completed | (no matcher, exit 2 blocks) |
| `ConfigChange` | Config file changed | `user_settings`, `project_settings`, `local_settings`, `policy_settings`, `skills` |
| `InstructionsLoaded` | When CLAUDE.md or rules files loaded | `session_start`, `nested_traversal`, `path_glob_match`, `include`, `compact` (exit code ignored) |
| `WorktreeCreate` | When a worktree is being created | (no matcher, any non-zero fails) |
| `WorktreeRemove` | When a worktree is being removed | (no matcher) |
| `Elicitation` | When MCP server requests user input | MCP server name (regex) |
| `ElicitationResult` | After user responds to MCP elicitation | MCP server name (regex) |
| `CwdChanged` | Working directory changes (e.g. cd) | (no matcher) |
| `DirectoryAdded` | Working directory added mid-session via `/add-dir` or the SDK `register_repo_root` request | `slash_command`, `register_repo_root` (runs in background, cannot block) |
| `FileChanged` | Watched file changes on disk | Filename basename (e.g. `.envrc`, `.env`) |
| `PermissionDenied` | User denies a permission request | Tool name (non-blocking, informational) |
| `PostToolBatch` | After full batch of parallel tool calls resolves | (no matcher, can block next model call) |
| `UserPromptExpansion` | User-typed slash command expands into prompt | Command name (can block expansion) |
| `Setup` | Fires with `--init-only` or `--init`/`--maintenance` in `-p` mode | `init`, `maintenance` (command type only, cannot block) |
| `PreSkillShellCommand` | Before a skill's injected shell command runs (after the permission check, including `bypassPermissions`) | `Bash`, `PowerShell`, `Bash\|PowerShell` (can block the command) |
| `Interrupt` | When an interrupt ends Claude's turn in the main conversation, e.g. Esc (v2.1.335+) | `user`, `session`, `system` (no decision control — output ignored except `terminalSequence`; 30s timeout) |

### Invalid Events (DO NOT USE)

These event names do **NOT** exist:
- `PreCommit`, `PostCommit`
- `PreBash`, `PostBash`
- `PreEdit`, `PostEdit`
- `BeforeToolUse`, `AfterToolUse`

### Hook Types

| Type | Description |
|------|-------------|
| `command` | Execute a shell command |
| `http` | Send POST to URL endpoint |
| `mcp_tool` | Call a tool on an already-connected MCP server; its text output is read like command stdout |
| `prompt` | Single-turn LLM evaluation (Haiku by default) |
| `agent` | Multi-turn verification with tool access |

Not every event accepts every type:

| Events | Types accepted |
|--------|----------------|
| `PreToolUse`, `PostToolUse`, `PostToolUseFailure`, `PostToolBatch`, `PermissionRequest`, `PermissionDenied`, `UserPromptSubmit`, `UserPromptExpansion`, `Stop`, `SubagentStop`, `TaskCreated`, `TaskCompleted`, `TeammateIdle` | all five |
| `SessionEnd`, `Notification`, `MessageDisplay`, `SubagentStart`, `StopFailure`, `Interrupt`, `PreCompact`, `PostCompact`, `PreModelSwitch`, `PostModelSwitch`, `ConfigChange`, `InstructionsLoaded`, `CwdChanged`, `DirectoryAdded`, `FileChanged`, `WorktreeCreate`, `WorktreeRemove`, `Elicitation`, `ElicitationResult`, `PreSkillShellCommand` | `command`, `http`, `mcp_tool` |
| `SessionStart`, `Setup` | `command`, `mcp_tool` |

`mcp_tool` hooks need the named server already connected. `SessionStart` and `Setup` usually fire before MCP servers finish connecting, so an `mcp_tool` hook there gets a non-blocking "not connected" error on its first run.

### Hook Handler Fields

| Field | Type | Description |
|-------|------|-------------|
| `if` | string | Permission rule syntax filter — only runs hook when matching (e.g. `Bash(git *)`) |
| `async` | boolean | Run in background, `command` type only |
| `shell` | string | Shell to use: `bash` (default) or `powershell` (Windows, requires `CLAUDE_CODE_USE_POWERSHELL_TOOL=1`) |
| `timeout` | integer | Per-hook timeout in seconds (defaults: 600 for `command`/`http`/`mcp_tool`, 30 for `prompt`, 60 for `agent`; lowered to 30 on `UserPromptSubmit`, `PreModelSwitch`, `PostModelSwitch` and to 10 on `MessageDisplay`; `SessionEnd` hooks share a 1.5s budget) |
| `statusMessage` | string | Custom spinner text shown during execution |
| `model` | string | Model override for `prompt` and `agent` hook types |
| `url` | string | URL for POST request (`http` type only) |
| `server` | string | Connected MCP server name (`mcp_tool` type, required). Plugin-bundled servers use `plugin:<plugin-name>:<server-name>` |
| `tool` | string | Tool to call on that server (`mcp_tool` type, required) |
| `input` | object | Tool arguments (`mcp_tool` type). String values support `${path}` substitution from the hook input, e.g. `"${tool_input.file_path}"` |
| `headers` | object | HTTP headers with env var interpolation (`http` type only) |
| `allowedEnvVars` | array | Env var names allowed in headers (`http` type only) |
| `once` | boolean | If true, runs only once per session then removed |

### Exit Codes

| Code | Meaning |
|------|---------|
| `0` | Allow/proceed |
| `2` | Block the action (stderr becomes Claude's feedback) |
| Other | Allow, but log error |

### Advanced Capabilities

- **PreToolUse `updatedInput`**: Hooks on `PreToolUse` can return JSON with `hookSpecificOutput.updatedInput` to modify tool inputs before execution, `additionalContext` to add context, and `permissionDecision` (`allow`/`deny`/`ask`).
- **PermissionRequest `decision`**: Hooks on `PermissionRequest` can return JSON with `hookSpecificOutput.decision.behavior` (`allow`/`deny`), `updatedInput`, `updatedPermissions`, `message`, and `interrupt`.
- **PostToolUse `updatedMCPToolOutput`**: Hooks on `PostToolUse` can return `hookSpecificOutput.updatedMCPToolOutput` to replace MCP tool output.

### Hook Input (stdin)

Hook commands receive a **JSON object via stdin** containing the full hook context. This is the primary way to access tool input — there is no `TOOL_INPUT` or `CLAUDE_TOOL_INPUT` environment variable.

**stdin JSON structure (for PreToolUse/PostToolUse):**

```json
{
  "session_id": "...",
  "cwd": "/path/to/project",
  "hook_event_name": "PostToolUse",
  "tool_name": "Edit",
  "tool_input": {
    "file_path": "/path/to/file.txt",
    "old_string": "...",
    "new_string": "..."
  },
  "tool_response": { "..." }
}
```

**Reading input in hook scripts:**

```bash
# Read a specific field with jq
FILE=$(cat | jq -r '.tool_input.file_path')

# Or capture all stdin first, then extract
INPUT=$(cat)
TOOL=$(echo "$INPUT" | jq -r '.tool_name')
```

### Environment Variables

| Variable | Description |
|----------|-------------|
| `CLAUDE_PROJECT_DIR` | Project directory path |
| `CLAUDE_SESSION_ID` | Current session ID |
| `CLAUDE_ENV_FILE` | Path to a file where hooks can write `KEY=VALUE` pairs to set environment variables for subsequent hooks |
| `CLAUDE_PLUGIN_ROOT` | Root directory of the plugin that registered the hook |
| `CLAUDE_PLUGIN_DATA` | Directory for plugin persistent data (survives plugin updates) |
| `CLAUDE_CODE_REMOTE` | Set to `1` when running in a remote/headless environment |

**Note:** Tool input is NOT available as an environment variable. Always read it from stdin.

### Example: Block git push

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "if cat | jq -r '.tool_input.command' | grep -q 'git push'; then echo 'Blocked: requires authorization' >&2; exit 2; fi"
          }
        ]
      }
    ]
  }
}
```

**Use for**: Actions that MUST happen every time, no exceptions. Deterministic, not advisory.

---

## Skills

Location: `.claude/skills/[name]/SKILL.md`

### Structure

```markdown
---
name: skill-name
description: What this skill does
disable-model-invocation: true|false
---

Content here...
```

### Frontmatter Fields

| Field | Required | Description |
|-------|----------|-------------|
| `name` | Yes | Skill identifier, used for `/skill-name` invocation |
| `description` | Yes | Brief description |
| `disable-model-invocation` | No | If `true`, only invoked via `/skill-name`. Default: `false` |
| `context` | No | Set to `fork` to run the skill in a forked conversation context |
| `hooks` | No | Object defining hooks scoped to this skill (same structure as global hooks) |
| `argument-hint` | No | Hint for autocomplete (e.g. `[issue-number]`) |
| `user-invocable` | No | `false` to hide from `/` menu (only Claude invokes) |
| `allowed-tools` | No | Tools allowed without permission when skill is active |
| `model` | No | Model to use when skill is active |
| `agent` | No | Subagent type for `context: fork` (e.g. `Explore`, `Plan`) |
| `effort` | No | Effort level: `low`, `medium`, `high`, `max` (Opus 4.6 only) |
| `paths` | No | Glob patterns that limit when skill is activated (comma-separated or YAML list) |
| `shell` | No | Shell for `!`command`` blocks: `bash` (default) or `powershell` |

### Variables

| Variable | Description |
|----------|-------------|
| `$ARGUMENTS` | Replaced with user input after `/skill-name` |
| `$ARGUMENTS[N]` | Access argument by 0-based index |
| `$N` | Shorthand for `$ARGUMENTS[N]` |
| `${CLAUDE_SESSION_ID}` | Current session ID |
| `${CLAUDE_SKILL_DIR}` | Directory containing SKILL.md |

**Note**: Skills support hot-reloading. Changes to SKILL.md files are picked up automatically without restarting Claude Code.

**Use for**: Domain knowledge, workflows, conventions that apply in specific contexts

---

## Subagents

Location: `.claude/agents/[name].md`

### Structure

```markdown
---
name: agent-name
description: What this agent does
tools: Read, Grep, Glob, Bash
model: sonnet
---

System prompt for the agent...
```

### Frontmatter Fields

| Field | Required | Valid Values |
|-------|----------|--------------|
| `name` | Yes | Agent identifier |
| `description` | Yes | Brief description |
| `tools` | No | `Agent`, `Artifact`, `AskUserQuestion`, `Bash`, `CodeHost`, `CronCreate`, `CronDelete`, `CronList`, `Edit`, `EnterPlanMode`, `EnterWorktree`, `ExitPlanMode`, `ExitWorktree`, `Glob`, `Grep`, `ListAgents`, `ListConnectors`, `ListMcpResourcesTool`, `ListPlugins`, `ListSkills`, `LSP`, `McpEvents`, `Monitor`, `NotebookEdit`, `PowerShell`, `PushNotification`, `Read`, `ReadMcpResourceTool`, `ReadNotifications`, `RemoteTrigger`, `REPL`, `ReportFindings`, `ScheduleWakeup`, `SearchMcpRegistry`, `SearchPlugins`, `SearchSkills`, `SendFeedback`, `SendMessage`, `SendUserFile`, `ShareOnboardingGuide`, `Skill`, `SubagentHandback`, `SuggestConnectors`, `SuggestPluginInstall`, `SuggestSkills`, `TaskCreate`, `TaskGet`, `TaskList`, `TaskOutput`, `TaskStop`, `TaskUpdate`, `TeamCreate`, `TeamDelete`, `TodoWrite`, `ToolSearch`, `WaitForMcpServers`, `WebFetch`, `WebSearch`, `Workflow`, `Write` |
| `model` | No | `opus`, `sonnet`, `haiku`, `inherit`, or full model ID (e.g. `claude-opus-4-6`). Default: `inherit` |
| `disallowedTools` | No | List of tools the agent cannot use |
| `permissionMode` | No | `default`, `acceptEdits`, `dontAsk`, `bypassPermissions`, `plan` |
| `skills` | No | Skills to preload into subagent context at startup |
| `hooks` | No | Object defining hooks scoped to this agent |
| `memory` | No | Persistent memory scope: `user`, `project`, `local` |
| `maxTurns` | No | Maximum number of agentic turns |
| `mcpServers` | No | MCP servers scoped to this subagent (name reference or inline definition) |
| `background` | No | Always run as background task (`true`/`false`) |
| `isolation` | No | `worktree` for isolated git worktree |
| `effort` | No | Effort level: `low`, `medium`, `high`, `max` (Opus 4.6 only) |
| `initialPrompt` | No | Auto-submitted as first user turn when running as main session agent (via `--agent`) |

#### Tools excluded from the `tools` field

The [tools reference](https://code.claude.com/docs/en/tools-reference) lists one tool that is **not** a valid `tools` value:

- **`EndConversation`** (v2.1.213+) — ends the session, used only against sustained abusive input or when the user explicitly asks for a demonstration. Subagents never receive it, and background tasks that share the main conversation's tool list can see it but calling it there ends nothing. It never prompts for permission, `PreToolUse` hooks do not run for it, and while any other tool remains it cannot be removed by a `tools` list, by `--disallowedTools`, or by `deny`/`ask` permission rules. A `"*"` deny rule that removes every other tool does remove it, unless an `allow` rule names it explicitly.

Because the tools-reference table lists it alongside ordinary tools, an automated docs diff will report it as "missing from the schema". That is a false positive — leave it out. The weekly `check-docs-updates` workflow subtracts it through its `IGNORED_DOCS_TOOLS` list; add a name to that list only after recording the reason in this section.

### Built-in Agents

Claude Code includes several built-in agents:

| Agent | Description |
|-------|-------------|
| `Explore` | Codebase exploration and analysis |
| `Plan` | Planning and task decomposition |
| `general-purpose` | General-purpose subagent for delegated tasks |
| `Bash` | Shell command execution agent |
| `statusline-setup` | Configure status line settings |
| `Claude Code Guide` | Answer questions about Claude Code features |

**Use for**:
- Tasks requiring separate/clean context
- Deep investigation without polluting main context
- Independent code review
- Specialized analysis (security, performance, etc.)

**Invocation**: `Use a subagent to...` or `Use the [name] agent to...`

---

## Permissions

Location: `.claude/settings.json`

### Structure

```json
{
  "permissions": {
    "allow": ["Bash(git commit *)"],
    "deny": ["Bash(git push *)"]
  }
}
```

### Pattern Syntax

Format: `ToolName(argument_pattern)`

Examples:
- `Bash(git commit *)` - Allow git commit with any message
- `Bash(npm test)` - Allow npm test
- `Edit(*.test.js)` - Allow editing test files
- `Agent(Explore)` - Match spawning the Explore subagent
- `Agent(my-custom-agent)` - Match a specific custom subagent
- `Skill(commit)` - Match invoking a specific skill
- `Skill(name *)` - Match skills by name prefix
- `MCPSearch` - Match MCP tool search capability

**Use for**: Controlling what Claude can do at the tool level

**Warning**: Does NOT work with `--dangerously-skip-permissions`. Use Hooks instead.

---

## CLAUDE.md

Location: `./CLAUDE.md` (project) or `~/.claude/CLAUDE.md` (global)

**Use for**:
- Global rules that apply to all sessions
- Instructions Claude can't infer from code
- Keep concise - bloated files get ignored

**Note**: Advisory, not guaranteed. Claude may not follow if context is cluttered. For guaranteed execution, use Hooks.

---

## Custom Commands

Location: `.claude/settings.json`

### Structure

```json
{
  "customCommands": {
    "test": "Run all tests and fix failures",
    "lint": "Run linter and fix all issues"
  }
}
```

**Use for**: Simple shortcuts, no parameters, one-line prompts

**Limitations**:
- No parameters (use Skills for parameterized workflows)
- Single-line prompts only
- Just text replacement, no logic

---

## MCP Servers

Location: `.mcp.json` (project) or `~/.claude.json` (global)

### Structure

```json
{
  "mcpServers": {
    "my-server": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@my-org/my-mcp-server"],
      "env": {
        "API_KEY": "your-key"
      }
    }
  }
}
```

### Valid Types

| Type | Required Fields | Description |
|------|----------------|-------------|
| `stdio` | `command` | Communicates via stdin/stdout. Requires `command`, optional `args` and `env` |
| `http` | `url` | Communicates via streamable HTTP (recommended). Requires `url`, optional `headers`, `headersHelper`, and `oauth` |
| `sse` | `url` | Communicates via Server-Sent Events. Requires `url` (deprecated, use `http` instead) |
| `ws` | `url` | Communicates via WebSocket. Requires `url`, optional `headers`, `env`, `oauth` |

### Additional Fields

| Field | Type | Description |
|-------|------|-------------|
| `headersHelper` | string | Shell command that outputs JSON headers on stdout (10s timeout, runs on each connection) |
| `oauth.clientId` | string | Pre-configured OAuth client ID |
| `oauth.callbackPort` | number | Fixed port for OAuth callback URL |
| `oauth.authServerMetadataUrl` | string | Override OAuth metadata discovery URL (must use `https://`, v2.1.64+) |

### Features

- **Channels**: MCP servers can push messages into sessions via `claude/channel` capability (enable with `--channels` flag)
- **Resources**: MCP servers expose resources accessible via `@` mentions
- **Prompts**: MCP prompts appear as `/mcp__servername__promptname` commands
- **Tool Search**: Deferred tool loading when MCP tools exceed 10% of context (enabled by default)
- **Elicitation**: MCP servers can request structured input from users mid-task
- **Dynamic Updates**: Supports `list_changed` notifications for dynamic tool updates

### Tool Naming

MCP tools are exposed with the naming convention: `mcp__<server>__<tool>`

For example, a server named `my-server` providing a tool named `search` would be available as `mcp__my-server__search`. Use this naming pattern when referencing MCP tools in hook matchers (e.g., `"matcher": "mcp__my-server__.*"`).

**Use for**: Integrating external tools and services (databases, APIs, custom tooling) into Claude Code sessions

**Limitation**: Background subagents cannot use MCP tools.

---

## LSP Servers

Location: `.lsp.json` (project) or `~/.claude/lsp.json` (global)

### Structure

```json
{
  "lspServers": {
    "typescript": {
      "command": "typescript-language-server",
      "args": ["--stdio"],
      "languages": ["typescript", "javascript"]
    }
  }
}
```

### Required Fields

| Field | Description |
|-------|-------------|
| `command` | The language server executable to run |
| `languages` | Array of language identifiers this server handles |

**Use for**: Code intelligence features such as diagnostics, hover information, completions, go-to-definition, find references, list symbols, find implementations, and trace call hierarchies integrated into Claude Code's workflow

**Limitation**: The language server binary must be installed separately on the system. Claude Code does not install language servers automatically.

---

## Agent Teams

Location: `~/.claude/teams/{team-name}/config.json`

Teams are orchestrated via natural language, not declarative JSON config. You define the team structure and agents, then describe delegation and coordination in natural language instructions.

### Structure

```json
{
  "name": "my-team",
  "description": "A team for parallel feature development",
  "agents": [
    {
      "name": "frontend",
      "description": "Handles UI components",
      "tools": ["Read", "Edit", "Write", "Bash"],
      "model": "sonnet"
    },
    {
      "name": "backend",
      "description": "Handles API endpoints",
      "tools": ["Read", "Edit", "Write", "Bash"],
      "model": "sonnet"
    }
  ]
}
```

### Required Fields

| Field | Description |
|-------|-------------|
| `name` | Team identifier |
| `description` | Brief description of the team's purpose |
| `agents` | Array of agent configurations |

### Settings

The `teammateMode` setting in `settings.json` controls how teammates run:

| Setting | Description |
|---------|-------------|
| `teammateMode` | How teammates are executed: `in-process`, `tmux`, or `auto` |

Delegation strategy and plan approval are controlled via natural language instructions to the orchestrator, not via JSON settings.

**Use for**: Parallel multi-agent orchestration where multiple Claude instances work on different parts of a task simultaneously

**Hooks**: `TeammateIdle` (teammate about to go idle), `TaskCreated` (task being created), `TaskCompleted` (task marked complete). Exit 2 blocks the action and sends feedback.

**Warning**: This is an experimental feature. You must set the environment variable `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` to enable it.

---

## Decision Quick Reference

| If you need... | Use |
|----------------|-----|
| Guaranteed execution | Hook |
| Tool restrictions | Permissions (or Hook if using skip-permissions) |
| Context-aware knowledge | Skill |
| Manual workflow | Skill + disable-model-invocation |
| Isolated analysis | Subagent |
| Global simple rule | CLAUDE.md |
| Prompt shortcut | Custom Command |
| External tool access | MCP Server |
| Code intelligence | LSP Server |
| Parallel multi-agent work | Agent Team (experimental) |

---

## Common Mistakes to Avoid

1. **Invalid hook events**: Always check `schemas/hooks.json` for valid event names
2. **Wrong hook structure**: Use nested `hooks` array with `matcher`, `type`, `command`
3. **Permissions with skip-permissions**: Use Hooks instead for guaranteed blocks
4. **Bloated CLAUDE.md**: Keep it concise, Claude may ignore if too long
5. **Using Agent Teams without the experimental flag**: You must set `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` or the feature will silently not work
6. **Forgetting that MCP tools need mcp__ prefix in hook matchers**: MCP tools are named `mcp__<server>__<tool>`, so hook matchers must use this full prefix (e.g., `mcp__my-server__.*`)
