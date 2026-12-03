# AI Agent Guide — OCC Shift Calendar

This file explains the project for future AI agents or developers editing it.

## Project Purpose

This is a single-file Hebrew RTL web app for manually entering OCC shifts, opening individual shifts in Google Calendar event creation, and exporting all selected shifts as an `.ics` calendar file.

The app is for OCC shift entry only. Keep the guide and public/user-facing documentation generic unless a specific operational detail is technically required by the app itself.

The app is designed for a user who receives monthly shift schedules and wants to quickly mark shifts on a calendar grid, then import them into Google Calendar or another calendar app.

## Main Files

- `challenge-shifts.html` — the complete app. It contains HTML, CSS, JavaScript, and an embedded logo as a Data URL.
- `index.html` — deployable copy for static hosting. Keep it synchronized with `challenge-shifts.html` when editing the app.
- `README.md` — public-facing GitHub README.
- `AI_AGENT_GUIDE.md` — this file, for future AI/code agents.

There is no build system, package manager, backend, database, framework, or external dependency.

## Deployment

For GitHub Pages, copy or rename:

```text
challenge-shifts.html → index.html
```

Then publish from the repository root via GitHub Pages.

The logo is already embedded in the HTML as a `data:image/png;base64,...` URL, so no separate image file is required for deployment.

## Shift Types

The app currently supports exactly one shift per date.

| Internal Type | Hebrew Label | Time |
|---|---|---|
| `morning` | `בוקר` | 06:00–14:30 |
| `afternoon` | `צהריים` | 14:00–22:30 |
| `night` | `לילה` | 22:00–06:30 next day |
| `mid` | `אמצע` | 10:00–18:30 |

Important code locations:

- `CYCLE_SINGLE` controls the normal click cycle.
- `SHIFT_LABELS` controls Hebrew labels used in UI and ICS summaries.
- `INFO` controls icons and CSS classes for each shift type.
- `SHIFT_TIMES` controls actual event times for both Google Calendar links and ICS export.

When adding or renaming a shift type, update all four places.

## Click / Touch Behavior

Current behavior:

- Single click on an empty/regular day cycles:

```text
Empty → Morning → Afternoon → Night → Empty
```

- Single click on a `mid` shift clears it.
- Long press on an empty day creates a `mid` shift.
- Long press on any existing shift clears it.

Important code locations:

- `bindDayCell(cell, year, month, day)` wires mouse/touch events.
- `cycleSingle(cell, year, month, day)` handles normal clicks.
- `cycleLong(cell, year, month, day)` handles long press behavior.
- `setShift(cell, y, m, d, type)` writes the shift state and updates the UI.

In the selected-shift chips list, each chip is clickable and opens Google Calendar event creation for that specific shift. The inner `×` button deletes the shift and must call `stopPropagation()` so it does not open the link.

Important UX rule: the `×` delete button is absolutely positioned in the top-right corner of every chip. When deleting from the chips list, call `setShift(..., false)` so the grid scroll-lock does not move the chips list. The chips grid uses `auto-fill` rather than `auto-fit`, and `chipsMinHeight` keeps the list from collapsing while shifts remain selected. This lets the user repeatedly tap the same top-right `×` position to delete many shifts without the button sliding away under their finger, and prevents a disappearing lower row from exposing a Google Calendar link under the tap point.

Avoid reintroducing double-click unless explicitly requested. Double-click previously made normal shift entry feel slow because click handling had to wait to distinguish single vs. double click.

## State Model

The global array is:

```js
let shifts = [];
```

Each shift object has this shape:

```js
{
  year: 2026,
  month: 7,
  day: 21,
  dateKey: "2026-07-21",
  type: "night"
}
```

`dateKey` is used to avoid ambiguity when the displayed grid includes days from the previous or next month.

## Calendar Grid

The grid shows full weeks, not only the selected month.

This means:

- At the beginning of the selected month, days from the previous month may appear.
- At the end of the selected month, days from the next month may appear.
- Adjacent-month cells receive the `.out` CSS class and show a small month/year hint.

Important code locations:

- `renderGrid()` calculates the first visible Sunday and last visible Saturday.
- `shiftForDate(y, m, d)` finds the shift for an exact date.
- `dateKey(y, m, d)` creates stable keys such as `2026-07-21`.

## Preventing Layout Jumps

The list of selected shift chips appears above the calendar grid. When the list grows to multiple rows, it can push the calendar down and cause accidental clicks.

Current solution:

- The chip list is allowed to grow normally.
- `withGridScrollLock(fn)` remembers the calendar grid's screen position before updating chips.
- After updating chips, it adjusts `window.scrollBy()` so the grid stays visually in the same place.
- `withGridScrollLock(fn)` dynamically adds only the small amount of temporary body padding needed if the user is near the bottom of the page and the browser has no room to scroll-compensate.
- `withGridScrollLock(fn)` corrects scroll immediately and again after layout/paint via `requestAnimationFrame`/short timeout because chip wrapping may settle one frame later on mobile browsers.

Important code location:

- `withGridScrollLock(fn)`
- `setShift(...)` calls `withGridScrollLock(renderChips)`

Do not replace this with fixed-height chip scrolling unless requested. The current solution keeps all selected shifts visible while avoiding accidental grid jumps.

## ICS Import

The app can import shifts from ICS data without adding a backend or dependencies.

Supported user inputs:

- A local `.ics` file via `FileReader` — primary/recommended.
- Pasted ICS text.
- A runtime-only ICS link from the user — best effort only because CORS commonly blocks static browser apps.

Privacy/security rules:

- Never hardcode a personal ICS link.
- Never save the ICS link to `localStorage`, `sessionStorage`, cookies, IndexedDB, README examples, or app code.
- Do not add a backend, proxy, tracking, or external parser dependency.

CORS limitation:

- Direct `fetch(url)` from a static page works only when the ICS provider allows browser CORS.
- Calendar providers may work in Google Calendar because Google imports server-to-server; that does not imply browser `fetch` will work.
- If CORS/network access fails, show a clear Hebrew error and use local-file or pasted-text import as the fallback.

Important code locations:

- `showImportPanel()` opens the import UI. Keep file upload / pasted text as the primary UX and URL import as a secondary best-effort option.
- `resetImportInputs()` clears file/text/link controls whenever starting/collapsing import so choosing the same `.ics` file again still fires the file input `change` event.
- `importFromIcsUrl()` fetches a user-entered link for the current runtime only.
- `importFromIcsFile(file)` reads a local `.ics` file.
- `importFromPastedIcs()` imports pasted ICS content.
- `unfoldIcsLines(text)` handles folded ICS lines.
- `parseIcsProperty(line)` parses `NAME;PARAM=VALUE:content` lines.
- `parseIcsEvents(text)` extracts `VEVENT` blocks.
- `parseIcsDateTime(prop)` supports UTC `Z`, floating local values, and `TZID=Asia/Jerusalem`.
- `shiftTypeFromSummary(summary)` maps the trailing Hebrew `SUMMARY` category to a standard shift type.
- `matchShiftTypeFromTimes(start, end)` independently maps source wall-clock times. Automatic import is allowed only when the name-derived and time-derived types match.
- `shiftFromIcsEvent(event)` converts one event to the app state shape.
- `syncSelectionFromPickerNow()` reads the currently centered month/year picker values immediately before import; call it before filtering imported events.
- `visibleRangeForMonth(year, month)` mirrors `renderGrid()` by including the Sunday-through-Saturday weeks that overlap the selected month.
- `importIcsText(text, sourceLabel)` performs batch import for that visible range only, applies one-shift-per-date overwrite behavior, updates `shifts`, renders the same grid/chips, and reports skipped/overwritten/out-of-range events.
- `setShiftByDate(y, m, d, type)` is the state-only helper shared by manual editing and batch import.


Import UX rule:

- After a successful import, call `collapseImportPanel()` so file/text/link controls are hidden again. The top month picker and the two main start buttons remain available.
- If the user clicks a main start button while shifts already exist, ask for confirmation before clearing the current board.

Mapping rule:

- Derive standard-shift candidates independently from the trailing Hebrew name in `SUMMARY` (`בוקר`, `צהריים`, `לילה`, `אמצע`) and from exact `SHIFT_TIMES`. Import automatically only when both identify the same type.
- Collect all name/time disagreements for the visible range and resolve them in one batch popup. Each row must show source date, source name, source hours, and the shift implied by the hours. Choice buttons must display the actual resulting shift names (not generic “choose by name/time”) plus `לא לשבץ`.
- Resolve the mismatch batch before opening any detailed `שונות` modal. Queue both source events named `שונות` and mismatch rows that the user reclassifies as `שונות`; after mismatch confirmation, process that queue in original source-event order. Cancelling the mismatch batch must stop the import before the special queue starts.
- If either the source name or source hours do not identify a standard shift, show all four standard shift choices plus `שונות` and `לא לשבץ` for that row. Choosing `שונות` must continue into the detailed custom-shift modal with the source date fixed and source hours prefilled when available.
- In the batch mismatch modal, `לא לשבץ` skips only that row while `ביטול הייבוא` aborts the whole in-progress import before any collected event is committed to `shifts`. The dedicated `שונות` modal must not show a cancel-import button; it offers save or `לא לשבץ` only.
- Handle `SUMMARY` category `שונות` before standard matching so it always opens the dedicated special-shift flow, even if its hours equal a standard shift.
- Import only events whose start date is inside the selected month's visible calendar range: the month plus any leading/trailing days needed to complete the first/last week. Feeds may contain multiple months and those must not all be imported together.
- Night shift starts on the event start date and must end the next calendar day.
- All-day/missing/unsupported `DTSTART`, unsupported source `שונות` times, and out-of-visible-range events are skipped with a user-facing count. Unknown standard names/hours are user-resolvable through the all-types mismatch choices rather than silently skipped.


Custom/special shifts:

- `custom` shift objects represent imported/manual special workdays such as OTipo `SUMMARY` category `שונות`. They keep the same one-shift-per-date model but add `label`, `start`, `end`, `nextDay`, `usePrefix`, and optional `notes`.
- `eventDataForShift(...)` must support both fixed `SHIFT_TIMES` shifts and custom shifts. Custom event titles are either `✈️🗺️ FOO - <label>` or the raw custom label when `usePrefix === false`.
- Google Calendar links include `details=` only when notes exist; ICS export emits `DESCRIPTION` only when notes exist.
- `openCustomModal(...)` is used for both imported `שונות` events and manual `+` entry. For imported `שונות`, emphasize the source date/time, default to `הדרכות`, and expose one dedicated `לא לשבץ` action (do not duplicate it inside the category select). For `אחר`, show the custom-name field and prefix checkbox.
- The `crew-scheduling` custom preset uses the label `💼🧑‍✈️Crew Scheduling` and `usePrefix:false`. Selecting it sets hours to `09:00–17:30`; reopening for editing preserves saved hours.
- Manual `+` entry supports regular shifts with date+notes only, and `שונות` with the same custom fields but no `לא לשבץ` option. Manual custom hours default to `09:00–17:00`.
- A long press on a selected-shift chip calls `editShift(...)`. Regular shifts expose notes only; custom shifts expose category/name/hours/prefix/notes. Editing must keep the original date fixed and suppress the Google Calendar click that would normally follow the press.
- `defaultPickerDate(...)` selects the current month normally, but defaults to the following month during the current month's final seven calendar days. Keep the year rollover behavior for late December.

## ICS Export

`doExport()` creates the calendar file locally in the browser.

Current ICS details:

- Event summary format:

```text
✈️🗺️ FOO - בוקר
✈️🗺️ FOO - צהריים
✈️🗺️ FOO - לילה
✈️🗺️ FOO - אמצע
```

- Times are exported in UTC `Z` format via `Date(...).toISOString()`.
- Location is exported as:

```text
[configured event location]
```

This intentionally matches the user's preferred Google Calendar export style. Do not add `GEO`, `URL`, or map fields unless explicitly requested; `DESCRIPTION` is used only for user-entered notes on manual/special shifts.

Important code locations:

- `doExport()`
- `SHIFT_TIMES`
- `eventDataForShift(...)`
- `fmtZ(...)`
- `esc(...)`

## Google Calendar Links

Each selected shift card in the chips list opens a Google Calendar event creation URL:

```text
https://calendar.google.com/calendar/render?action=TEMPLATE&text=<TITLE>&dates=<START>/<END>&location=<LOCATION>&ctz=Asia/Jerusalem&details=<NOTES>
```

Important code locations:

- `eventDataForShift(...)` builds shared event metadata.
- `googleCalendarUrlForShift(...)` builds the URL.
- `renderChips()` attaches the click/keyboard handlers to each chip.
- `.chip-del` is the inner delete button; deleting must not open Google Calendar.

## UI / Styling Notes

The app is Hebrew RTL:

```html
<html lang="he" dir="rtl">
```

Main styling uses CSS custom properties for dark/light mode.

Relevant CSS classes:

- `.chips` — selected shifts list.
- `.chip.*` — selected shift chips.
- `.chip-del` — delete button inside a selected shift chip.
- `.day-grid` — calendar grid.
- `.dc` — day cell.
- `.dc.out` — day from adjacent month.
- `.dc.sm`, `.dc.se`, `.dc.sn`, `.dc.sx` — morning/afternoon/night/mid colors.

## Safe Editing Checklist

After editing:

1. Open `challenge-shifts.html` in a browser.
2. Click `פתיחת לוח להזנת משמרות`.
3. Test normal click cycle:

```text
Empty → Morning → Afternoon → Night → Empty
```

4. Test long press:

```text
Empty → Mid
Existing shift → Empty
```

5. Add many shifts and verify the grid does not jump unexpectedly.
6. Test ICS import with local sample content/file:
   - Morning `06:00–14:30`.
   - Afternoon `14:00–22:30`.
   - Night `22:00–06:30` next day.
   - Mid `10:00–18:30`.
   - At least one UTC `Z` event and one floating/local event.
   - Confirm skipped/overwrite counts when applicable.
7. Test failed URL import and verify the Hebrew CORS/network fallback message points to pasted text or local file import.
8. Click a selected-shift chip and verify the Google Calendar URL includes `text`, `dates`, `location`, and `ctz` — no `details` parameter.
9. Click the `×` inside a selected-shift chip and verify it deletes the shift without opening Google Calendar.
10. Export ICS and check:
   - Summary format is correct.
   - Night shift ends the next day.
   - Times have `Z` suffix.
   - Location is correct.

## Known Design Decisions

- Single-file app for easy sharing and GitHub Pages hosting.
- No automatic OCR/AI recognition.
- No fixed external API calls; the only network import path is a secondary user-provided runtime ICS link, with local file/paste as the primary path and fallback for CORS failures.
- No localStorage persistence currently; refreshing clears selected shifts and any entered ICS link.
- The app is optimized for fast manual entry rather than complex scheduling logic.
