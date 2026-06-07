# CHANGELOG

All notable changes to AdjusterPilot are noted here. I try to keep this updated but no promises.

---

## [2.4.1] - 2026-05-29

- Hotfix for FCIC worksheet auto-population breaking on multi-peril policies when the loss cause code was anything other than drought (#1337) — this was embarrassing, found it the day after the 2.4.0 release
- Fixed offline sync occasionally dropping the last photo attachment in a field documentation session if the adjuster closed the app before the queue flushed
- Minor fixes

---

## [2.4.0] - 2026-04-11

- Rewrote the route optimization engine to handle county-level claim loads above ~340 stops; the old TSP heuristic was genuinely falling apart on large Western grain counties and this has been bothering me since beta (#892)
- Weather event polygon overlay now pulls NOAA storm reports as a secondary source when RMA's data feed is stale — adjusters were going into the field blind on hail events and that's not acceptable
- Improved USDA RMA submission preflight checks to catch missing APH records before the adjuster drives two hours to a farm (#441)
- Performance improvements

---

## [2.3.2] - 2026-01-08

- GIS field boundary rendering on mobile was chewing through battery on large corn/soy operations in Illinois and Indiana; reduced tile fetch frequency and the complaints have mostly stopped
- Damage code lookup now works fully offline — not sure how this shipped broken in the first place but here we are
- Fixed a crash when importing CLU shapefiles with certain projection metadata that USDA apparently started generating differently sometime last fall

---

## [2.2.0] - 2025-09-03

- Initial release of offline-first mobile sync — yield sample records, field photos, and damage assessments now queue locally and push when connectivity is restored, which covers basically every dead-zone township I've heard adjusters complain about
- Adjuster GPS position now feeds directly into the route sequencer in real time instead of only recalculating at session start; cuts backtracking significantly on days when claim priorities shift mid-route (#317)
- Added support for FCIC 2025 form revisions — RMA changed the acreage reporting section again and the old templates were rejected on submission
- Performance improvements