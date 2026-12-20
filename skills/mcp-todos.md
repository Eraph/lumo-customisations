---
name: mcp-todos
description: Mechanics for the Vikunja connector (Todos) — tool parameters, quirks and failure signatures. Load before any call. Domain conventions live in /tasks-and-calendars.
---

# Vikunja connector (mcp-todos) usage

Pure tool mechanics for the Vikunja task manager — only Vikunja-specific details live here.

## Object model

- **Hierarchy:** projects (nestable via `parent_project_id`) → tasks. Buckets exist only inside views.
- **IDs are integers everywhere** (task, project, label, comment, user) — contrast with string-ID trackers; never quote them as strings.
- **Two names per task:** the **task identifier** — human-facing `<PROJECTID>-<index>`, e.g. `PWT-57` — and the backing numeric `id`. Phil refers to tasks by identifier only; the tools accept ids only. Resolve identifiers per the next section before any tool call, and never treat the identifier's number as the id.
- **Labels are user-owned objects:** whoever creates one owns it; only the owner updates or deletes it.
- **All timestamps are stored UTC** (`Z` suffix). `0001-01-01T00:00:00Z` means "no due date" — never a real date; filter it out before reasoning.

## Resolving a task identifier

Phil refers to tasks by identifier (e.g. `PWT-57`) and will never quote a backing id. Verified 2026-12-20: assuming the number after the dash is the id reads the wrong task — `PWT-57` is task id 107, not 57. Resolve in two steps:

1. **Split the identifier.** The prefix before the dash is the project identifier; the number after is the task's per-project `index` — NOT its id (ids and indexes drift apart as tasks are created and trashed).
2. **Find the project by identifier,** then **the task by index.** `projects_list` has no filter — fetch it (optionally with `q`) and match on `identifier`. Prefixes are set on top-level projects (e.g. `PWT` = Personal, `MCW` = Family, `CAT` = Lumo) and inherited by their sub-projects' tasks. Then `tasks_list` with `filter = project = <project id> && index = <index>` — the verified resolution path.
3. **Confirm by read-back:** the resolved task's `identifier` must equal the one Phil used before acting on it.

Dead ends, verified: `tasks_list` rejects `identifier` as a filter field (400 "The task field 'identifier' is invalid"); project identifiers cannot be filtered, only matched from a listing; and `id = index` arithmetic is untrustworthy by construction.

## Reads

Every tool below has its own schema — parameter types and shapes come from tool discovery, never from these lines. What the lines carry is semantics: which tool, what it is for, and what the parameters mean.

- **`tasks_list`** — cross-project by design: no project parameter; scope with the filter language instead. `filter` uses Vikunja's filter syntax (operators `= != > >= < <= like in not in`, `&&`/`||`, parentheses, relative dates like `now+7d`) — full reference via `filter_syntax`, don't guess the grammar. `filter_timezone` resolves relative filters — pass it explicitly. `sort_by`/`order_by` pair positionally. The special value `relevance` requires `q` and is ignored where the database can't score it. `expand` embeds subtasks, buckets, comments and friends per task (repeatable; expanding subtasks can return more tasks than the page limit). `fields` prunes the response via dot paths.
- **`tasks_read`** — by numeric `task`; `expand` repeatable; sends an ETag.
- **`projects_list`** — archived projects excluded unless `is_archived=true`; `expand=permissions` adds the caller's max permission.
- **`projects_read`** — resolves the Favorites pseudo-project and saved-filter-backed projects; served fresh every call (user-scoped state, no ETag).
- **`labels_list`** — returns labels visible to the caller: their own plus any used on accessible tasks. NOT a global list.
- **`task_comments_list`** — sorts oldest-first by default; pass `order_by=desc` for newest first. `task_assignees_list` paginates; **`users_search`** matches username/name/email but only finds users who made themselves discoverable or share an external team, and never returns email addresses.
- **`filter_syntax`** — no-argument reference tool for the filter grammar used by task lists, project views and saved filters.
- Dated results arrive unordered — sort before reasoning.

## Writes

- **`tasks_create`** — requires `project` + `title`; optional `description`, `done`, `due_date`, `start_date`, `end_date`, `percent_done`, `priority`, `reminders`, `repeat_after`, `repeat_mode`, `bucket_id`, `hex_color`.
- **`tasks_update`** — PATCH-style: only fields present in the arguments change; `null` clears nullable fields. Setting `project_id` to a different project MOVES the task and also requires write access to the target project.
- **`tasks_delete` / `projects_delete`** — move to trash, restorable for 30 days. Project deletion requires admin, takes all sub-projects, tasks, views and buckets with it.
- **`projects_create`** — default views and a backlog bucket are created automatically; `parent_project_id` requires write access to the parent; `identifier` builds task identifiers (e.g. `PROJ-123`).
- **`projects_update`** — PATCH-style; an explicit `parent_project_id: 0` detaches the project to top level and requires admin.
- Labels CRUD — create (caller becomes owner), read (ETag), update (PATCH-style, owner only), delete (owner only).
- Comments — create/list/read/update/delete; update and delete are author-only; the parent task comes from the call path, not the body.
- Assignees — `task_assignees_create`/`delete`; the assignee must have access to the task's project.

## Task relations (generic action dispatcher)

Relation tools are dispatcher-only: discover via `find_action`, invoke via `do_action`. Verified 2026-12-20:

- **Argument names are camelCase** (`task`, `otherTask`, `relationKind`) — snake_case variants are rejected by validation, and the error text names the accepted properties.
- **Delete a subtask/parent relation from the PARENT side:** base `task` = parent id, `relationKind` = `subtask`, `otherTask` = child id. The child-side orientation (base = child) 404s with "The task relation does not exist" — the inverse relation is not directly addressable. Deleting the parent-side relation removes both directions.
- **De-parenting recipe (retiring a redundant parent):** detach each child with the parent-side delete, then verify the children are standalone via a `tasks_list` id filter (empty `related_tasks` on read-back), then `tasks_delete` the parent. Clearing the parent's procedural description before deletion keeps the record honest about intent.
- Relations are one at a time; there is no bulk relation tool.

## View positions (generic action dispatcher)

- **`tasks_position_update`** (discovered via `find_action`, invoked via `do_action`) — sets a task's position within ONE view: `project_view_id` selects the view, the task comes from the call path. Position is **per view**: ordering in a project's List view is fully independent of its Kanban bucket order and of every other project's views. Non-kanban views of ancestor projects can order the task via `include_subprojects`.
- **Sub-minimum spacing triggers server-side recalculation** of every position in the view, so the returned position value may differ from the one sent. When inserting several tasks in sequence, chain from the returned values rather than assuming the sent values took.
- The List view of each active project is the ranked board under the /tasks-and-calendars board-order conventions; the assistant maintains its order via this action (intake placement, Friday regroom, same-session urgency reorders).

## Value formats and gotchas

- **Rich text:** pass `format=markdown` to exchange descriptions and comments as Markdown. Markdown you send is converted to HTML on write — send `format=markdown` whenever you authored the text as Markdown.
- **`percent_done` is 0–1, not 0–100** (0.5 means halfway).
- **`priority` is a plain integer** — its meaning is convention (the /tasks-and-calendars ladder), not enforced by the API.
- **Repeat semantics:** `repeat_after` is in SECONDS. `repeat_mode`: 0 = every `repeat_after` seconds, 1 = monthly (ignores `repeat_after`), 2 = from the current date rather than the last set date. Marking a repeating task done respawns it with bumped dates/reminders.
- **`bucket_id`** is only meaningful when the task is accessed via a bucket view; moving a task between buckets requires both buckets to be in the same view.
- **`per_page` is silently capped** at the instance's configured maximum (reported as `max_items_per_page` by `/info`): a short page can mean a cap, not the end of results. Paginate with `page` and check totals before concluding anything.

## Generic action dispatcher

- **`find_action`** discovers Vikunja actions beyond the dedicated tools (task relations, teams, project views, and similar); **`do_action`** invokes one with arguments matching its discovered `input_schema`. Prefer dedicated tools; reach for the dispatcher only where no dedicated tool covers the task.
- Verified: attaching labels goes through the dispatcher one label at a time (e.g. `task_labels_create`); there is no bulk label-replace tool in this connector.

## Failure signatures

No connector-specific incidents verified yet; generic detection applies. Two connector behaviours make listings LOOK complete when they are not — `per_page` is silently capped and archived projects are excluded by default — so always check totals and pages before concluding a task's absence. When an incident occurs, verify it, then record it here.
