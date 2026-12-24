# Lantern Canal · 燃灯运河 — An Open World on the Grand Canal

[![make.fun](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/baixinlei567-lgtm/lantern-canal-open-world/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/baixinlei567-lgtm/lantern-canal-open-world/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)

Built for the make.fun bounty: https://make.fun/bounty/best-open-world-game-20261224-0000

A hand-drawn open world set in Tongzhou, where the Grand Canal ends and the
Randeng Pagoda (燃灯佛舍利塔) has guided grain boatmen home for centuries.
One pagoda, one river, 3,700 li of road home.

## The world

- **3600×2600 open map** — the winding Grand Canal, 3 stone arch bridges,
  9 landmarks: Randeng Pagoda, West Market, Tower-Elm Forest, Imperial
  Granary, Zhangjiawan Port, Canal Village, Golden Fields, Bell Peaks,
  South Dock. Minimap + full map (M), landmark discovery, objective arrow.
- **5-chapter quest chain** — meet Dengdeng the pagoda spirit → gather
  5 river lanterns → haul grain from Zhangjiawan to the Imperial Granary →
  calm 3 river spirits → light the pagoda's 2,248 bronze bells.
- **Sail the canal** — board the boat at the dock (E), cruise the whole
  river, disembark on either bank.
- **Live systems** — day/night cycle with fireflies, rain weather,
  8 wandering NPCs with bilingual dialogue, river-spirit combat
  (fiercer at night), fishing (F, golden carp!), 12 collectible lanterns,
  coins, healing herbs, levels, stamina sprint, localStorage save.
- **Zero external assets** — every pagoda tier, lantern, tree and spirit
  is drawn in code on canvas; sound is WebAudio-synthesised.

## Controls

| Key | Action |
|---|---|
| WASD / Arrows | Move |
| Shift | Sprint (stamina) |
| E | Talk / board boat / interact |
| Space / J | Sword attack |
| F | Fish by the canal |
| 1 | Eat herb (+4 HP) |
| M | Map |
| H | Help |
| Touch | Left-half joystick + on-screen buttons |

## Run

Open `game/index.html` in any browser, or serve the repo root with the
bundled `main.ts` / `serve.ts` kit entry.

## Screenshots

![Start](screenshots/1-start.jpg)
![Explore](screenshots/2-explore.jpg)
![Quest](screenshots/3-quest.jpg)
![Night](screenshots/4-night.jpg)

MIT License.
