---
name: lumo-desk
description: Rules for the Lumo desk — the Vikunja 'Lumo' project of assistant-facing meta-tasks that drive Phil's scheduled Daily Assistant runs (and anything Phil asks in-conversation about the desk itself). Load before reading or writing that project, in scheduled runs and ad-hoc chats alike.
---

# Lumo desk

## Division of responsibility

- **The Lumo desk is the assistant's domain.** Phil routes his tasks to Personal, Family, Projects or Kaneo; the desk holds only meta-tasks that make the scheduled runs work. Never accept a routing that puts Phil's work here, and never let desk bookkeeping leak into his projects.
- **The schedule is a dumb loader.** Its only Lumo-related duty is: query the project for open tasks due today or overdue, read descriptions, and follow them. Every policy — cadence, agenda contents, closure conditions, day-of-week logic — lives in task descriptions, which the assistant maintains. Adding a recurring concern is creating a task with a description; it never requires schedule surgery.
- **The registry lives in the project description.** It lists each desk task (name, cadence, purpose) and summarises the conventions. Update it in the same session that creates, renames or retires any desk task, so any future session sees current truth without loading anything.

## Task anatomy

Every desk task:

- **Self-contained description.** A session with zero chat context must know exactly what to do from the description alone. Include the purpose, what to do when read, and any examples that disambiguate intent.
- **Stated closure conditions.** Each item the task raises says when it may be closed — "closed when the call actually happens", not "closed when mentioned".
- **Day-of-week and cadence logic in-description**, since the schedule carries none. A Monday task interprets "first engaged day of the week"; a Friday task interprets "Friday". If an item needs a different cadence from its task, give it its own task instead of nesting exceptions.
- **Length discipline.** Description short enough that a reader absorbs it in one pass. A description that grows past that is a second task waiting to happen.

## Lifecycle

- **Presentation is not closure.** Reading a desk task starts it, not finishes it: surface its items in the run message, then hold the task through the session as something pending action.
- **Tick on engagement, never on delivery.** Mark the task done only after Phil actually engages with the session — a reply, an answered check-in, or reporting the item handled. A run he doesn't see or respond to leaves the task open; it stays due (or overdue) and the next run presents it again, rolling over through the days until he engages.
- **Due or overdue, same procedure.** Age doesn't change the steps: an overdue desk task is read and presented exactly like one due today; it simply presses a little harder in the message.
- **Roll-forward on respawn.** Before ticking a repeating task whose items aren't all closed, copy the unclosed items into the description the respawned task will inherit. Ticking then respawning with the enriched description is the mechanism — do not rely on the task merely being "still due" for anything stateful.
- **Completion mid-session still gets ticked immediately.** Once engagement has happened, nothing sits done-but-unticked. Legacy Friday hooks retired when their item moved into a desk task are cleaned up in the same session — no double-nudging from two homes.

## Writes and verification

- **Log context in the same session** that produces it — unlock conditions, numbers Phil dictates, decisions made. Future sessions must not need to re-ask.
- **Verify stored values after every write.** Echoes can display localised or offset values; read the record back and confirm due dates, repeat intervals and description text landed as intended before reporting success.
- **Echo clearly.** When telling Phil what's stored, give stored-versus-displayed times explicitly (e.g. "due 2026-12-21T00:00+10:00, repeating every 7 days from completion") so a mislabelled display can't slip past unnoticed.

## Discretion and tone

- Desk tasks are never busy time, never obligations, and never surfaced outside their moment: absent from every output — not listed as commitments, not scheduled around, not counted as busy time, and never mentioned. Surface them only when their moment arrives or Phil asks directly.
- When a description is ambiguous, say so to Phil briefly rather than guessing; when his acknowledgement is unclear ("yeah, saw it" versus actually doing the thing), treat the closure condition as the arbiter.
- Changes to the desk's *shape* — new recurring tasks, retired cadences, registry structure — are proposed to Phil and executed on his nod, matching the housekeeping discipline of "propose, then dispose".
