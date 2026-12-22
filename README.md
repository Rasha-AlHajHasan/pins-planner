# Pins planner

A mobile-first planner for daily tasks and habits. Each category has its own color and "pin" icon. The month calendar shows a pin for every category you worked on that day. Anything you didn't tick off counts as **not done**, so the weekly stats stay honest.

Built as a single-file web app (no framework, no build step). On iPhone you add it to the Home Screen, and it opens full screen like a native app.

**Live demo: https://rasha-alhajhasan.github.io/pins-planner/**

## Features

- **Your planner's name at the top.** Tap it to rename (e.g. "Rasha's calendar").
- **Categories as tabs.** Starts with Work, Studying, Reading, Self care, Quran, Home and Movies. They look like painted brush strokes: pale until picked, then full color. Create, rename, recolor, reorder and delete categories, each with one of 11 colors and 17 pin icons.
- **Fields that fit each tab.** Every category has a type that sets its fields: Studying asks for the *subject*, Reading the *book*, Work the *project*, Self care the *products or steps*, Quran the *surah or juz*, Home *cleaning or cooking* (one tap), Movies the *genre or platform*. Suggestions come from what you entered before.
- **Tasks and habits.** One-time tasks, or repeating habits (every day, weekdays, weekly), with a from–to time (duration worked out for you) and a reminder.
- **Time-based stats.** Time spent per week, per category and per day, plus breakdowns by subject, book, project or movie title.
- **Honest tracking.** Anything not ticked by the end of its day is counted as missed. "Do today" brings a missed task back without erasing the miss.
- **Archive.** Finished tasks stay in each category's archive. Stopped habits keep their history.
- **Pinned calendar.** Each day shows a pin per category. A bright pin means everything in that category was done; a faded pin means something was missed.
- **Weekly stats.** Completion rate, the category you worked on most, minutes per category, a day-by-day breakdown and a list of what wasn't done.
- **Reminders.** An in-app banner while the app is open, plus alarms in the calendar export so iPhone Calendar notifies you even when the app is closed.
- **Backup and restore.** One file with every tab, item, tick, setting and picture, saved through the iPhone share sheet or as a download. Restoring checks the file, shows what will be replaced, and can be undone.
- **Phone calendar export.** Generates an `.ics` file (RFC 5545) with repeating events (`RRULE`) and alarms (`VALARM`).
- **Welcome and bye messages.** Handwritten on the welcome screen and after "Finish my day"; both can be reworded in Settings, in English or Arabic.
- **Painted calendar page.** The month sits in the sky of an oil-style landscape that changes with the season.
- **App background.** A line-flower pattern sits behind the planner. Swap in your own picture, set its strength, or turn it off in Settings.
- **Welcome screen.** A floral splash where the welcome message writes itself, then the planner opens. Tap to skip. Pick your own picture in Settings; it is resized and kept in IndexedDB on the device, never uploaded. It is a cover, not a password.
- **Light, dark or auto theme.** In Settings; Auto follows the phone's setting. The choice is remembered.
- **Home Screen app icon.** A burgundy icon with a calendar and a small flower, plus a web app manifest for iPhone and Android.
- **Undo and safe-area support** for notched iPhones.

## Tech stack

| Layer | Used |
|---|---|
| Markup | HTML5 (`<dialog>` for edit sheets) |
| Styling | CSS: custom properties, `light-dark()`, `color-mix()`, grid and flexbox, safe-area insets |
| Logic | Vanilla JavaScript (ES2022), no dependencies |
| Icons | Inline SVG |
| Font | [Plus Jakarta Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans) (Google Fonts) |
| Storage | `localStorage` for the planner and IndexedDB for the background and welcome screen pictures, on the device (when hosted inside Claude, a synced document database) |
| Calendar | iCalendar `.ics` generation |

## Run it on your laptop

No install needed. Open `index.html` in Chrome or Edge.

To preview it at phone size: press **F12**, then **Ctrl+Shift+M**, and pick an iPhone from the device list.

Or serve it locally (lets you open it from a phone on the same Wi-Fi):

```bash
npx serve .
# then open the address it prints, e.g. http://localhost:3000
```

## Install on iPhone

1. Open https://rasha-alhajhasan.github.io/pins-planner/ in **Safari**.
2. Tap **Share**, then **Add to Home Screen**.

## How the data model works

```
cats/{id}   { name, color, icon, order, kind }
items/{id}  { title, sub, cat, date, rep: none|daily|weekdays|weekly, end?, time, to, min, remind }
done/{date} { ids: { [itemId]: true|false } }
```

An item "occurs" on a day based on its start date, repeat rule and optional end date. A day's occurrence is **done** only if it was ticked. Past occurrences that weren't ticked are **missed**. Stats and calendar pins are all computed from these three collections.

## License

[MIT](LICENSE)
