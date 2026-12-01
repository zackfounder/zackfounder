# Locker

A student-side replacement for ManageBac. One HTML file, no build step, no backend. Your data stays in your browser.

Open `index.html` in a browser, or host the `locker/` folder on any static host (Netlify, Vercel, GitHub Pages).

## What it does

- **Today**: overdue, due today, next 7 days, next class, week load, grades, focus timer.
- **Quick add**: type `sci lab report fri` and it picks the class, the date and the type. Works with `tomorrow`, `next tue`, `in 3 days`, `12/12`, `dec 20`, `@class`, `#test`.
- **Tasks**: steps, time estimates, notes, scores, undo on delete and complete.
- **Calendar**: month view with tasks and events. Import a `.ics` file.
- **Classes**: MYP criteria A to D, IB 1 to 7, or percent. Grade estimate, trend, target calculator ("what do I need next").
- **Timetable**: weekly grid, editable periods, feeds the "next class" card.
- **Journal**: service, creativity, activity and project entries with hours and the seven learning outcomes.
- **Command menu**: Ctrl/Cmd+K. Press `n` to jump to quick add.
- **Backup**: download, copy or restore a JSON backup from Settings.

## Getting data out of ManageBac

ManageBac has no student API, and a browser app cannot log in to it for you. The supported route is the calendar feed it already publishes:

1. ManageBac, Calendar, copy the iCal / subscribe link.
2. Open the link in a browser (change `webcal://` to `https://`) so it downloads a `.ics` file.
3. Locker, Settings, Import .ics. Duplicates are skipped on re-import.

Grades are not in that feed. Enter scores yourself, or later add a small server that signs in with your credentials and scrapes them (not included).

## Grade maths

- **MYP**: average of each criterion across all graded tasks, summed, scaled to 32, mapped with the standard boundaries (1-5 = 1, 6-9 = 2, 10-14 = 3, 15-18 = 4, 19-23 = 5, 24-27 = 6, 28-32 = 7). Nothing is rounded up early, so it errs low. Your teacher decides the real level.
- **IB 1 to 7**: weighted mean, rounded.
- **Percent**: weighted mean, mapped with the lower bounds in Settings.

## Limits worth knowing

- Data lives in one browser on one device. There is no sync yet. Back up from Settings.
- Not a school system of record. Teachers still post work and grades in ManageBac.
