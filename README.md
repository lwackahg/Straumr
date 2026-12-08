# Straumr

**Living water for Valheim: water physics, flowing rivers and working dams.** Rivers run white, the sea rises and falls with the tide, and you can dam a river and watch the pond fill and pour over your wall.

Screenshots: [GALLERY.md](GALLERY.md)

Straumr runs on Valheim's own worlds and shows best on Riverheim's. **It requires only BepInEx:** no framework, no library and no config mod. This is a **beta** (0.1): it works, and it is still being tuned.

> **Want more?** The full guide (every feature, setting, command and known issue) is on GitHub: [GUIDE.md](https://github.com/lwackahg/Straumr/blob/v0.1.7/GUIDE.md). The API for mod makers is there too: [API.md](https://github.com/lwackahg/Straumr/blob/v0.1.7/API.md). Questions and bug reports: the [Straumr Discord](https://discord.gg/bU9AD8hb8M). Every version's changes: [CHANGELOG.md](https://github.com/lwackahg/Straumr/blob/v0.1.7/CHANGELOG.md).

## New in 0.1.7

- **Free water (beta, on by default):** where a dam's pond runs round the dam over land, real water runs over the ground there, your digging included.
- **A dam can have up to 4 ways round,** and the server acts on a door, a dig or a piece placed or broken near a dam within about a second.
- **Swimmers, logs and floating things are carried** through a breach and over a spilling crest.
- **Cofferdams are on:** a closed ring of walls standing in water drains by itself; a sign reading "wet" keeps its water.
- **Floods are on by default,** far ponds are drawn to their shore, and ponds and falls freeze with Seasonality (*lab only*).
- **Falls are one sheet** that follows each piece's real shape, with a new daylight look (odd shapes may still look weird: see Known issues).
- **Basins under the falls keep their water,** and thin water on a deck runs to the edges it leaves by.
- **A new settings layout** (15 sections; your values carry over, but floods turn on) and a quieter console and log, a switch per log type.
- **Dedicated servers:** other mods get real answers from the API within about half a minute, from the same river field a hosted game builds.
- **Fixes:** a dam across a steep river is no longer read as a cofferdam, Atlas Pirate Ships are no longer thrown across the sea, and self-tests are out of the release file.

**How it was checked.** Self-tests, lab servers, a re-mesh of captured scenes, and one player's play on a dedicated server. **Not** tested with a group of players. All changes: [CHANGELOG.md](https://github.com/lwackahg/Straumr/blob/v0.1.7/CHANGELOG.md).

## What it does

**Rivers and their levels.** Every river flows from its source to its mouth, faster where it narrows. Rivers stand above the sea. Where fast water runs shallow it turns white, and it shoves and dunks swimmers. In a slot (the Strid) the water below can pull a swimmer under for half a second. You can always walk out. With Seasonality rivers rise in spring and fall in winter. Everyone on a server sees the same water.

**Dams and ponds** (experimental). Build a wall across a river, bank to bank, and a pond backs up behind it until it spills over the lowest part of the wall, or round its end. Break the wall and the pond falls through the gap. A door in the wall is a sluice gate.

**Cofferdams** (experimental). Wall off a patch of river, lake or sea, standing above the water. The water inside drains. Break the ring and it comes back. **Kept pools** (experimental): dig a basin, let river water in, then fill the channel in. The basin keeps its water.

**Floods** (on by default since 0.1.7). Rain raises the rivers: creeks first, great rivers later.

**The sea and tides.** Wind-driven currents run along the coasts. The tide moves the sea up to 0.6 m, twice a game day. Whirlpools off tidal straits can pull you under. `straumr atlas` shows the rivers, currents and tides of any seed. Other mods can read the water through a public API.

## The builder's limits

- The server holds 16 dams, 64 kept pools and 64 cofferdams. The next one is not taken. Only the server's console and log say so, once. Every player's walls count toward the 16, so one player can take them all. <!-- xr:cofferdamcap -->
- A dam's wall must cross the river from bank to bank, 10 cm or more over its ordinary level. Raised ground alone is not a dam.
- A pond is judged up to about 2 km from its dam. A pond stands up to 60 m over the sea by default. A cofferdam ring is judged in one 128 m square.
- Fences and other pieces with real gaps (at least 15 % open in their collision) let river water through, slowed, and do not hold a dam or close a ring. A fence, gate or ladder does not hold back a pond's water or a basin's; falling water is drawn straight through it.
- Free water carries 6 dams at once, the ones nearest a player. A way round it cannot carry keeps the old flat ribbon and is tried again after 60 s.
- If the join message passes 400 KB, a joining game gets no dams and no pools. 16 dams that each cover about 0.4 km² of pond reach that line.
- **Situational: an old world.** A dam on a steep river that an older version held as a drained ring heals by itself: at the first look after loading, the ring fills from the river and the dam's pond rises again. Measured once in the lab, at one place.
- More limits are in the [guide](https://github.com/lwackahg/Straumr/blob/v0.1.7/GUIDE.md#limits).

## Install

- Install Straumr on the server **and** on every player's game.
- Another Straumr version gets a notice on screen, not a refusal. A game and a server on different versions were not tested together: use the same version on both.
- **From 0.1.6:** a world saved by 0.1.6 loaded on 0.1.7 with no world damage and no error (tested). Going back to 0.1.6 and up again also gave no error, but 0.1.6 drops what it cannot read: see the next point.
- **Do not go back to 0.1.6 on a world saved by 0.1.7.** 0.1.6 holds at most 16 ways round a pool and reads basin shapes 2 to 5 only. It drops a kept-pool line it cannot read, and its next save writes the file without it. So every pool this version writes with 17 to 64 ways, and every shape-6 basin (the basins under falls), is lost for good if the world goes back to 0.1.6.
- **From 0.1.6: dams or kept pools gone after a restart?** 0.1.6 could fail to read its file once and then save an empty one. The old file is not deleted. It is in `BepInEx/config/Straumr-water/`, named `<world>.txt.kept-<date>-<time>` (kept pools) or `<world>.dams.txt.kept-<date>-<time>` (dams). Close the game (and stop the server). Delete or move the new `<world>.txt` or `<world>.dams.txt`, then rename the kept file back to that name.
- **If something looks wrong,** search `BepInEx/LogOutput.log` for `ALARM` and send those lines with your report. Each one names what went wrong and where. An ALARM is written once per cause, then counted.
- Settings are in `BepInEx/config/wackah.straumr.cfg`. All of them are in the [guide](https://github.com/lwackahg/Straumr/blob/v0.1.7/GUIDE.md#settings).

## Works with other mods

**It requires only BepInEx.** Everything here is optional. Details, and the settings that turn Straumr's part off: the [guide](https://github.com/lwackahg/Straumr/blob/v0.1.7/GUIDE.md#works-with).
- **Vanilla worlds:** Straumr works on them; dams and ponds come alive on Riverheim's rivers, which stand above the sea.
- **Riverheim 1.2.x and 1.3.x** both work. Back up your world before you change Riverheim's version.
- **Rivers and Lakes 1.2.1 and 1.3.0** were tested with it; Straumr puts currents in its rivers and lakes.
- **Seasonality:** Straumr's ponds and falls freeze with it (*lab only*).
- **NorgerWater:** Straumr steps aside by itself, but its tide is flattened. Not tested in game.
- **Atlas Pirate Ships:** fixed in this version: its ships get no current until a player takes the helm.
- **ValheimRAFT:** its vehicles are carried by currents (`[01 Start here] Boats` = 0 stops that). Also tested: Expand World Size.
- **Undertow, Fires Valheim Galaxies and shudnal's Seasons:** not tested; boats and swimmers could be carried twice.

## Read before you start

- **Dams, cofferdams, kept pools, free water and floods are ON by default.** On load, walls you built across a river become dams, and closed rings start to drain. To keep a world as it is, set `DamsEnabled`, `CofferdamsEnabled`, `PoolsEnabled`, `FreeWaterEnabled` and `FloodsEnabled` to false (all in `[01 Start here]`). On a server, use the server's config.
- **The water can hurt a player.** Whirlpools and the Strid pull swimmers under, white water shoves them, and a hole low in a dam's wall pulls swimmers through it. To turn these off, set `[05 Sea] Whirlpools` and `[06 Swimmers] Strid`, `Rapids` and `Wading` to 0, and `[09 Building] DragUnder` to false.
- **Back up `BepInEx/config/Straumr-water` with the world.** Dams, kept pools and free water each keep a file there, written with the world's save.
- **If you remove Straumr,** your world loads as before. Tested on a lab server: a world saved with dams, a kept pool and a cofferdam was started without Straumr and loaded every object, with no new error. Your walls stay as walls; the ponds and drained rings are plain Valheim water again (that last part was not looked at in a game). Straumr's files stay in `BepInEx/config`.

## Commands you need most

Type `straumr` commands in the console (F5). `straumr here` shows the water at your feet. `straumr report` writes a file about the water where you stand: send it with a bug report. `straumr scenedump` (needs `devcommands`) saves the world round you for offline review: use it for anything wrong with the water you see.

## Known issues

Tiers: **Breaking** (a crash, a broken save, or water plainly wrong in ordinary play), **Noticeable**, **Situational**, **Minor**. No known Breaking issues.

- **Noticeable:** current and foam can pour out of, or into, one spot mid-river (springs and drains), most on worlds with 1.2-style rivers.
- **Noticeable:** odd shapes may still look weird: logs, beams, fences, gates, pieces with holes, and round or corner edges can give thin strips, gaps or a sheet in a wrong place. <!-- xr:openness -->
- **Noticeable:** building at a large dam with falls can stutter while you place or remove pieces.
- **Noticeable:** water over a block that stands on the crest can look like a glass dome.
- **Noticeable:** ragged strips of water can hang under a deck. <!-- xr:recordmask -->
- **Noticeable:** seams can show between neighbouring falls. <!-- xr:films -->
- **Noticeable:** a deck or block that catches only a little water sheds it as a full white sheet.
- **Noticeable:** thin water running down a natural bank can be cut into teeth by the ground.
- **Noticeable:** a wide sheet can show a comb of narrow dark gaps above a deck's far edge.
- **Noticeable:** after a piece change the falls follow in two to three seconds and the pond's edge in up to eight. When a dam breaks, the drawn pond drops in steps and can stand up to a metre too high for some seconds.
- **Situational:** on steps stacked one over another, a little falling water can stop on a step. <!-- xr:shelves -->
- **Situational:** on a server with nobody online, a dam's flow waits for a player to come. <!-- xr:riverread -->
- **Situational:** on a top fed by a strong fall, the heavy falls off its sides sit near where the water lands.
- **Situational:** after you break the upper of two close dams, the two sides of its gap can stand at different levels for some minutes.
- **Situational:** on a very large build, the falls can take some seconds to appear after you arrive, and the pond's edge settles when they do.
- **Situational:** Seasonality's ice with Straumr's ponds was checked in the lab only.
- **Minor:** a wet top whose every edge stands higher than its water pours over them without filling up first.
- **Minor:** after a server restart, a pond that was filling or draining can come back a little lower for a few seconds.
- **Minor:** after going back to 0.1.6 and up again, the log can show one "invariant 3" line for a dam; the dam works.

More known issues, with their numbers and causes, are in the [guide](https://github.com/lwackahg/Straumr/blob/v0.1.7/GUIDE.md#limits).

## Not in 0.1.7

- A pond does not raise the river above it (no backwater yet).
- A kept pool does not trade water with a dam's pond through a gap dug between them. The gap holds: no water passes it either way.

**Also on:** [Thunderstore](https://thunderstore.io/c/valheim/p/Wackah/Straumr/) · [Hexium](https://valheim.hexium.gg/mods/Wackah/Straumr) · [Nexus Mods](https://www.nexusmods.com/valheim/mods/5130)

## Thanks

Inspired by the river worlds of Riverheim and the waterfalls of Rivers and Lakes. Go give them a look:

- **Riverheim:** [Thunderstore](https://thunderstore.io/c/valheim/p/Gurebu/Riverheim/) · [Discord](https://discord.gg/ES3J7mu6kW)
- **Rivers and Lakes:** [Thunderstore](https://thunderstore.io/c/valheim/p/Voxheim/RiversAndLakes/) · [Discord](https://discord.gg/vuHnDRqfjn)

Built with help from Claude, Anthropic's AI.
