# GRDDD for Claude Code

Read and act on your GRDDD Environment from inside Claude Code. Your
Systems, tasks, signals and team members, without leaving the terminal.

## What you get

Nine tools, six of which only read:

| Tool | Reads or writes |
| --- | --- |
| `list_systems`, `survey_environment` | read |
| `list_tasks`, `get_overdue_tasks` | read |
| `list_signals` | read |
| `list_team_members` | read |
| `create_task` | write |
| `update_task` | write |
| `create_signal` | write, and posts to Slack if this Environment has Slack connected |

Every tool carries an MCP annotation saying which of those it is, so
Claude Code can tell a read from a write before it calls one.

Two commands:

- `/grddd:survey` — what is blocking, what changed, what is quiet.
- `/grddd:task <what needs doing>` — create a task.

## Install

Three steps. The second one is the only one that needs anything from you.

### 1. Add the marketplace

```bash
claude plugin marketplace add Digital-Development-Design/grddd-claude-plugin
```

Or, in a Claude Code session, `/plugin marketplace add
Digital-Development-Design/grddd-claude-plugin`. From a local clone, point
at the clone's root instead — the leading `./` is required:

```bash
claude plugin marketplace add ./grddd-claude-plugin
```

### 2. Mint a token

Open GRDDD, go to **Settings, MCP tokens**, and create one. Copy it
immediately; it is shown once.

Two things about that token, because they decide what the plugin can do:

- **It is bound to one Environment.** Whichever Environment you minted it
  in is the only one this plugin can see. To work in a second
  Environment, mint a second token.
- **Only an owner or an ADMIN can mint one.** If the button is not there,
  you are a CONTRIBUTOR or a VIEWER on that Environment.

### 3. Install the plugin and paste the token

```bash
claude plugin install grddd@grddd
```

Claude Code prompts for the token when the plugin is enabled. It is
stored as a sensitive value, which means it goes to your operating
system's keychain, not into any settings file in your project. It is
never written to the repository and never reaches a skill or an agent.

If you run GRDDD on your own address, set **GRDDD address** at the same
prompt. The default is `https://www.grddd.io`.

## Honest limits

Read these before you decide the plugin is broken.

**Writes can be held, and that is the product working.** Every
Environment has an autonomy level. At level 1 GRDDD holds a write made
by an outside caller and tells you so; `create_task` returns

> Not performed. Held — autonomy level 1 requires confirmation before
> "create_task" runs.

and no task is created. Raise the Environment's autonomy level, or create
the task in GRDDD where it can be approved. Retrying is held the same way.

**You cannot choose which System a task lands in.** GRDDD's MCP surface
takes no System parameter, so a new task goes to the most recently
updated System in the Environment. `/grddd:task` tells you which one that
is before it writes, so you can stop it. If you need a specific System,
create the task in GRDDD.

**Documents are not exposed.** GRDDD can read and search Documents
in-app, but those tools are deliberately off this surface: they return
the prose someone wrote, and a token with no human watching should not
be able to read every brief in an Environment. Tasks and Signals are
structured rows; a document body is not.

**Rate limit.** 60 tool calls a minute per Environment, shared across
every token in it.

**One Environment per token, no switching.** There is no "switch
Environment" command, because the Environment is fixed at the auth
layer rather than passed per call. That is also why no caller-supplied
id is trusted.

## Every call is logged

Each tool call lands in that Environment's audit log with the token's
name as the actor, and every write also writes a trace row you can read
in GRDDD. If you are wondering what Claude did in your Environment, the
answer is in GRDDD, not in your terminal scrollback.

## If it does not connect

- `claude mcp list` should show `plugin:grddd:grddd` as connected. Note
  that it lists plugin servers only once the plugin's configuration has
  been filled in.
- A missing token is an error, not a silent failure: Claude Code refuses
  to substitute a value it does not have rather than sending an empty
  one.
- A 401 from the server means the token is revoked, expired, or was
  minted for a different address.
