# Tableboard Project 2027

Independent community information dashboard and research tracker for **Project 2027** connected with Roblox **Cruise Ship Simulator** by [Tableboard Studios](https://www.roblox.com/communities/4795028/Tableboard-Studios#!/about).

> **Disclaimer:** Unofficial, fan-made tracker. Not affiliated with, endorsed by, or representative of Tableboard Studios or Roblox.

## Current Status Snapshot (23 Dec 2026)

- **Listed publicly:** **YES** — Third-party group snapshot lists `Project 2027 (2027) — To be announced`.
- **Active development / internal testing:** **UNKNOWN**
- **Release window / date:** **TBA**
- **Proposed safety systems:** **Unconfirmed** (fan-made planning checklist only)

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

- `index.html` — Single-file tracker UI, styles, localStorage research log, and 20-item safety concept review checklist.
- `README.md` — Project overview, status notes, upgrade summary, and setup instructions.

## Contributing

Issues and pull requests are welcome. Please separate verified developer announcements from third-party snapshots, rumors, or fan concepts.
