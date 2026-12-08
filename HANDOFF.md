# HANDOFF

Rules version: 1.14
Inventory: 2026-12-08
Project language: English (product text and README)

## Goal
A Google Earth-like web app: a 3D globe with live data layers (clouds, weather, wind, aircraft, ships, earthquakes and more).

The user's own wording (2026-12-08): "Vilka öppna API:er kan vi använda för att bygga en google earth-liknande webbapp med realtidsdata? Vad finns? Moln och väder? Blåst? Flygplan? Jordbävningar? Vad mer? Jag är öppen för förslag"

## Current state
- Idea stage. No code yet.
- Candidate APIs and data sources researched 2026-12-08: see [docs/DATA-SOURCES.md](docs/DATA-SOURCES.md).
- Ideas are collected as items in [docs/BACKLOG.md](docs/BACKLOG.md).

## Next steps
1. Settle D-001 (globe engine) and D-002 (small server/cache for keys and rate limits).
2. Build a first version: globe + clouds + earthquakes + aircraft (all three data sources need no key).
3. Add more layers one at a time.

## Publishing
Not set up yet. Likely GitHub Pages for the site, plus a Cloudflare Worker for data that needs a key or caching (see D-002). Decide before the first build.

## Decisions
None yet.

## One-time actions
None yet.

## Pending adaptation
None.

## Environment notes
- 2026-12-08: Claude cloud session. Git push works; GitHub GraphQL (`gh repo view`, `gh pr list`) is blocked, the REST API (`gh api`) works.

## Inventory 2026-12-08
Repo created 2026-12-08, public, empty when inventoried: no branches, pull requests, issues or earlier documentation. Nothing sensitive found. Legal notes from the data source research are in the backlog (D-019).

## Recent entries
- 2026-12-08: Repo set up with agent rules; ideas and data sources from the first chat saved.
