# Claude Code CLI — Advanced & Hidden Features (PhD-level deep dive)

Every lesser-known capability, configuration knob, env var, keybinding, hook, slash command, subagent pattern, and operational trick — synthesised from Anthropic's docs, the March 2026 source-code leak, the power-user community, and operational analyses. Version: v2.1.114+ (April 2026).

---

## 0. The March 31, 2026 source-code leak — what was and wasn't exposed

Anthropic's Claude Code package was leaked via npm on March 31, 2026. The full 512k-line codebase became public. What was found:

| Feature | Status |
|---|---|
| **BUDDY** (AI pet / mascot) | Compile flag set to `false` in production builds. Cannot be enabled via config. |
| **KAIROS** (always-on ambient companion) | Compile flag `false`. Trade-secret. |
| **Undercover Mode** | Compile flag `false`. |
| **Every "hidden" slash command** | All already documented elsewhere — no real secrets |
| Actual config/env surface | Fully exposed — this document synthesises it |

**Takeaway:** the "hidden features" folklore is marketing. The *real* power is the existing documented surface — used well, mastered — not secret switches.

---

## 1. Keyboard shortcuts — every binding, including the obscure

### Session & generation control
| Binding | Action |
|---|---|
| **Esc** | Stop Claude's current generation (NOT Ctrl+C — that exits the session) |
| **Esc Esc** (double-tap) | **Open rewind menu** — roll back code-only / conversation-only / both |
| **Ctrl+C** | Exit Claude Code entirely |
| **Ctrl+D** | Exit on empty prompt |
| **Ctrl+L** | Clear screen (not conversation) |
| **Ctrl+R** | Reverse-search history |

### Prompt composition
| Binding | Action |
|---|---|
| **Ctrl+G** | Open system `$EDITOR` for multi-paragraph prompts |
| **Ctrl+S** | **Stash current prompt** — ask something else first, stash auto-restores |
| **Option+Enter** (mac) / **Shift+Enter** / **Ctrl+J** | Insert newline without sending |
| **Ctrl+V** (terminal) / **Cmd+V** (iTerm2) / **Alt+V** (Windows) | Paste image from clipboard |
| Pasting multi-line text | Auto-enters multi-line mode |

### Model / mode toggles
| Binding | Action |
|---|---|
| **Alt+T** | Toggle extended thinking |
| **Alt+P** | Switch model (Opus ↔ Sonnet ↔ Haiku) |
| **Alt+O** | Toggle Fast mode (Opus 4.6 higher-speed) |

### Task & agent control
| Binding | Action |
|---|---|
| **Ctrl+T** | Toggle task list visibility (tasks persist across compactions) |
| **Ctrl+B** | Move current Bash invocation to background |
| **Ctrl+F** | Kill all background agents (press twice within 3s to confirm) |

### Chord shortcuts (custom)
Sequences of keystrokes separated by spaces. Lets you create multi-key shortcuts without conflicting with existing bindings. Configure via `/keybindings` → edits `~/.claude/keybindings.json`. Changes are auto-detected — no restart needed.

---

## 2. Slash commands — the complete built-in catalogue (60+)

Type `/` to see the full list, or `/` + letters to filter.

### Core daily
- **`/help`** — list commands
- **`/init`** — initialise a project `CLAUDE.md`
- **`/review`** — code review of current changes
- **`/compact`** — summarise current conversation, keep context
- **`/cost`** — token + $ usage
- **`/clear`** — clear conversation (not context)

### Session management
- **`/resume`** — pick a previous session from an interactive list
- **`/continue`** (or `claude --continue`) — resume most recent session
- **`/rewind`** — list checkpoints, roll back file changes and/or conversation

### Configuration
- **`/keybindings`** — open `~/.claude/keybindings.json`
- **`/hooks`** — interactive hook editor
- **`/mcp`** — MCP server status
- **`/terminal-setup`** — make Option+Enter produce newlines (restart terminal after)
- **`/intro`** — create a starter `CLAUDE.md` with behaviour instructions

### Power / behaviour
- **`/btw`** — **ask a side question** without polluting main conversation context. Claude answers, main thread resumes from where it was. Works mid-task.
- **`/effort`** — set reasoning depth. High = Opus adaptive reasoning engaged (architecture, tricky debugging). Low = quick / cheap (renames, comments).
- **`/fast`** — Opus 4.6 Fast mode (faster output, same capability)

### Plan / autonomy
- **`/plan`** — enter **Plan Mode** (research-first, execute later)
- **`/model`** — switch model
- **`/advisor`** — consult a stronger reviewer model
- **`/loop`** — recurring / self-paced execution

### Custom slash commands
Live in `.claude/commands/<name>.md` (project) or `~/.claude/commands/<name>.md` (global). Just markdown files with frontmatter — instantly become `/name` commands.

---

## 3. Hooks — intercept every event

Hooks fire at specific points during a session. Claude Code passes JSON context about the event to your hook handler.

### Hook types
| Hook | Fires | Use case |
|---|---|---|
| **PreToolUse** | Before a tool runs | Block dangerous ops, validate inputs |
| **PostToolUse** | After tool success | Auto-format, log, notify |
| **UserPromptSubmit** | Before Claude processes your prompt | Inject context, validate prompts |
| **SessionStart** | When a session begins | Load env, brief Claude |
| **Stop** | When Claude finishes a response | Notify, play sound |

### Configuration location hierarchy
- `~/.claude/settings.json` (user-global)
- `.claude/settings.json` (project, team-shared)
- `.claude/settings.local.json` (project, personal — gitignored)
- Managed / enterprise policy (overrides all)

### PreToolUse example — block dangerous bash
```json
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "Bash",
      "hooks": [{
        "type": "command",
        "command": "if echo \"$1\" | grep -qE 'rm -rf|mkfs|dd if='; then echo 'BLOCKED'; exit 1; fi"
      }]
    }]
  }
}
```

### PostToolUse example — auto-format TS/TSX
```json
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "Edit|Write",
      "hooks": [{
        "type": "command",
        "command": "npx prettier --write \"$CLAUDE_TOOL_INPUT_FILE_PATH\" 2>/dev/null || true"
      }]
    }]
  }
}
```

### UserPromptSubmit example — inject today's date
```json
{
  "hooks": {
    "UserPromptSubmit": [{
      "hooks": [{
        "type": "command",
        "command": "echo \"Today is $(date +%Y-%m-%d)\""
      }]
    }]
  }
}
```

The hook's stdout becomes additional context Claude sees.

---

## 4. settings.json — 60+ options, 175+ env variables

### File hierarchy (precedence top → bottom)
1. **Managed** (enterprise-enforced, cannot be overridden)
2. **Command-line flags**
3. **`.claude/settings.local.json`** (gitignored, personal)
4. **`.claude/settings.json`** (project, team)
5. **`~/.claude/settings.json`** (user-global)
6. **Defaults**

### The `permissions` object
```json
{
  "permissions": {
    "deny":  ["Read(./.env)", "Read(./.env.*)", "Read(./secrets/**)", "Bash(rm -rf *)"],
    "ask":   ["Bash(git push*)", "Write(./config/**)"],
    "allow": ["Bash(npm *)", "Bash(pnpm *)", "Read(./src/**)"]
  }
}
```

**Evaluation order:** `deny` → `ask` → `allow`. First match wins.

### The `env` object
Inject env vars into every Bash tool call + hook script:
```json
{
  "env": {
    "NODE_ENV": "development",
    "CLAUDE_AUTOCOMPACT_PCT_OVERRIDE": "80",
    "EDITOR": "code --wait"
  }
}
```

### Key environment variables
| Variable | Purpose |
|---|---|
| `ANTHROPIC_API_KEY` | API credential |
| `ANTHROPIC_MODEL` | Default model override |
| `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` | Auto-compaction threshold (1–100). Default ~95. |
| `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS` | Disable all background task functionality (v2.1.4+) |
| `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` | Cut telemetry / auto-checks |
| `CLAUDE_CODE_MAX_OUTPUT_TOKENS` | Cap output per turn |
| `CLAUDE_CODE_USE_BEDROCK` / `CLAUDE_CODE_USE_VERTEX` | Cloud provider routing |
| `DISABLE_AUTOUPDATER` | Stop auto-updates |
| `DISABLE_TELEMETRY` | Self-explanatory |
| `MAX_THINKING_TOKENS` | Bound thinking budget |
| `EDITOR` / `VISUAL` | Multi-line prompt editor (Ctrl+G) |

Full list (175+) is in `~/.claude/settings.json` schema docs.

### Other settings categories
- **Sandbox** — isolate Bash from host environment
- **Attribution** — control git commit co-author lines
- **Model config** — per-task model overrides
- **Status line** — dynamic prompt line

---

## 5. MCP (Model Context Protocol) — third-party tool integration

### Transport types
| Transport | Use case |
|---|---|
| **stdio** | Local processes; direct system access |
| **HTTP** | Remote / cloud services (recommended for cloud) |
| **SSE** | Deprecated; use HTTP |

### Installation
```bash
# CLI wizard
claude mcp add

# Or edit ~/.claude.json directly:
{
  "mcpServers": {
    "playwright": { "command": "npx", "args": ["@playwright/mcp@latest"] },
    "github":     { "command": "npx", "args": ["-y", "@modelcontextprotocol/server-github"],
                    "env": {"GITHUB_TOKEN": "$GITHUB_TOKEN"} }
  }
}
```

### Tool Search — the critical context optimisation
Each MCP server adds tool definitions to Claude's system prompt, consuming context even when unused. With 50+ MCP tools:
- **Without Tool Search:** 50k–100k tokens consumed on tool defs
- **With Tool Search** (automatic on Sonnet 4+ and Opus 4+): **~8,700 tokens**

Massive saving. Enable by default in newer Claude Code versions.

### Runtime control
- `/mcp` — live server status, enable/disable per-server
- `claude mcp list` — list installed servers
- Unique-named multiple instances supported (e.g. two GitHub accounts)

### Useful MCPs for design work
- `playwright` — browser automation (the Evaluator's eyes)
- `chrome-devtools` — DOM inspection, console, network
- `figma` — read variables/styles/components from Figma files
- `github` — repo operations beyond gh CLI
- `filesystem` — structured file operations
- `postgres` / `sqlite` — database access

---

## 6. Skills — packaged reusable behaviours

### Structure
```
~/.claude/skills/<skill-name>/
├── SKILL.md          ← required, YAML frontmatter + markdown body
├── references/       ← optional, loaded on demand
├── scripts/          ← optional helper scripts
└── templates/        ← optional boilerplate
```

### SKILL.md frontmatter
```yaml
---
name: frontend-design
description: Use when building web components, pages, or applications...
allowed-tools: Read, Write, Edit, Glob, Grep, Bash
---
# skill body in markdown
```

### Invocation
| Mode | How |
|---|---|
| **Auto-invoke** | Claude decides based on `description` match |
| **Manual** | User types `/skill-name` |
| **Subagent-scoped** | Skill runs inside a subagent (isolated context) |

### Scopes
- **User (global):** `~/.claude/skills/`
- **Project:** `./.claude/skills/`
- **Plugin-bundled:** installed via plugin

### The critical insight
Skills bypass the context-window problem. They're loaded only when relevant — not always-on. 50 skills cost almost nothing; 50 always-loaded prompts would bankrupt the session.

---

## 7. Subagents — parallelism + context isolation

### Definition
Subagents are specialised AI assistants with their own context window, system prompt, tool access, and permissions.

### Where they live
```
~/.claude/agents/<agent-name>.md    ← global
./.claude/agents/<agent-name>.md    ← project
```

### Frontmatter example
```yaml
---
name: security-reviewer
description: Reviews code for security vulnerabilities
tools: Read, Grep, Glob
---
You are a security reviewer. Focus on: SQL injection, XSS, insecure crypto, ...
```

### When to dispatch subagents (Anthropic's rule)
Dispatch in parallel when work:
1. Spans **independent domains** (no shared state, no sequential deps)
2. Would bloat main context with detail
3. Benefits from specialised system prompts

**Do NOT dispatch** for:
- Sequential work (one task feeds into another)
- Tasks that need back-and-forth with user
- Trivially simple lookups (dispatch overhead > benefit)

### Programmatic parallelism (Agent SDK)
The Claude Agent SDK supports subagents natively. Agent teams let multiple agents communicate.

---

## 8. Plan Mode — the thinking-then-doing split

### Activation
- `/plan` or press Shift+Tab cycling through modes
- Programmatic: `--permission-mode plan`

### Behaviour
Claude researches the codebase + surfaces a full implementation plan, then **waits for approval** before any edits. Classic TDD-at-agent-level.

### Flow
```
1. /plan
2. Claude reads relevant files, builds a plan
3. You approve / revise / reject
4. Claude switches to auto-accept-edits mode
5. Executes the approved plan
```

### When to use
- Complex refactors across many files
- Architecture-altering changes
- Anything where "just start editing" could make a mess

---

## 9. Worktrees — isolated parallel sessions

### The problem
Two tasks, two branches, one repo → conflicting state.

### The solution: git worktrees + Claude Code `-w` flag
```bash
claude -w feature-auth
# Creates an isolated worktree + starts Claude in it
```

### Benefits
- Each worktree has its own files + branch
- Shared history + remote
- **Run two Claude instances in parallel** on different features
- Zero interference between sessions

### Cleanup
- If agent makes no changes → worktree auto-cleaned
- Otherwise: path + branch returned; manually `git worktree remove` when done

---

## 10. Auto Mode — the safer alternative to `--dangerously-skip-permissions`

### What it does
A **separate classifier model** reviews each action before it runs. Safe actions proceed; risky ones get blocked.

### The 3 risk categories
| Risk | Check |
|---|---|
| **Scope escalation** | Is Claude doing more than you asked? |
| **Untrusted infrastructure** | Action targeting unknown systems? |
| **Prompt injection** | Action driven by hostile content Claude read? |

### Availability (research preview)
- Team plan: ✓
- Enterprise + API: rolling out

### Activation
`claude --permission-mode auto`

### Caveats
Does NOT guarantee safety. Use for trusted general direction, not sensitive ops. Use in isolated environments anyway.

---

## 11. Checkpoint & Rewind system

### How it works
Claude Code automatically saves your code state **before each change**. Every edit creates a checkpoint.

### Restore options (tap Esc twice)
- **Code only** — roll back files, keep conversation
- **Conversation only** — roll back chat, keep files
- **Both** — time-travel fully

### Programmatic
`/rewind` command opens the same menu with search

### Why this changes everything
Enables **ambitious speculative editing**. You can let Claude try a wild refactor knowing one keystroke reverts everything.

---

## 12. Background tasks (long-running processes)

### Starting
- Natural language: "Start the dev server in background"
- Hotkey: **Ctrl+B** moves current Bash invocation to background
- Claude monitors output in real-time, spots errors, offers fixes

### Common uses
- Dev servers (`npm run dev`)
- Build watchers (`webpack --watch`)
- Test runners (`vitest`)
- Long data processing

### Disabling
```bash
export CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1
```

### Known gap
No public API to list active background tasks programmatically (open GitHub issue).

---

## 13. Status line — custom prompt presentation

### Generate a default
```bash
claude statusline
# Outputs a bash/zsh-styled config you paste into settings.json
```

### What the status line can show
- Current working directory
- Active git branch + change indicators
- Active Claude model
- Progress bar for remaining block time
- Token and dollar usage per session

### Schema
```json
{
  "statusLine": {
    "enabled": true,
    "template": "{{cwd}} ({{git.branch}}) — {{model}} — {{usage.tokens}} tok / ${{usage.dollars}}"
  }
}
```

---

## 14. Headless / print mode — for automation & CI

### Basic
```bash
claude -p "prompt here"          # non-interactive, stdout-only
claude -p "prompt" --output-format json
```

### CI-safe cocktail
```bash
claude -p "refactor lib/foo.ts to use async iterator" \
  --output-format json \
  --json-schema '{"type":"object","properties":{"changes":{"type":"array"}}}' \
  --max-turns 10 \
  --max-budget-usd 2.00 \
  --permission-mode bypassPermissions \
  --model sonnet-4-6
```

### Flag reference
| Flag | Purpose |
|---|---|
| `-p`, `--print` | Non-interactive |
| `--output-format` | `text` \| `json` \| `stream-json` |
| `--json-schema` | Force structured output matching schema |
| `--max-turns N` | Prevent infinite loops |
| `--max-budget-usd N` | Hard spending cap |
| `--permission-mode` | `ask` \| `auto` \| `bypassPermissions` \| `plan` |
| `--model` | Override default |
| `--continue` | Load most recent session |
| `--resume <id>` | Load specific session |
| `-w <branch>` | Worktree |
| `--fast` | Opus 4.6 fast mode |

### Piping
```bash
git diff HEAD~1 | claude -p "summarise this diff for our changelog"
```

---

## 15. Memory & context compaction

### Auto-compaction
Triggers at ~95% of context window. Configurable:
```bash
export CLAUDE_AUTOCOMPACT_PCT_OVERRIDE=80
```

### Compaction hierarchy (what Claude tries, in order)
1. **Session Memory Compact** — restructure existing session memory, no LLM call. Most auto-compactions succeed here.
2. **LLM summarisation** — if session memory can't compact enough
3. **Tool-result clearing** — drop bulky tool outputs, keep call records
4. **External memory tool** — persist state beyond the window

### What persists through compaction
- CLAUDE.md content (system prompt level)
- Task list (`Ctrl+T` items)
- `/compact` with a `--focus` flag preserves focus areas
- **Compact Instructions** section in CLAUDE.md tells the summariser what matters

### Manual control
- `/compact` — compact now
- `/compact --focus "authentication logic"` — preserve specific areas
- Add to CLAUDE.md:
  ```markdown
  ## Compact Instructions
  - Always preserve the current task list
  - Always preserve the original user goal
  - Summarise tool outputs but preserve error messages
  ```

---

## 16. Thinking modes (Opus 4.7 specific)

### Adaptive thinking (the only mode on 4.7)
Model decides when + how much to think based on task complexity. Manual thinking budget **no longer supported** on 4.7.

### Interleaved thinking
Automatically enabled with adaptive on 4.7. The model can think **between** tool calls, not just at turn start.

### Display control
```
# On 4.7, default is "omitted"
Set display:"summarized" to receive summarised thinking output
```

### Mid-session toggle
`Alt+T` toggles extended thinking on/off mid-session. Useful when a problem turns out harder than expected.

---

## 17. IDE integrations

### Supported
- **VS Code** — first-party extension, inline chat, inline code diffs
- **JetBrains** (IntelliJ, WebStorm, PyCharm, etc.) — first-party plugin
- **Cursor** — Claude Code runs inside the Cursor terminal
- **Neovim** — community plugins
- **Claude Code Desktop** — standalone app with embedded browser (autoVerify)

### The crucial desktop feature: **autoVerify + Preview MCP**
Already installed. On by default in Desktop. After every edit:
1. Starts dev server from `.claude/launch.json`
2. Headless browser takes screenshots
3. Inspects DOM
4. Clicks, fills, scrolls
5. Finds visual issues → patches → re-verifies

This is the **built-in generator-evaluator loop** — for free, without any manual Playwright MCP setup.

---

## 18. Session replay & export

### Sessions persist in
`~/.claude/projects/<project-hash>/<session-id>.jsonl`

Each line = one event (user message, tool call, tool result, assistant turn).

### Use cases
- **Replay**: `claude --resume <session-id>`
- **Audit**: cat the jsonl to review exactly what was said/done
- **Analysis**: parse jsonl to track token usage, tool patterns
- **Fork**: copy a session id, resume, continue a new branch

### Cleanup
Sessions don't auto-delete. For heavy users, consider:
```bash
find ~/.claude/projects -name "*.jsonl" -mtime +30 -delete
```

---

## 19. Cloud scheduling (recurring agents)

### The concept
Run a Claude Code task on a schedule (cron for AI agents).

### Activation
`/schedule` to create or manage triggers:
```
/schedule create "Check PRs and comment on any needing review" \
  --cron "0 9 * * 1-5"
```

### Use cases
- Daily standup summary from git commits
- PR babysitting (auto-review)
- Dependency update monitoring
- Incident timeline compilation

### Limitations
- Requires Anthropic Cloud Scheduling (gated)
- Billed per-run against your plan

---

## 20. Multi-agent orchestration (the Agent SDK)

### What the SDK gives you
- Programmatic agent loops
- Subagent dispatch
- Hook system exposed to your own code
- Memory management APIs
- File checkpointing APIs
- Session management

### Install
```bash
npm install @anthropic-ai/claude-agent-sdk
# or pip install claude-agent-sdk
```

### Agent loop primitive
```typescript
import { query } from "@anthropic-ai/claude-agent-sdk";

for await (const msg of query({
  prompt: "build a CRUD API for todos",
  options: {
    model: "claude-opus-4-7",
    maxTurns: 20,
    permissionMode: "auto",
    allowedTools: ["Read","Write","Edit","Bash"]
  }
})) { /* handle */ }
```

### Where this is going
Anthropic's **Managed Agents** (Brain/Hands/Orchestration) use this SDK as foundation. The three-agent harness behind Claude Design is built on it. Everything user-facing (Claude Design, Claude Code) is ultimately a Agent SDK harness.

---

## 21. Lesser-known operational tricks

### Pipe anything into Claude
```bash
# summarise a log
tail -1000 /var/log/app.log | claude -p "find error patterns"

# review a diff
git diff main...HEAD | claude -p "write release notes"

# explain a man page
man tar | claude -p "give me the 5 most common flags with examples"
```

### Inline file mentions
Drop `@filename` in your prompt — Claude auto-reads it. Works with globs (`@src/**/*.ts`) in recent versions.

### CLAUDE.md `@` imports
```markdown
# My project CLAUDE.md
@README.md
@docs/architecture.md
@~/.claude/design/DESIGN-PLAYBOOK.md
```
Every session auto-loads the imported files. Supports absolute paths and home-relative.

### Multi-line prompts in-terminal
- `Ctrl+G` → your `$EDITOR` opens
- Or run `/terminal-setup` once → `Option+Enter` gives newline forever

### Image-in-prompt
`Cmd+V` / `Ctrl+V` pastes a screenshot. Works for "why does this UI look wrong?" debugging.

### Send-without-running
Press **Enter on empty prompt** to get Claude's attention on context you just added.

### Cost tracking
`/cost` — per-session + all-time spend. Useful for budget planning.

---

## 22. Plugin system

### What a plugin can bundle
- Skills
- Custom slash commands
- Subagent definitions
- MCP server configs
- Hook definitions
- Status line templates
- Keybinding defaults

### Install
```bash
claude plugin install <name>
# or: claude plugin install https://github.com/user/my-plugin
```

### Marketplace
- Official: `buildwithclaude.com`
- Community: `awesome-claude-code` on GitHub

### Creating your own
```bash
claude plugin create my-plugin
# generates skeleton with plugin.json + all slots
```

---

## 23. What's coming / watch-list

### Known in-development
- **Mythos Preview** integration (gated)
- **Claude Code Web** — hosted dev environment in browser
- **Team collaboration** — multiple devs in one Claude Code session
- **Figma round-trip** — UI changes back to Figma automatically

### Partially shipped
- Auto mode (Team ✓, Enterprise/API rolling)
- Background tasks programmatic API (open issue)
- Expanded cloud scheduling

---

## 24. The minimum power-user loadout

If you only change 10 things, change these:

1. **`/init`** — every project gets a CLAUDE.md
2. **`/terminal-setup`** — multi-line input works
3. **`autoVerify` on** in Claude Code Desktop
4. **Enable Tool Search** (automatic on Sonnet 4+/Opus 4+)
5. **Set** `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE=80` — compact earlier
6. **Install 3 MCPs:** playwright, chrome-devtools, github
7. **Set** `permissions.deny: ["Read(./.env*)","Read(./secrets/**)"]`
8. **Create** `~/.claude/commands/review.md` custom slash command
9. **Bind** `Alt+T` habit to toggle thinking on hard problems
10. **Use** `Esc Esc` religiously — ambitious edits become safe

---

## 25. The sources

### Anthropic official
- https://code.claude.com/docs/en/settings
- https://code.claude.com/docs/en/hooks
- https://code.claude.com/docs/en/skills
- https://code.claude.com/docs/en/mcp
- https://code.claude.com/docs/en/commands
- https://code.claude.com/docs/en/sub-agents
- https://code.claude.com/docs/en/keybindings
- https://code.claude.com/docs/en/permission-modes
- https://code.claude.com/docs/en/interactive-mode
- https://code.claude.com/docs/en/common-workflows
- https://code.claude.com/docs/en/desktop
- https://code.claude.com/docs/en/whats-new
- https://platform.claude.com/docs/en/agent-sdk/hooks
- https://platform.claude.com/docs/en/agent-sdk/subagents
- https://platform.claude.com/docs/en/agent-sdk/file-checkpointing
- https://platform.claude.com/docs/en/build-with-claude/adaptive-thinking
- https://claude.com/blog/auto-mode
- https://www.anthropic.com/engineering/claude-code-auto-mode
- https://www.anthropic.com/news/enabling-claude-code-to-work-more-autonomously

### Third-party deep dives
- https://claudelog.com/ — mechanics deep-dive series
- https://claudefa.st/blog/guide/ — power-user guides
- https://github.com/hesreallyhim/awesome-claude-code
- https://github.com/disler/claude-code-hooks-mastery
- https://dev.to/holasoymalva/the-ultimate-claude-code-guide
- https://supalaunch.com/blog/claude-code-commands-you-didnt-know-about-hidden-features-shortcuts-guide
- https://wavespeed.ai/blog/posts/claude-code-hidden-features-leaked-source-2026/
- https://ccleaks.com/
