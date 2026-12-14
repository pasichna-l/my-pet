# My Pet · «Мій хвостик»

A personal pet-care tracker that installs on a phone like a native app — no App Store, no backend, no build step.
The interface is in Ukrainian.

**Live app:** _add your GitHub Pages link here_

## Features

- **Pet profile** — photo, name, sex, date of birth with automatic age, microchip number and chipping date.
- **Weight and height** — quick-glance tiles with sparklines; a detail screen with an interactive chart (hover/tap crosshair), entry form and history with deltas.
- **Care schedule** — monthly treatments (ticks, fleas, worms) and yearly vaccines (rabies, combined vaccine).
  Each item shows the next due date and "in N days"; items turn red when fewer than 7 days (monthly) or 14 days (yearly) remain.
  One record can cover several items (e.g. one tablet against ticks and fleas).
- **Notebook** — dated notes with photos and full-text search, organised into sections you can add, rename and delete (starters include *Commands* for training); a "vet visit" section adds structured fields (clinic, reason, what the vet said, what was prescribed).
- **Contacts** — vet, 24/7 clinic, groomer etc. with one-tap call and map link; the home screen shows the main clinic's name and number on a call button; Ukrainian phone mask.
- **Nutrition** — current food and portion (times × grams = daily total) with a change history.
- **Editable history** — tap any record (measurement, treatment, food change) to expand it, edit it or delete it; delete is only available inside the expanded record.
- **Photos** — crop with drag, pinch or slider zoom (round crop for the profile photo, aspect presets for notes); tap a photo to view it full screen and swipe between photos.
- **Services** — tiles for bathing, teeth and ear cleaning (my products, how often, dates with the next due date), groomer and dog trainer (contacts, call/map buttons, visits with notes), treatment courses with daily dose check-offs, training commands with progress levels, and custom items.
- **Calendar reminders** — add any next due date to the phone calendar as an .ics event with a reminder the day before.
- **Vet card** — one page with the profile, breed, chip, special notes (allergies etc.), vaccines, treatments, weight and food; print / save as PDF or share as text.
- **Data safety** — everything is stored on the device; the app requests persistent storage, reminds you weekly to save a backup and exports a JSON file through the share sheet (iCloud Drive / Google Drive). Backups can be imported back.
- **Works offline** — a service worker caches the app; installable to the home screen on iOS and Android.

## Tech

- Plain HTML, CSS and JavaScript in a single file (`my-pet.html`) — no frameworks, no dependencies, no build.
- Hash-based routing, bottom tab bar, mobile-first layout.
- Charts and illustrations are hand-written SVG.
- Data lives in `localStorage`; photos are resized on the device before saving.
- PWA: `manifest.webmanifest`, `sw.js` (network-first for the page, cache-first for assets), home-screen icons.

## Privacy

The site contains only the app code. Whatever you enter stays in your browser on your device and in backup files you save yourself; nothing is sent to a server.

## Install on a phone

1. Open the live link in **Safari** (iPhone) or **Chrome** (Android).
2. iPhone: Share → *Add to Home Screen*. Android: menu → *Install app* / *Add to Home screen*.
3. Launch it from the home-screen icon.

## Files

| File | Purpose |
|---|---|
| `my-pet.html` | The whole app |
| `index.html` | Redirects the site root to `my-pet.html` |
| `manifest.webmanifest` | App name, icons, standalone display |
| `sw.js` | Offline cache; bump `VERSION` after every update |
| `icons/` | Home-screen and favicon icons |
