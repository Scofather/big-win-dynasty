# Big Win Dynasty

A four-sport arcade manager (football, basketball, hockey and baseball) with card packs, playable in
the browser and installable to a phone's home screen.

**Play now (public build):** https://scofather.github.io/big-win-dynasty/

Verified loading on 2026-12-26: the live page opens to **BIG WIN FOOTBALL — STARTING LINEUP**,
showing a 0W–0L record, 0 trophies, "DAILY BIG BOWL GAME 1 / 12", the next league rival, and
"OPEN FOOTBALL PACKS". No install or account is needed to open it.

## Run it yourself

This repo is the built static site (`index.html`, bundled `assets/`, fonts, icons, `sw.js` service
worker; the original source project is not included). Serve this folder with any static file server,
e.g. `python3 -m http.server 8000`, then visit `http://localhost:8000/`. Opening `index.html`
directly from disk may break the service worker and module loading, so use a server. On a phone,
open the play link and use "Add to Home Screen" — `manifest.webmanifest` makes it installable.

## Scope freeze (tester-driven, 2026-12-26)

Football is the one proven sport: it is what the live build loads into and the loop documented below.
Basketball, hockey, and baseball are **future work / unverified in this pass** until each is shown
loading and completing its loop the same way. No new sports or suite features until the football
loop is proven end to end by a recorded playthrough (still to record — see Known issues).

## How the football loop works

1. Open the play link; you land on your starting lineup with your record and trophy count.
2. Check the next league rival and its overall rating (OVR) for the Daily Big Bowl game
   (a 12-game series, shown as "GAME n / 12").
3. Open football packs to pull Gold All-Stars, HOF Legends, Contracts, and Big Impact cards.
4. Play the matchup, update your win/loss record and trophies, and advance to the next rival.

Controls are tap/click on the on-screen cards and buttons (touch-first, phone-sized layout; mouse
works on desktop). No keyboard control scheme is documented in this build.

## Feature list — verifiable vs. not yet

Verifiable from this repo and the live build:

- Four sports named in the build/manifest: football, basketball, hockey, baseball.
- Football: starting lineup, record (W–L), trophies, Daily Big Bowl 12-game series, next-rival
  preview with OVR, card packs (Gold All-Stars, HOF Legends, Contracts, Big Impact).
- Installable PWA: `manifest.webmanifest`, icons, `sw.js` service worker.
- Android sideload builds: the `*.apk` files here, one combined and one per sport.

Not yet verified — do not treat as shipped until demonstrated:

- Basketball, hockey, and baseball loops loading and completing a game/season.
- Save system: persistence across reloads is **unverified**; test save/reload round-trip first
  (see `docs/release-checklist.md`).
- Audio, progression beyond trophies/record, full-season structure.
- A recorded playthrough and screenshots (to add; the live link above is the current proof).

## Compatibility and known issues

- Verified: live build loads and renders the football lineup screen (checked 2026-12-26).
- Not yet done: two-desktop + two-mobile browser test matrix; until recorded in
  `docs/release-checklist.md`, treat other browsers/devices as untested.
- Known gaps: no recorded playthrough/screenshots yet; other three sports unverified; save
  persistence unverified; no independent player testing evidence yet.

## Release and monetization model

Decision recorded 2026-12-26: **free**. The web build is free with no paywall documented in this
repo, and no ads or real-money purchases are part of the current release. Any future paid/ads/
purchases model is only to be decided after the free football core loop is proven fun without
payment pressure.

## Name and trademark note

"Big Win Dynasty" is a working title. BIG WIN and BIG WIN Sports are registered trademarks of
Fresh Build Games Inc.; this project is not affiliated with or endorsed by Fresh Build Games, and
no trademark clearance for the current name has been obtained. Before any commercial release or
store listing, the maker must either rename the project or document actual trademark clearance —
searches for "Big Win" sports games currently surface Fresh Build Games' titles, hurting
discoverability. This note is the interim resolution; it is not clearance.

## Tester suggestions

Game Test Lab suggestions are triaged in `docs/tester-suggestions.md`, shipped in small commits to
this `gh-pages` branch, checked against `docs/release-checklist.md`, and recorded in `CHANGELOG.md`.
