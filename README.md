# lumo-customisations
Skills, schedules and guides for getting the most out of Proton's Lumo Assistant.

These are intended for my own use, but I'm sharing them publicly as I believe they could be a useful reference for others.

To generate these skills and schedules, I've been talking with Lumo about what I want from them and having it generate the content. They are revised fairly regularly as opportunities for improvements are found.

## Lumo Settings

### How should Lumo behave?

Start with this line:

> Load the /global skill before doing anything else.

Add whatever personal customisations you want after that.

## Schedules

### [Daily Assistant](schedules/daily-assistant.md)

Triggers every morning, configured for 6:45am and behaves like an assistant to plan my day and keep me in check.

## Skills

### [Global](skills/global.md)

`/global`

A set of skills and conventions common to all chats with Lumo, including:

- A skill-routing table saying which skill handles what
- Working with MCP tools
- Understanding my runtime environment
- How skill availability works
- How to edit and backup skills

### [Time](skills/time.md)

`/time`

Grounding the current clock from a public web endpoint, and converting UTC to Brisbane time with explicit rollover rules.

### [Cover Letter Writer](skills/cover-letter-writer.md)

`/cover-letter-writer`

Skills to help write cover letters for when I'm applying for jobs. Consults my CV and some other cover letter examples to ensure accuracy and consistency.

### [Phil's Writing Voice](skills/phil-s-writing-voice.md)

`/phil-s-writing-voice`

A skill that helps to approximate my own writing style, and to avoid LLM giveaways.

### [Tasks and Calendars](skills/tasks-and-calendars.md)

`/tasks-and-calendars`

Skills for working with my tasks (Vikunja for personal/family, Kaneo for work) and calendars (Nextcloud), including conventions of what belongs where and treating the task list as a tree rather than a flat list.

### [Task Housekeeping](skills/task-housekeeping.md)

`/task-housekeeping`

Skills for tidying up tasks, flagging stale items, and so on.

### [Lumo Desk](skills/lumo-desk.md)

`/lumo-desk`

Rules for the Vikunja 'Lumo' project of assistant-facing meta-tasks that drive the scheduled Daily Assistant runs.

### Connector mechanics skills

- [mcp-todos](skills/mcp-todos.md) — `mcp-todos`: Vikunja connector mechanics
- [mcp-cloud](skills/mcp-cloud.md) — `mcp-cloud`: Nextcloud connector mechanics
- [mcp-github](skills/mcp-github.md) — `mcp-github`: GitHub connector mechanics
- [mcp-makodev-projects](skills/mcp-makodev-projects.md) — `mcp-makodev-projects`: Kaneo connector mechanics

## Connectors

### Running MCP Connectors Locally with Podman from Flatpak Lumo

1. Ensure Lumo can execute `flatpak-spawn`
  - With Flatseal, add `org.freedesktop.Flatpak` to _Talks_ under the _Session Bus_ section
  - Or from shell: `flatpak override --user --talk-name=org.freedesktop.Flatpak me.proton.Lumo`
  - Restart Lumo for the changes to take effect
2. Add the MCP Server in Lumo
  - **Transport:** Local (command)
  - **Command:** flatpak-spawn
  - **Args:**
    - podman
    - run
    - -i
    - --rm
    - docker.io/<container-id>:latest

### Active Connectors

#### Todos

Connected to the MCP server on my self-hosted Vikunja instance

#### GitHub

Connected to the MCP server on this repo only

#### Cloud

Connected to the MCP server on my self-hosted Nextcloud instance for calendars

#### MakoDev Projects

Connected to the MCP server on my self-hosted Kaneo instance

### Retired Connectors

#### Time

> Superseded by the [time](skills/time.md) skill which queries an HTTP endpoint instead

Container image: `theo01/mcp-time`

Provided Lumo with tools to get the current time, convert time zones, and add/subtract timespans. This was added to negate the need for the shell connector, and can safely be configured to allow every tool to be called without approval.