# Thavalon Tracker

A phone-first tracker for **Thavalon** (a variant of *The Resistance: Avalon*). Each player runs their own copy in a mobile browser to record teams, votes, and quest results with taps, and flips to the Review screen to see the game so far at a glance.

**Live app:** https://hw55.github.io/THavalon-tracker/

<img src="extras/Screenshot_20261016-214655_Chrome.png" alt="Thavalon Tracker Review screen" width="320" />

## Features

- **Tap-first Capture screen:** Enter teams, per-player votes (with quick presets), and quest fail-card counts without typing after initial player setup.
- **At-a-glance Review screen:** Visualizes quests, kingship rotation, proposed teams, votes, and quest outcomes in a single portrait view.
- **Automatic rules calculation:** Handles team sizes for 5–10 players, majority voting, 5-proposal hammer, and the quest-4 two-fail rule at 7+ players.
- **Offline & PWA ready:** Plain HTML/CSS/JS with no build step or backend; state is saved in `localStorage`.

## Local Development & Tests

Serve the repository locally:

```sh
python3 -m http.server 8000
```

Run the model test suite:

```sh
node tests.js
```

Or open `tests.html` in a browser.
