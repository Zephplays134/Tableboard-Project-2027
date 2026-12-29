# Tableboard Project 2027

The official announcement and update tracker for **Project 2027**, the next project from [Tableboard Studios](https://www.roblox.com/communities/4795028/Tableboard-Studios#!/about), developers of Roblox **Cruise Ship Simulator**.

> **Official tracker:** maintained by Tableboard Studios for Project 2027. Not affiliated with Roblox Corporation.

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

The page answers one question with evidence instead of hype: is Project 2027 a real, named Tableboard Studios project, and what is actually confirmed about it. It separates three claims: the group listing is official (the project is real and named); the release year 2027 is official; and the release month, trailer and full feature list are still unannounced. Re-check the original source before relying on any status.

### Announcement & research log

A local research log with search, source-type filtering (official, community, unverified), per-entry delete, JSON export/import with schema validation, and a one-click copyable status summary. Entries are stored in your browser under `project2027ResearchEntries`.

The JSON backup format is validated on import with a written schema: an array of entries, each with `title` (max 100 chars), `details` (max 700 chars), `url` (must be http or https), `type` (one of `official`, `community`, `unverified`), and `date`. Invalid files are rejected with a per-entry error list instead of silently loading broken data.

### Safety Systems Command Center

Twenty safety concept areas in planning (fire detection, bilge monitoring, muster drills, emergency power and more). Each card can be marked reviewed or un-reviewed, and the state is stored locally under `project2027SafetyReviews`. The section has a progress bar, keyword search, a review-state filter and a one-click reset. These are Tableboard Studios planning concepts; the on-page disclaimer states that no real equipment is connected and final game contents are not yet confirmed.

### Mobile-friendly layout

On phones the tracker stacks its cards, makes buttons and inputs touch-sized, keeps the section nav scrollable, and adds no sideways scrolling. The clock hides on small screens and the research-log toolbar goes vertical.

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

Issues and pull requests are welcome. Please separate official developer announcements from third-party snapshots, rumors, or planning concepts.

## License

MIT License. See [LICENSE](LICENSE) if present in the repository.

---

**Official Tableboard Studios project tracker · Project 2027 · Release year 2027 · Details to be announced**
