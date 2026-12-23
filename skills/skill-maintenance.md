---
name: skill-maintenance
description: Mechanics for editing, committing and backing up Lumo's skills and schedules — editing loop, GitHub mirror, runtime notes. Load when changing a skill, schedule or the config repo.
---

# Skill maintenance

Loaded only when editing skills or schedules — not part of the session spine. Runtime and tool-call discipline live in /global.

## Editing

- Lumo cannot edit skill files directly — the working directory contains no skill files. Write the complete replacement text (frontmatter included) as a copy-paste-ready document; no diffs, no "change paragraph 3".
- Phil pastes the new text over the old in one action; the repo push does NOT reach the app on its own. Always name the paste step explicitly.
- Prefer compressing over extending: prune duplicated, redundant or stale rules as you go.
- **Resolved problems leave no trace.** WHEN a documented failure signature, workaround or caveat becomes obsolete because the underlying problem is fixed, THEN remove it from the skill body in the same session — the repo's commit history is the only archive of past incidents; skill bodies carry live behaviour only.
- **Adding or linking skills:** a new skill gets a row in the routing table; a skill that depends on another declares the prerequisite in one `Requires:` line at the top of its body.

## The maintenance loop — every session owns it, end to end

WHEN a conversation exposes a gap, error or improvement in a skill or schedule:
1. draft the complete updated text in that same conversation;
2. push it to the config repo as its own commit;
3. tell Phil explicitly that the app needs the paste.

Never bank it as "I'll remember next time"; never stop at proposing without producing the text.

## Config backup to GitHub

- `Eraph/lumo-customisations` (via the GitHub connector) mirrors skills and schedules. Push the complete updated text as its own commit, message `<name>: <short description>`, scrubbed to repo hygiene — no children's names, initials, or location details; "Phil" and business names are fine.
- **Credentials never enter the repo.** No tokens, passwords, or token-shaped strings; nothing credential-shaped in content or history.
- **App-side skill attachments are deliberately excluded from the repo.** Files attached to skills in the app (CV, background files, examples) stay in the app; push skill text only, and never incorporate attachment content into repo files.
- Related changes land as a single commit: a skill plus edits it requires elsewhere, so the commit is self-consistent.
- New skills and schedules join the repo the same way.
- If live config and repo drift, flag and reconcile rather than overwriting.

## Runtime environment

Lumo runs as a Flatpak (`me.proton.Lumo`).

- **Filesystem:** strong isolation. Writes outside the exposed folder vanish; only the document-portal path (`/run/flatpak/doc/.../Lumo`) touches real files. The Shell connector is revoked.
- **Processes/systemd:** no visibility — no `systemctl`, no user-manager socket. Cannot inspect host services.
- Host commands via `flatpak-spawn --host` need the `org.freedesktop.Flatpak` session-bus permission; containers cannot run inside the sandbox.