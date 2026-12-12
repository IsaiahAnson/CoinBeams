# CoinBeams

CoinBeams is a UE4SS Lua mod for Grain Rot (UE 5.7) by Mentalize. It puts loot beams on gold and artifact
coins and a rarity-coloured light under valuables, and boosts the game's own rarity sparkle. It is purely
client-side visuals. `README.md` and `CHANGELOG.md` are the promise to users; the comments in the script
record the crashes already found and why each limit exists.

## Parts

- `Mods/CoinBeams/Scripts/main.lua`: the whole mod. Settings live in the `CFG` block at the top.
- `Mods/CoinBeams/enabled.txt` loads the mod. `UE4SS_Signatures/`: the UE 5.7 AOB signatures.
- `manifest.json`: the Thunderstore manifest (version, description, `GrainRot_UE4SS` dependency).

## Commands

- Draw the card offline: `python tools/make_downloads_card.py --out card.svg --downloads 1234 --version 1.0.0`
- There are no tests. A change is checked in game, with the result in `UE4SS.log`.

## Rules for every change

1. **Client-side visuals only.** Nothing is replicated, no gameplay value changes, friends don't need the mod.
2. **Lights never cast shadows, and budgets stay capped:** `MAX_ITEM_LIGHTS`, `MAX_ITEM_MARKERS`,
   `MAX_SPARKLE_COPIES`. Removing or sharply raising a cap needs a reason in the PR; a component burst on
   load crashed the game before.
3. **Nothing touches a level that is still streaming.** Sparkle and light work waits for `FX_SETTLE_FRAMES`,
   and the first sweep waits for `SWEEP_WARMUP`. Don't shorten or bypass these gates.
4. **The shared sparkle asset is patched once.** `G.curvesScaled` is never reset on level change; resetting
   it would multiply the size curves again every dungeon.
5. **Known crash shapes stay out.** No `K2_Set*Location` or `FHitResult` out-params, no `LoopAsync` or
   `ExecuteWithDelay` timers, no key APIs. Hooks register lazily inside `pcall`, under the error cap.
6. **No sparkle copies.** `SPARKLE_COPIES` stays `0`: a spawned copy keeps the shared effect's purple tint and
   stains white and blue items.
7. **Defaults users rely on.** All four tiers marked (`OUTLINE_MIN_QUALITY = 0`, `OUTLINE_MAX_QUALITY = 3`),
   `ITEM_BEAMS` off (misaligns on wall items), README colour table matching the `OUTLINE_*` colours.
8. **Track only this mod's own lights.** The double-light check must not ask whether an item already has a
   light component; every lamp does.
9. **Version in three places.** A release bumps `version_number` in `manifest.json`, the README "Version
   catalog" and `CHANGELOG.md` together. The `loaded v...` log number is the script's own build counter.

## Working rules

- Never commit to `main`. One topic per branch and pull request.
- Don't edit `UE4SS_Signatures/` in a feature change. No personal values in code, logs or commit text.

## Reviewing a pull request

- Check the change against the rules above first, then look for bugs.
- Say which rule a finding breaks and name the file and line.
- Flag a new `CFG` setting or changed default that the README configuration table does not mention.
- Skip style and naming, and problems that were there before the pull request.
