# Tableboard Project 2027

Independent community information dashboard and research tracker for **Project 2027** connected with Roblox **Cruise Ship Simulator** by [Tableboard Studios](https://www.roblox.com/communities/4795028/Tableboard-Studios#!/about).

> **Disclaimer:** Unofficial, fan-made tracker. Not affiliated with, endorsed by, or representative of Tableboard Studios or Roblox.

## Current Status Snapshot (23 Dec 2026)

- **Listed publicly:** **YES** — Third-party group snapshot lists `Project 2027 (2027) — To be announced`.
- **Active development / internal testing:** **UNKNOWN**
- **Release window / date:** **TBA**
- **Proposed safety systems:** **Unconfirmed** (fan-made planning checklist only)

## What Is This Site?

A single-file HTML/CSS/JavaScript dashboard that separates what can actually be verified about Project 2027 from what cannot. It tracks a truthful YES/NO status, keeps a research log of sources you have personally checked, and hosts a fan-made safety-systems planning command center. Everything runs client-side: no build step, no server, no accounts.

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

## Feature Guide

### Official project profile, features and updates

A profile band states the public listing facts in one place (Tableboard Studios, Cruise Ship Simulator, Roblox, 2027 release year, to-be-announced status), a features section separates what the existing game confirms from the areas being watched for Project 2027, and an updates section lists every tracker version on the page itself.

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

Twenty fan-made safety concept cards (fire detection, bilge monitoring, muster drills, emergency power and more). Each card can be marked reviewed or un-reviewed, and the state is stored locally under `project2027SafetyReviews`. The section has a progress bar, keyword search, a review-state filter and a one-click reset. These are planning ideas only; the on-page disclaimer states clearly that no real equipment is connected and nothing here confirms what Tableboard Studios is building.

### Copied summary

The **Copy summary** button puts a plain-text status block on your clipboard: the snapshot date, the YES/UNKNOWN/TBA status line, research-log counts by source type, and the safety-review progress.

### Keyboard and mobile

- Press `/` to jump to the research-log search (ignored while typing in a field).
- On phones the toolbar stacks full-width, buttons grow to comfortable touch size, the section nav scrolls sideways, and long URLs wrap instead of forcing horizontal scrolling.

### Link previews

Open Graph and Twitter card tags plus an inline ship favicon mean shared links render a titled preview card instead of a bare URL.

## Data and Privacy

All data (research entries and safety reviews) stays in your browser's local storage. There are no servers, no analytics, no cookies and no sign-in. Use Export/Import JSON to move data between devices.

## Truthful Source Notes

- The [Tableboard Studios Roblox group page](https://www.roblox.com/communities/4795028/Tableboard-Studios#!/about) is the primary public source; its description lists `Project 2027 (2027) — To be announced` under Current Games.
- The [Cruise Ship Simulator experience page](https://www.roblox.com/games/17234598656/Cruise-Ship-Simulator) confirms Tableboard Studios as the developer and describes the existing game (Mediterranean and Bahamas routes, Allegra/Vista/Oasis class ships, beta status).
- Fan sites, Discord servers and third-party trackers are treated as community or unverified sources unless a developer statement is behind them.

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/Zephplays134/Tableboard-Project-2027.git
   cd Tableboard-Project-2027
   ```
2. Serve `index.html` locally (or open it directly in a browser):
   ```bash
   python3 -m http.server 8080
   ```

## Repository Structure

- `index.html` — Single-file tracker UI, styles, localStorage research log, JSON schema validation, and the 20-item safety concept review checklist.
- `README.md` — Project overview, status notes, feature guide, and setup instructions.
- `CHANGELOG.md` — Dated history of every tracker upgrade.

## Contributing

Issues and pull requests are welcome. Please separate verified developer announcements from third-party snapshots, rumors, or fan concepts.
