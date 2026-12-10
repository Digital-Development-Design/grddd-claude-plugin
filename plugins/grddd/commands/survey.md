---
description: Survey the GRDDD Environment this token is bound to and report what needs attention
---

Survey the GRDDD Environment and tell the operator what is actually
blocking, in the order they should look at it.

Read, in this order, and stop as soon as you have enough to answer:

1. `survey_environment` — the cheapest cross-system view. One summary
   line per System: purpose, workflows, open task counts, goals, when it
   was last updated. Start here every time.
2. `get_overdue_tasks` — everything past its due date that is not done.
3. `list_signals` — what changed outside GRDDD and has not been triaged.
   These are inbound: Slack, calendar, email, CRM, Notion.

Only if the first three leave a real gap, call `list_tasks` or
`list_systems` for the detail you are missing. Every one of these is a
read; none of them changes anything.

Then write the report. Keep it to what an operator can act on this
morning:

- **What is blocking.** Name the System, name the task or Signal, say
  why it blocks. Lead with anything URGENT or overdue.
- **What changed.** Untriaged Signals, newest first. Say where each came
  from.
- **What is quiet.** Systems with nothing open, in one line. A System
  that has not been updated in weeks is worth naming as stale, not as
  healthy.

Rules for the report:

- Use the product's own words: Environment, System, Workflow, Signal,
  Task. Not workspace, not project, not notification.
- Give counts, not adjectives. "7 open, 1 URGENT" beats "quite busy".
- Say what you did not read. If you skipped `list_tasks` because the
  summaries were enough, say so in one line at the end.
- No emoji.

If `survey_environment` returns an empty list, the token is valid but
its Environment has no Systems yet. Say that, and say that Systems are
created in GRDDD itself — this plugin cannot create one.
