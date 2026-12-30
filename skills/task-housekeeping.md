---
name: task-housekeeping
description: A periodic maintenance pass over Vikunja, separate from the daily check-in. Runs within the Friday check-in or when Phil asks. Inherits all conventions from the Tasks and Calendars skill.
---

# Skill: Task Housekeeping (weekly sweep)

Requires: /tasks-and-calendars — load it first.

A periodic maintenance pass over Vikunja, separate from the daily check-in. Runs when Phil asks, or as part of the Friday check-in. The task and calendar conventions govern everything below.

## Procedure

1. **Pull the full open-task list** across all projects.
2. **Stale check** — flag any task with no update in over a month. For each: propose tick off (done-but-unrecorded), retire (no longer relevant), or shrink (break into a smaller first action). Never silently delete anything.
3. **Waiting check** — for every `waiting` task, ask "is it still blocked?" Compare against the unlock condition recorded in the description. If the condition has cleared (e.g. Proton ships contact/calendar sync), propose unlabelling and pulling the task into active rotation.
4. **Avoided check** — for `evening-call`/avoidance tasks, review the micro-step: is the weekly call night happening? If steps were skipped repeatedly, propose a *smaller* step (drafting questions in chat instead of calling; a single phone number to research), not more pressure.
5. **Due-date reality check** — anything due in the next week gets highlighted; anything overdue gets surfaced without drama and either re-dated or re-scoped.
6. **Duplicate check** — look for tasks that overlap or supersede each other (e.g. Review Budget vs the March financial review) and propose merging. Before proposing any merge or fold, pull both tasks' parent/child relations (recipe in /mcp-todos) and confirm they are siblings — folding a parent into its child, or the reverse, absorbs the other's subtree and corrupts the tree.
7. **Label audit** — items that have sat unlabelled and inactive for a long time are candidates for `waiting` (with a recorded reason) or the side-quest drawer.
8. **Side-quest drawer** — confirm it still contains genuinely open, fun items (Phil likes keeping these available as breaks). Retire completed ones; it should never be empty.
9. **Report** — a compact summary of proposals for Phil to approve, then execute the approved changes.

## Tone and limits

- Housekeeping proposes, Phil disposes. Bulk edits only after approval.
- Never let the sweep become a guilt exercise: retiring things is a legitimate, praiseworthy outcome ("decided not to do it" is progress).
- Keep the whole pass short — if the report is longer than a screen, summarise harder, not softer.
