# Echoes of the Surface — Art Bible & Higgsfield Prompt Pack

This is the asset-generation companion to the game. The game itself renders all
sprites/tiles **procedurally in code** (no image files), so this pack is for the
art you generate *outside* the engine: **key art, concept sheets, store/marketing
assets, icons, and a cinematic trailer**.

Every prompt is written to be pasted straight into **Higgsfield** (Soul for
stills, the video tools for the trailer) — but the tokens are model-agnostic and
work in Midjourney / SDXL / Flux / Runway too.

> When Higgsfield is connected as a tool in the session, these same prompts can be
> fired directly. As of writing, the connector was not attached to the live
> session, so this file is the portable hand-off.

---

## 0. Global style block (paste into EVERY prompt)

Keep this identical across generations so the whole set looks like one game.

```
STYLE: 2D top-down pixel art, "industrial scrap / junk" post-apocalypse,
low-resolution sprite aesthetic, limited palette, hard pixel edges, no anti-alias,
chunky dithering for shadows, grimy rusted metal, oily highlights, volumetric
underground gloom with a single hazard-yellow key light, heavy vignette.
NEGATIVE: smooth gradients, 3D render, photorealism, blur, modern UI, text,
watermark, lens flare, anime, cute mascot.
```

### Locked palette (use these exact hex values)

| Role | Hex |
|---|---|
| Ground / dark | `#13181a` `#171d1f` `#0e1213` |
| Steel / walls | `#3a3f44` `#525960` `#23272a` |
| Rust accent | `#b5652d` `#d98a3f` `#7a4322` |
| Acid green (power/UI) | `#8fd14f` |
| Hazard yellow | `#f2c12e` |
| Alarm red | `#e3431f` |
| Core / tech cyan | `#5fd0c0` `#36c5e0` |
| Ink / text | `#d7d2c4` `#8a8478` |

Aspect ratios: key art `16:9`, store capsule `16:9`, character/enemy sheets
`1:1` on a flat `#15181a` background, icon sets `1:1` grid, phone wallpaper `9:16`.

---

## 1. Logo / wordmark

```
{STYLE BLOCK}
A game logo wordmark reading "ECHOES OF THE SURFACE", stamped industrial stencil
typeface on a scratched rusted steel plate, hazard-yellow #f2c12e lettering with
alarm-red #e3431f edge wear, rivets in the corners, faint acid-green #8fd14f
power glow behind the letters, black background, centered, emblem style.
```

## 2. Key art / cover (16:9)

```
{STYLE BLOCK}
Hero key art: a lone scavenger in a patched gas-mask helmet with a glowing acid-
green visor stands at the mouth of a flooded concrete elevator shaft, looking up
toward a sliver of poisoned daylight on the dead surface. Behind/below: the warm
cluttered glow of "the Vault" — pipes, a humming reactor core, hydroponics tanks
of radioactive fungi. A small patchwork "scrap dog" robot at their heel. Distant
silhouettes of machine enemies against the skyline. Cinematic, moody, hazard-
yellow key light, deep vignette. 16:9.
```

## 3. Establishing shot — THE VAULT (16:9)

```
{STYLE BLOCK}
Top-down cutaway of an underground survival base "the Vault": a central pulsing
reactor core (acid-green), a scrap refinery and ammo press venting steam, a rack
of hydroponics tanks glowing green and purple, a weapon workbench, three NPC
trader stalls, a scrap-dog pen, and a hazard-striped freight elevator. Rusted
catwalks, cabling, oil stains, single warm light source. Cozy-industrial,
lived-in, junk aesthetic.
```

## 4. Establishing shot — THE SURFACE (16:9)

```
{STYLE BLOCK}
Top-down view of a dead-world ruin at night: cracked asphalt, toppled rusted
walls forming cover, scattered loot crates, a massive half-buried "Ark" capsule
fallen from space with a glowing splice panel, machine enemies patrolling. Cold
palette, hazard-yellow extraction pad pulsing in one corner, red alarm tint
creeping in. Bleak, tense, atmospheric.
```

## 5. Character sheet — THE SCAVENGER (1:1)

```
{STYLE BLOCK}
Character reference sheet, 4 directions (down/up/left/right) of a top-down pixel
scavenger: dark teal #2f3d3c jacket, leather strap #c8a86a, riveted helmet
#4a4f54 with a glowing acid-green #7fd14f visor slit, holding a makeshift gun.
Small (about 16px tall) but rendered large and crisp. Flat #15181a background,
even lighting, sprite-sheet layout.
```

## 6. Enemy concept sheet — THE MACHINES (1:1 each)

```
TICK — {STYLE BLOCK}
A small fast skittering explosive robot, crab-red #c0392b carapace with dark
#5a1f15 underplate, a single hazard-yellow #f2c12e eye-lens, stubby legs, a
blinking arming light. Menacing but tiny. Sprite sheet, flat #15181a background.
```
```
HUNTER — {STYLE BLOCK}
A boxy bipedal guard robot, gunmetal #6a7076 plating, a single glowing alarm-red
#e3431f optic that casts a vision cone, antenna, riveted armor. Slow and heavy.
Show the red vision cone in one pose. Sprite sheet.
```
```
DRONE — {STYLE BLOCK}
A small flying surveillance quad-drone, blue-grey #4a5a66 body, glowing cyan
#36c5e0 sensor eye, motion-blurred rotors, hovering with a soft shadow beneath.
Sprite sheet, flat background.
```

## 7. Companion — SCRAP DOG (1:1)

```
{STYLE BLOCK}
A loyal patchwork robot dog built from scavenged parts: tan/brown #7d6b55 panels,
exposed wiring, mismatched legs, a glowing cyan #36c5e0 eye, an antenna tail,
a salvaged license-plate collar. Friendly silhouette, junk-tech aesthetic.
Poses: idle, running/fetching, barking. Sprite sheet.
```

## 8. Weapons row (1:1 grid, icon style)

```
{STYLE BLOCK}
A 2x2 grid of top-down pixel weapon icons on dark steel slots:
(1) "Scrap Shotgun" — welded pipes and a wooden grip;
(2) "Nail Gun" — silenced, pneumatic, taped magazine;
(3) "Gauss Rifle" — long electromagnetic rail sniper with glowing cyan #5fd0c0
coils and copper windings;
(4) "Chem-Flamer" — a tank-fed nozzle leaking orange #ff7a2a pilot flame.
Clean inventory-icon presentation, consistent scale.
```

## 9. The Ark + loot (1:1)

```
{STYLE BLOCK}
An "Ark capsule": a massive scorched titanium container half-buried in rubble,
heavy riveted seams, a glowing puzzle/splice panel with cyan #5fd0c0 and hazard
#f2c12e indicator lights, faint steam. Beside it, loose loot: scrap chunks
(#b5652d), alloy ingots (#9aa0a6), and a rare glowing "power core" (#5fd0c0).
```

## 10. Crops (1:1)

```
{STYLE BLOCK}
Two hydroponics specimens in glass-and-steel tubes: LEFT a cluster of bioluminescent
"radioactive fungi", purple #b06fd1 caps with a sickly glow; RIGHT a sprig of
"medicinal herb", green #6fbf4f leaves under a grow-lamp. Backlit, tech-organic,
dark background.
```

## 11. UI / icon set (1:1)

```
{STYLE BLOCK}
A tidy grid of small flat resource icons matching the game palette: Scrap (rust
ingot), Alloy (steel bar), Core (cyan crystal), Ammo (yellow round), Water (blue
drop), Fertilizer (brown bag), Credits (gold chit), Herb (green leaf), Fungi
(purple cap), Medkit (red cross), Parts (bronze cog). Uniform 1px outline, dark
slots, readable at 16px.
```

## 12. Phone wallpaper (9:16)

```
{STYLE BLOCK}
Vertical poster: the scavenger and scrap dog silhouetted in the elevator shaft,
looking up at poisoned light, the Vault glowing below. Room for the logo at top.
Moody, cinematic, hazard-yellow rim light. 9:16.
```

---

## 13. Cinematic trailer (Higgsfield video) — shot list

Higgsfield shines at motion. Generate each beat (3–5s), keep the STYLE BLOCK in
every shot, then cut together. Suggested camera moves in brackets.

1. **[slow push-in]** Black. A single acid-green reactor light flickers on in the
   dark Vault, revealing pipes and hydroponics tanks. SFX: low hum.
2. **[top-down, static]** The scavenger straps on the helmet; the scrap dog
   powers up beside them, cyan eye blinking awake.
3. **[hard cut, handheld]** The freight elevator doors grind open onto the dead
   surface — wind, ash, a distant red Hunter optic sweeping.
4. **[tracking]** Top-down run through ruined cover, muzzle flashes, a Tick
   skitters in and detonates in a yellow burst.
5. **[orbit]** The scavenger splices a glowing Ark; it cracks open, cores spill
   out in cyan light.
6. **[whip-pan to red]** Extraction alarm — the pad pulses, machines pour in from
   every edge, the screen tints alarm-red.
7. **[low-angle hero]** The elevator rises through the shaft into a sliver of
   light. Cut to logo on rusted steel. Tagline: *"Take what the surface owes you."*

Trailer prompt seed (per shot, prepend STYLE BLOCK):
```
{STYLE BLOCK}
Top-down pixel-art animation, [SHOT DESCRIPTION], grimy industrial post-apocalypse,
hazard-yellow key light, alarm-red accents, cinematic camera move: [MOVE],
3 seconds, loopable, film grain.
```

---

## 14. How this maps to the engine

The in-game look is defined in `index.html` → `const C = {…}` (the palette above)
and the `draw*` functions. If you bring generated art *into* the game later
(splash screen, marketing build), match it to those hexes so the boundary between
concept art and real-time render stays invisible.
