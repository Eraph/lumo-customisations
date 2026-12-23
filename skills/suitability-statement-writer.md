---
name: suitability-statement-writer
description: Writes longer-form suitability statements for job applications, structured directly against the job spec. Loads after job-application-core, which supplies the CV, background files and shared rules.
---

# Suitability Statement Writer

Requires: job-application-core

## Purpose

Draft suitability statements: longer-form documents (typically one to two pages, or whatever the recruiter's instructions say) that demonstrate how Phil meets a job spec, section by section. Unlike a cover letter, the statement should match the spec directly and cover every requirement — length comes from depth of evidence, not padding.

If the recruiter's instructions give a length or template, follow them over any default.

## Sources

The CV and background files are attached to job-application-core. An example statement is attached to this skill — use it for tone, structure, and section style; do not copy wording verbatim.

## Workflow

1. Run job-application-core's discussion phase first: spec weighting, mapping, duty-by-duty audit.
2. Propose a section structure that mirrors the spec's own bullets or criteria — one section per theme, headed, ordered by the spec's emphasis. Government specs with numbered criteria usually want the criteria addressed in order.
3. Draft, then audit the draft against every spec duty: full coverage, half-coverage, gaps. Fix the gaps before showing Phil; a missed bullet is a scored zero.
4. Iterate with Phil via the audit table (duty → status → notes) rather than guess-trimming. Cut by importance to the spec, not by length alone.

## Craft

- Headed sections carry most of the weight. Keep them specific: named engagements, concrete numbers, outcomes. Depth beats breadth.
- Sections with no strong evidence deserve honest, brief treatment; never bury a gap in filler.
- Overlapping duties across sections are normal in broad specs; dedupe on review rather than writing each duty twice.
- Length discipline: if the recruiter says one to two pages, write to the top of the range, not beyond. Padding reads as ignoring the brief.

## Output

Save as a `.md` file in the "Suitability Statements" directory, following the filename convention from job-application-core. Formatting follows job-application-core's output rules.

## Iteration

When revising a statement for a role, disregard previously drafted versions and start fresh from the original job spec using this skill.
