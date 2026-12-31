---
name: mcp-todos
description: "Mechanics for the Vikunja connector (Todos) — tool parameters, quirks and failure signatures. Load before any call. Domain conventions live in /tasks-and-calendars."
---

# Vikunja connector (mcp-todos) usage

**Call card** (from /global): accepted-arguments list is the only inventory — a parameter named in prose is not an argument; copy the recipe below and change only the values in angle brackets; schema wins where it disagrees; error names fields → rewrite from that list; write → read back → compare → report; persistent failure → escalate to Phil.

This file is a **delta over tool discovery**. Parameters come from live discovery; the card and the recipes below carry the discipline and the shapes that repeat.

## Recipes

Argument names below are as of the last confirmed call (2026-12-31). A validation error naming accepted arguments means the recipe has drifted: rewrite from the schema's accepted list, then fix the recipe in /skill-maintenance.

- **Daily surfacing — open tasks due or overdue, or starting today or earlier:**
  `tasks_list` `{ filter: "done = false && (due_date <= now || start_date < now/d+1d)", filter_timezone: "Australia/Brisbane", fields: [id, identifier, title, description, start_date, due_date, priority, project_id, labels.title, percent_done], order_by: ["asc"], sort_by: ["due_date"] }`
  ⚠ pair every date condition with `done = false` — omitting it silently lets done tasks through. Unset dates are excluded from date comparisons by default (no sentinel leak); present due/overdue first, then tasks starting today, then overdue starts (start in the past, still open).
- **Open tasks in a project:** `tasks_list` `{ filter: "project = <project id> && done = false", fields: [...same...] }`
- **Project views (incl. each view's stored filter):** `project_views_list` `{ project: <project id>, fields: [id, title, view_kind, filter] }` — views implement the Todo/Scheduled board split (see /tasks-and-calendars).
- **Task titles by identifier (list per project):** `do_action` `{ action: "task_titles_list", arguments: { project: <project id> } }` — a dispatcher call, so the envelope is mandatory for it and for every other find_action-discovered action (see Object model).
- **Identifier lookup (PWT-57 → task):** `tasks_list` `{ filter: "project = <project id> && index = <index>", fields: [id, identifier, title, done, project_id] }` — never treat the number after the dash as the id.
- **Read one task:** `tasks_read` `{ task: <id>, format: "markdown", expand: ["subtasks"] }` (or `comments`, `comment_count`, `buckets`).
- **Read a task's relations (parent/child check):** `tasks_list` `{ fields: [id, identifier, title, related_tasks] }` (with the usual project or id filter) returns each task's relations inline — `subtask` entries are its children, `parenttask` its parent. One call covers a whole project; pull these before any merge or fold proposal (see /task-housekeeping duplicate check). Verified 2026-12-31 during a duplicate sweep.
- **Read a view's ordered board (position sort):** `do_action` `{ action: "project_view_tasks_list", arguments: { project: <project id>, view: <view id>, filter: "done = false", fields: [id, title, position, priority], sort_by: ["position"], order_by: ["asc"] } }` — the plain `tasks_list` cannot sort by position (400 demanding a project view ID it has no argument for); the dispatcher action is the read-back path. Verified 2026-12-31 during board ranking.
- **Tick a task done / set percent:** `tasks_bulk_update` `{ task_ids: [<id>], fields: ["done"], values: { done: true } }` — or `values: { percent_done: 0.9 }`. Simple single-field writes prefer `tasks_bulk_update`; it echoes the updated task, read it back to confirm.
- **Set dates:** `tasks_bulk_update` `{ task_ids: [<id>], fields: ["start_date"], values: { start_date: "<ISO with +10:00 offset>" } }` sets or moves a date. **Clearing a date needs the PATCH tool** — `tasks_update` `{ task: <id>, due_date: null }`; bulk update's values schema rejects null. Converting due→start (see Dates in /tasks-and-calendars) is therefore two writes: bulk to set the start, PATCH to clear the due — and **clearing a due date detaches a reminder anchored to it** (reminder.relative_to flips to a blank anchor); re-point the reminder at the start date in the same session.
- **Add a comment:** `task_comments_create` `{ task: <id>, comment: "...", format: "markdown" }`.
- **Create a task:** `tasks_create` `{ project: <project id>, title: "...", description: "...", format: "markdown" }` (add priority, due_date/start_date as ISO with offset, repeat_after in seconds, repeat_mode if needed).
- **Relate two tasks:** `do_action` `{ action: "tasks_relations_create", arguments: { task: <base task id>, other_task_id: <other task id>, relation_kind: "subtask" } }` — snake_case argument names throughout; the inverse relation is created automatically (e.g. a subtask relation also stores the parenttask relation on the other task). One relation per call — there is no bulk relation tool.

Anything not listed: discover the tool, read its accepted-arguments list, compose from that. Prefer the dedicated tools above over the dispatcher.

## Object model

- **Hierarchy:** projects (nestable via `parent_project_id`) → tasks. Buckets exist only inside views.
- **IDs are integers everywhere** (task, project, label, comment, user) — never quote them as strings.
- **Two names per task:** the **task identifier** — human-facing `<PROJECTID>-<index>`, e.g. `PWT-57` — and the backing numeric `id`. Phil refers to tasks by identifier only; the tools accept ids only. Resolve identifiers per the recipes before any call, and never treat the identifier's number as the id.
- **All timestamps are stored UTC** (`Z` suffix). `0001-01-01T00:00:00Z` means "no due date" — never a real date; filter it out before reasoning.
- **Dispatcher actions go through the do_action envelope.** Every action discovered via `find_action` (relations, labels, positions, views) is invoked as `do_action` `{ action: "<name>", arguments: { ...schema args } }`. Action parameters NEVER sit beside `action` at the top level — the envelope validation rejects them as unexpected additional properties, and it does so for every nested action. Invoking a dispatcher action as if it were a native tool fails with "Native tool ... is not available" — that error means wrong door, not missing connector setup.

## Bot identity

- The connector authenticates as a dedicated bot user — username `bot-lumo-cat`, display name "Lumo" (user id 2), owned by Phil. Writes appear authored by the bot, not Phil: expect `created_by` and comment authorship to read as Lumo.
- Access flows from a shared "Bots" team: read/write on Personal (PWT), Family (MCW) and Projects (PRJ) with its child projects, admin on Lumo (CAT). A team grant on a parent project flows down to child projects — verified December 2026 for reads on Server Infrastructure (SVR); writes assumed equivalent until tested.
- Verify identity with `user_show` whenever permissions behave oddly. A 403 on a task whose project is invisible to the current identity is expected, not a bug — re-check `projects_list` before diagnosing a tool failure.

## Beyond discovery

Learned through use; no tool schema carries these.

- **Delete a subtask/parent relation from the PARENT side:** base `task` = parent id, `relation_kind` = `subtask`, `other_task_id` = child id. The child-side orientation 404s with "The task relation does not exist"; deleting the parent-side relation removes both directions.
- **De-parenting recipe (retiring a redundant parent):** detach each child with the parent-side delete, verify the children are standalone via a `tasks_list` id filter (empty `related_tasks` on read-back), then `tasks_delete` the parent. Clearing the parent's procedural description before deletion keeps the record honest about intent.
- **View positions:** `tasks_position_update` via the dispatcher sets a task's position within ONE view (`project_view_id`; the task comes from the call path). Position is per view — a project's Todo view order is independent of its Full Backlog, Kanban and every other view. Sub-minimum spacing triggers server-side recalculation of every position in the view, so chain from the returned values rather than assuming the sent ones took. The Todo view of each active project is the ranked board under /tasks-and-calendars.
- **Labels attach one at a time** through the dispatcher (e.g. `task_labels_create`); there is no bulk label-replace tool.
- **Labels never go on create/update calls.** Neither `tasks_create` nor `tasks_update` accepts a `labels` argument — attaching is exclusively a dispatcher action (`task_labels_create`), after the task exists. Sending `labels` on either write is a validation error.

## Conventions

Priority ladder and meaning, ordered board (Todo view), dates (due vs start), labels and daily surfacing live in /tasks-and-calendars. The priority field is a plain integer whose meaning is convention, not API-enforced.

## Failure signatures

- **Verified dead ends for identifier lookup:** `tasks_list` rejects `identifier` as a filter field (400 "The task field 'identifier' is invalid"); project identifiers cannot be filtered, only matched from a `projects_list` listing. When an incident occurs, verify it, then record it in the desk's Incident ledger (CAT-3) and here if it's a stable signature.
