# Agent Instructions — challenge-shifts

## Project type

This is a small, single-file Hebrew RTL web app for manually entering work shifts and exporting/creating calendar events.

Main files:

- `challenge-shifts.html` — primary app source: HTML, CSS, JavaScript, embedded assets.
- `index.html` — deployable copy for static hosting/GitHub Pages. Keep it in sync with `challenge-shifts.html` when changing the app.
- `README.md` — public-facing documentation. Keep generic and avoid unnecessary private/operational identifiers.
- `AI_AGENT_GUIDE.md` — detailed implementation guide for future agents. Read it before non-trivial edits.

There is no backend, package manager, build system, framework, database, login, or server dependency.

## Before editing

1. Read `AI_AGENT_GUIDE.md`.
2. Inspect the relevant code region in `challenge-shifts.html` and, if present, compare with `index.html`.
3. Preserve the existing Hebrew RTL UX unless explicitly asked to redesign it.
4. Do not add external APIs, tracking, server calls, cloud storage, or secrets.

## Shift/calendar rules

- One shift per date.
- Supported shift types:
  - `morning` — בוקר — 06:00–14:30
  - `afternoon` — צהריים — 14:00–22:30
  - `night` — לילה — 22:00–06:30 next day
  - `mid` — אמצע — 10:00–18:30
- Normal click cycle: Empty → Morning → Afternoon → Night → Empty.
- Long press on empty day sets `mid`.
- Long press on existing shift clears it.
- Avoid reintroducing double-click behavior unless explicitly requested; it previously made normal entry feel slow.

## Editing rules

- Keep app behavior data-driven from shared helpers/constants where possible.
- If editing shift labels/times, update every relevant constant and both calendar link + ICS export logic.
- If changing the primary app file, keep `index.html` synchronized for deployment unless the user asks otherwise.
- Keep public documentation generic; do not add unnecessary company, location, or personal details.
- Prefer small, targeted changes over rewrites.

## Verification checklist

After changes, verify with real execution:

1. Open the local HTML in a browser.
2. Confirm no console errors on load.
3. Test at least one normal click shift cycle.
4. Test `mid` via long press if touch/long-press behavior was touched.
5. Test selected-shift card click opens the expected Google Calendar URL.
6. Test the inner `×` delete button does not open Google Calendar.
7. If ICS/export logic changed, capture/download the generated ICS and inspect event times, titles, location, and overnight behavior.

## Multi-agent orchestration workflow

The preferred workflow for this project is one main chat acting as an orchestrator that can spawn multiple parallel agents and then cross-check their work.

When the user asks for a meaningful change, review, or bug hunt, use this pattern:

1. Orchestrator clarifies the goal only if needed.
2. Spawn 2–3 focused agents in parallel:
   - UI/RTL agent: visual layout, Hebrew copy, mobile behavior.
   - Calendar/export agent: date math, Google Calendar links, ICS generation.
   - QA/regression agent: browser verification, console errors, edge cases.
3. Each agent should return:
   - what it inspected;
   - findings with file/line or function references when possible;
   - proposed changes or verification evidence;
   - uncertainty/blockers.
4. The orchestrator compares the outputs, resolves conflicts, and decides what to change.
5. After edits, run a separate verification pass rather than trusting the editing agent.
6. Final response should separate:
   - changes made;
   - what was actually tested;
   - remaining risks or next steps.

Use subagents for bounded parallel analysis. Use full independent Hermes processes with `hermes -w` only for long-running or highly isolated work. The repository's `main` branch must stay clean; every change should be made on a separate branch from `main`.
