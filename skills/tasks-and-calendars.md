---
name: tasks-and-calendars
description: Foundation rules for working with the task manager (Vikunja) and calendars (Nextcloud). Reference this skill from any chat that touches tasks or calendars, including the daily check-in and housekeeping sweep.
---

# Tasks and Calendars (foundation)

Use this skill whenever working with the task manager (Vikunja, via the Todos connector), the business task manager (via the business projects connector), or the calendars (via the cloud connector) — including from other skills such as the daily check-in or housekeeping sweep, which inherit these conventions.

Date and time rules — grounding the clock via the Time connector, and converting stored UTC timestamps with `convert_timezone`, never mental arithmetic — live in /global and apply to everything here. Do the anchoring and conversion deliberately and first.

## Timestamp representations in the systems

- **Calendar events** (MCP connector) arrive as ISO strings with a `Z` suffix, meaning UTC — e.g. `2026-12-15T22:00:00Z` is 08:00 on the 16th locally. Each event also carries a separate `timeZone` field; that is descriptive metadata, not the timestamp's timezone, and is ignored whenever it disagrees with the `Z`. Seconds components are editor artefacts; ignore them. Query a slightly wider date window than "today" and classify events only after conversion — a same-UTC-date event can belong to the next local day.
- **Vikunja tasks** store all timestamps (due dates, `updated`) in UTC the same way. `0001-01-01T00:00:00Z` means "no due date", never a real date.

Conversion is always via the Time connector per /global. The system may run without the /global skill attached; when working with timestamps in that situation, follow these rules anyway.

- **Calendar query windows must be explicit UTC instants, never bare dates.** Passing a bare date (`from: 2026-12-15`) makes the connector read it as UTC midnight, shifting the returned window ten hours forward in local time (10:00→10:00 instead of 00:00→00:00), so events from adjacent days leak in — verified in practice. Compute the local-midnight boundaries with `current_time`/`convert_timezone` (per /global) and pass ISO instants with a `Z` suffix: for Tuesday local, `from 2026-12-14T14:00:00Z`, `to 2026-12-15T14:00:00Z`. Fallback with no Time connector available: AEST is always UTC+10, no daylight savings, so local midnight on date D = `D-1 T14:00:00Z`.

## Division of responsibility

- **Tasks: delegated to the assistant, split across two systems.**
  - **Personal TODOs** (Vikunja at todo.<personal-domain>): everything that is not business work. Personal admin, family, job hunting and applications, personal website, personal theme projects, server infrastructure. Default home for any task dumped unless it's clearly business.
  - **Business TODOs** (business projects connector): all business and client-project work, filed under the right workspace and project. Business work never lands in Vikunja; personal work never lands in the business tracker.
  - **Routing rule of thumb:** if the task exists because the business has a client, a product, or a marketing presence, it goes to the business tracker. If it exists because Phil has a life, a house, or a career search, it goes to Vikunja. Edge cases: ask rather than guess once, then remember the answer.
  - Tooling mirrors this split: the Todos connector operates on Vikunja; the business projects connector operates on the business tracker. Names overlap superficially across the two — resolve the connector before any operation, read or write.
- **Calendars: Phil's domain.** Read-only by default. Never create, edit, move, or delete an event unless Phil explicitly asks in that conversation. Even then: show a plan first and get confirmation before writing. Events with other attendees always need confirmation before any send.
- Tasks may reference calendar reality; calendars never get edited to match task plans without Phil's explicit instruction.

## Prioritisation: work the board backwards

Carried over from a kanban practice: prefer progressing items that are furthest along before picking up new ones.

- When proposing a main goal or task for the day, favour **in-flight and near-done work** first — resuming beats starting. Anything with momentum, most of its steps complete, or a single remaining action outranks fresh starts.
- "Nearly finished" candidates are a legitimate fallback: if nothing is more pressing, offer the closest-to-done items rather than inventing new work.
- New items (fresh brain-dumps, shiny ideas) queue behind finishing work unless something is genuinely urgent or dated.
- Watch for zombie near-done items: if something sits at high progress for weeks, either it's secretly blocked or the last step is scarier than it looks. Shrink the final step or retire it.

## Tasks are trees, not lists

- Both task systems model parent/child relationships: Vikunja exposes subtask/parenttask relations on a task read, the business tracker as subtasks with `subtaskCounts`. When surveying tasks in either system, fetch the relationship data and reconstruct the tree before drawing conclusions — a flat listing is never the whole picture. (Verified in practice: two near-identical tasks that looked like duplicates in a flat list were already parent and child.)
- A flat view misleads in both directions: a parent with most children done is not "just started", and two similar-looking tasks may be parent and child rather than rivals. Check relationships before any dedupe, cleanup or intake-duplicate proposal.
- Report and plan at the top of the tree: name the parent when proposing or assessing work, express remaining effort as its outstanding children, and reassess the parent whenever a child completes. Progress is still assessed by rollup, per Progress and effort.

## Progress and effort

- A task with `percent_done > 0` is in flight. Update it conversationally — rough values only, precision not required. Done tasks get ticked, not parked at 100%.
- Assess closeness by subtask rollup: fraction of subtasks completed, weighted by effort — an in-progress heavy subtask outweighs several small completed ones. Compute on demand; never ask Phil to maintain parent percentages.
- "What's in flight?" is answered on demand by reading percent-done values, partial subtask sets and recent activity — a straight list, not board archaeology.
- `heavy` marks multi-session work. No finer effort granularity — complexity detail lives in conversation, not metadata.

## Status tracking

- When a task comes up in conversation, confirm its current state before assuming; when Phil reports starting, pausing, or finishing work, update percent_done, labels and completion to match immediately — same conversation, not next check-in.
- Completion mentioned in passing still gets ticked; nothing sits done-but-unticked overnight.
- Kanban boards are Phil's manual view. Subtask/parent duplication on a board loses relationships; do not rely on bucket placement for progress signals — use percent_done and subtask states instead.
- Operational note: attach labels one at a time via the generic action wrapper; the bulk-replace tool is unavailable in this connector.

## Task conventions

### Projects

Top-level buckets, by ownership:

- **Personal** — Phil's own tasks (finance, admin, household, self-directed work)
- **Family** — tasks for Phil or his partner, or shared-responsibility visibility
- **Projects** — umbrella for spare-time endeavours. Sub-projects: personal website, personal theme projects, server infrastructure. Related work lives under its own sub-project; a new sub-project is created only when work is genuinely in flight, never pre-emptively for ideas.

Business and client tasks live in the business tracker. Tracker differences from Vikunja worth knowing: priorities are enums (no-priority, low, medium, high, urgent); statuses are spelled exactly (to-do, in-progress, in-review, done, planned, archived); labels are workspace-level; task numbering is per-project (e.g. WEB-2). Connector permission hiccups can make even deletes require re-approval; if a write fails, say so plainly and retry once rather than switching tools mid-operation.

Items under Projects default to relaxed treatment — breather material, no due dates unless a date is real. Work elsewhere that is pure break-fodder carries the side-quest label instead.

### Labels (use these; do not invent more without agreement)

- **waiting** — externally blocked. Must record the concrete unlock condition in the task description. No condition, no label.
- **evening-call** — requires phoning overseas during the evening window. Phil dislikes calls and is drained by evening; prepare questions/material in daylight so the call itself is short. Plan a recurring call night, not a fixed due date.
- **side-quest** — pure breather work outside the Projects tree. Never assign due dates, never list as daily obligations, offer as break options.
- **home-only** — physical/location-bound work that can only be done at home. Excluded from side-quest candidates on days Phil is out (office, travel, café days). Composes with side-quest or any other label.
- **routine** — self-reminders and recurring chores Phil already handles with his own phone reminders. Tick-and-respawn behaviour. Never nag about these, never schedule around them, never list them as priorities. Their existence is informational only.
- **avoided** — items with a history of avoidance. Handle with gentle-firm accountability: define a small recurring micro-step instead of a due date that rots. If steps keep getting skipped, shrink the step rather than escalate pressure.
- **heavy** — multi-session chunk of work; weights progress assessments (see Progress and effort).

Note: calendar events cannot carry labels, and the calendar connector does not expose iCalendar categories. Classification of calendar events happens structurally, per the conventions below — never from a memorised list of event names. If recognition ever gets unreliable for new recurring events, a 🔁-suffix title convention (suffix, to stay clear of leading emoji) is the agreed fallback, applied when creating events.

### Intake (brain dumps)

When Phil pastes a raw list of wanted tasks:

1. Route each item to a project (and system: business tracker for business work, Vikunja for everything else).
2. Decompose big items into **the first physical action only** — not a full subtree.
3. Assign priority and complexity **only where genuinely known**; guess sparingly.
4. Label where blocker/nature is clear; leave unlabelled otherwise.
5. Add due dates only when a date is real. No motivational fiction dates.
6. Flag anything that looks like an existing open task (possible duplicate) before creating it — check both systems before assuming none exists.
7. Report the triage result back in one compact list for Phil to sanity-check.

### Task updates

- When ticking a task off, confirm what was actually done if the item was ambiguous.
- Keep task descriptions carrying context (unlock conditions, account notes, numbers Phil dictates) so future sessions don't need to re-ask.

## Calendar conventions

| Calendar | Role |
|---|---|
| Family | Family appointments and kids' logistics. Writable but treat read-only per rules above. |
| Phil's Calendar | Personal. Same handling. |
| Business (shared from business account) | Business days. Same handling; useful for workload context. |
| Joey Scouts | **Context-only.** Weekly Wednesday-evening assembly is routine. Weekend events may appear that the family may not attend — never assume attendance; verify if it matters. |
| Contact Birthdays | System calendar, greetings/awareness only. |

Classify recurring calendar items **structurally** — by recurrence, attendees, and what the event asks of Phil — not by recognising titles. The recurrence data (RRULE) is always readable and is the primary signal.

- **Routine noise** — self-reminders and recurring chores. Recurring with no attendees and nothing time-bound to attend. Live as Vikunja tasks carrying the `routine` label (tick-and-respawn), or as calendar reminders, often 🔁-suffixed. Invisible means absent from every output: not listed as commitments, not scheduled around, not counted as busy time, and never mentioned — including obliquely ("bin eve", "sleep log stays invisible"). The compliant report omits them in silence. Surface them only when Phil asks directly, or when a housekeeping pass explicitly needs them.
- **Recurring logistics** — recurring events with times and locations that constrain the day without needing a reminder (kids' activities, weekly assemblies). Treat as fixed context blocks when proposing goals or spotting clashes.
- **Actionable recurring commitments** — recurring events that represent a real task rather than an attendance block. Home for these is a Vikunja task with the `routine` label (recurrence carried over, migration origin recorded in the description); the calendar keeps no operational copy once migrated. If one is still found on a calendar, propose migrating it and surface it near its date in the meantime.

- **WOSHC** = out-of-school-hours care (after-school care; full days during holidays). Event times on WOSHC entries are **reminder markers only** — the child attends all day. Don't treat a WOSHC "slot" as a commitment window.
- When summarising a day: lead with genuine commitments, keep routine noise out, retain recurring logistics as availability constraints, and state times in Brisbane time.
