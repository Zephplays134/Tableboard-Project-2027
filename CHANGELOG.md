# Changelog

All notable changes to the Project 2027 tracker. Dates are UTC.

## [2.5] - 2026-12-28

### Added

- Official badge row in the hero (official tracker, release year 2027, platform Roblox, status to be announced) and an Official notice block in the profile section stating who maintains the tracker and what is still to be announced.

## [2.4] - 2026-12-28

### Changed

- The tracker is now presented as the official Tableboard Studios project page: official branding in the header, hero, social-preview tags and footer, official profile wording, and the Safety Systems Command Center presented as studio planning with final game contents not yet confirmed.
- The "unofficial fan-made tracker" disclaimer is replaced with an official-tracker line (maintained by Tableboard Studios; not affiliated with Roblox Corporation).
- README now opens with official status badges and an Official Notice section stating what is official and what is still to be announced.

## [2.3] - 2026-12-28

### Added

- Official project profile section: developer, genre, platform, release year (2027) and status per the public group listing, with a truthful note that no month, trailer or launch window has been announced.
- Project features section: confirmed Cruise Ship Simulator features (operating ships, Mediterranean/Bahamas routes, Allegra/Vista/Oasis classes, live beta) kept clearly separate from the feature areas watched for Project 2027.
- Updates section: an on-page version history mirroring this changelog.
- Navigation links to the new Profile, Features and Updates sections.
## [2.2] - 2026-12-28

### Added

- Mobile-friendly layout pass for screens 760px and narrower: toolbar controls stack full-width with a center-aligned Import JSON button, buttons grow to 12px touch targets, the section nav scrolls sideways, the sticky header un-sticks, the decorative clock hides, entry headers stack, "Open source" links render as tappable chips, and `overflow-wrap: anywhere` stops long URLs from causing horizontal scrolling.
- `-webkit-text-size-adjust: 100%` so iOS does not inflate text in landscape.

### Documentation

- README expanded with a feature guide (research log schema and example, safety command center, copied summary, keyboard and mobile behavior), data and privacy notes, truthful source notes, and a changelog reference.

## [2.1] - 2026-12-28

### Added

- Open Graph and Twitter card meta tags plus an inline ship favicon, so shared links render a proper preview card.
- Storage guards: research-log saves and both safety-review writes catch quota/private-mode failures and warn instead of failing silently.
- Snapshot-date single source: `SNAPSHOT_SHORT` / `SNAPSHOT_LONG` constants feed every display through `data-snapshot-*` attributes.
- Keyboard shortcut: pressing `/` outside a text field focuses and scrolls to the research-log search.

## [2.0] - 2026-12-23

### Added

- Initial single-file tracker: truthful YES/NO status card, research log with JSON export/import validation, source directory, development stage tracker, and the 20-card Safety Systems Command Center with review tracking.
