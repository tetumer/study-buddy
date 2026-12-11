# Study Buddy

A study dashboard that runs in the browser and installs like an app. Set up your subjects, time your study sessions, track your goals and weekly routine, keep notes, and see how much you studied each day.

**Live site:** https://tetumer.github.io/study-buddy/startup.html

## Features

- **Setup:** enter your name and subjects. Each subject gets its own color.
- **Study timer:** pick a subject, set the minutes, and an alarm rings when the session ends.
- **Daily stats:** a chart on the dashboard shows the minutes you studied per subject today.
- **Goals:** add a task with a subject and a deadline, and delete it when it's done.
- **Weekly routine:** add study slots by day and time. An alert card shows on the dashboard when one is about to start.
- **Daily reminders:** a page for your own reminders.
- **Notes:** write and delete simple notes.
- **Installable (PWA):** install it from the browser's install button on the dashboard page.

## Tech

- HTML, CSS and plain JavaScript, with no framework
- [Chart.js](https://www.chartjs.org/) (included locally) for the stats graph
- Service worker and web app manifest for installing
- Data is stored in your browser's `localStorage`

## Run it locally

No build step. Download the repo and either open `startup.html` in a browser, or serve the folder:

```
python -m http.server 8000
```

Then open `http://localhost:8000/startup.html`. The service worker only works when the site is served over `http://localhost` or `https`, so use a local server if you want to test installing.

## Project structure

| File | What it does |
|------|--------------|
| `startup.html` | First-time setup (name and subjects) |
| `index.html` | Dashboard: subjects, stats graph, links to other pages |
| `study.html` | Study session timer with alarm |
| `goal.html` | Goals |
| `routine.html` | Weekly routine |
| `reminders.html` | Daily reminders |
| `note.html` | Notes |
| `script.js` | Shared logic for all pages |
| `sw.js`, `manifest.json` | Offline caching and install support |

## Notes

- All data stays in your own browser. It is not synced between devices, and clearing your browser data erases it.

## License

MIT, see [LICENSE](LICENSE).
