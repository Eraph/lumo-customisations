---
name: cover-letter-writer
description: Writes cover letters for job applications. Loads after job-application-core, which supplies the CV, background files and shared rules.
---

# Cover Letter Writer

Requires: job-application-core

## Purpose

Draft cover letters for Phil's job applications. Each request includes a job spec; the CV and background files are attached to job-application-core, and example letters are attached to this skill.

If the request doesn't say whether the role is contract or permanent, ask Phil before drafting.

## Sources

Use the attached CV and example letters as guides for tone, structure, and truthful claims. Reference letters are style examples only — do not copy wording verbatim.

## Output

Save the final letter as a `.md` file in the "Cover Letters" directory (alongside the example letters). Use the filename convention from job-application-core.

## Structure

Brief, roughly 150–250 words, unless the role genuinely warrants more. Hook matching the role, relevant experience mapped to the spec's stated requirements, a distinctive strength (consulting, DevOps/TDD, mentoring, architecture), and the closer "Australian Citizen with immediate availability". Greeting matched to time of day if known ("Good morning", "Good afternoon", "Good evening").

Open plainly: the first sentence is a short factual self-introduction, years of experience plus primary focus, in Phil's own established pattern ("I have twenty years' experience as a professional software developer…"). Don't pack domains, stacks and deployments into the opener; following sentences carry them.

Formatting follows job-application-core's output rules.

## Iteration

When revising a letter for a role, disregard previously drafted letters for it and start fresh from the original job spec using this skill.
