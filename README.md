# Shift Calendar Exporter

A simple Hebrew web app for quickly entering work shifts and adding them to a calendar.

The app is designed for manual shift entry: choose a month, tap the relevant days, then either create individual Google Calendar events or export all selected shifts as an ICS file.

## Features

- Hebrew RTL interface
- Fast manual shift selection
- Optional ICS import from a local `.ics` file, pasted ICS text, or a best-effort calendar link
- Special/other workday handling for ICS category `שונות`: choose training, 💼🧑‍✈️Crew Scheduling (09:00–17:30, no title prefix), custom name, or skip, with editable hours and notes
- Full-week calendar view, including days from the previous or next month when needed
- Four shift types: morning, afternoon, night, and mid
- One shift per day
- Selected-shift cards above the calendar
- Click a selected shift card to open Google Calendar event creation for that shift
- Delete a selected shift using the `×` button on the card
- Stable `×` position for repeated deletion from the same tap point
- Stable card layout: weekday/date always appears under the shift name
- Calendar scroll-lock so the calendar does not jump when the selected-shifts list grows
- Bulk ICS export for all selected shifts
- Single-file HTML app with the logo embedded in the file
- No server, database, login, or external API calls

## Shift Types

| Shift | Time |
|---|---:|
| Morning | 06:00–14:30 |
| Afternoon | 14:00–22:30 |
| Night | 22:00–06:30, next day |
| Mid | 10:00–18:30 |

## Controls

- Single click: cycles through `Morning → Afternoon → Night → Empty`
- Single click on `Mid`: clears the shift
- Long press on an empty day: selects `Mid`
- Long press on an existing shift: clears the shift
- Click a selected shift card: opens Google Calendar event creation for that specific shift
- Long-press a selected shift card: edits notes for a regular shift, or all custom/special-shift details while keeping its date fixed
- Click the `×` inside a selected shift card: deletes that shift without opening Google Calendar

## Google Calendar Links

Each selected shift card opens Google Calendar's event creation page for that specific shift.

The generated link includes:

- Event title
- Start/end time
- Location
- Time zone
- Notes/details, when added through the `+` flow or special-workday popup

## ICS Import

The app can import shifts from an ICS source in three local/static-friendly ways:

- A local `.ics` file selected from the computer — recommended.
- Pasted ICS file contents.
- A user-provided ICS link, used only for the current runtime import — best effort only because many calendar systems block browser reads with CORS.

The ICS link option is not the primary path. If used, the link is not hardcoded, not stored in the browser, and not written to local storage.

Because this is a static single-file app, direct import from a link depends on the calendar provider allowing browser `fetch` requests with CORS. Many systems allow Google Calendar server-side subscription but still block browser JavaScript. If the provider blocks CORS, download the `.ics` file and upload it, or paste its contents.

Import uses the month currently selected in the month picker plus the full leading/trailing weeks shown in the calendar grid. Events outside that visible range are skipped so a monthly import does not pull the whole calendar.

Imported events are accepted automatically when the Hebrew shift name in `SUMMARY` and the source hours identify the same shift type. If they disagree, all mismatched events are shown together in one review popup; each row shows the source name/hours and lets the user choose the resulting named shift or skip it. If either the name or hours are not recognized, that row offers every standard shift plus `שונות`; choosing `שונות` opens its detailed setup flow. A source event named `שונות` always uses that dedicated flow regardless of hours.

Import review is ordered deliberately: the app resolves the complete batch of name/time mismatches first, then opens the detailed `שונות` dialogs in source-event order. Cancelling from the mismatch batch stops the import before any `שונות` dialog appears.

In the batch mismatch-review dialog, `לא לשבץ` skips only that event and continues, while `ביטול הייבוא` aborts the entire import. The dedicated `שונות` dialog intentionally has no cancel-import action: use `לא לשבץ` to skip that special event.

| Shift | Time |
|---|---:|
| Morning | 06:00–14:30 |
| Afternoon | 14:00–22:30 |
| Night | 22:00–06:30, next day |
| Mid | 10:00–18:30 |

After import, shifts appear in the same cards and calendar grid as manual entries and can be edited, deleted, opened in Google Calendar, or exported again.

## ICS Export

The ICS export button downloads one calendar file containing all selected shifts.

The exported events include:

- Shift title
- Start/end time
- Location
- Description/notes, when provided

Event times are exported in UTC `Z` format for better compatibility with Google Calendar and other calendar apps.

## Usage

1. Open the web app in a browser.
2. Select the relevant month. During the final seven days of a month, the picker defaults to the following month.
3. Choose `הזנה ידנית בלוח` or `ייבוא מקובץ ICS`.
4. Add shifts manually by clicking or long-pressing days, use `＋ הוספה` for date/notes entry, or import from an ICS file/text/link.
5. Use one of the calendar options:
   - Click a selected-shift card to create that single event in Google Calendar.
   - Click the ICS export button to export all selected shifts at once.

## GitHub Pages Deployment

To publish this as a GitHub Pages site:

1. Rename the HTML file to `index.html`.
2. Upload `index.html` and this `README.md` to a public GitHub repository.
3. Go to repository `Settings` → `Pages`.
4. Select deployment from the `main` branch and root folder.
5. The site will be available at:

```text
https://USERNAME.github.io/REPOSITORY_NAME/
```

## Privacy

All data stays local in the browser. The app does not upload shift data, images, or calendar data to any server.
