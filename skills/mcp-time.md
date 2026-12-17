---
name: mcp-time
description: How to use the Time connector's tools — parameters, quirks and failure signatures. Load before making any Time connector call. Timezone conventions (which zone, UTC storage rules) live in /global.
---

# Time connector (mcp-time) usage

This skill is purely tool mechanics for the Time connector: `current_time`, `convert_timezone`, `add_time`, `compare_time`, `relative_time`. Which timezone to use and how stored timestamps are interpreted are conventions in /global — this skill doesn't care.

## Shape every call from the schema

On first use in a session, fetch the tool's schema and construct arguments from the actual parameter names. Connectors silently drop unknown arguments and apply documented defaults, so a malformed call succeeds with unseen input. (Verified: passing `timestamp` instead of `time` to `convert_timezone` made it return the current time, no complaint.)

## current_time

Returns the current time.

- **Parameters:** `timezone` (IANA name; default is UTC — never rely on the default), `format` (predefined names or a Go-style custom layout; each component shows its example against the reference time, e.g. `"2006"` year, `"January"`/`"01"` month, `"Monday"` weekday, `"15"` hour, `"04"` minute).
- **Recommended grounding call:** `timezone: Australia/Brisbane`, format `"Monday, 2 January 2006, 15:04"` — the weekday comes from the server, never derived by counting days.

## convert_timezone

Converts a time between zones.

- **Parameters:** `time` (the instant; **NOT `timestamp`** — see failure signature above), `input_timezone` (default UTC; if the input string carries its own zone, that takes precedence), `output_timezone` (default UTC — always set it explicitly), `format`.
- Parses RFC3339 and common formats, and carries the correct rolled date across date boundaries — trust the tool, never mental arithmetic, even for an "obvious" case.
- **Quirk: the output always carries a `Z` suffix even when the time is in the output timezone.** Judge the value by the numbers plus the arguments passed, never by the suffix. Sanity-check surprising results against the UTC+10 fallback arithmetic (per /global) before acting.
- Never convert silently: state both the stored value and the converted value when presenting.

## relative_time

Parses natural-language relative expressions ("next Friday", "three days ago") with an optional reference `time`. Verified quirks:

- **Unsupported words fail silently.** Suspect a failed parse whenever the output's seconds look "now-ish"; rerun with an explicit timestamp instead.
- **Compound expressions lose their tail.** "tomorrow at noon" returned tomorrow at midnight, dropping "at noon" without complaint.
- **Bare clock words anchor to the server's UTC day** and can resolve into the past. Always pass an explicit reference `time` for these, or a Brisbane-morning query will mislead.
- Rule of thumb: `relative_time` for simple, unambiguous expressions only; anything that matters goes through `convert_timezone` with an explicit timestamp.

## add_time and compare_time

- **`add_time`**: adds or subtracts a duration (`duration` is required, e.g. `"1h2m3s"` or `"-1h"`); optional `time` (defaults to now), `timezone`, `format`.
- **`compare_time`**: orders two times — `time_a`/`time_b` with their own `time_a_timezone`/`time_b_timezone` params; returns -1 (a before b), 0 (equal), or 1 (a after b).

## Failure signatures

The generic failure-detection rules in /global apply. Time-specific tells — treat the call as failed and re-shape it from the schema whenever:

- different inputs produce identical outputs;
- a fixed timestamp yields a "now-ish" result;
- a "conversion" doesn't actually move the time.

On suspicion, re-run with corrected arguments and sanity-check against the UTC+10 arithmetic before relying on the result.
