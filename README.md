# Neon Drift

A quick neon arcade game for 2-minute phone sessions.

Drag (or use arrow keys / WASD) to steer the ship, grab amber orbs to build streaks, dodge magenta shards across escalating levels, and pick up shields and hearts to survive.

## Features

- Three speeds: Chill (×1), Normal (×2), and Turbo (×3 scoring)
- 3 lives, pause, and synthesized sound effects with a mute toggle
- Escalating levels
- High-score table, best score, games played, and total orbs saved in browser `localStorage`

## Play locally

Open `index.html` in a browser, or serve this folder with any static file server:

```bash
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## Deploy

This is a dependency-free static site. Deploy the folder to Vercel or any static host; `index.html` is the entry point.

> Note: this public static version stores high scores in each browser's `localStorage`, unlike the Muse Library version, which stores them in the app's own data.
