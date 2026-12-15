# 322 — Backroom

A browser-based pixel-art management/tycoon prototype about the fictional business around competitive sports.

## Play locally
Open `index.html` in a browser. No build step, dependencies, API keys, or backend are required.

## GitHub Pages
The repository includes a Pages workflow. Enable **Settings → Pages → Build and deployment → GitHub Actions** once. Pushes to `main` then publish automatically.

## Prototype systems
- Six selectable sports disciplines.
- Generated agents with individual motivations, ambition, loyalty, and contract prices.
- Negotiations and recruitment with probabilistic outcomes.
- Club acquisition and portfolio management.
- Fictional betting-market positions, resolved at the end of each week.
- Network upgrades, reputation, influence, event log, and local save.
- Responsive dark pixel-inspired management interface.

All betting and match manipulation mechanics are fictional abstractions for a single-player management game. There are no real-money wagers, real sporting events, external bookmaker integrations, or instructions for manipulating actual competitions.

## Current scope
Build 0.1.0 is a playable vertical-slice prototype. It uses deterministic seeded rosters with randomized attributes and localStorage saves. Later iterations can add deeper match simulation, richer pixel art, expanded sports-specific rules, story events, rival syndicates, and balancing.
