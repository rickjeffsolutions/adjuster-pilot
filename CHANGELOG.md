# AdjusterPilot Changelog

All notable changes to AdjusterPilot will be documented in this file.
Format based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

<!-- AP-559 | added this entry 2026-06-28 around midnight, sorry for the messy commit history on this one -->

## [2.7.3] - 2026-06-29

### Fixed
- **Route optimization** — waypoints were occasionally getting reordered wrong when a claim had a lat/lng that sat exactly on a county boundary line. Took me three days to find this. Three. Days. (see AP-552)
- **Offline sync** — fixed a race condition where queued edits made while offline would sometimes get dropped on reconnect if the sync window was < 400ms. Maddening bug. Marcus spotted it in the field last Tuesday
- **Offline sync** — attachment thumbnails no longer show broken image icon after coming back online; was a cache invalidation issue introduced in 2.7.1, my fault
- **FCIC worksheet generation** — Coverage A/B totals were being rounded to integer before the depreciation calc instead of after. This was causing ~$2-14 discrepancy on larger claims. Reported by at least four field adjusters, sorry it took this long, we know
- **FCIC worksheet generation** — "Additional Living Expense" line item was printing as blank on PDF export when value was exactly $0.00 instead of showing the zero. Insurers were flagging these
- **FCIC worksheet generation** — fixed page break logic so the signature block never splits across pages anymore. No idea how this survived QA honestly

### Changed
- Route optimization now prefers highway routing for legs > 18 miles (was 25mi, changed per feedback from the Gulf Coast team)
- Offline mode indicator is now visible in the top bar at all times, not just when you first go offline — several adjusters thought the app was broken when they lost signal

### Known Issues
- iOS 18.4 users may see a brief white flash when opening the FCIC worksheet preview. Haven't been able to reproduce consistently. Probably the WKWebView thing Dmitri mentioned. AP-558

---

## [2.7.2] - 2026-05-11

### Fixed
- Crash on launch for users with >500 claims in active queue (AP-538)
- Route optimizer failing silently when Google Maps API quota hit — now shows proper error toast
- Date fields on worksheets defaulting to 1970-01-01 in certain timezones (gracias Eduardo for the repro steps)

### Added
- Swipe-to-archive on claim list
- Export route as GPX file (finally, been on the list since forever)

---

## [2.7.1] - 2026-04-02

### Fixed
- Offline queue not persisting across app restarts on Android 14 — was a SharedPreferences vs DataStore migration issue
- FCIC form version header showing "2021-R3" instead of "2024-R1" — this was bad, thank you to everyone who reported it

### Changed
- Bumped min Android to 10 (API 29). Sorry for anyone still on 9, it's time

---

## [2.7.0] - 2026-03-18

### Added
- **FCIC worksheet generation** — full support for 2024-R1 form spec (AP-501)
- Background sync every 8 minutes when on WiFi
- Claim photo compression setting (low/medium/high) to help adjusters in rural areas with limited upload bandwidth
- Deep link support for `adjusterpilot://claim/{id}` — useful for the dispatch integration

### Fixed
- Route optimizer not accounting for ferry crossings on coastal routes (AP-489, reported by Keys team)
- Several crashes related to null policy numbers on legacy imported claims

<!-- TODO: write up the migration notes for 2.7.0 still, blocked since March 14 — AP-503 -->

---

## [2.6.x and earlier]

Older entries archived. See `docs/legacy-changelog.txt` or git log pre-tag `v2.6.9`.