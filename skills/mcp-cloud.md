---
name: mcp-cloud
description: "Mechanics for the cloud (Nextcloud) connector — recipes, object model, event wire format, failure signatures. Load before any call."
---

# Nextcloud connector (mcp-cloud) usage

**Call card** (from /global): accepted-arguments list is the only inventory — a parameter named in prose is not an argument; copy the recipe below and change only the values in angle brackets; schema wins where it disagrees; error names fields → rewrite from that list; write → read back → compare → report; persistent failure → escalate to Phil.

This file is a **delta over tool discovery**. Parameters come from live discovery; the recipes below carry the shapes that repeat.

## Recipes

Argument names below are as of the last confirmed call (2026-12-22). A validation error naming accepted arguments means the recipe has drifted: rewrite from the schema's accepted list, then fix the recipe.

- **List calendars:** `calendar_list_calendars` `{}` — returns each calendar's `name` and `path` (use the path, not the name, in event calls).
- **List events in one calendar (explicit UTC instants — never bare dates):** `calendar_list_events` `{ calendar: "/remote.php/dav/calendars/Phil/<cal>/", from: "<YYYY-MM-DD>T14:00:00Z", to: "<next-day>T14:00:00Z" }` — a local Brisbane day runs from 14:00Z the day before to 14:00Z; sort returned events by `start` before reading.
- **List a folder:** `files_list` `{ path: "/" }` (or `{ path, limit }` for a paged listing).

Anything not listed: discover the tool (or `mcp_guide` for unfamiliar modules), read its accepted-arguments list, compose from that.

## Object model

- **Files** are addressed by user-folder-relative paths (`/Documents/report.pdf`); `/` is the folder root.
- **Calendars** are addressed by calendar PATH as returned by `calendar_list_calendars`; **events** by UID within a calendar.
- **People** are Nextcloud ACCOUNT IDs, never emails — resolve with `users_search` first.
- Calendar events cannot carry labels and the connector exposes no iCalendar categories.
- **Writes outside the personal folder** (shared, team, external storage) require asking the user first, then re-issuing with `confirm_shared: true`.
- **Modules vary by server**: `mcp_guide` lists every available module and tool; `mcp_status` reports endpoint health.

## Event wire format

- Events store UTC (`Z` suffix); each also carries a separate `timeZone` field that is descriptive metadata only — ignore it wherever it disagrees with the `Z`. Seconds components are editor artefacts — ignore them.
- Imported series with RRULE+RDATE expand natively from the start plus the extra dates, IGNORING the rule — classify after conversion.

## Failure signatures

- **VERIFIED — bare-date query windows.** `from`/`to` as bare dates read as UTC midnight, shifting the returned window ten hours forward locally and leaking events from adjacent days. Always pass explicit UTC instants (`Z` suffix).
- **VERIFIED — write-call shape differs from reads.** Calendar event creation demands `summary` (not `title`) and ISO timestamps with explicit offsets, while its read sibling accepts different shapes. Because malformed write-calls surface as approval prompts, not errors, the schema check must precede the first plan call.
- **VERIFIED — batch deletions: re-map UID → title immediately before firing.** A delete batch must be built from a listing taken moments before the deletes, not from an earlier survey; reminder events sharing a weekday pattern (e.g. a weekly and a fortnightly Sunday item) invite UID transposition, and a deleted series is recoverable only via calendar trash or recreation from remembered details. Verified 2026-12-31: a four-event retirement batch took out the wrong one of two same-pattern series on the same calendar.
- Generic detection applies: validate output against input (events outside the requested window, a listing ignoring its folder argument) and re-shape from the schema on suspicion.
