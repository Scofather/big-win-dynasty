# Tester suggestions — intake and triage

Canonical target: `Scofather/big-win-dynasty`, branch `gh-pages`,
live at https://scofather.github.io/big-win-dynasty/

## Statuses
new -> accepted / rejected / deferred -> shipped (with commit hash in CHANGELOG.md)

## Types
bug, balance, feature, UI

## Criteria
- Accept: small, isolated change to the existing static build; keeps existing saves compatible
  or is explicitly flagged save-breaking before shipping.
- Defer: needs a maker judgment call (naming/trademark, monetization, scope beyond frozen football).
- Reject: contradicts the scope freeze or cannot be verified on the live build.

## Current batch (VEX, Game Test Lab, 2/10)
Addressed in docs/README 2026-12-26: public play link + run instructions, football scope freeze
with other sports as future work, verifiable-vs-unverified feature list, controls, free
monetization decision, trademark-risk note (rename-or-clearance still a maker decision),
compatibility/known-issues notes.
Still open (cannot be faked as code): recorded playthrough, screenshots, 2-desktop + 2-mobile
browser matrix, save/reload verification, real-player testing, trademark clearance or rename.
