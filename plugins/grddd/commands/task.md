---
description: Create a task in the GRDDD Environment this token is bound to
argument-hint: <what needs doing> [due <date>] [urgent|high|normal|low]
---

Create a task in GRDDD from this request: $ARGUMENTS

If the request is empty, ask what the task is and stop. Do not invent one.

Before you write anything, know where it will land. The task goes to the
**most recently updated System** in the Environment the token is bound
to. GRDDD's MCP surface takes no System parameter, so you cannot choose.
Call `survey_environment` and tell the operator which System that is —
the one with the latest "Updated:" date — before you create the task, so
they can stop you if it is the wrong one.

Then call `create_task` with:

- `title` — required. Concrete and action-led. "Settle the Vercel
  billing path", not "Vercel". No trailing full stop.
- `description` — the detail from the request, if there is any. Leave it
  out rather than padding it.
- `priority` — `URGENT`, `HIGH`, `NORMAL` or `LOW`. Only set it if the
  request actually says so. Default is NORMAL; silence is not urgency.
- `dueDate` — an ISO date string, only if a date was given. Resolve
  relative dates ("Friday") against today and say in your reply which
  date you used.
- `assigneeId` — only if a person was named. Get the id from
  `list_team_members` first; the field takes an identity id, not a name.
  If the name does not match a member, create the task unassigned and
  say so.

After it is created, say in one line what was created, in which System,
with which priority and due date. Do not claim more than the tool
returned.

**If the call comes back "Not performed."** That is not a failure of
yours and not a bug. GRDDD held the write because this Environment's
autonomy level does not allow an outside caller to make this change. The
task was not created. Tell the operator exactly that, and that the two
ways forward are to raise the autonomy level for that Environment, or to
create the task in GRDDD itself where it can be approved. Do not retry
the call — a second attempt is held the same way.
