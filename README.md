# GreatApe plugin

Work with your GreatApe digital employees from the assistant you already use: Claude (chat, Cowork
and Claude Code), ChatGPT and Codex. Hire an employee from what your assistant knows about your
work, see your employees, give one a task and files, answer its questions, read its progress and
results, and cancel work you no longer need.

**Status: phase 4.** The plugin points at `https://api.greatapeai.com/mcp`. The server is
coworker-agent #1165 (phases 1-4). Installing a pack from `upload_files` also needs employees on
the sandbox image with the `install-employee-pack-task` skill, and the dashboard in the chat needs
the dashboard's `mcp-app` screen.

## What's here

```
.claude-plugin/marketplace.json      Claude marketplace
.agents/plugins/marketplace.json     Codex / ChatGPT marketplace
plugins/greatape/
  .claude-plugin/plugin.json         Claude plugin manifest
  .mcp.json                          the GreatApe MCP server, for Claude
  plugin.json                        OpenAI plugin manifest
  mcp.json                           the GreatApe MCP server, for ChatGPT and Codex
  skills/greatape/SKILL.md           when to use which tool
  skills/employee-pack/SKILL.md      interview, build the pack, hire and send it (copied from
                                     Greatape-AI/greatapeai-skills, plus the connected step)
```

Both plugins connect to the GreatApe MCP server, where you sign in with your GreatApe account and
pick an organization. One connection acts in one organization; to switch, disconnect and connect
again.

## Install

**Claude Code**

```
/plugin marketplace add Greatape-AI/greatape-plugin
/plugin install greatape@greatape
```

Then run `/mcp`, choose GreatApe and sign in.

**Claude (chat, Cowork)**: add this repository as a plugin marketplace, install GreatApe, then
connect it under Settings → Connectors and sign in.

**Codex**

```
codex plugin marketplace add Greatape-AI/greatape-plugin
```

Install GreatApe from the plugin list and sign in when asked.

**ChatGPT**: until the plugin is listed, add the server as a custom MCP server in developer mode:
`https://api.greatapeai.com/mcp`.

## Tools

The server has 18 tools.

| Tool | What it does |
|---|---|
| `get_account` | Who you're signed in as, and in which organization |
| `list_employees` | Your organization's employees; in Claude and ChatGPT it also shows them as cards |
| `get_employee` | One employee in detail: owner, timezone, channels, connected apps, apps to fix, recent tasks, heartbeat |
| `show_dashboard` | Show an employee's dashboard in the chat: what needs you, this week's work, and tabs for tasks, routines, check-ins, workflow runs and approvals |
| `create_employee` | Hire a new employee; you become its owner |
| `update_employee` | Change an employee's name, description or timezone |
| `read_employee_config` | Read an employee's config files (`IDENTITY.md`, `COMPANY.md`, `SOUL.md`, `GOALS.md` and the rest) |
| `upload_files` | Stage text files for an employee, to send with `create_task` or `message_task` |
| `create_task` | Give an employee a task with a brief |
| `list_tasks`, `get_task` | An employee's tasks, and one task's progress and results |
| `message_task` | Answer a task's question or add to it |
| `cancel_task` | Stop a task for good |
| `schedule` | An employee's routines: create, list, get, update, pause, resume or cancel one |
| `set_heartbeat` | Change an employee's heartbeat (its regular check-ins): on or off, how often, active hours |
| `list_approvals`, `decide_approval` | Requests an employee is waiting on because a rule says to ask first, and approving or denying one |
| `workflow_runs` | An employee's workflow runs: the list, one run's status, or its logs |
