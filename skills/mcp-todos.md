---
name: mcp-todos
description: "Mechanics for the Vikunja connector (Todos) — only what tool discovery cannot tell you: identifier resolution, dispatcher-learned behaviour, failure signatures. Load before any call. Domain conventions live in /tasks-and-calendars."
---

# Vikunja connector (mcp-todos) usage

This file is a **delta over tool discovery**. Parameter names, types, enums, per-tool semantics and pagination behaviour come from live discovery; the point-of-use gate in /global requires fetching a tool's schema before composing a call. Only what no schema states lives here.

## Object model

- **Hierarchy:** projects (nestable via `parent_project_id`) → tasks. Buckets exist only inside views.
- **IDs are integers everywhere** (task, project, label, comment, user) — contrast with string-ID trackers; never quote them as strings.
- **Two names per task:** the **task identifier** — human-facing `<PROJECTID>-<index>`, e.g. `PWT-57` — and the backing numeric `id`. Phil refers to tasks by identifier only; the tools accept ids only. Resolve identifiers per the next section before any tool call, and never treat the identifier's number as the id.
- **All timestamps are stored UTC** (`Z` suffix). `0001-01-01T00:00:00Z` means "no due date" — never a real date; filter it out before reasoning.

## Bot identity

- The connector authenticates as a dedicated bot user — username `bot-lumo-cat`, display name "Lumo" (user id 2), owned by Phil. Writes therefore appear authored by the bot, not Phil: expect `created_by` and comment authorship to read as Lumo.
- Access flows from a shared "Bots" team: read/write on Personal (PWT), Family (MCW) and Projects (PRJ) with its child projects, admin on Lumo (CAT). A team grant on a parent project flows down to child projects — verified December 2026 for reads on Server Infrastructure (SVR); writes assumed equivalent until tested.
- Verify identity with `user_show` whenever permissions behave oddly. A 403 on a task whose project is invisible to the current identity is expected, not a bug — re-check `projects_list` before diagnosing a tool failure.

## Resolving a task identifier

Phil refers to tasks by identifier (e.g. `PWT-57`) and will never quote a backing id. Verified 2026-12-20: assuming the number after the dash is the id reads the wrong task — `PWT-57` is task id 107, not 57. Resolve in two steps:

1. **Split the identifier.** The prefix before the dash is the project identifier; the number after is the task's per-project `index` — NOT its id (ids and indexes drift apart as tasks are created and trashed).
2. **Find the project by identifier,** then **the task by index.** `projects_list` has no filter — fetch it (optionally with `q`) and match on `identifier`. Prefixes are set on top-level projects (e.g. `PWT` = Personal, `MCW` = Family, `CAT` = Lumo) and inherited by their sub-projects' tasks. Then `tasks_list` with `filter = project = <project id> && index = <index>` — the verified resolution path.
3. **Confirm by read-back:** the resolved task's `identifier` must equal the one Phil used before acting on it.

## Beyond discovery

Learned through use; no tool schema carries these.

- **Task relations go through the dispatcher** (`find_action` → `do_action`). Argument names are camelCase (`task`, `otherTask`, `relationKind`); snake_case is rejected and the error names the accepted properties. Relations are one at a time — there is no bulk relation tool.
- **Delete a subtask/parent relation from the PARENT side:** base `task` = parent id, `relationKind` = `subtask`, `otherTask` = child id. The child-side orientation 404s with "The task relation does not exist"; deleting the parent-side relation removes both directions.
- **De-parenting recipe (retiring a redundant parent):** detach each child with the parent-side delete, verify the children are standalone via a `tasks_list` id filter (empty `related_tasks` on read-back), then `tasks_delete` the parent. Clearing the parent's procedural description before deletion keeps the record honest about intent.
- **View positions:** `tasks_position_update` via the dispatcher sets a task's position within ONE view (`project_view_id`; the task comes from the call path). Position is per view — a project's List view order is independent of its Kanban order and of every other project's views. Sub-minimum spacing triggers server-side recalculation of every position in the view, so chain from the returned values rather than assuming the sent ones took. The List view of each active project is the ranked board under /tasks-and-calendars.
- **Labels attach one at a time** through the dispatcher (e.g. `task_labels_create`); there is no bulk label-replace tool.

## Conventions

Priority ladder and meaning, ordered board, labels and daily surfacing live in /tasks-and-calendars. The priority field is a plain integer whose meaning is convention, not API-enforced.

## Failure signatures

- **Verified dead ends for identifier lookup:** `tasks_list` rejects `identifier` as a filter field (400 "The task field 'identifier' is invalid"); project identifiers cannot be filtered, only matched from a `projects_list` listing. When an incident occurs, verify it, then record it here.
- **RESOLVED 2026-12-22 — `q=` search on `tasks_list` 500s on todo.rakhama.com** ("unexpected error occurred"), reproducibly regardless of other parameters, identical on retry. Root cause was server-side, not connector-side: the 19 Dec podman auto-update pulled paradedb/paradedb 0.28.3 while the `pg_search` extension in the database stayed at 0.24.0 — `q` drives Vikunja's ParadeDB BM25 search (`pdb.score`), and every search-shaped call died with `pdb.ctid_is_valid` until `ALTER EXTENSION pg_search UPDATE` plus a container restart healed it. The API-visible error carried none of this detail (bare 500); only the Vikunja pod logs did — check there, and check extension/library version parity, before blaming the connector. `filter=` expressions bypass ParadeDB entirely and kept working throughout. Regression-verified working same day.
- **Due-state filters must be explicit.** Omitting `done = false` from a due-date filter silently lets completed and routine-labelled tasks through — the silent-degradation failure in miniature. Always pair `due_date` conditions with `done = false`, and compose the full filter before firing rather than patching a call afterwards.
