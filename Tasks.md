# Tasks

Tasks adds a lightweight local to-do list to FluidBars. The compact panel can show your pending-task count, the next due task name, or an overdue count, and the flyout lets you add, complete, reopen, and delete tasks without leaving the bar.

## At A Glance

| Detail | Value |
|---|---|
| Category | Productivity |
| Panel size | Compact checklist icon with count or task text |
| Flyout | Add-task input, pending tasks, completed tasks, due dates, and direct task actions |
| Works well with | [Calendar and Date](Calendar-and-Date), [Countdown Timer](Countdown-Timer), [Focus Timer](Focus-Timer) |

## What It Shows

The compact panel supports three modes:

- **Count** — Shows how many pending tasks remain.
- **Next due** — Shows the title of the pending task with the earliest due date.
- **Overdue** — Shows how many tasks are overdue.

If overdue highlighting is enabled, overdue tasks are emphasised in the flyout and the compact panel switches to an overdue warning colour so missed deadlines stand out immediately.

The flyout is split into collapsible sections:

- **Add Task** — Enter a task title, optionally pick a due date, and add it directly from the bar.
- **Pending Tasks** — Shows active tasks with a checkbox, optional due-date metadata, and a delete action.
- **Completed Tasks** — Optionally shows completed tasks with completion timestamps and the ability to reopen them.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Compact display** | Choice | `count` | Show pending task count, next due task title, or overdue count on the compact panel. |
| **Show due dates** | Boolean | On | Show due-date metadata in the flyout task list. |
| **Show completed tasks** | Boolean | Off | Show completed tasks in a separate flyout section. |
| **Completed retention (days)** | Number | 7 | Automatically remove completed tasks after this many days. `0` keeps them forever. Range: 0–365. |
| **Sort by** | Choice | `dueDate` | Sort pending tasks by due date or by creation order. |
| **Highlight overdue tasks** | Boolean | On | Highlight overdue tasks and the compact panel when a due date has passed. |
| **Max display tasks** | Number | 15 | Maximum number of tasks shown in the flyout at once. Range: 5–50. Pending tasks are prioritised when the limit is reached. |
| **Show add task input** | Boolean | On | Show the add-task controls in the flyout. |

## Common Uses

- **Daily task triage** — Keep a short working list visible without opening a separate notes or task app.
- **Deadline awareness** — Use due dates with the next-due or overdue compact modes when you want deadlines visible on the bar at all times.
- **Focus support** — Pair the panel with [Focus Timer](Focus-Timer) or [Countdown Timer](Countdown-Timer) to keep work sessions and deliverables visible together.

## Tips

- This first-party release is intentionally **local-only**. Tasks are stored in host-managed panel settings on the current machine; cloud sync for Microsoft To Do or Todoist remains future scope.
- Completed-task retention is enforced automatically. Set retention to `0` if you want completed items to remain available for reference until you delete them manually.
- If you use the **Max display tasks** limit and enable completed tasks, the flyout prioritises pending items first so active work stays visible.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Calendar and Date](Calendar-and-Date)
- [Countdown Timer](Countdown-Timer)
- [Focus Timer](Focus-Timer)