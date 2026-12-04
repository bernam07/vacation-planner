# ClearDay — Calendar & Vacation Planner

Personal calendar and multi-year vacation planner built with **Angular 22** (Signals + `OnPush` + PWA) and **Firebase** (Google Sign-In + Cloud Firestore + Firebase Hosting).

**Live App:** [https://clearday-pt.web.app](https://clearday-pt.web.app)

## Features

- **Main Calendar:** Month, Week, and Agenda views, live event search, recurring events (`daily`, `weekly`, `monthly` with end-of-month clamping, `yearly`), overnight event splitting, schedule conflict detection, custom color-coded categories (with drag-and-drop reordering), and keyboard shortcuts (`N` new event, `T` today, `1`/`2`/`3` switch views).
- **Multi-Year Vacation Planner:** Independent vacation & office closure allowances per year, Shift+Click range selection, grouped consecutive time-off stretches, per-day notes, one-click **Approve all**, automatic long-weekend bridge ideas, and configurable Portugal holidays (national holidays + optional Carnival & municipal holiday).
- **Automatic Calendar Sync:** Approved vacations and office closure days sync automatically into the main calendar.
- **Firebase Cloud Sync:** Private per-user data under `/users/{uid}/...` with real-time `onSnapshot` sync across devices, automatic first-login migration from `localStorage`, and offline local mode fallback.
- **Portability & Themes:** Export `.ics` (iCalendar), Export/Import `.json` backups, and Dark / Light / System themes.

## Local Development

```bash
npm install
npm start
```

Open `http://localhost:4200`.

## Tests & Production Build

```bash
npm test
npm run build
```

## Firebase Hosting & Backend

- **Hosting Site:** `clearday-pt` (`https://clearday-pt.web.app`)
- **Auth:** Google Sign-In (`firebase.json`)
- **Firestore:** Standard Edition in `eur3` with strict owner-only rules in [firestore.rules](firestore.rules)

Deploy everything (Hosting + Firestore rules + Auth):

```bash
npm run deploy
```
