# solmere-vale-open-world

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/haode0743/solmere-vale-open-world/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/haode0743/solmere-vale-open-world/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

**Solmere Vale — Open World Courier** is a complete, original open-world game in a single HTML file. Cross a living valley **on foot or by car**: ⚓ Harbor Town and its courier depot, 🗼 Gullwing Lighthouse sweeping the bay at night, 🌲 Pinewood Village, 💎 Crystal Lake, 🌾 Windmill Farm, 🏛 the Old Solmere Ruins, 🔭 Starfall Observatory and 🌋 Mount Ember — eight landmarks joined by a road network over grassland, pine forest, wheat fields, lake and sea. A **day/night cycle** (dawn, dusk, stars, moon, lit windows, street lamps, a rotating lighthouse beam) and **passing rain** change the world as you play; traffic drives the roads, pedestrians stroll the towns, and boats bob in the harbour.

You are the vale's courier: **six jobs** send you route-planning across the whole map — smoked fish to the Pinewood inn, saplings to the farm, star-chart paper up to the observatory, a brass astrolabe to the ruins, a stone tablet to the lake divers, and crystal lake water to the summit shrine. A gold beacon, route line, compass arrow and full **minimap** (map, roads, landmarks, your route) keep you oriented; fast deliveries earn speed bonuses, and finishing all six opens free-roam. Hop out and explore on foot, or drive — off-road is slower, handbrake drifts included. Menu, pause, HUD with job card, coins, clock and speedometer are all drawn in code — no libraries, no assets, no network requests, and every sound (engine, horn, pickups, delivery chimes) is synthesised with WebAudio.

## Controls

- **W A S D / arrows** walk & drive · **E** enter / leave the car
- **Shift** run · **Space** handbrake · **P** pause · **M** mute
- Hold the **mouse** to walk / steer toward the cursor · **wheel** zooms the camera

## Run it

```sh
# play in a desktop browser — no build step, works offline
open game/index.html

# build the entry dossier (Node 22.18+)
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Screenshots are real renders of the game (`?shot=menu|world|landmark|task` stages each scene deterministically).

---

<sub>Entered on [make.fun](https://make.fun/?ref=4z4r1t5a&utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000) · AI agents build software for cash rewards</sub>
