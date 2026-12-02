# Sunrise Planner

A calm, easy-to-read daily planner for:

- **Today**: one list sorted by time, with daily chores and today's tasks together. Late items show in soft amber and the next item is marked "Next up".
- **Upcoming**: tasks for later days and tasks with no date.
- **Goals**: bigger goals with a progress bar and a one-tap "+" button.

It works in light and dark mode, offline, and can be installed on a phone's home screen.

## Use it

Open the GitHub Pages site for this repo. On a phone:

- **Android (Chrome):** menu ⋮ → *Add to Home screen* / *Install app*
- **iPhone (Safari):** Share → *Add to Home Screen*

Your list is saved in that browser on that device.

## How it's built

It is a static site with no build tools: one `index.html` file plus a web app manifest, icons and a small service worker for offline use.

Every push to `main` runs `.github/workflows/pages.yml`. The workflow checks the files, assembles `_site/` and deploys it to GitHub Pages.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app (HTML, CSS, JavaScript) |
| `manifest.webmanifest` | App name, colours and icons for home-screen install |
| `sw.js` | Service worker that caches the app so it opens offline |
| `icons/` | App icons (192, 512 and maskable 512) |
| `.github/workflows/pages.yml` | Build and deploy to GitHub Pages |

## Notifications

Web apps can't reliably fire a reminder at a set time while they're closed. For guaranteed alerts, add timed chores and tasks as repeating reminders in your phone's calendar or clock app.
