---
name: symphony
description: |
  Manage OpenAI Symphony — the autonomous agent orchestrator that connects Linear issues to Codex.
  Use this skill whenever the user wants to: start/stop/restart Symphony, create Linear issues for agents
  to work on, check agent status, configure WORKFLOW.md, create new demo projects to test with Symphony,
  monitor Codex sessions, troubleshoot sandbox or workflow state issues, or anything related to automated
  coding workflows with Linear + Codex. Also trigger when the user mentions "symphony", "codex agents",
  "linear issues for agents", or wants to send coding tasks to autonomous agents.
---

# Symphony Orchestration Skill

Symphony polls a Linear project for issues, spawns Codex agents in isolated workspaces, and manages
the full lifecycle: clone repo, implement changes, open PR, track progress via Linear comments, and
land the PR when approved.

## Environment

These paths and values are specific to this machine. Reference them instead of guessing.

| Item | Value |
|------|-------|
| Symphony install | `/Users/topraktarkandikici/Desktop/untitled folder 17/symphony/elixir/` |
| Symphony binary | `./bin/symphony` |
| WORKFLOW.md | `/Users/topraktarkandikici/Desktop/untitled folder 17/symphony/elixir/WORKFLOW.md` |
| Mise (Elixir/Erlang) | `~/.local/bin/mise` |
| Workspaces root | `~/code/symphony-workspaces` |
| Dashboard | `http://127.0.0.1:4000/` |
| Linear workspace | `toprakk` |
| Linear team prefix | `TOP` |
| Linear project slug | `symphony-adc9efd6244f` |
| GitHub user | `toprak1919` |
| Codex CLI | `~/.bun/bin/codex` (v0.111.0) |

## Starting Symphony

Symphony requires mise in PATH, the LINEAR_API_KEY, and the guardrails acknowledgment flag.

```bash
export PATH="$HOME/.local/bin:$PATH"
cd "/Users/topraktarkandikici/Desktop/untitled folder 17/symphony/elixir"
export LINEAR_API_KEY="$LINEAR_API_KEY"
mise exec -- ./bin/symphony ./WORKFLOW.md --port 4000 \
  --i-understand-that-this-will-be-running-without-the-usual-guardrails
```

Run this in the background so the conversation can continue. The `--port 4000` flag enables
the web dashboard and JSON API.

If LINEAR_API_KEY is not set in the environment, check if the user has one or help them create
a new personal API key in Linear (Settings > Security & access > Personal API keys).

## Stopping Symphony

Find and kill the background task running the symphony binary, or use TaskStop if it was launched
as a background task in this session.

## Monitoring Agents

Use the JSON API to check status without leaving the terminal:

```bash
# All agents
curl -s http://127.0.0.1:4000/api/v1/state | python3 -m json.tool

# Specific issue
curl -s http://127.0.0.1:4000/api/v1/TOP-<number> | python3 -m json.tool

# Force a refresh (re-poll Linear immediately)
curl -s http://127.0.0.1:4000/api/v1/refresh
```

Key fields in the response:
- `status`: "running", "idle", or error state
- `running.tokens`: input/output/total token usage
- `running.turn_count`: how many Codex turns have been used
- `running.last_message`: latest event from the Codex session
- `workspace.path`: the filesystem path where Codex is editing code

Other monitoring options:
- **Web dashboard**: http://127.0.0.1:4000/
- **Log file**: `tail -f "/Users/topraktarkandikici/Desktop/untitled folder 17/symphony/elixir/log/symphony.log.1"`
- **Workspace files**: `ls ~/code/symphony-workspaces/TOP-<number>/` to see the actual code
- **Linear comments**: the Codex Workpad comment on the issue shows plan, progress, and validation

## Creating Linear Issues

When creating issues for Symphony to work on, they need:

1. **Status: Todo** — Symphony only picks up issues in active states (Todo, In Progress, Rework, Merging)
2. **Project: Symphony** — must be assigned to the Symphony project so it shows up in the poll
3. **Clear title and description** — Codex uses these to understand the task

You can create issues via the Linear UI or the `gh`/API approach. The description should include:
- What needs to change and why
- Which files are involved (if known)
- Acceptance criteria
- Any test/validation requirements

Symphony polls every 5 seconds and will automatically pick up new Todo issues.

## Linear Workflow States

The team "Toprak" (TOP) has these custom workflow states that Symphony depends on:

| State | Category | Purpose |
|-------|----------|---------|
| Backlog | Backlog | Not touched by Symphony |
| Todo | Unstarted | Symphony picks these up and starts working |
| In Progress | Started | Codex is actively implementing |
| Human Review | Started | PR is open, waiting for human approval |
| Rework | Started | Reviewer requested changes, Codex will redo |
| Merging | Started | Approved, Codex will land the PR |
| Done | Completed | Terminal, no action |
| Cancelled | Cancelled | Terminal, no action |
| Duplicate | Cancelled | Terminal, no action |

If any of these states are missing, add them in Linear: Settings > Teams > Toprak > Issue statuses.

## Creating a New Project for Symphony

When the user wants to test Symphony with a new project:

1. Create a project directory on the Desktop
2. Initialize a git repo with some starter code
3. Create a GitHub repo and push it: `gh repo create <name> --public --source=. --push`
4. Update WORKFLOW.md `hooks.after_create` to clone the new repo:
   ```yaml
   hooks:
     after_create: |
       git clone --depth 1 https://github.com/toprak1919/<repo-name> .
   ```
5. Create a matching project in Linear (or reuse the existing Symphony project)
6. Restart Symphony to pick up the config change

## Configuring WORKFLOW.md

The WORKFLOW.md at `/Users/topraktarkandikici/Desktop/untitled folder 17/symphony/elixir/WORKFLOW.md`
has YAML frontmatter for config and a Markdown body used as the Codex session prompt.

Key config sections:

```yaml
tracker:
  kind: linear
  project_slug: "symphony-adc9efd6244f"  # from the Linear project URL
  active_states: [Todo, In Progress, Merging, Rework]
  terminal_states: [Closed, Cancelled, Canceled, Duplicate, Done]

polling:
  interval_ms: 5000  # how often to check Linear

workspace:
  root: ~/code/symphony-workspaces  # isolated workspace per issue

hooks:
  after_create: |  # runs after workspace is created
    git clone --depth 1 https://github.com/toprak1919/<repo> .

agent:
  max_concurrent_agents: 10
  max_turns: 20  # max Codex turns per issue

codex:
  command: codex --config shell_environment_policy.inherit=all --config model_reasoning_effort=xhigh --model gpt-5.3-codex app-server
  approval_policy: never
  thread_sandbox: danger-full-access  # allows git operations
  turn_sandbox_policy:
    type: dangerFullAccess
```

Important: after editing WORKFLOW.md, Symphony must be restarted to pick up changes.

## Troubleshooting

### Sandbox permission errors (can't write to .git/)
Change `thread_sandbox` to `danger-full-access` and `turn_sandbox_policy.type` to
`dangerFullAccess` in WORKFLOW.md. The `workspace-write` policy blocks git operations.

### Missing Linear workflow states
Codex reports it can't find "Human Review", "Rework", or "Merging" states. Add them in
Linear: Settings > Teams > Toprak > Issue statuses > click "+" on the "Started" category.

### Symphony won't start — guardrails banner
Add `--i-understand-that-this-will-be-running-without-the-usual-guardrails` to the command.

### LINEAR_API_KEY not set
The key was created in Linear > Settings > Security & access > Personal API keys with the
name "Symphony". It needs to be exported in the shell that runs Symphony.

### Codex not found
Codex is installed at `~/.bun/bin/codex`. Make sure the PATH includes bun's bin directory,
or Symphony's `codex.command` uses the full path.

### Agent stuck or not picking up issues
- Check the issue is in the Symphony project and has status "Todo"
- Force a refresh: `curl -s http://127.0.0.1:4000/api/v1/refresh`
- Check logs: `tail -20 "/Users/topraktarkandikici/Desktop/untitled folder 17/symphony/elixir/log/symphony.log.1"`
- Clean stale workspaces: `rm -rf ~/code/symphony-workspaces/TOP-<number>` and restart

### Issue moves to Done without PR
Usually means Codex completed the code changes but was blocked from pushing. Check the
Codex Workpad comment on the Linear issue for blocker details.
