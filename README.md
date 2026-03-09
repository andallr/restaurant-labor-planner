# 🍽️ Restaurant Labor Planner

A single-file HTML app for restaurant managers to plan weekly staffing and track labor cost % against a revenue target — no spreadsheet required.

## What It Does

- **Revenue & budget setup** — Enter weekly revenue target + labor cost % goal → calculates max labor budget in dollars
- **Staff builder** — Add employees with name, role (Server/Cook/Host/Bartender/Busser/Dishwasher), and hourly rate
- **Weekly schedule grid** — 7 days × 3 shifts (AM/PM/Late). Navigate forward/backward by week.
- **Shift assignments** — Drop staff into any shift with hours worked
- **Running totals** — Total labor hours, total labor $, actual labor cost % vs. target
- **Color-coded status** — Green = on track, Yellow = within 5% of limit, Red = over budget
- **Print-ready** — Clean print layout hides controls, shows just the schedule
- **LocalStorage persistence** — Staff list and all schedule data saved locally in the browser

## How to Run

Open `index.html` in any modern browser. No server needed, no build step, no dependencies.

```bash
open index.html
# or double-click it in Finder
```

## Stack

- Plain HTML + Vanilla JS
- Zero dependencies (no CDN, no npm)
- LocalStorage for persistence

## What to Change Next

- **Export to CSV/PDF** — Download the week's schedule as a file
- **Overtime alerts** — Flag staff hitting 40h for the week
- **Multiple restaurant locations** — Add a location switcher
- **Shift templates** — Save a "typical Saturday" layout and copy it
- **Employee notes/availability** — Mark days unavailable per person
- **Historical tracking** — Compare actual vs. planned week over week
- **Auth + cloud sync** — Move from localStorage to a backend so managers can share schedules

## Folder

`~/Documents/Ai projects/Personal/restaurant-labor-planner/`
