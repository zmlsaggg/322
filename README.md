# 322 — Backroom

A browser-based pixel-art sports-business management game set in a fictional competitive scene.

## Run
Open `index.html` in a modern browser. No build step, dependencies, API keys, or backend are required.

## Deploy
The repository includes a GitHub Actions workflow for GitHub Pages. Enable **Settings → Pages → Build and deployment → GitHub Actions** once. Pushes to `main` publish the static site.

## Build 0.2.0
- Six selectable sports disciplines.
- Negotiable agents with individual motivations, loyalty, ambition, and contract prices.
- Club acquisition and a growing asset portfolio.
- Six-round league season with a generated home/away fixture list, match simulation, standings, form and season champion.
- Player/roster influence on match strength, club morale, and training-centre upgrades.
- Rival syndicates with relationship scores and diplomatic meetings.
- Sponsor contracts with reputation requirements and recurring income.
- Weekly operating statement covering sponsorship, club revenue, wages, and maintenance.
- Fictional virtual market positions, reputation, influence, event journal, and local saves.
- Responsive dark pixel-inspired management interface.

## Game boundaries
All sports, clubs, characters, negotiations, and market systems are fictional. Market positions use virtual in-game currency only; there are no real-money wagers, real sporting events, external bookmaker integrations, or instructions for manipulating actual competitions.

## Save data
Campaign data is stored in the browser's `localStorage`. It stays in that browser profile and is not synced between devices. Use the in-game save control; the game also writes a save when the page is closed.
