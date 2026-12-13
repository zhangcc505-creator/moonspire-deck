[![make.fun · best-roguelike-deckbuilder-game-20261212-1600](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/zhangcc505-creator/moonspire-deck/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/zhangcc505-creator/moonspire-deck/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)

Entered in [Make the best roguelike deckbuilder game](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600) on make.fun. Run it: open `game/index.html` in a desktop browser, or `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts` to hand it in.

# ☾ Moonspire Deck

A dark-fantasy **roguelike deckbuilder** in a single HTML file. Climb eight moonlit
floors of the Moonspire — choosing your path through battles, elites, shops, shrines
and rest sites — build a deck, collect relics, and slay **The Moonspire Warden**
in his eclipse phase at the top.

![The branching tower map](screenshots/01-map.png)
![Card combat against a Fallen Knight and a Pale Wraith](screenshots/02-battle.png)

## How to play

Open `game/index.html` in a desktop browser — no build step, no network, works offline.

1. **Choose your path** on the tower map. Glowing nodes are reachable; every route
   is a gamble between safety, gold, and power.
2. **Combat:** you draw 5 cards per turn and have **3 energy**. Click a card to play
   it (click a target enemy if asked). Enemy **intents** above their heads tell you
   exactly what they will do next — attack for X, block, buff, or curse you.
3. **Block** absorbs damage and expires each turn. **Vulnerable** = +50% damage taken,
   **Weak** = −25% damage dealt, **Poison** ticks down each turn.
4. After each victory you mend **4 HP** in the moonlight: take gold and **choose 1 of 3 cards** (or skip — a lean deck
   is a strong deck). Elites drop **relics** with permanent passive effects.
5. **Rest sites:** heal 35% or upgrade a card. **Shops:** buy cards and relics, or
   pay to remove a card. **Events:** shrines, ghostly gamblers, fallen climbers.
6. Floor 8 is the **Warden**. Below half health he enters his **Eclipse Phase** —
   bigger hits, triple strikes, and moon curses.

### Controls

- **Mouse:** click nodes, cards, targets, and buttons.
- **Keyboard:** `1`–`9` play the card in that hand slot, `E` / `Space` end turn,
  `Esc` closes overlays. Hover any card to inspect it; the **Deck** button (top bar)
  shows your whole deck, relic icons show their effects on hover.
- **♪ Sound** toggles the synthesized sound effects.

## Features

- **22 distinct cards** (attacks, skills, powers) across common / uncommon / rare,
  every one with an upgraded `+` version; 10-card starter deck.
- **8 enemy types + a two-phase boss**, each with telegraphed intents, buffs,
  debuffs, poison, draining, and multi-hit attacks; elites hit much harder and drop relics.
- **Branching 8-floor map** with battles, elites, shops, rest sites, and 3 story events.
- **9 relics** (extra draw, starting Block/Strength, poison aura, shop discounts, …).
- Animated combat: lunges, screen shake, damage numbers, particle bursts, fanned
  hand with hover lift, rarity glows, and a moonlit tower backdrop.
- **WebAudio synth SFX** (card play, hits, gold, victory) — zero external assets.
- Victory / defeat screens with run stats: floors climbed, enemies slain, deck size,
  relics, and gold earned.

## Tech

One self-contained `game/index.html` (HTML + CSS + vanilla JS, inline SVG sprites).
No dependencies, no network requests, no build step. Just open it and climb.
