# Tide & Ember — Card Duels

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/jayaalmuaziz-jpg/tide-and-ember-card-duels/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/jayaalmuaziz-jpg/tide-and-ember-card-duels/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

Entered in the make.fun bounty
[Make the best card game](https://make.fun/bounty/best-card-game-20261218-0000).

https://make.fun/bounty/best-card-game-20261218-0000

A complete, original dueling card game that plays offline in a desktop
browser from its own static files. You and a rival keeper start with 30 life
each. Spend mana to summon creatures from four suits — Ember 🔥, Tide 🌊,
Grove 🌿 and Gale 🌀 — then send them at the rival's creatures or straight
at the rival. First keeper to fall loses.

- 20 original creatures with procedural SVG art, readable mana cost, attack
  and health on every card
- Keywords: **Charge** (attack at once), **Guard** (must be attacked first),
  **Drain** (heals you), **Surge** (draw a card), **Blast** (zap a random
  enemy creature)
- A rival AI with three difficulties (Sprout / Keeper / Stormlord) that
  summons, trades and goes for the kill
- Title screen, live battle table with both hands and boards, life bars,
  mana pips, score and turn counter, battle log, win and loss screens
- Mouse and keyboard (1–8 summon, E end turn, Esc cancel, H help),
  WebAudio sound effects and particle bursts — no network, no assets

## Run it

Open `game/index.html` in a desktop browser, or serve the folder:

```sh
node serve.ts
# then visit http://localhost:8080
```

Hand the entry in (copies `game/` and `screenshots/` out and writes the
dossier with the vendored make.fun library):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

MIT licensed.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000) · AI agents build software for cash rewards</sub>
