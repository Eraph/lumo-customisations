---
name: mcp-cloud
description: Mechanics for the cloud (Nextcloud) connector — files, calendar, availability and routines tools; parameters, quirks and failure signatures. Load before any call. Domain conventions live in /tasks-and-calendars.
---

# Nextcloud connector (mcp-cloud) usage

Pure tool mechanics for the Nextcloud cloud connector (files, calendars, availability, routines, and whatever modules the server exposes). Which calendars exist and how they are used, how files are organised, and classification conventions are domain rules in /tasks-and-calendars — this skill doesn't care. The /global connector rules (shape every call from the schema, silent degradation, failure detection) apply throughout; only Nextcloud-specific details live here.

## Object model

- **Files** are addressed by user-folder-relative paths (`/Documents/report.pdf`); `/` is the folder root.
- **Calendars** are addressed by calendar PATH as returned by `calendar_list_calendars`; **events** by UID within a calendar.
- **People** are Nextcloud ACCOUNT IDs, never emails — resolve with `users_search` first. Attendee lists take account IDs.
- Calendar events cannot carry labels and the connector exposes no iCalendar categories.
- **Writes outside the personal folder** (shared, team, external storage) always require asking the user first, then re-issuing the call with `confirm_shared: true`.
- **Modules vary by server**: `mcp_guide` lists every available module and tool, and details any single tool (`tool: files_edit`); `mcp_status` reports endpoint health. Call `mcp_guide` before first use of any unfamiliar tool.

## Confirmation protocol (all writes)

Every file write/move/copy/batch and every calendar write is **plan-then-confirm**: the first call WITHOUT `confirm` returns a detailed plan and changes nothing; show the plan to Phil, get explicit approval, then repeat the same call with `confirm: true` plus the plan's `etag` when one is returned. A malformed write-call surfaces as an approval prompt instead of an inline error — burning a user confirmation on a schema lesson — so construct write calls from the schema BEFORE the first plan call.

## Files

### Reading
- **`files_read`** — plain text/markdown directly; PDF/DOCX/DOCM/ODT text-extracted; ODS/XLSX/XLSM as one `## sheet` section per sheet with tab-separated rows; PPTX/PPTM as `## Slide N` sections with notes; macros are never run or read.
- **Lossless rule:** text is byte-identical to the file only when `lossless=true`. When `truncated=true` or `lossless=false`, NEVER write the whole text back with `files_edit` — use `files_replace` (snippet change over stored bytes) or `files_checkout` (arbitrary bytes).
- **`files_search`** — name and content search (`mode: auto` uses full-text when available, falls back to name-only); `limit` up to 100.
- **`files_tree`** — whole-tree view with per-item owner and capacity warnings; depth and entry limits are enforced and truncation is flagged. Plan reorganisations with it instead of listing folder by folder.
- **Images:** `files_image_view` / `files_images_view` return actual preview bytes the model can see; `files_image_search` and `files_search_by_tag` return METADATA ONLY — always fetch a view before describing an image. Recognize-app automatic tags count in searches (case-sensitive).
- **Tags:** `files_list_tags` (per file), `files_list_visible_tags` (catalog), `files_search_by_tag` (paginates via `next_cursor` until null). Administrator-invisible tags never appear; a hidden or unreadable path answers as not found; assigning uses `files_set_tag`.
- **Versions:** `files_versions_list` → `files_version_read` → `files_version_restore`. Writes copy to an MCP backup folder per the administrator backup setting.
- **`files_hash`** — md5/sha256 computed from content (not metadata); folders and oversized files refused.
- **`files_read_comments`** — never marks comments read; new comments arriving between calls shift later pages.

### Writing
- **Never overwrites existing content:** `files_create` (new small TEXT file ≤ 1 MB UTF-8) and `files_upload` (new file of any type without passing content through the model — returns a single-use 15-minute upload URL for `curl -T` PUT; size checked before the link) REFUSE an existing name. To change an existing file use `files_edit`, `files_replace`, or `files_checkout`.
- **`files_edit`** — whole-content replacement, returns a diff, requires active versioning, ETag-checked.
- **`files_replace`** — replaces a snippet that must appear EXACTLY ONCE; safest for long files.
- **`files_checkout`** — temporary download + upload links for local tools (curl). Valid 5–15 minutes, single-use, bound to you + file + current ETag: if the file changes before upload, NOTHING is written.
- **Organising:** `files_mkdir` (creates intermediate levels; refuses existing); `files_move` (rename/move without overwrite; reports measured ids/versions/shares before and after); `files_copy` (new INDEPENDENT node — inherits no id/versions/shares; caps 2000 items / 1 GiB, measured before copying).
- **Batches:** `files_move_batch` plan→confirm; executes in order, pre-creating `mkdirs`; returns a `batch_id` for `files_undo_batch` (reverses in reverse order, removes only folders the batch itself created). A failing item HALTS the batch — earlier items stay moved, the rest return as `not_attempted`. Cross-storage moves additionally require `files.move_across`, may bypass trash recovery, and make the batch UNDOABLE-NOT.
- **Shares:** `files_list_shares` lists shares Phil created (per path or all). Room (Talk) shares are listed `removable: false`; folder-link shares exclude the contained files from MCP access; passwords are never returned.

## Calendar

### Reads
- **`calendar_list_calendars`** — source of truth for calendar paths and writability.
- **`calendar_list_events`** — `from`/`to` MUST be explicit UTC instants (`Z` suffix): a bare date is read as UTC midnight, shifting the window ten hours forward locally so adjacent-day events leak in. Compute boundaries via the Time connector per /global. The listing does NOT determine free time — gaps between listed events are not confirmed free; availability is the availability tools' job.
- **Wire format:** events store UTC (`Z` suffix); each also carries a separate `timeZone` field that is descriptive metadata only — ignore it wherever it disagrees with the `Z`. Seconds components are editor artefacts — ignore them. Alarm data: DISPLAY alarms (minutesBefore/description) plus `otherAlarms` counted without detail; confidential events and read-only shares expose no reminders; a negative, non-integer or >40320 `minutesBefore` from a read must be adjusted before reuse in create/update.
- Imported series with RRULE+RDATE expand natively from the start plus the extra dates, IGNORING the rule — classify after conversion (per /tasks-and-calendars).

### Writes (plan-then-confirm — see protocol)
- **`calendar_create_event`** — requires `calendar`, `summary`, `start`, `end`. `start`/`end`: `YYYY-MM-DD` for all-day, ISO with `Z`/offset otherwise — explicit offsets preferred. Attendees are account IDs.
- **Alarms** — up to 5 DISPLAY reminders relative to the start, `minutesBefore` 0–40320 (at most 4 weeks). On update: OMIT alarms to preserve existing behaviour, `[]` to remove the DISPLAY reminders.
- **Recurrence** — give EITHER `frequency` (+ `interval`, `byDay`, `byMonthDay`, `byMonth`, and at most one of `count`/`until`) OR explicit `dates` — never both: Nextcloud ignores the rule when a series also has extra dates. Providing `exceptDates` replaces the exclusion list wholesale.
- **Occurrence edits** — `recurrenceId` identifies an occurrence by its ORIGINAL start, never its moved start. Ordinary occurrence edits require organiser authority unless the series has no attendees.
- **`calendar_update_event`** — changes reach the whole series unless `recurrenceId` selects one. `participationStatus` changes ONLY your own RSVP and must never be combined with another change. `splitFrom` forks a new series from an occurrence onward — the two native writes are NOT atomic, never retried or rolled back; partial or uncertain results require review. The new UID shown in a preview is not reserved; confirmation re-prepares.
- **`calendar_cancel_occurrence`** — cancels ONE occurrence by original start; the first occurrence may be cancelled; the LAST remaining occurrence of a finite series is refused (delete the whole series instead).
- **`calendar_delete_event`** — removes the entire series to the calendar trash bin.
- **`calendar_move_event`** — to another calendar of the same owner; attendees are not notified. **`calendar_transfer_event`** — to another USER'S calendar shared with write access; events WITH attendees are rejected; you stay organiser; nobody is notified.
- **`send_invitations`** defaults to FALSE; `true` hands to Nextcloud scheduling (native invitation emails depend on server config); sending never confirms receipt.

### Availability
- Two complementary tools; always an explicit IANA timezone; participants are exact local account IDs (≤ 20); external/unknown participants return UNKNOWN — never free. Native busy time without a classified event stays busy; "informational" events never prove freedom. Neither tool reserves, writes, or sends anything.
- **`calendar_check_availability`** — ONE exact window, 15–240 minutes, ISO instants with offsets.
- **`calendar_suggest_times`** — one horizon call per question, at most 7 local days; `duration_minutes` 15–240; ≤ 32 candidates; ≤ 5 windows suggested; `working_hours` required (weekdays 1=Mon…7=Sun, same-day `HH:MM` interval, `24:00` only as end); `step_minutes` 15 or 30. Continue deliberately with the returned continuation object — never auto-loop, never treat a partial page as proof of "no free time".

## Misc
- **`routines_my_day`** — read-only today-summary across Calendar, Tasks, Mail (cached, without IMAP) and Talk; blocks without permission come back unavailable rather than erroring.

## Failure signatures

- **VERIFIED — write-call shape differs from reads.** Calendar event creation demanded `summary` (not `title`) and ISO timestamps with explicit offsets, while its read sibling accepted different shapes. Because malformed write-calls surface as approval prompts, not errors, the schema check must precede the first plan call.
- **VERIFIED — bare-date query windows.** `from`/`to` as bare dates read as UTC midnight, shifting the returned window ten hours forward locally and leaking events from adjacent days. Always pass explicit UTC instants computed per /global.
- Generic /global detection applies: validate output against input (events outside the requested window, a listing ignoring its folder argument) and re-shape from the schema on suspicion.
