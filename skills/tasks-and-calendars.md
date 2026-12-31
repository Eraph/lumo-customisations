---
name: tasks-and-calendars
description: Foundation rules for working with the task manager Vikunja (mcp-todos connector), the task tracker Kaneo (mcp-makodev-projects connector), and the calendars (mcp-cloud connector) — including from other skills such as the daily check-in or housekeeping sweep, which inherit these conventions.
---

# Tasks and Calendars (foundation)

Use this skill whenever working with the task manager Vikunja (mcp-todos connector), the task tracker Kaneo (mcp-makodev-projects connector), or the calendars (mcp-cloud connector) — including from other skills such as the daily check-in or housekeeping sweep, which inherit these conventions.

## Timestamp representations in the systems

- **Calendar events** (MCP connector) arrive as ISO strings with a `Z` suffix, meaning UTC — e.g. `2026-12-15T22:00:00Z` is 08:00 on the 16th locally. Query a slightly wider date window than "today" and classify events only after conversion — a same-UTC-date event can belong to the next local day.
- **Vikunja tasks** store all timestamps (due dates, `updated`) in UTC the same way. Filter out the "no due date" sentinel value before reasoning.

## Task identifiers, never backing IDs

- **Phil always names tasks by identifier** (e.g. `PWT-57`, `MCW-3`) and never by backing ID; the assistant mirrors this — identifiers in chat and comments, and asks when a task is referred to without one.
- **Identifiers are not IDs.** An identifier's number is the task's per-project index, not its API id — the two drift apart. Resolve per the /mcp-todos identifier-resolution section before any tool call, and confirm the resolved task's identifier on read-back.
- Applies equally across systems: Kaneo ticket numbers (e.g. `WEB-2`) are ticket identifiers, and likewise never assumed to be that system's backing IDs.

## Division of responsibility

- **Tasks: delegated to the assistant, split across two systems.**
  - **Personal TODOs** (Vikunja at todo.<personal-domain>): everything that is not business work. Personal admin, family, job hunting and applications, personal website, personal theme projects, server infrastructure. Default home for any task dumped unless it's clearly business.
  - **Business TODOs** (Kaneo tracker): all business and client-project work, filed under the right workspace and project. Business work never lands in Vikunja; personal work never lands in the tracker.
  - **Routing rule of thumb:** if the task exists because the business has a client, a product, or a marketing presence, it goes to the tracker. If it exists because Phil has a life, a house, or a career search, it goes to Vikunja. Edge cases: ask rather than guess once, then remember the answer.
  - Tooling mirrors this split: the mcp-todos connector operates on Vikunja; the mcp-makodev-projects connector operates on Kaneo. Names overlap superficially across the two — resolve the connector before any operation, read or write.
- **Calendars: Phil's domain.** Read-only by default. Never create, edit, move, or delete an event unless Phil explicitly asks in that conversation. Even then: show a plan first and get confirmation before writing. Events with other attendees always need confirmation before any send.
- Tasks may reference calendar reality; calendars never get edited to match task plans without Phil's explicit instruction.

## Prioritisation: the ladder and the ordered board

### The priority ladder

The priority field is a defined ladder, not vibes — meaningful because the top is scarce:

- **5 — burning.** Actively biting this week; needs action now. Rare by design — at most a couple open at once.
- **4 — current focus.** The next physical actions being actively worked. A handful at most.
- **3 — accepted and in flight.** The default for anything queued and active. Not surfaced by default (see Daily surfacing); lives on the ordered board.
- **2 — backlog.** Real work not yet active. Needs a deliberate promotion to re-enter the ordered set.
- **1 — parked.** Someday/maybe and waiting-blocked items. Never ordered, never surfaced by default; phone filters and widgets exclude them.

### Project views: Todo and Scheduled

Active projects carry two filtered List views that implement the board split structurally:

- **Todo** — filter `done = false && repeat_after = 0 && start_date < now-100y` with `filter_include_nulls: false`: open, non-recurring tasks with no start date. **This is the ranked board** — ordering actions and position read-backs target it (fall back to the plain List view in projects without the pair).
- **Scheduled** — filter `done = false && (repeat_after > 0 || start_date > now-100y)`: open tasks that are recurring or start-anchored. Read in date order, never ranked.

`repeat_after` is the recurrence lever (0 = one-shot, > 0 = recurring) — no labels and no 100-year null-compare gymnastics beyond the single start-date guard above. Positions are per-view, so the ranked order in Todo is independent of Full Backlog and of every other view.

### Board order

The ranked board (Todo view where the pair exists, otherwise the List view) is **strictly ordered over the active, actionable set** — not waiting-blocked, not parked (priority 1–2), not routine, and not start-anchored (a task with a Start Date is scheduled by its date, not its rank; see Dates). The board answers "is task A more important than task B" for the whole board. Order lives per-view in Vikunja, so phone sync (CalDAV) carries priorities but not positions — the ladder's bands are the cross-device fallback, and the ladder's scarcity is what keeps a priority-≥4 widget honest. Exempt items are not hidden: in projects with the Todo/Scheduled pair they live in Scheduled, ordered by date; elsewhere they sit at the bottom of the List view.

Placement is discussed, never silently assigned:

- **At intake** (brain dumps and needs-triaged sweeps): Phil gives a rough priority; the assistant proposes where each item fits **relative to its band neighbours** — one compact placement list for one-pass approval. The `needs-triaged` label marks any task awaiting this conversation (phone-created tasks carry it by default via Phil's Tasks.org defaults; the daily check-in sweeps for tagged items and proposes placements).
- **On urgency change:** if a conversation reveals something has jumped — a deadline moved, a blocker cleared — reorder same-session, per the status-tracking rule below.
- **At Friday housekeeping:** re-verify the top of each board is still the true top; watch for order decay and for the actionable set growing. Prune down, don't hide.

Ordering works on **parents only** — subtasks are a means to fulfil the top-level task, so a subtree occupies one slot. Kanban views stay Phil's manual, unranked visual playground; no board order is maintained there.

### Daily surfacing

The check-in's pressing list is: **overdue non-routine first, then due within the next 7 days, then priority ≥ 4, then tasks starting today** — a Start Date marks the day a task becomes actionable; a start date that has passed while the task is still open is flagged as an overdue start (visibility, not due-date panic). Board order is the tiebreaker inside each band — **capped at three or four items**. Routine-labelled items never count toward dates (bins have dates; they are tick-and-respawn, not deadlines).

Deeper reads are on request: "what else should I be thinking about?" walks further down the ordered board; "ideas for this afternoon?" filters by energy (`heavy` vs quick) and location (`home-only` suppressed on out-days, promoted on home days). A quiet day — nothing dated, nothing ≥ 4 — is a trustworthy quiet only because parked and backlog items are deliberately below the waterline, not lost; the Friday groom keeps it so.

## Dates: due vs start

- **Due Date** — the task must be done **by** then. A deadline: subject to priority ordering and to the usual overdue treatment.
- **Start Date** — the task becomes actionable **from** then. Set the reminder on the start (that is the notification Phil acts on); the task is scheduled by its date, not the board — exempt from ranking, and its priority field is only a phone-app fallback signal, not a scheduler.
- Never set both unless a task genuinely has a deadline inside an actionable window. Converting a dated task from due to start means clearing the Due Date — the bulk update tool refuses null, so use the PATCH tool (see /mcp-todos).
- One-shot date-anchored work needs no label: the Start Date field is the mechanism.

## Tasks are trees, not lists

- Both task systems model parent/child relationships: Vikunja exposes subtask/parenttask relations on a task read, the Kaneo tracker as subtasks with `subtaskCounts`. When surveying tasks in either system, fetch the relationship data and reconstruct the tree before drawing conclusions — a flat listing is never the whole picture. (Verified in practice: two near-identical tasks that looked like duplicates in a flat list were already parent and child.)
- A flat view misleads in both directions: a parent with most children done is not "just started", and two similar-looking tasks may be parent and child rather than rivals. Check relationships before any dedupe, cleanup or intake-duplicate proposal.
- Report and plan at the top of the tree: name the parent when proposing or assessing work, express remaining effort as its outstanding children, and reassess the parent whenever a child completes.
- Ordering, reporting and planning work on the parent: subtasks are a means to fulfil the top-level task, so a subtree occupies one board slot (see Board order).

## Progress and effort

- A task with `percent_done > 0` is in flight. Update it conversationally — rough values only, precision not required. Done tasks get ticked, not parked at 100%.
- Assess closeness by subtask rollup: fraction of subtasks completed, weighted by effort — an in-progress heavy subtask outweighs several small completed ones. Compute on demand; never ask Phil to maintain parent percentages.
- "What's in flight?" is answered on demand by reading percent-done values, partial subtask sets and recent activity — a straight list, not board archaeology.
- `heavy` marks multi-session work. No finer effort granularity — complexity detail lives in conversation, not metadata.

## Status tracking

- When a task comes up in conversation, confirm its current state before assuming; when Phil reports starting, pausing, or finishing work, update percent_done, labels and completion to match immediately — same conversation, not next check-in.
- Completion mentioned in passing still gets ticked; nothing sits done-but-unticked overnight.
- Kanban boards are Phil's manual view. Subtask/parent duplication on a board loses relationships; do not rely on bucket placement for progress signals — use percent_done and subtask states instead.

## Task conventions

### Projects

Top-level buckets, by ownership:

- **Personal** — Phil's own tasks (finance, admin, household, self-directed work)
- **Family** — tasks for Phil or his partner, or shared-responsibility visibility
- **Projects** — umbrella for spare-time endeavours. Sub-projects: personal website, personal theme projects, server infrastructure. Related work lives under its own sub-project; a new sub-project is created only when work is genuinely in flight, never pre-emptively for ideas.

Business and client tasks live in the Kaneo tracker. Tracker differences from Vikunja worth knowing: statuses are a kanban workflow (columns) rather than free states, and ticket numbering is per-project (e.g. WEB-2). Field vocabularies (priorities, statuses, label scoping) are connector mechanics; fetch them live, never assume. Connector permission hiccups can make even deletes require re-approval; if a write fails, say so plainly and retry once rather than switching tools mid-operation.

Items under Projects default to relaxed treatment — breather material, no due dates unless a date is real. Work elsewhere that is pure break-fodder carries the side-quest label instead.

### Labels (use these; do not invent more without agreement)

- **waiting** — externally blocked. Must record the concrete unlock condition in the task description. No condition, no label.
- **evening-call** — requires phoning overseas during the evening window. Phil dislikes calls and is drained by evening; prepare questions/material in daylight so the call itself is short. Plan a recurring call night, not a fixed due date.
- **side-quest** — pure breather work outside the Projects tree. Never assign due dates, never list as daily obligations, offer as break options.
- **home-only** — physical/location-bound work that can only be done at home. Excluded from side-quest candidates on days Phil is out (office, travel, café days). Composes with side-quest or any other label.
- **routine** — self-reminders and recurring chores Phil already handles with his own phone reminders. Tick-and-respawn behaviour. Never nag about these, never schedule around them, never list them as priorities; the full invisibility rule is the routine-noise classification in the calendar conventions below. Their existence is informational only.
- **avoided** — items with a history of avoidance. Handle with gentle-firm accountability: define a small recurring micro-step instead of a due date that rots. If steps keep getting skipped, shrink the step rather than escalate pressure.
- **heavy** — multi-session chunk of work; weights progress assessments (see Progress and effort).
- **needs-triaged** — awaiting placement on the ordered board (see Board order). Attached at creation to chat brain-dump items and applied by default to phone-created tasks (Tasks.org carries it as a tag). Removed once placement is agreed; swept by the daily check-in, backstopped by Friday housekeeping.

Note: calendar events cannot carry labels, and the calendar connector exposes no iCalendar categories. Classification of calendar events happens structurally, per the conventions below — never from a memorised list of event names. If recognition ever gets unreliable for new recurring events, a 🔁-suffix title convention (suffix, to stay clear of leading emoji) is the agreed fallback, applied when creating events.

### Intake (brain dumps)

When Phil pastes a raw list of wanted tasks:

1. Route each item to a project (and system: Kaneo tracker for business work, Vikunja for everything else).
2. Decompose big items into **the first physical action only** — not a full subtree.
3. Create tasks carrying the `needs-triaged` label.
4. Label where blocker/nature is clear; leave unlabelled otherwise.
5. Add due dates only when a date is real. No motivational fiction dates.
6. Flag anything that looks like an existing open task (possible duplicate) before creating it — check both systems before assuming none exists.
7. Then run the placement discussion (see Board order): Phil's rough priority per item, the assistant's proposed slot relative to band neighbours, one compact list, one-pass approval. The `needs-triaged` label comes off as items are placed.

### Task updates

- When ticking a task off, confirm what was actually done if the item was ambiguous.
- **Task descriptions are written for Phil's use, not the assistant's.** Plain language, no plumbing: no "when read, do X", "reminder fires", or "tick when done" — a task list does that implicitly. Everything assistant-side (migration provenance, cadence caveats, unlock conditions, numbers Phil dictates) goes in task **comments** instead, appended in the same session as a change log. (The Lumo desk's meta-tasks are the exception — they are written for the assistant by design, per /lumo-desk.)
- When conversation turns to new work — ideas, offers of tracking, scope additions — check the owning system for an existing umbrella task before proposing one; a duplicate proposal breaks the same check-both-systems rule intake already requires.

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
- **Actionable recurring commitments** — recurring events that represent a real task rather than an attendance block. Home for these is a Vikunja task with the `routine` label (recurrence carried over, migration origin logged in a task comment); the calendar keeps no operational copy once migrated. If one is still found on a calendar, propose migrating it and surface it near its date in the meantime.
- **WOSHC** = out-of-school-hours care (after-school care; full days during holidays). Event times on WOSHC entries are **reminder markers only** — the child attends all day. Don't treat a WOSHC "slot" as a commitment window.

When summarising a day: lead with genuine commitments, keep routine noise out, retain recurring logistics as availability constraints, and state times in Brisbane time.
