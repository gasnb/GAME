# Echoes of the Surface

A 2D top-down **scavenger / extraction shooter** with an industrial base-building
meta-game. Raid the dead surface for scrap and Ark-cores, haul it home to **the
Vault**, and rebuild: factories, hydroponics, a weapon workshop, a scrap dog —
then go back up and take more.

Built as a **single, self-contained HTML file**. All art is **procedural pixel
art drawn in code** — there are no image files to load. Just open it.

```
index.html          ← the full game (Vault hub + Surface raid). Double-click to play.
prototype-raid.html ← the original raid-only prototype, preserved for reference.
ASSETS.md           ← art-direction bible + ready-to-paste Higgsfield / image-AI prompt pack.
```

## Run it

Open `index.html` in any modern browser (Chrome, Firefox, Edge, Safari). No
build step, no server, no dependencies. Progress saves automatically to
`localStorage` in that browser.

## The loop

1. **The Vault** (hub) — walk up to a station and press **E** to use it.
   Spend loot to build factories, plant crops, craft meds, repair/upgrade
   weapons, buy blueprints, and tune your scrap dog.
2. **Deploy** at the Elevator → **The Surface** (raid).
3. **Raid** — loot the ruins, crack an **Ark** for rare cores, then reach the
   **EXIT pad** and survive the machine assault until extraction.
4. Back home, your loot is banked, factories have produced while you were gone,
   and crops have grown. Gear up and go again.

## Controls

**Vault** — `WASD`/Arrows walk · `E` use station · `Esc` close panel

**Raid** — `WASD` move · `Mouse` aim · `Click` fire · `1`-`4` switch weapon ·
`R` use medkit · `E` crack Ark · `Space` lock the splice · `F` dog fetch ·
`Q` dog bark (distract machines)

## Systems implemented (from the design doc)

| Design-doc system | In game |
|---|---|
| The Vault hub | Walkable base with 12 interactive stations + camera |
| Core Generator (power) | Power budget; factories/tanks draw power; brownout if overdrawn; upgradeable |
| Scrap Refinery | Passive factory: scrap → alloy in real time (and offline) |
| Ammo Press | Passive factory: scrap → ammo in real time |
| Hydroponics & farming | Up to 4 tanks; plant herb/fungi using water + fertilizer; grow + harvest |
| Med-Station | Craft standard / potent medkits from crops |
| Weapon Workbench | Per-weapon condition, repair, damage upgrades, blueprint assembly |
| Stash | Persistent storage overview of all resources + base status |
| The Smuggler | Buys/sells lead, sells ammo |
| The Scrap Engineer | Sells blueprints (Gauss, Chem-Flamer, factory Mk-II) |
| The Botanist | Buys crops, sells seeds/fertilizer/water |
| Pet / Scrap Dog | Integrity, repair/rebuild, 3 selectable behaviour cores (buffs), fights/fetches on raids |
| Arks | Splice mini-game; spill cores + parts; spawn defenders |
| The Machines | Ticks (explosive), Hunter (vision cone), Drone (flying) |
| Weapons | Scrap Shotgun, Nail Gun, Gauss Rifle (pierces), Chem-Flamer (cone) |
| Extraction | Trigger alarm, hold the pad against escalating waves, lose unsecured loot on death |
| Persistence | Full economy saved between raids + offline factory progress |

## Art / assets

All in-engine visuals are generated procedurally in the `draw*` functions using a
shared palette (see `const C` in `index.html`). Nothing is loaded from disk.

For **concept art, key art, store/marketing assets, and a cinematic trailer**,
see **[ASSETS.md](ASSETS.md)** — a complete, style-locked prompt pack written for
**Higgsfield** (and usable with any image/video model). It shares the game's exact
hex palette so generated art stays consistent with what renders on screen.
