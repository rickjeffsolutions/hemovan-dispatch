# CHANGELOG

All notable changes to HemoVan Dispatch are documented here.

---

## [2.4.1] - 2026-05-30

- Fixed a race condition in the ETA sync loop that was causing component expiration windows to drift by several minutes under high walk-in volume — thanks to whoever opened #1337, that one had been bothering me for a while
- Tightened up the traffic feed ingestion pipeline; bad data from the weather delay signal adapter was occasionally poisoning stop reorder calculations mid-shift
- Minor fixes

---

## [2.4.0] - 2026-04-11

- Rewrote the donor reminder scheduler from scratch — the old one had too much state living in the wrong place and would silently drop reminders when two appointment windows overlapped in the same dispatch zone (#892)
- Added support for platelet-specific expiration thresholds separate from whole blood and packed RBC components; this was long overdue and closes a real gap in how we handle short-shelf-product routing
- Vehicle ETA recalculation now triggers on walk-in spike events above a configurable threshold instead of only on traffic feed updates — route reordering should feel a lot more responsive during busy weekend drives
- Performance improvements

---

## [2.3.2] - 2026-02-03

- Patched the live traffic feed adapter to stop caching stale corridor data across shift boundaries; blood centers on the eastern region config were seeing phantom delays on morning dispatches (#441)
- Improved stop reordering logic to weight component age more aggressively when two candidate stops have similar ETAs — prioritizing by expiration clock was always the intent but the comparison was basically backwards in one edge case

---

## [2.3.0] - 2025-09-17

- Initial release of the dynamic mid-shift reorder engine; this is the core feature the whole product has been building toward — ingests traffic, weather, and walk-in signals and resequences active routes without dispatcher intervention
- Donor appointment window sync now pulls directly from the regional scheduling API instead of the flat-file export workaround we had been using since beta; latency on appointment confirmation reminders dropped significantly
- Added configurable buffer windows per blood component type so dispatch logic can account for the difference in shelf life between components before committing to a stop sequence
- A bunch of internal refactoring that I should have done months ago, plus minor fixes