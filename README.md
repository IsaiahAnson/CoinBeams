<p align="center">
  <img src="https://raw.githubusercontent.com/IsaiahAnson/CoinBeams/main/assets/banner.svg" width="100%" alt="CoinBeams, a Grain Rot mod by Mentalize. Find the loot worth carrying at a glance. Client-side visuals, Friends don't need it, UE4SS." />
</p>

<h1 align="center">CoinBeams</h1>

<p align="center">
  <strong>Loot beams on coins, rarity glows under valuables, and brighter in-game sparkles for Grain Rot.</strong>
</p>

<p align="center">
  <img alt="Game" src="https://img.shields.io/badge/Game-Grain%20Rot%20(UE%205.7)-0f766e?style=flat-square" />
  <img alt="Framework" src="https://img.shields.io/badge/Framework-UE4SS%20Lua-1e3a5f?style=flat-square" />
  <img alt="Scope" src="https://img.shields.io/badge/Scope-Client--Side%20Visuals-10b981?style=flat-square" />
  <a href="https://thunderstore.io/c/grain-rot/p/Mentalize/CoinBeams/"><img alt="Thunderstore" src="https://img.shields.io/thunderstore/v/Mentalize/CoinBeams?style=flat-square&label=Thunderstore&color=0f766e" /></a>
  <a href="https://github.com/IsaiahAnson/CoinBeams/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/badge/License-All%20Rights%20Reserved-d97706?style=flat-square" /></a>
  <br />
  <img alt="Lua" src="https://img.shields.io/badge/lua-%232C2D72.svg?style=flat-square&logo=lua&logoColor=white" />
  <img alt="Unreal Engine" src="https://img.shields.io/badge/unrealengine-%23313131.svg?style=flat-square&logo=unrealengine&logoColor=white" />
  <img alt="Steam" src="https://img.shields.io/badge/steam-%23000000.svg?style=flat-square&logo=steam&logoColor=white" />
  <a href="https://github.com/IsaiahAnson/CoinBeams"><img alt="GitHub" src="https://img.shields.io/badge/github-%23121011.svg?style=flat-square&logo=github&logoColor=white" /></a>
</p>

<p align="center">
  <a href="https://thunderstore.io/c/grain-rot/p/Mentalize/CoinBeams/"><img src="https://raw.githubusercontent.com/IsaiahAnson/CoinBeams/stats/downloads.svg" width="100%" alt="Download count and latest version on Thunderstore. Get it on Thunderstore." /></a>
</p>

---

**Find the loot worth carrying, without hunting pixel by pixel.** Grain Rot marks valuable items with a small sparkle. It is easy to miss in a dark room, and telling a Rare from an Epic usually meant walking up to each one and inspecting it. **CoinBeams** makes the whole system readable at a glance.

---

## What It Does

- **Loot Beams on Coins:** Every gold coin and artifact coin gets a soft, see-through pillar of light rising from it — gold beams on gold, purple on artifact. The beam always points straight up, however the coin lands, tumbles, or flies.
- **Rarity Glow Under Valuables:** Furniture, paintings, plants, lamps, and treasures each get a small coloured light at their base, in the colour of their tier. A light has no shape and no up-vector, so it sits correctly on a hanging picture just as well as on a floor prop. It never casts shadows and the count is capped per level.
- **Brighter Sparkles:** The game's own rarity sparkle is amplified rather than replaced — bigger and faster, still scattered across the item's own surface, still in the game's own colours.

---

## Rarity Colours

| Tier | Colour |
| --- | --- |
| Common | White |
| Rare | Blue |
| Excellent | Pale cyan-blue |
| Epic | Purple |

All four tiers are marked by default.

---

## Multiplayer and Safety

Purely **client-side visuals**. Nothing is replicated, no gameplay value is changed, and friends do not need the mod installed. Lights never cast shadows, particle work is capped and spread across frames, and all cosmetic work waits for the level to finish streaming before it runs.

---

## Configuration

Open `Scripts/main.lua` and edit the `CFG` block at the top.

| Setting | What it does |
| --- | --- |
| `ITEM_LIGHT` | Master switch for the rarity glow |
| `ITEM_LIGHT_INTENSITY` | Glow brightness in candelas |
| `ITEM_LIGHT_RADIUS` | How far the glow reaches, in cm |
| `MAX_ITEM_LIGHTS` | Ceiling on lights per level |
| `OUTLINE_MIN_QUALITY` | Lowest tier that gets marked — `0` Common, `1` Rare, `2` Epic |
| `OUTLINE_MAX_QUALITY` | Highest tier that counts as loot — `3` includes Excellent |
| `OUTLINE_COMMON` / `OUTLINE_RARE` / `OUTLINE_EXCELLENT` / `OUTLINE_EPIC` | Tier colours |
| `SPARKLE_SPEED` | Twinkle rate of the item sparkles |
| `SPARKLE_SIZE_MULT` | Sparkle size |
| `ITEM_BEAMS` | Optional upright beam on valuables (off — it misaligns on wall-mounted items) |
| `LAYER_COUNT`, `BASE_H`, `TIP_H` | Coin beam shape and height |

---

## Install

Use a mod manager — it handles the dependency and the file layout for you.

---

## Version catalog

### 1.3.1

- **Lamp-type valuables now get their glow:** Floor lights, lamps, and anything else that emits light were skipped entirely — the check that prevents double-lighting asked whether the item already owned a light component, which is true of every lamp by definition. It now tracks only the lights this mod adds.
- **Items no longer need to be approached or nudged first:** The game puts particle systems to sleep when you are not near them, and sleeping sparkles were being ignored, so an item stayed dark until you walked up to it or picked it up. A room now lights up as you enter it.
- Added a fallback for items that refuse a light on the first attempt, and raised the per-level light ceiling from 28 to 64 now that far more valuables are found.
- New icon.

<details>
<summary><strong>Earlier versions (1.3.0 – 1.0.2)</strong></summary>

### 1.3.0

- **Excellent tier now supported.** The game has a fourth rarity above Epic that inspects as "Excellent" and carries its own pale-blue sparkle. Every earlier version discarded those items outright, so they never got a glow. They are now marked in their own colour.
- **Furniture is marked properly.** Chairs, tables, paintings, floor lamps and plant pots were skipped because the mod only looked for treasure-class objects. It now treats anything the game attaches its rarity sparkle to as loot, which covers every sellable prop type.
- **The sparkle boost actually applies.** A component test checked a property that does not exist, so the pass that enlarges and speeds up the game's own sparkles had never once run. Sparkles are now noticeably livelier.
- Glow retuned much softer after testing — it marks the item without lighting the room.
- Sparkle colours are correct on every tier. Extra sparkle copies are no longer added, because a spawned copy keeps the shared effect's purple tint regardless of colour settings and contaminated white and blue items.

### 1.2.2

- Description corrected to match what the mod actually does.

### 1.2.1

- New icon.
- Rarity light brightness doubled.
- Sparkle density scaled to each item's measured size, so a large item reads as clearly as a small one.

### 1.2.0

- Found the real item sparkle effect — earlier versions had been enhancing the coin effect, which is why item sparkles never changed.
- Item sparkles enhanced directly, so they stay glued to the item's surface and align correctly on wall-mounted pictures.
- Added the rarity light.
- Item beams turned off by default; they sprouted out of picture frames.
- Fixed an intermittent crash on loading in.

### 1.1.2

- Fixed a crash on load caused by building far too much geometry per item.
- Item markers made much smaller; the old ones punched through ceilings.

### 1.1.1

- Valuables given a rarity-coloured marker.
- Common items included alongside Rare and Epic.

### 1.1.0

- First pass at marking valuables by rarity.
- Bigger, faster coin sparkles.

### 1.0.2

- Beams on freshly dropped coins now appear instantly instead of seconds late.

</details>

See the full release history in [`CHANGELOG.md`](https://github.com/IsaiahAnson/CoinBeams/blob/main/CHANGELOG.md).

---

## License

All rights reserved — see [`LICENSE`](https://github.com/IsaiahAnson/CoinBeams/blob/main/LICENSE).

- **Permitted:** View the source code, and download, install, and use the released software for your own personal, non-commercial use.
- **Not Permitted:** Copying, modifying, merging, publishing, redistributing, re-uploading, sublicensing, or selling this software or any portion of it (in source or compiled form, including as part of another project, mod pack, or service) without prior written permission from the copyright holder.

For permission requests, contact Isaiah Anson through GitHub (`@IsaiahAnson`).

`Copyright (c) 2026 Isaiah Anson. All rights reserved.`
