# Resume Quest

Resume Quest is a single-page, gamified resume builder. Complete career quests, earn career points, and build a live resume preview in your browser.

## Features

- Six guided resume quests:
  - Identity
  - Career Summary
  - Experience
  - Education
  - Skills
  - Extra Achievements
- Live resume preview that updates as you type
- Career points and replayable quest rewards
- Progress tracking across Rookie, Pathfinder, Career Crafter, and Resume Hero levels
- Upgrade shop with three purchasable boosts:
  - **Point Amplifier** — increases all quest rewards by 25% per level
  - **Momentum Engine** — earns passive points while the page remains open
  - **Finish Line Boost** — adds 50 points to every completed quest
- Automatic progress saving through browser `localStorage`

## Running locally

Open `index.html` directly in a browser, or serve the repository with any static HTTP server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Data and privacy

Resume Quest runs entirely in the browser. Resume values, quest progress, points, and upgrades are stored in `localStorage` on the current device; no account or backend is required.
