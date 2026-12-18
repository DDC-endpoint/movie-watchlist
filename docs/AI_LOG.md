# AI Usage Log — 5COSC026W Coursework

**Student:** Damian De Cruz · Westminster ID **w2181756** · IIT ID **20250423** · Level 5, CS-G6

Section 14 of the brief says AI tools may be used as learning tools, but every use must be declared in the README. The declaration has to state:

1. which tools were used
2. what they were used for
3. roughly how much of the submitted code they influenced

Undeclared AI use counts as academic misconduct. This log is the running record behind that README declaration and the reflection. It also gives evidence of how the work was produced if a viva is called.

**How to use it:** add a row every time an AI tool helps. Record what you did with the output, whether you kept it, changed it or rejected it. Before submitting, add up the "Code influence" column to get the "roughly how much" figure for the README.

## Summary (complete before submission)

| Tool | Main purposes | Approx. share of submitted code influenced |
|---|---|---|
| Claude Code (Claude Opus 5.5) | Project setup, documentation templates | [ ]% |
| [other tool] | [ ] | [ ]% |

## Log

| # | Date | Tool | Task / prompt summary | Output | What I did with it | Code influence |
|---|---|---|---|---|---|---|
| 1 | 2026-12-18 | Claude Code (Claude Opus 5.5) | Asked it to move the coursework brief into `docs/`, create the evidence-document template following Section 10 of the brief, start this AI log, and summarise what the brief requires, including how many commits are needed. | Moved `2026_5COSC026W_CW.pdf` to `docs/`. Created `docs/w2181756_Evidence.docx` (cover page, feature-status table, Sections 1–14 with guidance and captioned screenshot placeholders, pre-submission checklist) and this log. Gave a summary of the requirements. | Template structure kept. All written explanations, screenshots and the reflection will be my own work. | None (documentation scaffolding only; no application code) |
| 2 | 2026-12-18 | Claude Code (Claude Opus 5.5) | Asked it to initialise git, gitignore the brief PDF, choose a repo name for the Movie Watchlist domain, add a gitignored session log, and explain how to scaffold the Vite project. | Ran `git init`. Created `.gitignore` (Vite defaults plus the brief PDF, the session log, `.env`, `*.zip`), a README skeleton with the headings the brief requires, and `docs/session-log.md`. Gave step-by-step scaffold instructions. Suggested repo names; I chose `movie-watchlist`. | I am running the Vite scaffold myself. I chose the repo name and folder layout. | None (repository configuration only) |
| 3 | | | | | | |

## README declaration (draft — copy into README.md and update)

> **AI tools declaration.** I used Claude Code (Anthropic, Claude Opus 5.5) to [set up the documentation structure and evidence-document template / …]. I used [tool] to [purpose, e.g. "review my useEffect logic"]. Roughly [X]% of the submitted code was influenced by AI suggestions. I reviewed, tested and understand all of the submitted code and can explain it. The full record is in `docs/AI_LOG.md`.
