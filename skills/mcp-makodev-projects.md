---
name: mcp-makodev-projects
description: Mechanics for the Kaneo connector — tool parameters, quirks and failure signatures. Load before any call. Domain conventions live in /tasks-and-calendars.
---

# Kaneo connector (mcp-makodev-projects)

Pure tool mechanics for the Kaneo tracker. How the tracker is used day-to-day and how tasks route between task systems are domain conventions in /tasks-and-calendars — this skill doesn't care. The /global connector rules (shape every call from the schema, silent degradation, failure detection) apply throughout; only Kaneo-specific details live here.

## Object model

- **Hierarchy:** workspaces → projects → tasks.
- **Columns are per project.** A task's `status` is a column slug from that project's board — fetch with `list_project_columns` and never assume a spelling from memory.
- **Labels are workspace-level.** Custom fields are per project.
- **IDs are opaque strings** (`workspaceId`, `projectId`, `taskId`, `labelId`, `commentId`, relation ids, time-entry ids). Ticket IDs (display form, e.g. `WEB-2`) are not internal IDs: resolve with `get_task_by_ticket_id`, passing `workspaceId` or `projectId` when more than one accessible project could share the key.
- **User IDs** for assignees: resolve via `list_workspace_members`. `users_search` never returns email addresses and only finds users who are discoverable or share a team — prefer members lists when the person is known to be in the workspace.

## Reads

- **`list_workspaces`** — no parameters. Better Auth organisations; typically call this first to anchor IDs.
- **`list_projects`** — paginated; archived projects excluded unless `is_archived=true`; `expand=permissions` adds the caller's max permission.
- **`get_project`** — by id.
- **`list_tasks`** — per project (`projectId` required; there is no cross-project listing). Pagination via `page` and `limit` (default 50, max 100) with `pagination.totalPages`; labels/links/column metadata ride on a second related page — follow `pagination.relatedTotalPages` via `relatedPage` for complete metadata. Filters (applied before pagination): `status` (column slug), `priority` (enum), `assigneeId`, `dueBefore`/`dueAfter` (ISO date-time), `sortBy` (`createdAt` | `priority` | `dueDate` | `position` | `title` | `number`), `sortOrder`. Dated results arrive unordered — sort before reasoning (per /global).
- **`get_task`** — by `taskId`. Custom field values are never included; fetch them separately.
- **`get_task_by_ticket_id`** — ticket form (`KAN-12`); disambiguate with `workspaceId`/`projectId`.
- **`search`** — `q` required; `type` one of `all|tasks|projects|workspaces|comments|activities`; optional `workspaceId`/`projectId`, `limit` (max 50).
- **`list_project_columns`** — the source of truth for status slugs; the values `create_task`, `update_task` and `update_task_status` accept.
- **`list_project_custom_fields`** — definitions (id, name, type, required, options, defaultValue). `fieldId` for writes comes from here.
- **`get_task_custom_field_values`** — per task; fields without a value are omitted (omission means unset); multiselect values arrive as JSON array strings.
- **`list_task_comments` / `get_task_relations` / `list_task_time_entries` / `get_time_entry` / `list_task_activity` / `list_notifications` / `whoami`** — straightforward by their ids; `whoami` takes no parameters.

## Writes

- **`create_task`** — `projectId`, `title`, `description`, `priority`, `status` are ALL required (no defaults are applied for you). Optional `dueDate`, `startDate` (ISO date-time), `userId` (assignee). `status` must be a live column slug.
- **`update_task`** — fetch-merge-full-update: the tool reads the current task, merges your fields, then writes everything back. `null` clears `description`, `dueDate`, `startDate` or `userId`. Moving projects means setting `projectId` (write access needed there).
- **`update_task_status`** — `taskId` + column slug only.
- **`update_task_due_date`** — `taskId`; omit `dueDate` to clear it.
- **`move_task`** — `taskId` + `destinationProjectId`; optional `destinationStatus` (a slug from the DESTINATION project).
- **`duplicate_task`** — same project; copies fields and labels; optional `title` renames the copy.
- **`delete_task`** — moves to trash with a 30-day restore window; requires write access.
- **Relations** — `create_task_relation` with `sourceTaskId`, `targetTaskId`, `relationType`:
  - `subtask`: SOURCE is the parent, TARGET is the child — direction matters.
  - `blocks`: SOURCE blocks TARGET — directional.
  - `related`: bidirectional, stored as a single record.
  Delete by relation id with `delete_task_relation`.
- **Labels** — `labels_create/read/update/delete` plus attach/detach:
  - `labels_list` returns the caller's own labels plus any used on accessible tasks — NOT a global list. Sends an ETag; pass `If-None-Match` on a later read for a 304.
  - `labels_update` is PATCH-style: only provided fields change.
  - `labels_delete`: owner only. Workspace-label cascades resume automatically; repeat the call if `pendingDeletion` remains true.
  - `attach_label_to_task(labelId, taskId)`; **`detach_label_from_task` takes only `labelId`** — no taskId (it detaches from the label's current task).
- **Assignees** — `update_task_assignee`; `userId: null` unassigns.
- **Recurrence** — `update_task_recurrence`: `frequency` (`daily|weekly|monthly|yearly`), `interval` (1–99, default 1), `weekdays` (weekly only; integers 0=Sunday … 6=Saturday), and **`timeZone` is required with any frequency** — a wrong zone moves the next occurrence to another local day. Omitting `frequency` stops recurrence. Behaviour to know: when a repeating task reaches a final column, the next task is created in the first open column, due one step after the completed task's due date.
- **Time entries** — `create_time_entry` (`taskId` + ISO `startTime`; omit `endTime` to leave the entry running). `update_time_entry` requires `startTime`, which cannot be later than `endTime`.
- **Custom fields** — `set_task_custom_field_value(taskId, fieldId, value)`; the value's shape follows the field type: date as `YYYY-MM-DD`, dropdown as one of its options, multiselect as an array of options, plus boolean/number/text. `null` clears the value — except on required fields, which cannot be cleared.
- **Comments** — create/list/read; update and delete only your own comments.
- **Projects** — `create_project` requires `name`, `workspaceId`, `icon`, `slug`; parenting under another project needs write access to the parent; default views and a backlog bucket are created automatically. `update_project` is PATCH-style. `projects_delete` trashes the project and all sub-projects (30-day restore); admins only.

## Failure signatures

No Kaneo-specific incidents verified yet. Until there are: apply /global's generic detection (validate output against input; treat implausible listings and unchanged writes as failures; re-shape from the schema on suspicion). When an incident occurs, verify it, then record it here.
