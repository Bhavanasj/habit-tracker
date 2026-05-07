# 21-Day Habit Tracker

A simple, single-file habit tracker for building (or breaking) habits over a 21-day challenge. Works on phone and desktop, saves locally, and optionally syncs across devices via a private GitHub Gist.

**Live app:** https://bhavanasj.github.io/habit-tracker/

## Features

- **21-day challenge format** — pick your habits, check them off day by day
- **Mobile-first design** — bookmark it or add to your home screen for an app-like feel
- **Offline-friendly** — all progress auto-saves to your browser's `localStorage`
- **Cross-device sync (optional)** — connect a GitHub Personal Access Token to back up and sync via a private Gist
- **Zero install, zero backend** — one HTML file, no build step, no server

## Using the app

1. Open https://bhavanasj.github.io/habit-tracker/ on any device.
2. Add the habits you want to track for the next 21 days.
3. Tap a day to check off habits as you complete them.
4. (Optional) Tap **Connect** in the header to enable cross-device sync — see below.

## Enabling cross-device sync

Sync uses a private GitHub Gist as the backing store. You'll need a Personal Access Token with the `gist` scope:

1. Go to https://github.com/settings/tokens
2. **Generate new token → Generate new token (classic)**
3. Name it (e.g. `habit-tracker-sync`), set an expiration, and check **only** the `gist` scope
4. Click **Generate token** and copy it (starts with `ghp_…`)
5. In the app, tap **Connect** and paste the token

The token is stored only in your browser's `localStorage` and is sent only to the GitHub API. To sync to a new device, paste the same token there.

## Privacy

- No analytics, no tracking, no third-party scripts beyond Google Fonts.
- Your habits and check-ins live in your own browser and (if you connect) your own private Gist.
- The token never leaves your device except in direct calls to `api.github.com`.

## Local development

It's a single static file:

```bash
git clone https://github.com/Bhavanasj/habit-tracker.git
cd habit-tracker
open index.html   # or just double-click it
```

No dependencies, no build.

## Hosting

Hosted free via GitHub Pages from the `main` branch root.
