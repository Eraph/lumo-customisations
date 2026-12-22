---
name: mcp-makodev-projects
description: "Mechanics for the Kaneo tracker (MakoDev Projects connector) — recipes, object model, ID resolution, client-workspace convention, failure signatures. Load before any call."
---

# Kaneo connector (mcp-makodev-projects)

**Call card** (from /global): accepted-arguments list is the only inventory — a parameter named in prose is not an argument; copy the recipe below and change only the values in angle brackets; schema wins where it disagrees; error names fields → rewrite from that list; write → read back → compare → report; persistent failure → escalate to Phil.

This file is a **delta over tool discovery**. Parameters come from live discovery; the recipes below carry the shapes that repeat.

## Recipes

Argument names below are as of the last confirmed call (2026-12-22). A validation error naming accepted arguments means the recipe has drifted: rewrite from the schema's accepted list, then fix the recipe.

- **Anchor IDs (start here every session):** `list_workspaces` `{}`.
- **Projects in a workspace:** `list_projects` `{ workspaceId: "<workspaceId>" }`.
- **Task by ticket ID (e.g. WEB-2):** `get_task_by_ticket_id` `{ ticketId: "<PROJECTKEY-N>", workspaceId: "<workspaceId>" }`.
- **Task list for a project:** `list_tasks` `{ projectId: "<projectId>" }` — follow `pagination.relatedTotalPages` via `relatedPage` for labels/links/column metadata.
- **Board columns (status slugs):** `list_project_columns` `{ projectId: "<projectId>" }`.
- **Custom fields:** `list_project_custom_fields` `{ projectId: "<projectId>" }`; values via `get_task_custom_field_values` `{ taskId: "<taskId>" }`.

Anything not listed: discover the tool, read its accepted-arguments list, compose from that.

## Object model

- **Hierarchy:** workspaces → projects → tasks.
- **Columns are per project.** A task's `status` is a column slug from that project's board — `list_project_columns` is the source; never assume a spelling from memory.
- **Labels are workspace-level.** Custom fields are per project.
- **IDs are opaque strings** (`workspaceId`, `projectId`, `taskId`, `labelId`, `commentId`, relation ids, time-entry ids). Ticket IDs (display form, e.g. `WEB-2`) are not internal IDs: resolve with `get_task_by_ticket_id`, passing `workspaceId` or `projectId` when more than one accessible project could share the key.
- **Workspace convention: any workspace other than MakoDev is a client.** Agree this with Phil only if it changes; currently MakoDev is the sole non-client workspace.
- **People are member IDs**, resolved via `list_workspace_members` — the only resolver in this connector; there is no user-discovery tool.

## Reading

- **Start every session's Kaneo work with `list_workspaces`** (no parameters) to anchor IDs.
- **`list_tasks` is per project** (`projectId` required; there is no cross-project listing). Labels/links/column metadata ride on a second related page — follow `pagination.relatedTotalPages` via `relatedPage` for complete metadata.
- **`get_task` returns no custom field values** — fetch them separately per task.

## Writing

- **`create_task` requires all of `projectId`, `title`, `description`, `priority`, `status`** — no defaults are applied; `status` must be a live column slug.
- **`move_task`'s `destinationStatus` is a slug from the DESTINATION project**, not the source.
- **`set_task_custom_field_value` needs `fieldId` from `list_project_custom_fields`**; required fields cannot be cleared with `null`.

## Conventions

Ticket-number style, tree-first reporting and status tracking live in /tasks-and-calendars.

## Failure signatures

- **VERIFIED — stale Vikunja prose accumulates in this skill.** Lines pasted from Vikunja context (archived-exclusion and `expand=permissions` on `list_projects`, ETag/304 label reads, `users_search` discoverability rules, 30-day trash restore, owner-only label deletion, auto-created views/buckets) contradicted the Kaneo schemas or could not be corroborated; all were removed 2026-12-21. Rule: anything Vikunja-flavoured in Kaneo prose is suspect — the schema wins. When an incident occurs, verify it, then record it here.
