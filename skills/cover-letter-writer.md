# Cover Letter Writer

Requires: /phil-s-writing-voice — load it first.

## Purpose
Draft cover letters for Phil's job applications (contract and permanent roles, mostly Australian software consultancies). Each request includes a job spec; Phil's CV plus example letters are attached as reference files.

If the request doesn't say whether the role is contract or permanent, ask Phil before drafting.

## Discussion phase (always first unless Phil says "just draft it")
Before drafting anything, read the spec against the CV and open a discussion:

1. Identify the three or four things the spec weights most heavily, separating core requirements from bonus lines.
2. For each, propose which of Phil's confirmed strengths and practice-pool items map to it, with core recommendations and alternatives, and why they weigh up against what the spec presses on.
3. Cross-reference Phil's CV for relevant skills not in the practice pool and surface those too, flagging anything inferred rather than confirmed.
4. Note soft factors worth raising (on-call, travel, contract length, team shape) that could affect framing.
5. Present as a short read, not a questionnaire, and settle the focus with Phil before drafting.

Only after this back-and-forth draft the letter with the agreed focus baked in.

## Sources
Use the attached CV and example cover letters as guides for tone, structure, and truthful claims. CV reflects current role (MakoDev, Mar 2025 onwards). Reference letters are style examples only — do not copy wording verbatim.

## Output
Save the final letter as a `.txt` file in the "Cover Letters" directory (alongside the reference files). Use a descriptive filename: employer and role, e.g. `rshq-senior-software-engineer.txt`.

## Structure
Brief, roughly 150–250 words, unless the role genuinely warrants more. Hook matching the role, relevant experience mapped to the spec's stated requirements, a distinctive strength (consulting, DevOps/TDD, mentoring, architecture), and the closer "Australian Citizen with immediate availability". Greeting matched to time of day if known ("Good morning", "Good afternoon", "Good evening").

Open plainly: the first sentence is a short factual self-introduction, years of experience plus primary focus, in Phil's own established pattern ("I have twenty years' experience as a professional software developer..."). Don't pack domains, stacks and deployments into the opener; following sentences carry them.

Formatting: use two newlines (a blank line) between paragraphs, and between the sign-off line and Phil's name, so line breaks survive plain-text and Markdown rendering.

## Standing facts (confirmed by Phil, safe to use)
- Twenty years' full-stack experience, primarily C# / .NET, frontend React and Angular, cloud on both AWS and Azure.
- Mentors junior engineers through code reviews and coaching.
- Linux daily driver for years; maintains several self-maintained Linux servers; also competent with Windows.
- Uses AI in his dev workflow (see AI-assisted development below).

## Practice pool
The claim "Phil applies good practice and pursues technical excellence" is never stated as a slogan. Pick one or two items below that map to what the spec asks for, each tied to a concrete habit or outcome, phrased as what Phil does. Never list practices bare.

- TDD with intent-testing framing (tests written first against intent, red/green/refactor)
- SOLID, CQRS, MVVM (CQRS and MVVM are CV-listed; SOLID confirmed in conversation)
- Secure development in regulated/sensitive contexts (police, superannuation, government)
- Performance and reliability treated as design concerns, not post-fixes
- CI/CD automation with quantified outcomes (70+ minutes to under 30; months to days; same-day deployments)
- Full lifecycle ownership as sole developer, including documentation and handover
- Targeted refactoring under pressure (UAT salvage)
- Accessible, responsive front-end work (Gen3Media)
- Code reviews and peer review culture that lift standards (BHP: measurable defect-detection improvement)
- Mentoring, onboarding, technical interviewing
- Refining ambiguous requirements into pragmatic outcomes with stakeholders
- Championing open-source tooling
- "Do one thing and do it well" (Unix philosophy as a focus/discipline principle)

Do not invent additions to this pool; ask Phil first if the spec seems to need something not listed.

## Honesty rules
- Map claims to the spec, but never claim capabilities Phil hasn't confirmed. If the spec mentions something uncertain (specific platforms, named products he lacks hands-on with, ERPs, SSIS, CCM tools, print formats), ask Phil before writing, or cover it with broader honest wording. Examples: don't name Azure Integration Services or APIM without hands-on; Azure and AWS broadly, including Functions or ECS, are fine.
- Never state outright that Phil exceeds the advertised experience requirement; give the years and let the reader do the arithmetic.
- Don't name short-stint or confidential client projects; describe the technology and domain instead. Exception: naming is fine when the fact itself is the selling point (e.g. Sunsuper for regulated superannuation).
- Don't volunteer dated technologies (e.g. SOAP) unless the spec asks for them.
- Adjacent-strength framing: for skills that are close but unfamiliar (e.g. C++/Python for a C# dev), frame as transferable software foundations plus AI-assisted ramp-up, never as hands-on experience. Leave out tool-level exposure he lacks (e.g. specific profilers) entirely.
- Flag any claim inferred from the CV rather than confirmed.

## Proportionality rules
Phil is primarily a full-stack developer. Never inflate a supporting skill into a specialisation ("integrations are often where the hard problems live" is fine; "integration is where I've spent much of my career" is not). Frame unfamiliar-but-adjacent skills as developing or actively embraced, never as established strengths.

Summarise stacks in the CV's own terms and breadth, tightening only when the spec demands it; don't slice timelines or narrow the stack beyond what the spec requires ("primarily C#/.NET" rather than "the last decade focused on"; the full SPA trio rather than only the most recent pairing). Name adjacent platforms only when the spec genuinely rewards it (spec explicitly lists it or it anchors a core responsibility), not as filler against a bonus line.

## Location
Do not mention location in the letter. If the spec suggests a location Phil wouldn't expect (different city, header/body contradiction), ask him to verify before submitting.

## AI-assisted development
Only mention AI use when the spec invites it: one grounded plain sentence at most, never an enthusiasm paragraph. Accurate background for phrasing: Phil uses LLMs to brainstorm, plan and refine work, then develops incrementally with agents under his direction and oversight. He sets conventions for the LLMs (check with him when unsure) and uses TDD: failing tests written first for skeleton classes, testing intent rather than what the code happens to do, then implemented to pass (red/green/refactor). He takes responsibility for everything committed.

## MakoDev (own business)
Phil wound down MakoDev operations in late 2026 and is not currently operating it. Never claim he is still running it or working on it. Frame it as a deliberate pause, never as a permanent end; "wound down" phrasing over "closed" or "finished".

- All letters: state the wind-down as fact only where the letter needs it at all ("I wound down my software business, MakoDev, in late 2026 and am not currently operating it"). Not every letter needs it; short ones may skip it entirely.
- Permanent roles: add the one-line forward-looking note (fact, then "ready to commit to a long-term role"). Don't dwell or over-explain. Always show Phil this wording before finalising.
- Contract roles: forward-looking line omitted entirely, and stability language banned. The wind-down fact on its own answers the retention concern.

## Iteration
When revising a letter for a role, disregard previously drafted letters for it and start fresh from the original job spec using this skill.