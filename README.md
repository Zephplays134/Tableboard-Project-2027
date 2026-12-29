# Tableboard Project 2027

The official announcement and update tracker for **Project 2027**, the next project from [Tableboard Studios](https://www.roblox.com/communities/4795028/Tableboard-Studios#!/about), developers of Roblox **Cruise Ship Simulator**.

> **Official tracker:** maintained by Tableboard Studios for Project 2027. Not affiliated with Roblox Corporation.

![Official tracker](https://img.shields.io/badge/tracker-Official-2ea44f) ![Release year](https://img.shields.io/badge/release_year-2027-1f6feb) ![Platform](https://img.shields.io/badge/platform-Roblox-fb6b1d) ![Status](https://img.shields.io/badge/status-To_be_announced-ffca72)

## Official Notice

This tracker is maintained by **Tableboard Studios**, the developers of Roblox **Cruise Ship Simulator**.

- **Project 2027 is official:** it is listed on the [Tableboard Studios Roblox group](https://www.roblox.com/communities/4795028/Tableboard-Studios#!/about).
- **Release year is official:** 2027.
- **Still to be announced:** the release month, trailer and full feature list.
- **Safety concepts** shown in the command center are Tableboard Studios planning concepts; the final game's contents are not yet confirmed.

## Current Status Snapshot (23 Dec 2026)

- **Official listing:** **YES** — The Tableboard Studios Roblox group lists `Project 2027 (2027) — To be announced`.
- **Active development / internal testing:** **UNKNOWN**
- **Release window / date:** **TBA**
- **Safety systems:** **In planning** (20 concept areas; final game contents not yet confirmed)

## What Is This Site?

The official single-file HTML/CSS/JavaScript tracker for Project 2027, maintained by Tableboard Studios. It presents the official project profile, feature plans and update history, keeps a research log of public sources behind each status, and hosts the safety-systems planning command center. Everything runs client-side: no build step, no server, no accounts.

## What Was Upgraded in `index.html`

- **Sticky navigation bar:** Quick jumps to `#status`, `#log`, `#sources`, and `#safety-center`.
- **Research log management:** Individual entry deletion, JSON export/import backup, and source-type filtering.
- **Safety command center upgrades:** Progress bar, keyword search, review-state filter (`All`, `Not reviewed`, `Reviewed`), and one-click reset.
- **Visual clarity:** Highlighted unconfirmed watchlist tags and added a snapshot-date pill in the hero header.
- **Link previews:** Open Graph and Twitter card tags plus an inline ship favicon, so shared links show a proper preview card.
- **Storage safety:** research-log and safety-review saves now warn gracefully when browser storage is full or in private mode, instead of failing silently.
- **Single source of truth:** the snapshot date now lives in one JavaScript constant that updates every display automatically.
- **Keyboard shortcut:** press `/` anywhere on the page to jump to the research-log search.
- **Mobile-friendly:** stacked toolbar controls, touch-sized taps, a scrollable section nav, and no sideways scrolling on phones.
- **Official project profile:** developer, genre, platform, release year (2027) and status, presented like an official project page.
- **Project features:** confirmed Cruise Ship Simulator features separated from the feature areas being watched for Project 2027.
- **Updates timeline:** an on-page version history mirroring `CHANGELOG.md`.
- **Fully official presentation:** the page is now the official Tableboard Studios project tracker (header, hero, social preview tags and footer rebranded).

## Feature Guide

### Official project profile, features and updates

A profile band states the official listing facts in one place (Tableboard Studios, Cruise Ship Simulator, Roblox, 2027 release year, to-be-announced status), a features section separates what the existing game confirms from the areas being watched for Project 2027, and an updates section lists every tracker version on the page itself.

### Truthful YES / NO status card

The status card answers three separate questions independently: is Project 2027 publicly listed (YES), is active development confirmed (UNKNOWN), and is there a release date (TBA). Listing evidence and production evidence are never mixed together.

### Research log

- Add entries with a title (max 100 characters), details (max 700), a source URL (http or https), a source type (`official`, `community`, or `unverified`) and the date checked.
- Entries are stored locally in your browser under the key `project2027ResearchEntries`.
- Search across title, details and URL, and filter by source type.
- Delete any single entry; clearing everything asks for confirmation first.
- **Export JSON** downloads `project-2027-research-log.json`.
- **Import JSON** validates every entry before anything is applied and shows exactly which entries failed and why. A valid file looks like:

```json
[
  {
    "title": "Group listing shows Project 2027",
    "details": "The Tableboard Studios group description lists Project 2027 (2027) — To be announced.",
    "url": "https://www.roblox.com/communities/4795028/Tableboard-Studios#!/about",
    "type": "official",
    "date": "2026-12-23 14:00"
  }
]
```

Import rules: the file must be a JSON array of objects with exactly the keys `title`, `details`, `url`, `type` and `date`; `url` must be a real http(s) URL; `type` must be one of the three source types; limits above apply. Nothing is saved if validation fails.

### Safety Systems Command Center

Twenty safety concept areas in planning (fire detection, bilge monitoring, muster drills, emergency power and more). Each card can be marked reviewed or un-reviewed, and the state is stored locally under `project2027SafetyReviews`. The section has a progress bar, keyword search, a review-state filter and a one-click reset. These are Tableboard Studios planning concepts; the on-page disclaimer states that no real equipment is connected and final game contents are not yet confirmed.

### Copied summary

The **Copy summary** button puts a plain-text status block on your clipboard: the snapshot date, the YES/UNKNOWN/TBA status line, research-log counts by source type, and the safety-review progress.

### Keyboard and mobile

- Press `/` to jump to the research-log search (ignored while typing in a field).
- On phones the toolbar stacks full-width, buttons grow to comfortable touch size, the section nav scrolls sideways, and long URLs wrap instead of forcing horizontal scrolling.

### Link previews

Open Graph and Twitter card tags plus an inline ship favicon mean shared links show a proper preview card with the tracker's own description.

### Storage safety

Saving research entries or safety reviews when browser storage is full (or in private browsing) now shows a clear warning instead of failing silently.

### Snapshot date in one place

The snapshot date lives in a single JavaScript constant. Changing it updates the pill, the evidence section and the copied summary everywhere at once.

## Running Locally

1. Download `index.html`.
2. Double-click it. No build step, no server, no dependencies.
3. Everything (research log, safety reviews, settings) stays in your browser's local storage.

## Privacy Notes

- No accounts, no cookies, no analytics, no server calls. The page runs entirely in your browser.
- Research entries and safety-review states live in `localStorage` on the device that saved them.
- External links go to public sources (Roblox, GitHub). Nothing is tracked by this page.

## Truthful Source Notes

- The [Tableboard Studios Roblox group page](https://www.roblox.com/communities/4795028/Tableboard-Studios#!/about) is the studio's own listing; its description lists Project 2027 as `Project 2027 (2027) — To be announced`.
- The [Cruise Ship Simulator experience page](https://www.roblox.com/games/17234598656/Cruise-Ship-Simulator) is the studio's own game page for the existing title.
- Rolimon's and Discord directory pages are third-party snapshots and are used only to confirm what the group listing says.
- Fan sites, Discord servers and third-party trackers are treated as community or unverified sources unless a developer statement is behind them.
- This page separates what is official (the project and its 2027 release year) from what is still unannounced (release month, trailer, full feature list).

## Contributing

Issues and pull requests are welcome. Please separate verified developer announcements from third-party snapshots, rumors, or planning concepts.

## License

MIT License. See [LICENSE](LICENSE) if present in the repository.

---

**Official Tableboard Studios project tracker · Project 2027 · Release year 2027 · Details to be announced**
