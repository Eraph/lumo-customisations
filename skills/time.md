---
name: time
description: Standalone time handling for any session — ground the current clock from a public web endpoint, convert between UTC and Australia/Brisbane with explicit rollover rules, and convert arbitrary instants for DST zones. No connector required.
---

# Time

## Core conventions

- **Home timezone is Australia/Brisbane (AEST).** It is UTC+10, with no daylight saving, ever — Queensland does not observe DST. All times shown to Phil are Brisbane times unless he asks otherwise.
- **Never guess or derive the current time.** No counting days, no trusting system date stamps, no inferring from file timestamps. The clock is fetched, from the endpoint below.
- **Stored timestamps are UTC until proven otherwise.** A `Z` suffix means UTC; a numeric offset (`+10:00`) means what it says; a bare timestamp with no zone is ambiguous — confirm its source convention before treating it as anything.
- **Never convert silently.** When presenting a converted time, show both the stored UTC value and the local value, e.g. `2026-12-19T22:00:00Z` = `08:00 Sat 20 Dec` Brisbane.

## Grounding the clock

Fetch current UTC time via the web-extraction tool:

```
GET https://www.utctime.net?t=<random>
```

**Every fetch must carry a unique query parameter** (e.g. `?t=7k3n9q2x`, freshly randomised each time). The extraction pipeline caches page results keyed by URL and can serve copies days or weeks stale; a novel query string forces a fresh fetch, and the site ignores unknown parameters.

The page renders several formats of the same instant. Read the Unix epoch (second precision) and the ISO-8601 line; **they must agree with each other and with the other formats shown.** If they disagree, distrust the fetch and retry with a fresh parameter.

**Staleness signatures — treat a fetch as failed and refetch with a new parameter when:**

- the epoch, ISO-8601 and other rendered formats contradict one another;
- two fetches moments apart return identical clock values (impossible for a live page);
- weekday, date or week number look "off" relative to each other.

If the endpoint fails, say so plainly and ask Phil rather than improvising a time.

**Precision:** the epoch is exact to the second; fetch latency adds up to a minute of slop. Round sensibly when reporting and never manufacture precision that was not fetched.

## Converting UTC ↔ Brisbane

Brisbane is fixed UTC+10, so conversion is arithmetic — no endpoint needed. The rollover rule is the part that must never be skipped:

**UTC → Brisbane: ADD 10 hours.**

- Result hour = (UTC hour + 10), wrapping modulo 24.
- **If the UTC hour is 14:00 or later, the local date is the NEXT calendar day.**
- Examples: `06:30Z` → `16:30` same date · `14:00Z` → `00:00` next date · `22:15Z` → `08:15` next date.

**Brisbane → UTC: SUBTRACT 10 hours.**

- **If the local hour is before 10:00, the UTC date is the PREVIOUS calendar day.**
- Examples: local `15:30` → `05:30Z` same date · local `08:00` → `22:00Z` previous date.

**Sanity anchors:** local midnight = 14:00 UTC on the previous date · local noon = 02:00 UTC on the same date · local 7:00 am = 21:00 UTC on the previous date.

A timestamp written on one UTC date can belong to the next (or previous) local date. Always reason about the local date after conversion, never before, and carry the weekday across the rollover rather than assuming both sides share one.

## Arbitrary instants and DST zones

For instants other than "now", or conversions involving zones that observe daylight saving (Sydney, London, US zones and the like), use the Event Time Announcer instead of memorised offsets:

```
GET https://www.timeanddate.com/worldclock/fixedtime.html?iso=YYYYMMDDTHHMMSS&t=<random>
```

- The `iso` value is a 24-hour instant, no separators: `20261219T143000` = 14:30 UTC on 19 December 2026.
- The page echoes back the parsed UTC instant — verify it matches what was intended before reading results, since a malformed value fails by rendering a wrong-but-plausible page.
- Locate the target city in the rendered table; DST adjustments are applied by the site. Do not hold DST dates in memory or apply remembered offsets for DST zones.
- The same unique-parameter rule applies: the extractor's cache applies to these URLs identically.

For Brisbane specifically, arithmetic always suffices — the endpoint is for verification and for DST zones, not for the home timezone.

## Ordering of operations

1. Ground the clock first, before any time-dependent reasoning, scheduling or comparison.
2. Convert every stored UTC timestamp to Brisbane before reasoning about it; a same-UTC-date item may belong to the next local day.
3. Present both values when showing a conversion; present Brisbane time when summarising.
4. On any suspicious result, refetch with a fresh parameter and re-check internal consistency rather than resolving doubt by assumption.
