# Changelog

All notable changes to the Project 2027 tracker. Dates are UTC.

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
