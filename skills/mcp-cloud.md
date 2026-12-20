---
name: mcp-cloud
description: "Mechanics for the cloud (Nextcloud) connector — a delta over tool discovery: object model, event wire format, failure signatures. Load before any call."
---

# Nextcloud connector (mcp-cloud) usage

This file is a **delta over tool discovery**. Parameter names, types, enums, per-tool semantics, the confirmation protocol and per-tool write rules all come from live discovery; the point-of-use gate in /global requires fetching a tool's schema before composing a call. Only what no schema states lives here.

## Object model

- **Files** are addressed by user-folder-relative paths (`/Documents/report.pdf`); `/` is the folder root.
- **Calendars** are addressed by calendar PATH as returned by `calendar_list_calendars`; **events** by UID within a calendar.
- **People** are Nextcloud ACCOUNT IDs, never emails — resolve with `users_search` first.
- Calendar events cannot carry labels and the connector exposes no iCalendar categories.
- **Writes outside the personal folder** (shared, team, external storage) require asking the user first, then re-issuing with `confirm_shared: true`.
- **Modules vary by server**: `mcp_guide` lists every available module and tool and details any single tool; `mcp_status` reports endpoint health. Call `mcp_guide` before first use of any unfamiliar tool.

## Event wire format

- Events store UTC (`Z` suffix); each also carries a separate `timeZone` field that is descriptive metadata only — ignore it wherever it disagrees with the `Z`. Seconds components are editor artefacts — ignore them.
- Imported series with RRULE+RDATE expand natively from the start plus the extra dates, IGNORING the rule — classify after conversion.

## Failure signatures

- **VERIFIED — bare-date query windows.** `from`/`to` as bare dates read as UTC midnight, shifting the returned window ten hours forward locally and leaking events from adjacent days. Always pass explicit UTC instants (`Z` suffix).
- **VERIFIED — write-call shape differs from reads.** Calendar event creation demands `summary` (not `title`) and ISO timestamps with explicit offsets, while its read sibling accepts different shapes. Because malformed write-calls surface as approval prompts, not errors, the schema check must precede the first plan call.
- Generic detection applies: validate output against input (events outside the requested window, a listing ignoring its folder argument) and re-shape from the schema on suspicion.
