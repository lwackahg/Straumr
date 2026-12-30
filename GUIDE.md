# Straumr guide

The reference for Straumr 0.1.9. The front page is the [README](https://github.com/lwackahg/Straumr/blob/v0.1.9/README.md). The API for mod makers is [API.md](https://github.com/lwackahg/Straumr/blob/v0.1.9/API.md). Every version's changes: [CHANGELOG.md](https://github.com/lwackahg/Straumr/blob/v0.1.9/CHANGELOG.md). Questions and bug reports: the [Straumr Discord](https://discord.gg/bU9AD8hb8M).

Contents:
- [Getting started](#getting-started), [If something looks off](#if-something-looks-off)
- [The new water](#the-new-water), [Flow map](#flow-map)
- [Features](#features), [Free water](#free-water), [The river overlay](#the-river-overlay)
- [Works with](#works-with), [Multiplayer](#multiplayer), [The seed atlas](#the-seed-atlas)
- [Limits](#limits)
- [Settings](#settings)
- [Commands](#commands)
- [FAQ and troubleshooting](#faq-and-troubleshooting)
- [Known issues](#known-issues)
- [Roadmap](#roadmap)

## Getting started

### Install

1. Install **BepInEx** (BepInExPack Valheim). It is the only requirement.
2. Install **Straumr** with your mod manager, or unpack the whole zip into one folder in `BepInEx/plugins`. `Straumr.dll` and the two `StraumrWater` files must lie side by side.
3. Start the game. The rivers flow on any world, Valheim's own or Riverheim's.

Install Straumr on the server **and** on every player's game. See [Multiplayer](#multiplayer) for what the server sends and what stays yours. Other mods that Straumr works with are listed in [Works with](#works-with). None of them is required.

Another Straumr version gets a notice on screen, not a refusal. Use the same version on the server and in every game. A 0.1.8 game on a 0.1.9 server shows the old water. That was not tried with real players.

### Read before you start

- **Dams, cofferdams, kept pools, free water and floods are ON by default.** On load, walls you built across a river become dams, and closed rings start to drain. To keep a world as it is, set `DamsEnabled`, `CofferdamsEnabled`, `PoolsEnabled`, `FreeWaterEnabled` and `FloodsEnabled` to false (all in `[01 Start here]`). On a server, use the server's config.
- **The water can hurt a player.** Whirlpools and the Strid pull swimmers under, white water shoves them, and a hole low in a dam's wall pulls swimmers through it. To turn these off, set `[05 Sea] Whirlpools` and `[06 Swimmers] Strid`, `Rapids` and `Wading` to 0, and `[09 Building] DragUnder` to false.
- **Back up `BepInEx/config/Straumr-water` with the world.** Dams, kept pools and free water each keep a file there, written with the world's save.
- **If you remove Straumr,** your world loads as before. Tested on a lab server: a world saved with dams, a kept pool and a cofferdam was started without Straumr and loaded every object, with no new error. Your walls stay as walls; the ponds and drained rings are plain Valheim water again (that last part was not looked at in a game). Straumr's files stay in `BepInEx/config`.
- **It needs more memory than 0.1.7.** Straumr keeps a map of where water runs in your world. Only the server, or the game that hosts, does this. Making it took between 170 and 990 MB in my tests, and larger worlds take more. On a small rented server, leave 1 GB free. If the server shows more processor cores than you pay for, set `[99 Admin] WorkerCores` to the number that you have. See [Files](#files).
- On a dedicated server, keep `[01 Start here] RiverLevels` on (the default). Dams need it.

### Riverheim 1.2 and 1.3

Both work. Straumr 0.1.2 cannot read Riverheim 1.3: if your rivers broke after you updated Riverheim, update Straumr.

To move a world from Riverheim 1.2 to 1.3:

- **Back up the world first** (its `.fwl` and `.db` files). The first time Riverheim 1.3 saves an old world, it converts it to Worldhalla's format, and Riverheim 1.2 cannot read it after that.
- A world made with Riverheim_Config's settings needs **Riverheim_Config 3.1.1 or later** on Riverheim 1.3, or its terrain changes.

### Upgrading

- **Before you update, copy `BepInEx/config/Straumr-water`** together with your world. That folder holds your dams, pools and free water.
- **Coming from 0.1.8?** Your ponds stand lower in 0.1.9. A dam now gets only the water that you can see in its river. In my test world, most ponds fell by less than 0.7 m, and one fell by 1.3 m. To get the old levels back, set `[02 Rivers] ShownFlow` to false.
- **Going back to 0.1.8** was tried on a test server, and then forward again. The dams were still there. Keep the copy that you made before the update.
- **Coming from 0.1.7?** Ponds and lakes can settle at a new level, because more places where water can leave are counted. A pond held by fences, gates or grates can drop. A pond behind a second wall can stand higher. If a pond looks wrong, load the world once more, then type `straumr refresh`. It can take some minutes, and it deletes nothing.
- **Straumr makes a copy itself** (new in 0.1.9). The first time a new version loads your world, it copies the world's water files before it changes them. The copies are in `BepInEx/config/Straumr-water/before-update`, in a folder with your world's name. Each copy is a folder with both versions and the date in its name, for example `older-to-0.1.9_20270102-203000`. The last three stay. Valheim's own world save is not in it.
- **To put a copy back by hand:** leave the world, or stop the server. Open the folder of the copy. Copy all its files, but not `straumr-copy.info`, into `BepInEx/config/Straumr-water`. Replace the files that are there. If you also want the older Straumr, install it before you load the world again. Your water is then as it was at that time. What you built stays as it is now.
- **To put a copy back with a command:** type `straumr restore` to see the copies, and `straumr restore 1` for the first one. Straumr puts it back when you leave the world or the server stops, not before. It copies today's files first, so you can go forward again. `straumr restore off` takes your request back.
- **The first load of a world after an update is slower than later ones.** The same goes for the first load after you add or change any mod. See [Files](#files).
- Worlds saved by 0.1.5, 0.1.6, 0.1.7 and 0.1.8 were loaded on test versions of 0.1.9 on a test server. Every dam was there, and there was no error.
- Going back to 0.1.7 with a world saved by 0.1.8 was tried on a small world: the dam was still there, at the same level. 0.1.7 does not show the overflow ponds. Keep the copy you made before the update.
- **Do not go back to 0.1.6 on a world saved by 0.1.7 or 0.1.8.** 0.1.6 holds at most 16 ways round a pool and reads basin shapes 2 to 5 only. It drops a kept-pool line it cannot read, and its next save writes the file without it. So every pool that 0.1.7 or 0.1.8 writes with 17 to 64 ways, and every shape-6 basin (the basins under falls), is lost for good if the world goes back to 0.1.6.
- **From 0.1.6: dams or kept pools gone after a restart?** 0.1.6 could fail to read its file once and then save an empty one. The old file is not deleted. It is in `BepInEx/config/Straumr-water/`, named `<world>.txt.kept-<date>-<time>` (kept pools) or `<world>.dams.txt.kept-<date>-<time>` (dams). Close the game (and stop the server). Delete or move the new `<world>.txt` or `<world>.dams.txt`, then rename the kept file back to that name.
- **Settings:** see [the upgrade rule](#settings).

### Building with water: where to look

The rules for dams, gates, breaches, cofferdams and kept pools are in [Features](#features) (Dams and ponds, Cofferdams, Kept pools). The numbers behind them are in [Limits](#limits). In play, `straumr dam` tells you each dam's state, its pond's level and what the river below carries. `straumr dam show` marks where each dam within 1 km spills or where its water goes round, with a beam and a label. The label says which pond it is and where its water goes. `straumr dam off` clears the marks. `straumr refresh` looks at the dams and overflow ponds round you again. If a wall makes no pond, see [FAQ and troubleshooting](#faq-and-troubleshooting).

### If something looks off

Straumr is a beta. If a part gives you trouble, switch it off and go on playing. Change the file `BepInEx/config/wackah.straumr.cfg` and save it. The game or server reads it again within a few seconds. "Server" means the server's file, or your own when you play alone or host: a player who joins a server gets the server's value.

| What you see | What to do | Who | Load the world again? | What stays |
|---|---|---|---|---|
| A pond or dam stands wrong, for example after an update | `straumr refresh` for 500 m round you, `straumr refresh all` for the whole world | You, when alone or host. On a server only its admins | No | Everything. It looks at each dam and overflow pond again, two at a time, and says when it is done. It can take some minutes: 8 dams and 15 ponds took 3 to 6 minutes. It deletes nothing. A pond may rise or fall. It needs `DamsEnabled` on |
| Dams or their ponds are wrong | `[01 Start here] DamsEnabled` = false | Server | Yes, to clear the ponds made by overflow | Walls stay as walls. The saved dams stay in the file |
| A walled-off pit drains or fills wrongly | `[01 Start here] CofferdamsEnabled` = false. The water comes back into the pits | Server | No | Walls, and the saved rings |
| A dug basin or an overflow pond is wrong | `[01 Start here] PoolsEnabled` = false. Basins lose their own water, and water below a dam fills no hollows | Server | No | The saved pools |
| Water runs over land where it should not | `[01 Start here] FreeWaterEnabled` = false. A plain strip is drawn where a pond runs round its dam | Server, for everybody | No | Dams and ponds |
| The same, in your game only | `[01 Start here] FreeWaterEnabled` = false in your own file. You do not see or feel that water any more | Each player | No | Everything |
| Waterfalls look broken | `[13 Built water] SpillSheets` = false. This hides the picture only. The water still flows, and deep water on a wall top still pushes you | Each player | No | Everything |
| Boats are pushed about | `[01 Start here] Boats` = 0. No current or wave moves a boat | Server | No | Everything |
| Swimmers are pushed or pulled | `[01 Start here] Players` = 0 (currents, white water, the Strid, whirlpools, holes in dams, surf) and `[06 Swimmers] Wading` = 0 (on foot). For creatures: `[06 Swimmers] Mobs` = 0 | Server | No | Everything |
| Rivers flood after rain | `[01 Start here] Weather` = false. Rain then changes no river, neither its level nor its speed | Server | No. The rivers go down over some minutes | Everything |
| The sea rises and falls too much | `[01 Start here] TideRange` = 0 and `[05 Sea] StormSurge` = 0 | Server | No | Everything |
| Logs float off or behave oddly | `[08 Logs] LogDrift` = false. Logs are as in plain Valheim | Server | No | Everything |
| Other things float off | `[08 Logs] Items` = 0 and `[05 Sea] WaveDrift` = 0 | Server | No | Everything |
| Water sounds are wrong | `[14 Sound and HUD] SoundEnabled` = false | Each player | No | Everything |

**Switching a part on again.** Switch it on and load the world again. Dams, rings and pools are back with the water they had at the last save before you switched them off. Without loading again, dams and rings are found anew when a player comes near, as if they had stood there for a long time or were just built: a pond can start full or fill again.

**Three switches do less than their name says.**

- `FloodsEnabled` = false: small rivers no longer flood, but the great rivers still rise a little with rain. For no rain at all use `Weather`.
- `CurrentsEnabled` = false: rivers and the sea lie still, but water at a dam and free water still carry you.
- `Seasons` = false: rivers no longer follow the seasons. With the Seasons mod installed, the sea still goes still before a freeze, and its ice still counts.

### Files

`BepInEx/cache/Straumr` holds what Straumr works out once for each world: the river levels, their cross sections and the map of where water runs (22 MB on one world). After an update of Straumr, or after any mod is added or updated, the first load of a world makes them again. On one world the map took 13 to 17 seconds beside the game. Later loads read it from the disk. You can delete the folder at any time. It is not part of your save. Do not mix it up with `BepInEx/config/Straumr-water`, which holds your dams, pools and free water: back that one up.

`BepInEx/config/Straumr-shapecache.bin` holds the measured shapes of all building pieces, so that Straumr measures each only once. The first start with new building mods is slower. If you delete the file, it is made again.

**A damaged file of the dams.** A line that cannot be read costs that one dam. The other dams load, and the line stays in the file as it was. Two cases are different, and the log says so:

- The line that starts with `transit` (water on its way between dams) is damaged: no dams are read, and nothing about dams and cofferdams is saved until it is mended. Stop the server. Then put back a backup, or delete that one line: the dams and ponds stay, only the water on its way is lost.
- The top of the file is damaged, or the file belongs to another world: it is set aside with `.kept-` and the time in its name. The dams that stand are found again as they are.

## The new water

New in 0.1.9, and on by default. The river, the pond, the water over the wall and the waterfall are one body of water.

**Where you get it.** Build a wall in a river. The new water takes over round that wall. You see the old water for a few seconds before that.

**What it does.**
- It fills, spills, falls and pushes. It reacts about one second after you remove a piece, open a gate or build a wall.
- It can stand and run above other water: on a deck, in a channel over a river, in a room behind a door.
- When a dam breaks, a wave goes down the valley. Part of it comes back to the wall.
- It rests when nothing moves. Then it costs very little.
- It is saved with your world.

**How many places.** Up to three places can have the new water at a time (`NewWaterPlaces`). Any other place has the old water until one is free. If you join a server, you see it at each place near you. On a PC with two cores or fewer, or on a server with an older version, you see it only at the nearest one. Dams at the open sea keep the old water. On Riverheim worlds, so do dams at a river's mouth. When a season mod freezes the water, you see the old water until the thaw. Type `straumr newwater` to see why a dam has the old water.

**Small PCs and servers.** With two processor cores or fewer, a new settings file starts with one place, and without very large ponds. You can change both.

**Very large ponds.** 160 m is 80 wood floors in a row. A pond wider than that gets the new water too, one at a time (`NewWaterLargePonds`). In my tests this took from ten seconds to a little over a minute. One takes up to 600 MB of memory on the host or the server, or up to 900 MB if 16 GB are free. Each player who sees it needs up to 400 MB. It can use more while a dam breaks. Straumr only starts one when enough memory is free: it takes at most a quarter of that.

**Floods of very large ponds.** When such a dam breaks, the new water can go along with the flood, up to 400 m down the river. Then the flood is one water from the wall to there. This is much work, so the game first tries for about a second whether the PC that holds the world is fast enough. It tries again for another very large pond when the last try is more than ten minutes old. You can also decide this yourself with `[99 Admin] NewWaterFollowsFloods`: Auto, On, or Off. With Off, the new water ends 32 m behind the wall, and the old flood goes on from there.

**On a slow PC.** If a flood is too much work, the new water runs in slow motion for a while.

**With other players.** The server or host calculates the water and sends it to all players. While a player digs, other players can see slightly wrong water for two or three seconds. I have not tried the new water with a second player in a normal game yet.

**The fast files.** The heavy math is in `StraumrWater_win.dll` (Windows) and `StraumrWater_linux.so` (Linux). Keep both in the same folder as `Straumr.dll`. Straumr first checks that the file gives exactly the same numbers as its own math. If it does not, or if a system cannot load its file, Straumr does the math the slower way. The water is the same.

**How to turn it off.** Set `[01 Start here] NewWater` to false on the server, or in your own settings if you host or play alone. The old water of 0.1.8 comes back. Your dams stay. Ponds keep their new, lower level. If you want the old levels too, also set `[02 Rivers] ShownFlow` to false.

## Flow map

New in 0.1.9. Open the big map (M). Moving lines show where the water flows and how fast, in all places that you have explored. Point at water to see its speed, direction and depth.

- Press F or click "Water flow" on the map to turn it on or off. You can change the key (`FlowMapKey`).
- Click the gear beside "Water flow" to change the lines: number, size, brightness, colors, arrow heads and how much the map tells you. With a game pad, use the settings file.
- Hold Left Shift on the big map to see where a floating thing goes in the next 20 minutes. You can change the key (`FlowMapDriftKey`) and the time (`FlowMapDriftMinutes`).
- These settings are yours only. Other mods can limit or change the flow map: see [API.md](https://github.com/lwackahg/Straumr/blob/v0.1.9/API.md).

## Features

### What it does

**Rivers**
- Every river flows from source to mouth, faster where it narrows, slow where it widens into a lake, and slower near the banks than mid-stream. Creeks run about 1 m/s and great rivers about 1.3 m/s (you swim about 2).
- Water slides along the banks and round islands instead of running into them, and carries on out past a river's mouth before it fades.
- Where several rivers share the same water (Riverheim often runs a few through one channel, sometimes in opposite directions), that water gets one way down: its shortest way to the sea. Rivers keep the direction Riverheim drew unless the other way is less than half as long, so they rarely run back toward the hills.
- A river that ends in a lagoon or bay runs out through it to the sea.
- **Rivers carry their water**. Straumr estimates how much water each river carries: from the land draining into it on Riverheim worlds, from the length of channel above it on Valheim's own. A river sounds as full as the water it carries. Where the water has two ways down (a loop, or a lake with a second way out), the second way carries its share, worked out from how easily each runs (`[02 Rivers] Splits`).
- **Chutes**. Where a river runs down into a stretch its banks hold lower, the slope (up to 3 cm a metre) shows as white water, in the foam and the sound, and the river runs faster along it, up to the typical river's speed (`[02 Rivers] Chutes`; 0 = only the look and the sound).
- **White water** where fast water runs shallow  (worked out from the Froude number, the way real rapids form). White water shoves swimmers about, now and then pulls them under for a moment, and wears them out.
- **Strid** (called Undertow in 0.1.2): where a river runs fast through a slot, a channel deep for its width, its surface stays smooth while the water below now and then pulls a swimmer under for half a second or so, with at least 15 s between pulls in the worst slot (40 s in a mild one). It fades out as the water turns white, which handles swimmers its own way. It costs no stamina and, at the default setting, never takes anyone more than 1.5 m below where they swim. The Strid is the River Wharfe's slot, which it is modelled on.
- **Wading:** walking in a current over your ankles, the water pushes you downstream, more the deeper it is and with the speed squared. Walking upstream is slower going. It never takes more than half your slowest walking pace, so you can always walk out.
- Swimming costs the usual stamina whichever way you swim, as in real water: the current changes where a stroke takes you, not what it costs. `SwimWithCurrent` and `SwimAgainstCurrent` can change that (0.85 makes going with a river a little easier, 1.25 fighting it a little harder).
- Rocks, logs, posts and walls that break the surface bend the current, with slack water and a small back-eddy behind them; the water stalls against their upstream face. A rock counts only as big as the part of it the water meets at the surface. A stone just under the surface doesn't stop it. A wall across a channel stops the flow, and the water above it lies still.
- **Eddies behind the ground**: where a sand bar, an island or a point sticks out into a river, the water past its end curls back into its lee, and over a bar that is out of the water or barely covered the river splits round it instead of running over. It goes by how much water covers the ground right then (the tide, the river's level, the waves), so it comes and goes with them (`[02 Rivers] LeeEddies`).
- Bends push surface water to the outside bank, shallow rivers alternate pools and riffles, and side rivers meet in a swirling seam.
- **Weather and seasons:** rain swells the creeks first and the big rivers later; a thunderstorm swells them more. The rain is the lowlands' (Meadows, Black Forest, Plains, Mistlands) as Valheim draws it for each weather spell, worked out again from the server's clock, so it is the same for every player wherever they stand. With Seasonality or Seasons, spring snowmelt runs high and winter runs low (or freezes, if that mod freezes the water). The rivers' levels follow all of it.
- Dig a channel below the water line between two waters and the current runs through it, in your game.

**River levels**
- Rivers stand above the sea. Running water needs a slope to push it, so each river's surface climbs gently from the sea toward its source, worked out from the speed the river shows: steeper where it runs fast and narrow. On the Riverheim world it was checked on, the banks let rivers stand up to 1.34 m above the sea in an ordinary season (`[01 Start here] RiverLevels`; `RiverLevelScale` makes them higher or lower).
- The banks decide how high. Where a 64 m square's water can't rise to the river's full height without spilling over land away from the river or leaving ponds in hollows, it stands lower there, and the river runs down into it at up to 3 cm a metre (see *Chutes*).
- The water slopes smoothly from one square to the next, with no steps at their edges. Swimming, boats and floating things meet the same surface you see.
- With Seasonality or Seasons the rivers stand higher in spring and lower in winter: how high goes with how fast they run, squared, so mid-spring's 1.4 times the speed stands about twice as high where the banks allow. In spring they may also spread over more of the low ground beside them, the flood plains (`[03 River levels] SpringFlooding`; `RiverFlooding` says how far they may spread at all), which dry out again as the season turns; rivers fed by mountain snow rise in the afternoons. In Seasonality's freeze the water stands still under the ice at its winter level: rivers, dam ponds and kept pools where they stood, the ice drawn and walked on at that level, and a river runs on under the ice into a pond at its winter flow, so the pond holds its level through the winter (since 0.1.7).
- Rain raises them a little, following the great rivers, which swell later and less than the creeks. With `[01 Start here] FloodsEnabled` on it raises them by each river's own size's rain (see *Floods*).
- The levels change at most once a weather spell (five minutes into it), and a new level fades in over half a minute. Every player's game works the same surface out from the world, the shared settings and the server's clock.
- **A river slows down where a pond stands in it** (since 0.1.8). Its level above the pond does not rise.
- Driftwood washes up just above each river's spring high water: a strandline that shows how high the water can come.
- Valheim's own worlds barely show it: their banks are low and their rivers slow.

**Dams and ponds** (experimental, on by default: `[01 Start here] DamsEnabled`; the server's setting is everyone's)
- What counts as a dam is the same for the old and the new water. What this list says about surges, falls and overflow is about the old water. How the new water moves is under [The new water](#the-new-water).
- Pieces you build, ground you raise, or both, standing across a river from bank to bank, 10 cm or more over its ordinary level, dam it. Raised ground alone is enough since 0.1.8. Water runs over a dam of earth as it runs over ground, not as a white fall. The water backs up behind the wall as a level pool over everything joined to it below that level, at the river's own flow, until it spills over the lowest part of the wall or finds a way round.
- The pool fills on the in-game clock: an hour's filling takes an in-game hour (75 real seconds with Valheim's 30-minute day). Below the dam the river carries only what comes over or through the wall, and runs lower while the pool fills.
- **Breaches and surges.** Break a wall and the pool falls through the gap as over a weir, fast at first and slowing as the head falls. The released water runs down the river as a front at real speed (the river's own current plus a long wave's speed in its depth: about 6.6 m/s on a river 3 m deep running 1.2 m/s), so you can watch it come. It moves in every frame and spreads out from the river over the low land beside it. The river stands higher behind it. A pool downstream takes the surge into its own pool. Overtopping never breaks a dam.
- **How wide and how fast.** A breach, a hole or a gap is measured along the wall, so a wall built at an angle counts its true length, and stone taken down beside a break widens it. The crest is measured the same way, so a diagonal dam doesn't spill too easily. A pour never runs faster than water can at its depth, and a pond that spills round a wall's end over a narrow col stands the weir's head over the col's real width.
- **Gates.** A door standing in a dam's wall is a sluice gate (up to 8 a dam). Opened, it passes water over its sill, and under its lintel through an opening, both ways. A gate opens or shuts over 5 in-game minutes; the door itself swings at once. A bottom door is a low outlet, a top door a weir.
- **Holes.** A hole broken low in the wall with pieces still standing over it, or an open gate under its lintel, draws swimmers within one and a half times its height toward it, harder the more water it passes, and takes them through if it is a metre or more each way (out below the dam, on its jet); a smaller one holds them against it (`[09 Building] DragUnder`).
- **Fences, gates and grates** (since 0.1.8). Straumr measures the gaps of every piece from its shown shape, in bands half a metre high. A band that is less than 15 % open is a wall. The rest lets water through by its open share: a wood fence 26 %, a wood fence gate 38 %, an iron grate 28 %. A dam with such a piece in it loses water there. A cofferdam with such a piece leaks: it drains only as far as its drain can beat the leak. A grate laid flat as a floor lets nothing fall through: the gaps are looked through from the side only.
- **Breaches and spilling crests.** A swimmer over an opening open to the top (a breach's gap, a notch, a stretch of crest the pond spills over) where the water over its sill is 0.5 m deep or more is carried out over it at the water's speed there (at most `[02 Rivers] MaxSpeed`), eased in over the last metre before the wall's face and on to the far side of the wall's footprint; before it, on the pond's side, the pond's drift carries them toward where it leaves; on a stretch of wall that passes no water they are held. Where a drowned hole holds them, the hole's rule applies, not this. Switched with `[09 Building] DragUnder`.
- **Two dams in a row.** The water between them is a cofferdam while nothing flows into it. Once the upper dam's pond pours into it, it fills as the lower dam's pond. If the upper dam breaks into a dry ring, the ring fills over the timing curve (see Cofferdams) and then the two come level. Where the dams are so close that the upper breach opens straight into the lower pond's water, the two become one water held by the lower wall. Water is neither made nor lost at the hand-over. Where the upper dam's water goes round it and comes back into the river below the lower dam, the lower pond doesn't get the whole river. Break the upper wall and the lower pond falls to the open water above it.
- **Two ponds that meet.** When the lower pond rises over the upper wall, the two become one water at one level. Build a wall between them and they part again.
- **A second wall in a pond's shore** now really holds the water (since 0.1.8), so a pond behind one can stand higher than in 0.1.7. A door in such a wall counts as shut, also while it stands open: the pond then looks for its way out elsewhere and can stand up to about 1.3 m too high. A door in the dam itself works as before.
- **Overflow makes real ponds** (since 0.1.8). Water that leaves a dam runs downhill. If it comes to a hollow, it fills the hollow and makes a pond there. When that pond is full it spills on to the next hollow, until the water meets a river, a lake or the sea. If the next hollow has no lower way out of its own, it fills too, and then the two become one pond. That pond runs out over its lowest rim. If you dig or build so that they part again, each keeps the water that stood in it. You did not dig these ponds and you do not own them: they are there as long as water comes. They are saved with the world, they are on the map, and they do not count toward the 64 kept pools. [Very large worlds](#works-with) have no such ponds.
- **Water it's open to.** A pond open to other water (the river above it round the wall's end, another channel of a braided river, or the river above through a broken upper wall) can't stand above that water by more than its flow needs to get through the opening. Where the water can go round, the dam lets it go round at the river's own level.
- **Free water** (beta, on by default: `[01 Start here] FreeWaterEnabled`, each game's own). Where a dam's pond runs round the dam over land (its way round: a dug canal, a low saddle), the server runs Straumr's free-water engine on the 1 m ground there, your digging included, and every game draws that water in place of the old flat ribbon. Past that engine's box the water runs on over the ground. The flow is still the dam's own: the engine routes and draws it and makes none. See *Free water* below.
- **Logs and floating things over the crest.** Where the water crossing a dam's crest is deep enough to float a thing, runs at 0.05 m/s or more, and the opening is at least as wide as the thing is thick (and under a lintel the thing clears it), a floating thing goes over, in your game and on the server's log drive alike. Over a free crest that is a head of about 0.6 m for a fir or pine log and about 2.2 m for oak, so oak usually stays caught. A log longer than a notch is wide, lying across it, jams until you turn it. A thing that went over takes no impact damage for 10 s. Boats: `[07 Boats] BoatsOverCrest` (off by default).
- **The falls.** Where a pond pours over a crest, over blocks or through a breach, the falls are one sheet that follows each piece's real shape and falls off every free edge. Basins under the falls keep their water. When you place or break a piece, only the water it reaches is made again. The old fall stays until the new one is ready, and the fall and the pond's edge change in one frame. On one large dam that took about 0.65 seconds (the middle value of eight tries, with a preview of 0.1.8). What is still rough is in [Limits](#limits) and [Known issues](#known-issues).
- **The look of the falls** (new in 0.1.8). `[13 Built water] FallsLook`, yours only, not sent by a server. It changes at once, also while you play. `FallsSeeThrough` sets how much you see through the falls, in every look. Water on wall tops and frozen falls keep their own colours.

  | Look | What you see |
  |---|---|
  | Soft (start) | pale grey-green water with many fine white streaks |
  | Old | darker green water with a few broad white streaks |
  | Mix | halfway between Soft and Old |
  | White | the most white, in fine streaks from top to bottom |
  | Turquoise | bright blue-green water with a few white streaks |
  | Clear | calm green water with only a little white; you see more of the wall behind it |
  | Wild | dark water with strong white foam right from the edge |
  | Peat | brown water, as from a bog, with a few white streaks |

- **The look.** A dam's pond is drawn as a body of water of its own with the game's water look, its edge on the ground's own shoreline and the wall (`[13 Built water] OwnSurface`, each player's own). Where it pours over the wall or through a breach, the water hangs off the pond's edge down the wall (`[13 Built water] SpillSheets`). A pond is drawn to its own shore up to 896 m from you, also where the ground is not loaded in your game (made from the world's own ground, replaced by the real ground when the zone loads; far zones show no digging until they load). A thick fall is drawn with its two layers joined at the sides, so a fall's edge is not seen as two sheets.
- **Sleeping and time skips move the dams' clock too.** After a night's sleep, a filling or draining pond has moved on by the night's time, as if you had watched. This is correct, not a bug. A console time skip does the same.
- Dams are written to `BepInEx/config/Straumr-water/<world>.dams.txt` by the server with the world's save, and only then. Free water has its own file beside it (`<world>.free.txt`, see *Free water*). A restart resumes a filling pool, a spill or a breach where the world was saved: after a clean stop that is where it was, and after a crash or a kill it is the last world save. A dam standing with no record there (a world from before, or `[01 Start here] DamsEnabled` just turned on) is taken as long closed, its pool full.

**Cofferdams** (experimental, on by default: `[01 Start here] CofferdamsEnabled`)
- A patch of river, lake or sea walled off on every side by pieces standing at least 10 cm above the highest water outside (the river's level, plus the highest spring tide and a full storm's surge where the tide reaches), with no gap, is a cofferdam. Ground or a bank may close the ring too.
- A ring with fences in it leaks (see *Fences, gates and grates* above).
- Its water falls at `[09 Building] CofferdamDrainRate` (0.5 m a real minute) until the bed lies bare. Break the ring and the water fills back in through the gap as over a weir. An enclosure built before the setting is turned on drains too.
- `[13 Built water] WaterMask` (each player's own) hides the game's water over a drained cofferdam, so from past 128 m you see the bed inside the walls instead of flat water.
- **Filling from a dam above: the timing curve.** A dry cofferdam below a dam that breaks fills from that dam's pond through the opening, by the head across it. That can take seconds or hours in the water's own time, and the dams' clock runs 48 times faster than the water's own time (with Valheim's 30-minute day), so a short fill would be over before you saw it. A fill plays at its own pace when it is short and is sped up only as far as it needs to be when it is long, never past the clock's own 48 times. A fill that would take 5 s of the water's own time plays in about 5 s; 1 minute in about 36 s; 80 minutes in about 2 minutes. A ring refilled by its own river, with no dam above pouring into it, is paced the same way. Only these fills are paced this way: ponds, spills and surges keep the clock's pace and the surge's own speed.
- **Wet or dry.** `[09 Building] CofferdamDefault` (`Dry` or `Wet`, default `Dry`) is what a closed ring does with its water when no sign says: Dry drains it, Wet keeps it where it stands. A sign inside a ring (standing within 1 m of an inside cell) whose whole text is "wet" or "dry", in any case, sets that ring. If signs in one ring disagree, wet wins. A sign in reach of two rings counts for neither. `[09 Building] CofferdamSigns` (default true) turns signs off. The server reads signs at its look, a switch re-seals the ring from where its water stands, and `straumr here` inside a ring says which rule applies and why.
- **Overtopping.** Water outside that rises over a ring's lowest wall top fills the ring over that wall, over a time you can watch, with or without a player near (a ring far from every player is watched from the server's own water levels, at up to 48 points of its walls). When the water outside falls again the ring keeps what it holds, up to the top it came over: with a wet rule for good, with a dry one until it drains. A ring that holds a dam's pool is as before. The refill is charged to the pond through its tables, so no water is made.
- Saved with the world, like dams.

**Kept pools** (experimental, on by default: `[01 Start here] PoolsEnabled`)
- Water you cut off from the river with ground alone keeps its own level instead of following the river: dig a basin, let the water in through a channel (from a dam's pool too), fill the channel in again, and the basin keeps the water it had, through floods and after the dam is gone. It keeps its water, not its level: dig it deeper or wider and the same water stands lower, throw earth in and it rises and spills over its rim.
- Only water the server saw joined to the water outside and then cut off is kept: a pond it never saw joined stays as it is. A gap dug in the rim lets it fill or drain to the water outside; what it lets into a river runs down that river as a dam's release does; a door standing in its rim is a gate. Two kept pools joined by digging come level.
- The server keeps its pools in `BepInEx/config/Straumr-water/<world>.txt`, written when the world saves.
- Ponds made by a dam's overflow are not kept pools: they do not count toward the 64.

**Floods** (experimental, on by default since 0.1.7: `[01 Start here] FloodsEnabled`)
- Rain raises each river's level by its own size's rain, as it already speeds its current. Creeks rise within an in-game hour of a storm's start; great rivers peak about a day after the rain began and fall back over days. A high river holds the rivers running into it up at their mouths. A stretch whose low banks hold the river down in ordinary weather spills over them in a flood (`[03 River levels] FloodRoom`, `FloodPonds`). With floods off, the levels follow only the great rivers' rain.
- The levels step every in-game hour (75 real seconds), each step fading in over the next.
- A flood spreads over the low ground beside its river: its surface falls away from the river at 3 cm a metre, never below the river's ordinary level, up to 44 m past the river's own water, so its edge is where the ground comes up through it, also in squares the rivers' plan doesn't hold. It doesn't flow on as a wave: each size of river rises and falls on its own clock (a bigger river later and longer), so going down a river that grows the peak comes later. Two rivers at different levels with flooded land between them can show a short steep step where the spreads meet.

**The sea**
- Wind-driven currents run along the coasts, through the sounds and between islands; shallow swamps and marshes stay mostly calm, apart from the wind's drift on their broader pools. Rips run out from open beaches, and longshore drift runs along them.
- **Wind** drifts the surface of the sea, and of lakes and broad slow reaches too: from about 8 m off the shore, fully from about 60 m out. Running channels don't take it. A storm pushes harder than a breeze.
- **Waves** carry floating things slowly the way they run: downwind on open water, turning in toward the beach over the shallows, so with the wind onshore driftwood, wreckage and felled logs wash up. In a full gale the drift is about 0.05 m/s far out and up to 0.3 m/s over about 10 m of water. Small boats with someone aboard take a share of it, a longship none. In a strong wind the shallows turn to surf, which pushes swimmers the way the waves run. None in a river's channel.
- **Breakwaters**: walls and other built pieces standing in the water, and ground raised above it, keep out the waves coming from upwind. A fence shelters less than a solid wall: waves and the current go through its gaps. The calm is most just behind them, less further back, none past 128 m. Valheim shapes its waves only at the corners of each 64 m zone, so the calm shows across a harbour-sized basin, not behind one short wall. Boats ride the same calmer waves that are drawn (`[05 Sea] Breakwaters`; `NaturalShelter` lets the land as the world made it calm the waves in its lee too, off by default).
- **Tides:** the sea rises and falls up to 0.6 m either side of its usual level twice a game day (0.8 m at spring tides). Bays behind narrow mouths rise less and later, and their mouths race in and out (about 1.5 m/s, 2 m/s at spring tides). Up river mouths the flood pushes against the river and the ebb speeds it out. Slack water comes at high and low tide, a little later each day, and the moon sets the size: spring tides at full and new moon, gentle neaps between. A storm raises the sea a little more on top (up to 0.3 m in a full storm), as far up rivers as the tide reaches.
- **The Deep North's ice**: the game lays its sea ice at a fixed height, so the tide had put water on top of it. Over the ice the tide and the storm surge now fade to nothing, back to the full tide over about a kilometre, and tidal streams and whirlpools fade there the same way.
- What Valheim checks against the water follows the tide: swimming, boats, floating things, building damage under water, placing water pieces, fires going out, and creatures deciding where the water is.
- **Whirlpools** spin up off the ends of tidal straits near the peak of each tide. At the rim of a turning whirlpool's core the pull draws you in gently (about 1.2 m/s, slower than you swim, so you can swim away) and harder toward the eye; within 0.4 of the core (4 to 12 m from the middle) it is faster than you can swim, so once that close you're carried into the eye. There it pulls you under for a second every 4 s and costs 3 stamina a second, until after 6 s it lets go and you can swim clear. In full while it turns at 1 m/s or more, near the peak of the tide. Boats and floating things aren't gripped (`[06 Swimmers] WhirlpoolGrip`). The sea also dips into a funnel at the eye, which you swim, float and sail in (`[05 Sea] WhirlpoolFunnel`).
- A line under the minimap tells you the tide near any coast: *"Flood tide · full · high water in 6 min · +0.1 m"*.

**The water's surface** (still being tuned)
- Ripples and sun glints on the water move with the current. Straumr lays a thin see-through sheet on the water round you, with its own shader. It rises and falls with the game's waves and the tide, and the current carries its ripples along. It only adds glints and the sky's light on the ripples. Still water doesn't show it, running water (from 0.5 m/s) shows it in full, and it fades out by about 60 m from you.
- The shader is built into `Straumr.dll` for each platform: Windows (which also covers Proton), Linux and Mac.
- It switches itself off where it can't run (no shader for your platform, or a graphics card that can't run it), when NorgerWater is installed, while Seasonality has the water frozen, on Rivers and Lakes' water, and toward the Deep North, where the game calms its big waves.
- `straumr overlay` in the console turns it off and on in your game, to compare, and says whether it's on, and why if it couldn't start at all. Its settings are under `[12 Surface]`.
- `straumr overlay river` is a different thing: see *The river overlay* below.

**Life on the water**
- **Foam** shows which way and how fast the water goes: a few scraps on all water (still water too), much more where it runs, shears and meets, in rafts, lace and strands drawn out by the current, and white water with streaks and spray. It fades where it meets a bank or a rock instead of ending on a hard line (`[11 Foam] SoftEdges`), and `[11 Foam] Lift` sets how high it floats. Rivers murmur, fuller the more water they carry, and rapids roar (sounds made from the physics of bubbles, with no recordings), and mist lies on the water at dawn.
- Driftwood washes up in bends and just above the spring high water, and fish hold in the pools.
- **Felled logs float**, about two thirds under, and drift with the current and the waves: rolled into a river, a log is carried off downstream, pivoting round an end that grounds and lining up with the stream.
- **Log drives** (lab-tested, not yet played). A wall or dam across a river catches what floats down against it. Still water backed up against it drifts toward it (at 5 cm/s at least) so things reach it instead of stopping short (`[08 Logs] DamApproach`). Pieces with gaps at the waterline (a lattice, a table's legs, an open frame) pass water and catch what is thicker than their gaps (`[08 Logs] Screens`). On the server, logs and floating items in a river with nobody near are carried on down it until a barrier catches them or the sea, a lake or another mod's water takes them; a player coming near takes them over where they are (`[08 Logs] ServerDrive`, `Items`). A thing caught within 40 m upstream of a barrier counts as inside a base, so Valheim doesn't remove a dropped item after an hour (`CaughtIsBase`). Where the water crosses a dam's crest deep and fast enough, things go over it (see *Logs and floating things over the crest*).
- Boats feel the current while someone's aboard but always keep some headway, and a boat stopped against a bank or dock stays moored.
- A boat left to drift in a river (someone aboard, no one at the helm, sail furled and oars shipped, not moored) slowly swings round to lie along the current, bow or stern downstream, whichever is nearer: across a 1 m/s current it comes round in about half a minute to a minute, quicker in faster water. It fades out on open water.
- A boat left empty (not moored) rides as if at anchor: it stops where it was left, swings a couple of metres either way, and in a river turns to lie along the current; board it and it's free (`[07 Boats] AnchorEmptyBoats`).
- A line under the minimap while you're aboard a boat gives its speed through the water and over the ground, and what the current does along its heading: *"Boat 2.4 m/s through water"*, *"3.1 m/s over ground"*, *"current +0.7 (helping), running NE"*. The current there is the share of it that carries boats (`[01 Start here] Boats`). Valheim's own boats only, so far.
- **Ponds and streams are on your map** and the minimap, in blue (since 0.1.8).
- Ruins and other stonework the world placed don't crumble where a steep world leaves their edge hanging (`[09 Building] StandingRuins`).

### Free water

Free water is beta and on by default. It is the water that runs over the ground where a dam's pond goes round the dam (a dug canal, a low saddle), and, since 0.1.8, the water of falls that land on dry ground. Before 0.1.7 that water was drawn as a flat ribbon; the dam's record still decides how much water goes round, and the engine only routes and draws it.

- **What it does.** The server sets the engine up on the 1 m ground round the dam's pass (the players' digging in, the dam's own wall shut), with the dam's pond as its source and the rivers and other ponds as held water that takes what reaches it. Each game draws the result on the ground in Straumr's sheet shader, in Valheim's water colours (`straumr freewater look own` gives the sheet's own teal in your game). What is drawn is what Valheim's water checks see: you swim where it is deep and get wet where it is shallow, logs and items float on it, boats float where it is deeper than the hull sits, and the current pushes you downhill (up to 6.35 m/s, the most a stamp holds). It has no waves of its own.
- **What it takes over.** The way round's flat ribbon. A dam's crest, its falls, shelves, hole jets and gates are drawn as falls.
- **Falls that land on dry ground** run on from there down to the next river or hollow (since 0.1.8). In 0.1.7 that water ended after 40 m. On a dedicated server it starts some seconds after a player comes within 400 m of the dam or logs in there. It ends when every player is more than 500 m away. The dam and its pond go on as always. Checked on a test server, not yet confirmed by a player.
- **Cut off.** When the way round is cut off (its record gone or breached, a wall across the run, a hole that drops the pond under the sill) the water is not dropped. It runs away downhill through the engine, with the source giving only what the record had passed, until nothing is wet past the sill, or it has stood still for 10 looks (under 2 L/s out and nothing in), or 180 s have passed; what still stands then (in hollows and in the cut under its sill) goes at once. If the way round passes again meanwhile, it is fed again from where the water stands.
- **Time skips.** A clock jump (a sleep, a console time skip) is not poured over the grid: the grid takes the last look's share at the record's rate, and the rest is booked onward to where the water goes.
- **Saved with the world.** `BepInEx/config/Straumr-water/<world>.free.txt`, written by the server with the world's save (never between saves): a header, then a line per carried dam with its water deflated. After a restart a dam's water is put back when the dam, its pass (within 2 m), its way round (within 5 cm) and its box match; else the dam is set up afresh and says why. Another world's file, or one of another shape, is put aside as `<file>.unread-<date>` and not read. A 0.1.6 world has none and sets up afresh. A server that is stopped keeps the file; remove Straumr and it stays unread.
- **Switches.** `[01 Start here] FreeWaterEnabled` (default true) is not shared: each game and the server have their own. Off on the server (or a game hosting its world): no engine, every game draws the ribbon. Off on a game: that game draws the ribbon and feels none of it. A game with no sheet shader draws the ribbon. As an admin (or with `devcommands` on a game hosting its world), `straumr freewater off|on` sets the server's. Turned off, all of this water ends within seconds. `straumr freewater` prints what this game draws and, on the server, what it carries and costs.
- **Limits and costs** (each number is the code's unless marked *lab*; the *lab* numbers were measured on 0.1.7 and not again on 0.1.8):
  - **No fixed number of dams.** In 0.1.7 at most 6 were carried. Now every dam that passes water round over land is, set up one after another, the nearest to a player first.
  - **The box.** The zones holding the dam's pass and the point 128 m along the way to the rejoin (or the rejoin, if nearer), each with 40 m round, at most 4 by 4 zones of 64 m (257 by 257 cells). Past the box the water runs on over the ground, up to 48 map squares of 64 m.
  - **Which ways round.** A way round is carried only where the 1 m ground's saddle lies within 24 m of the record's pass and under the pond. One the engine cannot carry keeps its ribbon and is tried again after 60 s or when its record changes. Two dams whose ways round leave by one pass (within 8 m): one is carried, the other's ribbon stays.
  - **Cost** (*lab*, the checked dam, the dam of the played world, on a Mono server, 14.85 m³/s, a run of 150 m): 25 to 28 ms of a worker thread each real second, 2.9 MB (a box of 2 by 2 zones 1.3 MB, 4 by 4 zones 5.4 MB), the main thread 0.017 ms a frame while steady. Ways round past a wall's end that enter the river within 7 m cost 1 to 9 ms. More dams cost more in the same measure.
  - **Network** (*lab*, the checked dam): 2 to 9 KB a second to a player steadily, 15 KB in the busiest second, 8.1 KB for the largest stamp. At most 16 KB a second (`SendEvery`) go to one player, the nearest dams first, and none while that player's send queue is over 10 KB (Valheim's own line for the world's sync), so a player joining waits.
  - **Save** (*lab*): the checked dam with 1,153 m³ in 2,843 cells wrote a 60.4 KB file (about 16 bytes a wet cell), and 1,380 m³ wrote 79 KB; the main thread's part of a save is 0.3 to 2.6 ms.
  - **Start** (*lab*): at a server start a way round waits for the rivers' surface over its box and is not carried until it has it, with the ribbon drawn meanwhile. On the world it was played on, the checked dam was set up 68 to 76 s after the server started, 14 to 22 s after the world loaded. A player who joins in that time sees the ribbon, then free water.
- **Not built:** building and editing in free water; ponds drawn by the engine itself. Free water follows the 1 m ground and the dam's rate: at a high pond at the checked dam (36 m³/s) the water at the canal's mouth stands 1.2 to 2 m over the pond, because the record's 4 m weir law and the 1 m sill disagree.

### The river overlay

`straumr overlay river` draws, in your game only, an outline of where the rivers within 300 m ran before any dam, at their ordinary level. The two edges of each channel are amber lines 0.5 m wide, drawn over everything with no depth test, so they show under any depth of water and through hills (if Unity's coloured shader is missing here, the fallback shader's own depth test applies). Type it again to remove it, or `straumr overlay river off`. `status` says how many river points are drawn and what making the lines cost; `test` runs its self-test. Nothing is kept, sent or saved. The lines are made again each time you move 50 m, or when the rivers' levels are worked out again. Known limit: it shows the natural river as the world drew it at an ordinary season's level, not this season's or a flood's level, and not a channel anyone dug; where a bend is tighter than the river is wide, the inside edge is cut short.

### Works with

**It requires only BepInEx.** Everything here is optional. Straumr finds these mods by itself when they are installed. Where two mods fight, the setting that turns Straumr's part off is named (`[section] Key`; on a server, set it in the server's config).

- **Vanilla worlds:** Straumr works on them. Vanilla rivers run at sea level almost everywhere, so many dams there are simply passed round; Riverheim's rivers stand above the sea, and that is where dams and ponds come alive.
- **[Riverheim](https://thunderstore.io/c/valheim/p/Gurebu/Riverheim/) 1.2.x and 1.3.x** both work. Back up your world before you change Riverheim's version. Riverheim 1.3 is a [Worldhalla](https://thunderstore.io/c/valheim/p/Gurebu/Worldhalla/) plugin and needs it; Straumr finds Riverheim's rivers through Worldhalla's public API by reflection, so Straumr itself still needs only BepInEx. If Riverheim's insides change again, Straumr says so once in its log and carries on with Valheim's own rivers rather than failing. Two warnings, both from how Riverheim and Worldhalla work, not from Straumr:
  - **Old 1.2 worlds convert one way.** A world made by Riverheim 1.2 loads in 1.3.x with the same terrain (checked: the generation code gives identical heights, biomes and rivers for 10 seed and preset pairs), but the first save writes Worldhalla's format, which Riverheim 1.2 can't read. A player's game asks first; a dedicated server just does it. Back up the `.fwl` and `.db` files before you move a world.
  - **Worlds made with Riverheim_Config's settings need Riverheim_Config 3.1.1 or later** on Riverheim 1.3.x, or their terrain changes.
- **[Rivers and Lakes](https://thunderstore.io/c/valheim/p/Voxheim/RiversAndLakes/) 1.2.1 and 1.3.0** were tested with it, and 1.4.0 was played with it. On a played world, Straumr found the same streams with both (357 pouring into still water or a river). Straumr reads its rivers and lakes through its API and puts currents in them. Its streams carry on as jets into still water, and its bigger lakes drift with the wind, once Rivers and Lakes shares its water with other mods. Where one of its streams comes down a fall, the jet starts at the foot of the fall, and the plunge drives it out faster (up to half again for a fall of 10 m or more). Streams that pour into a raised river meet it at the river's level. Where a stream runs into Straumr's water at the sea's level, Straumr's water is the water there. To stop Straumr's jets where its streams pour into other water: `[02 Rivers] Inflows` = false. A Rivers and Lakes river that drops beside a Straumr dam can get its own fall, mist and spray next to Straumr's falls.
  Its water never freezes.
- **[Seasonality](https://thunderstore.io/c/valheim/p/RustyMods/Seasonality/):** with it the rivers run faster and stand higher in spring, with flood plains, and run slower and stand lower in winter. Straumr's ponds and falls freeze with it (*lab only*): a pond or kept pool is drawn as ice out to its shore, a dam's falls hang as still ice, and ice holds you. `[04 Seasons] IceFreeSpeed` above 0 keeps the zones where a river runs that fast open in winter. A wall broken in the frost shows its new falls as hanging ice until the thaw. A narrow run of free water past its box looks like ice but does not hold you.
- **Seasons (shudnal's mod): first support, tell me what you see.** Straumr follows its calendar and its winter ice. On a test server freezing and thawing went right, and it ran on a Riverheim world and on a plain Valheim world. A server draws no ice, and nobody has looked at it in a game. Known: the sea stays open in the Ashlands but stands still, and `IceFreeSpeed` does nothing. Never run Seasons and Seasonality together: Seasons refuses to load.
- **NorgerWater:** Straumr steps aside by itself: no pond, kept pool, cofferdam water or breakwater is drawn under it, and its moving surface switches off. With NorgerWater, driftwood lands above the tides only and springs get no river level. NorgerWater takes one sea level from one loaded zone, so Straumr's tide is flattened. Not tested in game. Nothing to switch off.
- **Atlas Pirate Ships:** fixed in 0.1.7: its ships get no current until a player takes the helm. Valheim's own ships and other mods' plain player ships are carried as before. Seen working in game once, with the code of Atlas Pirate Ships 1.0.1 read. To stop Straumr carrying any boat: `[01 Start here] Boats` = 0.
- **[ValheimRAFT](https://thunderstore.io/c/valheim/p/zolantris/ValheimRAFT/):** its vehicles are carried by currents while a player is aboard or within 20 m and they are not anchored. `[01 Start here] Boats` = 0 stops that. A vehicle or a moving body is never read as a wall by a dam or a ring.
- **Expand World Size:** worlds of any size. Straumr reads its live world radius, the edge's width and the stretch by name when it is installed, never requiring it, and solves the sea's currents out to the world's own edge. Checked with Expand World Size 1.45 on a lab server on worlds with a 21 km radius (22 km edge), a 7 km radius (7.5 km edge) and the default; the sea solve takes about 10.7 to 13.6 s on a 22 km edge, in the background at load. Riverheim's map stays the size Riverheim made it, so a bigger radius adds sea, not land. "Stretch world" works too, and the atlas no longer undoes it in the world you play; the limits are under [Known issues](#known-issues).
  If the world's edge is more than 16 km from the middle, Straumr makes no map of where water runs (new in 0.1.8). Water below a dam then goes on down its river and does not fill hollows. Dams and ponds should work as always, but I have not tried such a world with 0.1.8 yet. The log says it once.
- **Undertow and Fires Valheim Galaxies:** not run together with Straumr. Their pages say both push the sea currents, so boats and swimmers could be carried twice. If you see that, turn Straumr's sea down (`[05 Sea]` OceanSpeed, Tides, Rips, Longshore, WindDrift, StormDrift and WaveDrift to 0), or set `[01 Start here] CurrentsEnabled` = false. Untested.
- **Mods that add many building pieces:** Straumr measures each piece's shape once and keeps it (see [Files](#files)). The first start with such a mod is slower. A very large piece, such as a whole cellar, counts as solid: no water runs through its gaps. If one piece is broken, only that piece is skipped.

### Similar mods

Neither of these was run together with Straumr (see Works with). Running Straumr with **[Undertow](https://thunderstore.io/c/valheim/p/RavenIronStudios/Undertow/)** (Raven Iron) is not recommended. Both mods give the sea currents and push boats, swimmers and floating things along them, so at sea you would be carried twice, by two sets of currents that don't know about each other.

Running Straumr with **Fires Valheim Galaxies** (incompletionists) is not recommended. Both mods raise and lower the sea with a tide, run the rivers' mouths and push boats and swimmers along currents, so the tide would be moved by both at once and anything afloat carried twice.

### For mod makers

Straumr has a public API for other mods (water wheels, mills, fishing, sailing AI, current charts): it reports the water's physical properties and leaves the gameplay to you. `StraumrApi.Sample(position)` gives the current, depth, tide and more in one call; also a river's rise above the sea, how full it runs, how much water it carries and whether the ground is flood plain or under flood water. `StraumrApi.Outlook(position)` gives a river's next four hours, `StraumrApi.LevelsChanged` says when the river surface round the player changes, and dams, cofferdams, gates, water power (`Work`, `BestDrop`, `HydraulicPower`) and drift paths have members of their own. If your mod changes the shape or size of a placed piece, call `StraumrApi.WaterGeometryChanged` (new in 0.1.8), so that the falls follow. Soft-depend on `wackah.straumr` and your mod works with or without Straumr installed. `ApiVersion` stays 1. The full guide, with examples and its limits, is [API.md](https://github.com/lwackahg/Straumr/blob/v0.1.9/API.md).

### Multiplayer

**Tested on a dedicated server with lab clients** (join, settings, restart), **and played on a private server.** A preview of 0.1.8 ran there for 4 hours 46 minutes, with up to 4 players in survival. Straumr logged no error, and the server needed no restart. Nobody built a dam that evening. Nobody has yet had two or more real players in the same pond, joined mid-fill or watched the same surge from two places.

Install Straumr on the server and on every player's game. The server's physics settings are sent to everyone who joins, and players get their own back when they leave: all of sections `01 Start here` to `09 Building` (except `FreeWaterEnabled`), and `ThroughUnexplored` in `99 Admin`. That includes the white-water thresholds (`WhiteFroude`, `WhiteFroudeFull`, `WhiteMinSpeed`, in `06 Swimmers`) and `StandingRuins`; the description of each setting says whose it is. How the water looks and sounds stays each player's own choice. `[01 Start here] FreeWaterEnabled` is not shared: each game and the server have their own. A shared setting the server doesn't send is held at its default while you're on that server.

Tides run off the server's clock, so everyone has the same tide. The rivers' levels are worked out the same way on every player's game, from the world, the shared settings and the server's clock (its season and its weather), so everyone sees the same water. Rain moves the levels only while a player's game draws the same weather as the server's: `straumr weather` says whether it does. Where it doesn't (a weather mod or setting that differs), rain still moves that player's currents, but not the water's height.

Dams, cofferdams and kept pools are decided by the server: it finds them, and sends each game a record with the settings; each game works the water out from that record and the server's clock, so a boat, a swimmer and a dropped item sit at the same water in every game. A game that joins late, or comes back after being far away, gets the same water. The server's own water stays at the sea's level, as with the tide: only players' games raise the rivers. On a dedicated server, dams and the server's log drive need `[01 Start here] RiverLevels` on.

Players who join with an older Straumr, or none, are told on screen which Straumr the server runs and that their water will differ. A player whose server has no Straumr, or another version, is told too. An unknown or damaged part of the settings package costs only itself: the rest is read.

Mixed versions: neither side is refused, and each is told the versions differ. Update the server and every player together. Tried once: a 0.1.7 game could join a 0.1.8 server, the player and the server's log were both told, and that game did not see the overflow ponds. A 0.1.8 game on a 0.1.7 server was not tried.

### The seed atlas

- `straumr atlas` in the console (F5) opens a page from your own game at `http://localhost:8765`.
  - Type any seed: your game builds that world in memory (nothing is saved) and shows its rivers, sea currents, tides and whirlpools.
  - It starts whole-world, and fills in real detail as you zoom. Press **D** for a debug view of why the water does what it does at any spot, and **T** for the tide.
  - Layers (all in the panel): rivers, sea currents, tidal races, whirlpools, white water, **River levels** (off by default: where raised rivers stand over land, and the spring flood plain), **Fords** (off: where a river can be waded across), **Water power** (off: the strongest water per area, for water wheels) and **Built water** (dams and their pools, kept pools, cofferdams and the river below each dam).
  - **Drift** (key **R**): click the water and it draws the path something floating takes from there over 5, 15 or 60 minutes.
  - It shows the whole map, so don't type a seed you want to keep a surprise (or list it in `[99 Admin] AtlasHiddenSeeds`).
  - On an Expand World Size world the page reads the world's edge and draws the stretched rivers; a seed you type is built with the played world's size (see [Known issues](#known-issues)).
  - Only that page can read it (a key it gets from the game), and it closes a few seconds after you close the page.
- `straumr map` writes the world you're in to a file the same page can open.
- On a dedicated server the atlas is started from the config file by its admin, and its `@here` seed is the server's own world.

## Limits

The builder's hard limits and the rules behind them. Each number is from the code.

### Building

Each limit says what happens at it and where you are told. Most are told only in the server's log, once.

- **Dams: 32.** The world can hold 32 dams. A wall past the 32nd is not taken as a dam until you take another dam down. `straumr dam` near that wall says so, and the server's log says it once. A dam whose wall is gone does not count, also while its pond still runs out. Every player's walls count toward the 32, so one player can take them all. Ponds made by overflow do not count.
- **A dam's doors:** at most 8 of a dam's doors are taken as gates (lowest sills first); a door past the eighth counts as wall. An open door that is not in a dam's own wall (a side channel, a mill race, a way round) also counts as wall to the dam's pool. Leave a gap, not an open door, where the water should go round.
- **A dam's wall** is built pieces, raised ground or both, across the river from bank to bank, 10 cm or more over its ordinary level. Walls and stones that do not dam a river bend the water like rocks and leave calm water behind them.
- **Slanted walls leak in the old water.** There, a slope of two or more roof panels, one above the other, does not hold water back.
- **Pieces with gaps** pass water by their open share. Less than 15 % open is a wall. A dam of fences holds only a little water back, and a cofferdam of fences leaks. A grate laid flat lets nothing fall through. See [Dams and ponds](#features).
- **Not dams:** a wall in a river's tidal reach that the highest tide and a storm's surge can top, and a dam the water goes round at the river's own level. Overtopping never breaks a dam. A wall has to be broken.
- **Pond reach: about 2 km.** The server looks for where a pond spills in a box 1 km square round the dam, doubled while the water reaches the box's edge under its spill level, up to 4 km square (2 km each way). If it reaches the last box's edge, the dam is not judged ("too big"): no pond rises there, the river runs as before, and `straumr dam` says "its pool would reach further than Straumr looks (N m round the dam) before it spills: not judged". A player within 150 m also gets a console line when a dam's verdict changes. Ponds longer than about 500 m were checked only in a closed-form test, not in the lab or in play.
- **Ceiling: 60 m.** A pond or kept pool may stand up to 60 m over the sea by default (`[09 Building] Ceiling`, 9.5 to 100 m). A dam's pond is also worked out only up to 3 m over its wall's highest point. At the limit the pond stops rising and passes all that comes in: `straumr dam` says "held at the cap", and `straumr pools` says a kept pool stopped at the cap. Valheim's own water ends 10 m over the sea; above that, Straumr's own water carries it.
- **Cofferdams: 64.** The 65th ring is not taken. The server's log says it once. A ring must hold 4 m² or more of water.
- **A cofferdam's size.** The server looks at a ring in one 128 m square: the pieces and 8 m of water round them. A ring's pieces may stand up to about 112 m apart. Where pieces stand within half a metre of each other over more than 128 m, no ring there is judged, and a known dam among them stands as it was. The server's log says it once, and the server's own `straumr cofferdam` says it for a spot within 200 m. A ring's walls must stand at least 10 cm above the highest water outside, with no gap.
- **Kept pools: 64.** The 65th is not taken. The server's log says it once. Ponds made by overflow do not count. A kept pool is only made from a cut the server saw. A pocket under 4 m² is left be.
- **Log-drive barriers: 64.** A wall or dam across a river that catches what floats down is a barrier. The server holds 64. A barrier past the 64th is not taken: logs and items the server carries down the river with nobody near pass it, and still water does not drift toward it. The server's log says "log drive: 64 barriers already; more aren't taken", once. Nothing is shown in the game.
- **What a joining player is sent.** The server sends its dams, pools, cofferdams and log-drive barriers to each player who joins, in parts if it is more than 400 KB. A game on 0.1.7 does not know the parts: over 400 KB it gets no dams and no pools.
- **Free water: a box, 48 map squares, a rule for ways round.** See [Free water](#free-water). A way round the engine cannot carry draws the ribbon; `straumr freewater` on the server says why.
- When a pond rises past the top of what has been surveyed, its sheet can end short of the shore for a moment, and the log can show one `invariant 14` line. The next look puts it right.
- After you load in, a dam's way round starts 25 to 45 seconds after you arrive.
- After a load, a dam keeps the measurements it was saved with until a player comes near, or somebody builds or digs within 512 m. Until then its pond can stand a little off. No water is lost.
- When two ponds have become one water, part of the river that comes in between the two walls is not counted (13 % at the one place I measured).
- Overflow ponds stand still, neither filling nor draining, after you change `RiverLevelScale`, `RiverFlooding`, `SpringFlooding`, `FloodRoom` or `FloodPonds` (`[03 River levels]`), or after Riverheim changes the land. Setting the value back wakes them.
- One error in drawing can take the surfaces and falls of all ponds away until you leave the world. Load it again, and send me the log.
- Ruins and rocks the world was made with can form a small closed ring beside water. Its puddle can drain and fill again by turns.
- If you put a wall up and take it away again before the hollow behind it is full, the lake can still jump by up to about a metre.
- With nobody near, the shore of a rising pond is put right only when somebody comes.

### Rivers and levels
- River levels change at most once a weather spell (five minutes into it), and a new level fades in over half a minute. The seasons move them in small steps. Arriving in a world, the levels come some seconds after the currents.
- Rain raises the levels only as much as it swells the great rivers (all of it with `[01 Start here] FloodsEnabled` on), and only while your game draws the server's weather (`straumr weather` says). Otherwise it moves only the currents in your game.
- Where a square's banks hold the river lower, the river runs down into it at 3 cm a metre. In spring that can be a drop of over a metre in about 50 m.
- The server's own water stays at the sea's level, as with the tide. Only players' games raise the rivers.
- Valheim's own worlds barely show the levels: their banks are low and their rivers slow.
- In a wide bay or sea arm with several river lines far apart, the current can swirl oddly between them, or drift across toward a river a couple of hundred metres off instead of along the one on the map.
- Where two ways to the sea through the same water are nearly equal, the water splits between them and lies slack where they part.
- A lake no river runs into lies still apart from the wind, and so can broad water far from any river.
- If a Riverheim update changes how its rivers are built, Straumr can't read their water. It works it out from each river's length instead, and says so in `BepInEx/config/Straumr-stream.txt`.

### Sea and surface
- The tide raises the sea one 64 m square at a time, so neighbouring squares can differ a little. The rivers' rise slopes smoothly across the squares. Waves behind breakwaters are as coarse as Valheim's own, 64 m.
- A few things Valheim keeps at its fixed sea level do not move with the tide or the rivers' rise: mist, embers, the beach's shading, and where the world placed things.
- Valheim's own water surface does not move with the current. Straumr's moving surface lays ripples and glints on it within about 60 m of you, mostly on running water. Beyond that, on slack water, and wherever the moving surface is off, the foam and the things floating on it show the flow.
- Straumr knows the water within about 160 m of each player (further where they have been lately). A boat 1 km from every player is out of its sight. The server runs no water of its own except the tide's clock, the log drive and what it decides about dams, cofferdams and pools.

### Other mods
- Rivers and Lakes' own streams and lakes move as that mod draws them. Straumr adds its stream jets and the wind's drift on its lakes once Rivers and Lakes shares its water with other mods.
- ValheimRAFT's vehicles ride the current, but the boat speed line, the current turning a boat (`BoatTurn`, `BoatYaw`), the anchor for empty boats and the waves' drift on boats cover Valheim's own boats only so far.
- Log drives have been checked in the lab, not yet in play.
- With Expand World Size, the sea solve at load takes about 10.7 to 13.6 s on a 22 km edge (1.5 s on a default world), and the atlas's whole-world build about 30 s instead of 9 s, with about 30 MB more memory while the field is made. The sea's currents at full flood are weaker on a big world.

### Older notes on the falls (0.1.7)

These notes were made on 0.1.7 and earlier. The falls were reworked for 0.1.8 and nobody measured the notes again, so some may be gone. The list that counts is [Known issues](#known-issues). The numbers come from the author's own large dam (the dam the lab's captured scenes were taken from), called "the checked dam". "Older layouts" means captures of earlier layouts of that dam, not today's. The tiers are Breaking, Noticeable, Situational and Minor, as in [Known issues](#known-issues).

**Noticeable**

- A deck or block that catches only a little water sheds it as a full white sheet, so it looks like more water than it is. Top 113 on the checked dam: 0.070 m3/s off a 2 m edge, drawn as a sheet 4.6 m tall. A lower "Falls see-through" makes thin sheets fainter (at 15, against the default 77, the noon see-through median went 0.014 to 0.10 at the 824 view, 0.055 to 0.21 near, 0.004 to 0.12 close).
- At a notch the pond's edge can show small upright blades and shards beside the falls.

**Situational and untiered**

- Water over a block that stands on the crest can look like a glass dome.
- Ragged strips of water can hang under a deck. A thin strip off a deck's edge can end in the air: 1.24 m over the water at (-1044.2, 35.6, -2507.8) and 0.89 m at (-1036.9, 35.2, -2485.9), on older layouts of the checked dam. On today's layout one fall's foot stood 0.38 m over the water on the first bake after load, at (-1036.1, 38.1, -2491.8); an existing gap between two sheets near the deck at (-1038.9, 36.5, -2502.6) is 1.62 m (it was 1.56 m).
- Seams show between neighbouring falls, and some lower edges are ragged. At the north-east end of the checked dam two neighbouring falls part as they drop; from the front it shows as a thin seam line in the sheet. Measured 1.01 m before the end fix and 1.07 m with it; one blunt foot 0.73 m (0.68 m before).
- At a dam's end that is not closed yet, where the pond still reaches low ground past the last crest stone, the falls at that end are thin twisted strips and the pond's surface stops short of them. The end fix adds two strips there.
- When a crest end changes, the feet of the falls below the dam move a little (0.3 to 0.6 m in the picture checks, mostly on older layouts), and at two places on the crest film a thin strip line moved.
- When posts or poles stand in a notch, the dam's level calculation does not see them. At the checked dam's centre notch the books use a width of 3.79 m and the grid 2.99 m (about 27 % more than gets past the posts), so the falling sheet is drawn about 0.6 as thick as the flow it carries, and the pond stands a little too low.
- At the second notch with posts a small patch of sky can still show under the pond's edge; the centre notch is closed.
- Water parts at a step's end. Where one part of a fall runs down a face and the next flies past the end of that face, the two part and are not joined. On the checked dam this happens at one end and three other places, 0.7 to 1 m below the top.
- Posts, poles and trophies poke through a fall and the water parts round them. A boat or cart by a dam does not shape the falls.
- The pond's edge can stand past a dam's end, up to about 1 to 2.7 m at a few dams, because the dam's record reaches further than its stone. On some other dam shapes the pond was drawn down into a deep slot or past a dam's end further than before; not re-measured since.
- Past the end of a few dams the pond can dip in a straight line to the ground inside its own shore. Seen in 4 frames of the checked dam's captured scenes.
- A sloped log at the crest is drawn dry, and pale finger-like strips show on a sloped roof slab.
- Thin water over stone is darker and bluer than the pond and can show as a dark slab.
- Stairs and sloped stone: the falls follow the piece's real shape, and a short white sheet scrap can show above a stair's top step. Beside a stair a fall's lower edge can look jagged and stepped for a few metres.
- Where a stretch of falls ends beside a dry piece that stands in the pond's edge (a block whose top is just over the water), the pond's surface can end ragged there, with small holes beside the piece. The pond's edge is exact where water pours over and is cut on a 1 m grid at pieces; the two do not join there.

**Minor**

- A steep triangle of water at a basin's brink.
- Small angular pieces of water at the rim between two neighbouring basins.
- Close up, a thin fall tail can read as a glassy string.
- A fall's foot can stand inside a wall it lands beside, by less than 0.25 m.
- At the second notch with posts: a few loose shards of water in the middle, a thin vertical line through the right curtain, and a small blue sliver beside the right post at the pond's surface.
- Near the slot posts a thin strip with a spiky top edge can show along the back of a notch, and small teal slivers at the curtain heads beside the posts.
- At a few dam ends the pond's edge stands a hand's width over where the crest stone stops.
- Where falling water lands on the front edge of a beam or plank, the sheet beside it can cut a little into the corner of that edge; every fall does this where one stream lands on a piece and the next falls past it.

### Springs and drains

You see the current and foam pour out of, or into, one spot mid-river. Counted on 214 squares of a Riverheim 1.2.1 world: 68 cells of spring in 13 spots and 18 cells of drain in 4 spots. On plain Riverheim 1.3.1 the same audit found no spring and no drain (25 cells of spring in 5 spots before the 0.1.7 fix).

### Known issues in detail (numbers and causes)

The README lists the known issues in one line each. Here are numbers and causes, where I have them.

- **Noticeable: stutter while you build at a large dam.** Each piece placed or removed there makes the falls and the pond's edge again. Measured on a preview of 0.1.8, one piece taken out at a time: the longest frame was typically 148 ms, and 485 ms at worst. The first minute after you load in can stutter too, most at the first load after an update.
- **Noticeable: falls late after a game start.** The falls of a large dam took 12 and 15 seconds to appear in two starts, and up to 38 seconds in older test runs. Until then the pond is a plain sheet.
- **Noticeable: water through an open gate or a grate** can look like thick, dark slabs.
- **Noticeable: springs and drains.** You see the current and foam pour out of, or into, one spot mid-river. It still happens on worlds with 1.2-style rivers.
- **Situational: ice.** Seasonality's freeze with Straumr's ponds was checked in the lab only.

The rest of this list was written for 0.1.7 and not checked again on 0.1.8:

- **Noticeable:** a wide sheet can pass through a stone block under it instead of ending on its top.
- **Noticeable:** water over a block that stands on the crest can look like a glass dome.
- **Noticeable:** ragged strips of water can hang under a deck. A strip off a deck's edge can end in the air, up to 1.24 m over the water (on older layouts of the checked dam).
- Seams can show between neighbouring falls, and some lower edges are ragged. Thin water over stone is darker and bluer than the pond.
- On steps stacked one over another, a little of the falling water can stop on a step instead of running on down.
- **Situational:** on a server with nobody online and floods on, a dam's flow is not updated until a player comes. For a moment at a server start, a broken dam can read the sea's level as the river below it: the pond behind its breach then drains faster (in the lab, about 0.4 m in 20 s or more), until the rivers are worked out and it reads the real river again.
- **Noticeable:** a deck or block that catches only a little water sheds it as a full white sheet. A lower "Falls see-through" makes thin sheets fainter. At a notch the pond's edge can show small upright blades and shards beside the falls.
- **Noticeable:** thin water running down a natural bank can be cut into teeth by the ground.
- **Noticeable:** a wide sheet can show a row of narrow dark upright gaps, like a comb, above a deck's far edge.
- **Situational:** on a top fed by a strong fall, the heavy falls off its sides sit near where the water lands.
- **Minor:** a wet top whose every edge stands higher than its water still pours over those edges. It does not fill up first.
- **Minor:** when the server restarts, a pond that was filling or draining at that moment can come back a little lower. It finds its level again in seconds.
- **Situational:** two dams close together in one river: if you break a gap in the upper dam while the pond of the lower dam stands higher, the water on the two sides of the gap can stand at different levels for some minutes. It levels out by itself. To clear it at once, close the gap or remove the rest of the upper dam.
- **Minor:** after you go back to 0.1.6 and then up again, the log can show one "invariant 3" line for a dam. The dam works.
- **Situational:** after a save and restart, one lab sequence of edits (a ring's wall broken and rebuilt in a set order) left a dam's pond holding more than a fresh look finds (76,278 m³ against 13,740 in the last lab run, 2026-12-08; the level 0.16 m lower than afresh). It has been in every lab build since 2026-11-12 and is not fixed yet; not measured again on the release build.
- **Noticeable:** a deck that falls land on can look wet all over, also where little water runs.
- **Situational:** a wall thinner than 25 cm across a small basin can let a little water show on its dry side.
- **Noticeable:** a fall from a round or corner edge can split into thin strips on its way down.

### Older notes, not checked again since 0.1.4

- **A hole under a wall piece draws no water.** You see no water at a hole that has wall above it and the pool above that, and the pond stands lower than it should. It was also in 0.1.4.
- **A dam across one branch** of a river that splits round an island still takes the whole river's flow, and the current just above a bypassed wall still runs into the wall.

## Settings

Everything is in `BepInEx/config/wackah.straumr.cfg`, and most settings apply within a couple of seconds. The file has 15 numbered sections, `01 Start here` first and `99 Admin` last, and each description starts by saying whose the setting is. **Shared** settings (sections 01 to 09, and `ThroughUnexplored` in 99) come from the server when you join one (yours apply again when you leave); the rest are your own, or the server's alone. 175 settings: 86 are shared, 89 are not.

**The upgrade rule.** The first start after updating from 0.1.6 or older carries your old values to their new places. A value you changed is kept. A value at the old default takes the new default. The one exception is floods: a file with floods off (the old default) has them on after the update; to keep them off, set `FloodsEnabled` to false again after the first start. The old file is kept once as `wackah.straumr.cfg.before-0.1.7`. `[Dams] SpillRamp` is retired with its code. Four defaults differ from 0.1.6: `FloodsEnabled`, `FloodRoom`, `FloodPonds` and `Strid`. The old names of the moved settings are at the end of this section.

**New in 0.1.9.** 28 settings are new:

- `[01 Start here]` `NewWater`
- `[02 Rivers]` `ShownFlow`
- `[11 Foam]` `OnGraphicsCard`, `Wakes`, `FloatingLeaves`, `FloatingLeavesMost`, `LooseFlecks`
- `[12 Surface]` `MuddyFloods`, `ShortRipples`, `SmoothFloods`
- `[14 Sound and HUD]` `FlowMap`, `FlowMapKey`, `FlowMapArrows`, `FlowMapDetail`, `FlowMapStrokes`, `FlowMapSize`, `FlowMapBrightness`, `FlowMapDriftKey`, `FlowMapDriftMinutes`, `FlowMapCalm`, `FlowMapFast`
- `[99 Admin]` `NewWaterPlaces`, `NewWaterLargePonds`, `NewWaterFollowsFloods`, `NewWaterFastSums`, `WorkerCores`, `WaterWhileLoading`, `BackupBeforeUpdate`

Three defaults changed: `FloodRoom` (8 to 4), `FloodPonds` (256 to 64) and `Strid` (1 to 0.5). A value that you changed yourself is kept. A value that is still the old default takes the new one, once.

**New in 0.1.8.** One setting is new: `[13 Built water] FallsLook`. Two are gone: `[08 Logs] ScreenPieces` and `WallPieces`. Straumr now measures how open each piece is. If you had changed these lists, your list is no longer read, and the log says so once.

**New in 0.1.7.** 17 settings were new: 4 player switches (free water, BoatsOverCrest, CofferdamSigns, CofferdamDefault: the ones the changelog names) and 13 for the look, the log and admin.

**`[01 Start here]`** (shared, except `FreeWaterEnabled`): The switches and dials most people touch.

| Setting | Default | What it does |
|---|---|---|
| `NewWater` | true | The new water round dams and walls. Off: the old water of 0.1.8 everywhere. Your dams stay. See [The new water](#the-new-water). New in 0.1.9. |
| `CurrentsEnabled` | true | All of Straumr's currents: rivers, sea gyres and tidal streams, whirlpools, surf, wind drift, and carrying swimmers, boats and floating things. Off, that water lies still (the tide still rises and falls). |
| `Speed` | 1.2 | How fast a typical river runs (m/s; real lowland rivers run about 1, and you swim about 2). Great rivers run a little faster than creeks, narrows faster, broad reaches and lakes slower. |
| `Boats` | 0.6 | How strongly the current carries boats (below 1 keeps rivers sailable upstream). |
| `Players` | 1 | How strongly the current carries swimming players (0 = not at all, up to 3). |
| `TideRange` | 0.6 | How far the open sea rises above and falls below its usual level with an average tide (m; spring tides more, neaps less, see SpringNeap); seas behind fast straits less and later. 0 = no tide (a storm's surge still raises the sea: StormSurge 0 for none). |
| `RiverLevels` | true | Rivers stand above the sea, rising gently toward their sources (the slope that drives their current), higher in spring and lower in winter; the water slopes smoothly from one of Valheim's 64 m squares to the next. Off: all water at the sea's level, as before 0.1.3. |
| `Seasons` | true | With the Seasonality or the Seasons mod, the rivers rise and fall with the seasons (and stop if its winter freezes the water). The seasons' strengths are in 04 Seasons. |
| `Weather` | true | Rain swells the rivers: the creeks at once, the big rivers later and for longer, and the great rivers' levels a little. The rain is the lowlands' as Valheim draws it, the same for every player. |
| `FloodsEnabled` | true | Rain floods the rivers' levels, each river by its own size's rain: creeks rise within an in-game hour of a storm, great rivers peak about a day later; a flood spreads over the low ground beside its river. Off: the levels follow only the great rivers' rain. On by default since 0.1.7 (it was off). |
| `DamsEnabled` | true | Built pieces, raised ground or both, standing across a river from bank to bank, 10 cm or more over its ordinary level, dam it: the water backs up behind them until it spills over the lowest part or finds a way round. Break a wall and the pool drains as a surge down the river; a door in the wall is a sluice gate. On a dedicated server it needs `RiverLevels` on. |
| `CofferdamsEnabled` | true | Walled-off patches of water drain and lay the bed bare to build on; break the ring and they refill. The walls' tops must stand 10 cm above the highest water there, with no gap. Wet or dry: `CofferdamDefault`. |
| `PoolsEnabled` | true | Water cut off from the river with ground alone keeps its own water: dig a basin, let the water in through a channel, fill the channel in again, and the basin keeps what it had, through floods and after a dam is gone. The server keeps its pools in `BepInEx/config/Straumr-water/<world>.txt`. |
| `FreeWaterEnabled` | true | Beta. Where a dam's pond runs round it over land, the server runs the free-water engine and every game draws that water in place of the old ribbon. Not shared: on the server (or a game hosting its world) off means no engine and every game draws the ribbon; on a player's game off means that game draws the ribbon and feels none of it. Admins can also use `straumr freewater off|on`. New in 0.1.7. |

**`[02 Rivers]`** (shared): How rivers flow: speeds and the small effects.

| Setting | Default | What it does |
|---|---|---|
| `ShownFlow` | true | A dam gets as much water as its river shows. Off: it gets the water of all the land above it, like in 0.1.8. New in 0.1.9. |
| `VanillaSpeed` | 0.7 | On worlds without Riverheim: how fast Valheim's own rivers run, times the usual (they're lazy channels between lakes). |
| `MaxSpeed` | 3 | Rivers never run faster than this, however narrow (m/s; real rapids are about 3). |
| `Chutes` | 1 | Where a river runs steeply down into a stretch its banks hold lower (a chute, white to look at), it runs faster too: up to the typical river's speed at the steepest, along the river's own way. Times this; 0 = chutes only look and sound white. |
| `Bends` | true | Round a bend the surface water drifts to the outside bank (helical flow): floating things and swimmers are carried outward. |
| `Splits` | true | A river's other way round (a loop's far side, a lake's second way out) carries its share of the water, from how easily each way runs; off: it drifts at a third of the river's speed, as before 0.1.3. |
| `Seams` | true | Where a side river joins, the seam between the two waters rolls into drifting swirls and gathers foam along it. |
| `Riffles` | true | Flowing rivers alternate shallow, fast riffles (whiter) and deep, slow pools, a riffle every six widths. |
| `Boils` | true | Big, deep, fast rivers well up in boils now and then: domes of water spreading outward from a spot. |
| `Inflows` | true | Rivers and Lakes streams carry on as a jet where they pour into other water (the sea, a river, or one of its own lakes). |
| `Obstacles` | true | Rocks, logs, posts and walls standing in the water bend the current round them: it stalls against them, runs faster round their sides and leaves slack water behind. |
| `LeeEddies` | 1 | Eddies curling back into the lee of sand bars, islands and points (0 = none, up to 2). |
| `LeeEddyCover` | 0.4 | How deep the water over a bar's top must be before the river runs straight over it and its eddy is gone (m); the eddy is whole while the top is out of the water or covered by up to a fifth of this. Never more than half the water's depth beside the bar. |

**`[03 River levels]`** (shared): How high rivers stand and how far they spread over low ground, in ordinary weather and in floods.

| Setting | Default | What it does |
|---|---|---|
| `RiverLevelScale` | 1 | How high the rivers stand, times what their currents need (1: as worked out; 0.5: half as high). |
| `RiverFlooding` | 0.5 | How far raised rivers may spread over low ground beside them: each 64 m square's water may grow by up to this share of the water it already has (0.5: marshes and flood plains fill; 0.15: banks get wet, flat meadows mostly stay dry). Where a river would spread further, it stands lower there instead. |
| `SpringFlooding` | 4 | In spring (with Seasonality or Seasons), how many times RiverFlooding's spread the rivers may take: flood plains fill with the melt and dry out again as the season turns, a step at a time (1: the same all year). |
| `FloodScale` | 1 | How much of the rain's swell the rivers' levels take (1: as much as their currents; 2: twice, so floods stand higher; 0: none). The currents don't change. |
| `FloodRoom` | 4 | In a flood, how many times RiverFlooding's spread the rivers may take over low banks and flood plains (4: a 64 m square's water may grow to three times itself; 8, the default up to 0.1.8: five times). Where a flood would spread further, it stands lower there instead. |
| `FloodPonds` | 64 | In a flood, how much water may stand in hollows apart from the river in each 64 m square (square metres; outside floods 16): rain pooling in low ground. |

**`[04 Seasons]`** (shared): Rivers rising and falling with the seasons and the rain; winter ice.

| Setting | Default | What it does |
|---|---|---|
| `Spring` | 1.4 | How fast the rivers run in the middle of spring (snowmelt), times their usual speed. |
| `Summer` | 1 | How fast the rivers run in the middle of summer, times their usual speed. |
| `Fall` | 0.8 | How fast the rivers run in the middle of autumn (low and lazy), times their usual speed. |
| `Winter` | 0.7 | How fast the rivers run in the middle of winter, when the water doesn't freeze, times their usual speed. |
| `RainSwell` | 0.3 | How much faster the rivers run after a good rain (0.3: 30% faster). |
| `StormSwell` | 0.6 | How much faster the rivers run after a thunderstorm (light rain about a third of RainSwell). |
| `Snowmelt` | 0.35 | In spring, how much faster rivers fed by mountain snow run at the late-afternoon peak of the melt than at dawn. |
| `IceFreeSpeed` | 0 | With Seasonality's winter freeze: a 64 m zone where a river runs at least this fast (m/s: its rapids and narrows, about 2.2) stays open, as do the strongest tidal races and whirlpools. Seasonality freezes whole 64 m squares, so open water shows as square holes in the ice. 0 = everything freezes. With the Seasons mod everything freezes, whatever is set here. |

**`[05 Sea]`** (shared): Tides, ocean currents, storm surge, surf, wind drift, whirlpools, and how waves are calmed.

| Setting | Default | What it does |
|---|---|---|
| `Tides` | 1.5 | Tidal streams: the narrow sea channels flood and ebb twice a tidal day (a little later each day; stronger at spring tides, see TidalMonth), fastest where a narrow mouth feeds a big bay (m/s at the strongest; real straits run 1-3, Saltstraumen 10; 0 = none). |
| `OceanSpeed` | 0.8 | The typical open-sea current (m/s): wind-driven gyres, seeded from the world, along the coasts and through straits. 0 = none. |
| `StormSurge` | 0.3 | How far a full storm raises the sea on top of the tide (m), growing with the wind squared, so a breeze adds next to nothing; it reaches up rivers and into bays as far as the tide does, and comes and goes at the tide's own pace. 0 = off. |
| `SpringNeap` | 0.35 | How much bigger spring tides are than the average, and neap tides smaller (0.35: springs x1.35, neaps x0.65; 0 = every day the same). |
| `TidalMonth` | 16 | Without the Seasonality or the Seasons mod: game days from one full moon to the next (spring tides every half of it, neaps between). With one of them each season is one lunar month, full moon as it begins. |
| `Whirlpools` | 1 | Whirlpools off the ends of tidal straits, turning near the peak of each tide: how hard they spin (1: as fast as the strait's tide; 0 = none). |
| `WhirlpoolFunnel` | 3 | How deep a whirlpool's surface sinks toward its eye, times what its spin would hold (1 = physical; 0 = flat; up to 6; at most 4 m). |
| `Rips` | 0.8 | Rip currents off open beaches when the wind blows onshore: narrow jets out to sea that come and go (m/s in a gale; 0 = none). Swim along the beach to get out of one. |
| `Longshore` | 0.5 | The surf's current along open beaches when waves come in at an angle (a share of the full surf-zone formula; 0 = none). |
| `WindDrift` | 0.5 | Surface drift downwind at full wind (m/s), on roomy slack water: the sea, a lake's middle, a broad slow reach (not a running channel). 0 = none. |
| `StormDrift` | 0.3 | Extra surface drift in a gale (m/s at full wind), on the same water as WindDrift but growing with the wind squared: a breeze barely adds any, a storm pushes hard. 0 = none. |
| `WaveDrift` | 1 | How strongly the waves carry floating things, small boats a little, and swimmers in the surf (1 = the drift Valheim's own waves would carry; 0 = none, up to 3). |
| `Windrows` | true | In a steady wind, foam on open water gathers in lines along the wind (Langmuir circulation). |
| `Breakwaters` | 1 | Calmer waves in the lee of what players build: walls and other built pieces standing in the water, and raised ground, keep out the waves from upwind, most just behind them, none past 128 m. 1 = all the shelter worked out, 0 = off (the game's own waves). Not under NorgerWater. |
| `NaturalShelter` | false | With Breakwaters: the land as the world made it calms the waves in its lee too (islands, headlands, river banks), not only what players built. Off by default: it changes the waves near land everywhere. |

**`[06 Swimmers]`** (shared): What the water does to swimmers and creatures: rapids, slots, whirlpools, wading, swimming effort, and where water counts as white.

| Setting | Default | What it does |
|---|---|---|
| `Mobs` | 1 | How strongly the current carries swimming creatures. |
| `Rapids` | 1 | How hard white water handles swimmers: it shoves them from side to side, dunks them now and then, and wears players out (0 = not at all, up to 2). |
| `WhiteFroude` | 0.45 | Water counts as white water from this Froude number, speed / sqrt(9.81 x depth): fast shallow water breaks white, fast deep water runs smooth. |
| `WhiteFroudeFull` | 0.9 | Fully white water, with spray, from this Froude number (1 = supercritical: the water outruns its own waves). See WhiteFroude. |
| `WhiteMinSpeed` | 0.8 | Never white water below this speed, however shallow (m/s). See WhiteFroude. |
| `Strid` | 0.5 | How hard a river's slot (a channel deep for its width) pulls swimmers under now and then, with no white water to warn of it. Above 1 pulls harder, not more often (0 = never, up to 2). 1 was the default up to 0.1.8. |
| `WhirlpoolGrip` | 1 | How hard a turning whirlpool takes hold of swimmers (1 = a gentle draw at the rim of its core, faster than you swim within 0.4 of the core, under for a second every 4 s at the eye until it lets go after 6 s; 0 = the old gentle drift and the eye's tumble only; up to 2). |
| `Wading` | 1 | How hard the current pushes players wading in it, never more than half your slowest walking pace (0 = off, up to 2). |
| `SwimWithCurrent` | 1 | Swimming with the current costs this times the usual stamina, in full swimming straight downstream as fast as you swim (1 = the same; 0 to 3). |
| `SwimAgainstCurrent` | 1 | Swimming against the current costs this times the usual stamina, in full swimming straight into a current as fast as you swim (1 = the same; 0 to 3). |
| `CreaturesFollowTide` | true | Creatures find the sea's edge where the tide has it now, not at the sea's usual level (works where players' games run the creatures). |

**`[07 Boats]`** (shared): How boats behave in currents.

| Setting | Default | What it does |
|---|---|---|
| `BoatMinSpeed` | 3 | A boat under sail or oar keeps at least this much headway against the current (m/s; 0 = the current can stop it). |
| `MooringReach` | 2.5 | A boat set to stop with anything solid at the waterline (a bank, a dock, a rock) this close to its bow, stern or sides (m) is moored: the current doesn't move it. Stopped out in the stream it still drifts. 0 = never moored. |
| `BoatTurn` | 0.35 | How much the current turns a boat whose bow and stern sit in different currents (0 = never, 1 = fully; capped at 0.15 rad/s, half that while someone steers). |
| `BoatYaw` | 1 | A boat drifting free (someone aboard, no one at the helm, sail furled and oars shipped, not moored) slowly swings round to lie along the current, bow or stern downstream, whichever is nearer: at 1, a boat lying across a 1 m/s current comes round in about half a minute to a minute, quicker in faster water. |
| `AnchorEmptyBoats` | true | A boat left empty on the water (not moored) rides as if at anchor: it stops where it was left, may swing a couple of metres either way, and in a river turns to lie along the current. Someone boards it, and it's free again. |
| `BoatsOverCrest` | false | A test, off by default. A boat with someone aboard that comes to a dam's crest where the water pouring over it is deep enough to float its hull, fast enough to carry it and wider than the boat is beamy is carried over and drops with the water: a wild ride that can wreck it (a karve takes 30 of its 500 a hard knock, two a second at most, 10 more for hitting the water hard; one that lands upside down keeps taking damage until it sinks). A thin sheet, a narrow gap, an empty or moored boat, or one its helmsman steers away are never carried over. New in 0.1.7. |

**`[08 Logs]`** (shared): Logs and floating things: how they drift, and how screens and walls stop them.

| Setting | Default | What it does |
|---|---|---|
| `LogDrift` | true | Felled tree logs float, about two-thirds under, and drift with the current and the waves, so timber can be floated down a river. Off = logs as Valheim has them. |
| `Items` | 1 | How strongly the current carries floating items. |
| `Screens` | true | Built pieces with gaps at the waterline pass water and catch what floats down. Off: every piece in the water walls it. Changes rings and dams already built of such pieces. |
| `DamApproach` | true | Still water backed up against a wall or a dam across a river drifts toward it (toward where a dam's pool leaves, else its middle) at 5 cm/s at least, so whatever floats there reaches it instead of stopping short. Never felt by a swimmer or a boat. |
| `ServerDrive` | true | Logs and floating items in a river with nobody near are carried on down it until a barrier catches them; a player coming near takes them over. On a dedicated server it needs `RiverLevels` on. |
| `ServerItems` | true | With ServerDrive: floating items (wood and anything else with a float) are carried too, not only logs. |
| `CaughtIsBase` | true | An item lying caught at a barrier (within 40 m upstream of it) counts as inside a base, so Valheim doesn't remove it an hour after it was dropped. |

**`[09 Building]`** (shared): Dams, cofferdams and the ruins rule: the server decides and every game follows.

| Setting | Default | What it does |
|---|---|---|
| `Ceiling` | 60 | The highest a dam's pond or a kept pool may stand over the sea (m; 9.5 to 100). Above 10 m Straumr's own water volumes carry it, in each player's game; an older Straumr can't swim, sail or float in that part. |
| `DragUnder` | true | A hole broken low in a dam's wall, or an open gate under its lintel, draws swimmers toward it and through; and near a breach or a spilling crest the water carries swimmers through and over it (off: they are held still there). |
| `CofferdamDrainRate` | 0.5 | How fast a closed cofferdam's water falls, in metres a real minute (0.01 to 60; no seepage: it stays dry until the ring is broken). |
| `CofferdamDefault` | Dry | What a closed ring does with its water when no sign inside says: `Dry` drains it and lays the bed bare, `Wet` keeps it where it stands. Water outside rising over a ring's wall always fills it. New in 0.1.7. |
| `CofferdamSigns` | true | A sign inside a ring whose whole text is "wet" or "dry" (any case) sets that ring's rule; off: every ring follows CofferdamDefault. New in 0.1.7. |
| `StandingRuins` | true | Stonework the world placed (ruins, towers, the pieces of other locations) never collapses for lack of support. What players build keeps the game's building physics. |

**`[10 Server world]`** (the server's alone, not sent: only its file counts): What the server puts in the world: driftwood, river fish, the rocks at sinks and springs.

| Setting | Default | What it does |
|---|---|---|
| `DriftwoodEnabled` | true | Driftwood (branches, for wood) washes up inside the rivers' tight bends and beside swallow holes, topped up near players as time goes by. |
| `DriftwoodEveryMinutes` | 20 | How often the river brings more driftwood (real minutes; an in-game day is about 30). |
| `DriftwoodPrefab` | Pickable_Branch | What washes up: one prefab name, or several separated by commas (each spot gets one at random). Any networked prefab is taken, not only pickables: a creature or a piece would come at every spot along every river. |
| `FishEnabled` | true | A few of the biome's fish are kept where river fish hold: deep pools on the outside of bends, where rivers join, and at swallow holes. |
| `FishEveryMinutes` | 20 | How often the fish spots near players are topped up (real minutes). |
| `FishPerSpot` | 3 | Most fish kept at a spot. |
| `FishKinds` | Meadows: Fish1, Fish2; BlackForest: Fish2, Fish1; Swamp: Fish5; Mountain: Fish4_cave; Plains: Fish7; Mistlands: Fish9; DeepNorth: Fish10; AshLands: Fish11 | Which fish in which biome (prefab names; the first most often). |
| `RocksBig` | (empty) | The main rock of each sink and spring, by prefab name, separated by commas ("rocks survey" lists the boulders). |
| `RocksSmall` | (empty) | The smaller rocks set either side of the big one (empty: the big ones, smaller). |
| `RocksDoorway` | BigRock, widestone, BigRock | The doorway the water goes into (or comes out of): the rocks either side, the slab across them, and the boulder behind, by prefab name in that order (the boulder follows RocksBig in a biome with its own rock). Empty: a plain pile from RocksBig and RocksSmall. |

**`[11 Foam]`** (your own, not shared): The foam on the water.

| Setting | Default | What it does |
|---|---|---|
| `OnGraphicsCard` | true | Yours only. Your graphics card draws the foam, which costs your game less. Off: the foam as before 0.1.9. New in 0.1.9. |
| `Wakes` | true | Yours only. Running water heaps up against a post, a wall's end, a rock or a pier and draws a V behind it. The faster it runs, the longer the V. New in 0.1.9. |
| `FloatingLeaves` | true | Yours only. Leaves, twigs and bits of grass float on rivers and ponds near you. You can only see them, not pick them up. New in 0.1.9. |
| `FloatingLeavesMost` | 60 | Yours only. The most leaves and twigs near you at once, 0 to 200. New in 0.1.9. |
| `LooseFlecks` | false | Yours only. Small white flecks on open water that flows smoothly, as before 0.1.9. Off: foam only where water really breaks. With `Wakes` and `FloatingLeaves` both off, the flecks are there in any case. New in 0.1.9. |
| `Enabled` | true | Flecks of foam floating on the water show which way and how fast it flows (the game's water surface doesn't move with the current). |
| `Radius` | 60 | Flecks appear on water within this distance of the camera (m). |
| `Rate` | 240 | How much foam: the water round the camera is looked at twice this many times a second, and foam gathers where it is fast, white or shearing (all water gets some, slow and still water too, so it shows lying still). More foam costs your game more work. |
| `MaxFlecks` | 1500 | Most flecks alive at once. |
| `Size` | 0.4 | Typical fleck size (m); most are smaller than this, a few much bigger. |
| `CalmSpeed` | 0.3 | Water slower than this hardly foams; foam thickens from here to about 1.2 m/s faster (m/s). |
| `Opacity` | 0.6 | How solid the foam looks (0 = invisible, 1 = opaque); white water is a little more solid. |
| `Brightness` | 2 | How bright the foam is for the light on the water (1 = the scene's light as Unity reports it, which looks dull: the game brightens what it draws, and foam doesn't go through that). Never so bright that the game's bloom makes it glow. |
| `Lifetime` | 5 | How long a fleck lasts (s): short, so they read as strokes of current going by, as on the flow map; a little longer on slow water, shorter in fast runs. Longer makes rafts that drift and gather. |
| `Rafts` | 1.5 | How many flecks gather in each raft of foam (1 = as made; 0 = single flecks only, 2 = rafts twice the size). |
| `Spray` | 0.3 | How often spray kicks up off the fastest white water (0 = never, 1 = often). |
| `SoftEdges` | true | Foam (and the river mist) fades where it meets a bank or a rock instead of being cut off on a hard line (Straumr's own foam shader, from the scene's depth when the game already draws it). |
| `Lift` | 0.04 | How far the foam floats above the water's surface (m). Raise it a little if waves hide the foam. |
| `WhiteWater` | true | Fast water, and rivers running steeply down into lower water, look white: thicker, bigger foam, streaks along the flow, and spray at the fastest. Only the look: where it counts as white water is the server's (06 Swimmers), and it handles swimmers the same either way. |

**`[12 Surface]`** (your own, not shared): The moving ripples, glints and the mist.

| Setting | Default | What it does |
|---|---|---|
| `FlowOverlay` | true | The water's surface ripples and glints move with the current (a thin sheet on the water round you with its own shader). Off by itself where it can't run, and under NorgerWater. |
| `Ripples` | 0.55 | How steep the moving ripples are (0 = flat, 1 = choppy). |
| `Glints` | 0.5 | How bright the sun's glints on the moving ripples are (0 = none). |
| `SkyLight` | 0.4 | How much the ripples show the sky's light, brighter where they tilt toward it and darker where they tilt away (0 = none). |
| `Lift` | 0.04 | How far the ripple sheet sits above the game's water (m): a little, so the two don't flicker through each other. |
| `RippleSize` | 5 | How big the ripple pattern is before it repeats (m). |
| `FlowPeriod` | 1.8 | How long each copy of the ripples is carried before it fades and restarts (s): longer stretches them more on fast water, shorter pulses more. |
| `SoftEdges` | true | Fade the ripple sheet where it meets banks and rocks, from the scene's depth (only when the game already draws it; turn off if the sheet vanishes). |
| `MistEnabled` | true | Mist on the water at dawn, lighter at dusk and after rain. |
| `MistAmount` | 1 | How much mist (0 = none, 2 = twice as thick). |
| `MuddyFloods` | true | Yours only. The first rush of a flood over dry land is brown, and the water clears again slowly. New in 0.1.9. |
| `ShortRipples` | 0.15 | Yours only. How strong the short ripples on fast water are, 0 to 1. 0: only the wind's. New in 0.1.9. |
| `SmoothFloods` | true | Yours only. Fast water near you moves smoothly from one step to the next instead of in small jumps. Your graphics card does the work. What you see is up to a fifth of a second behind. New in 0.1.9. |

**`[13 Built water]`** (your own, not shared): How dams, cofferdams and kept pools are drawn in your game.

| Setting | Default | What it does |
|---|---|---|
| `SpillSheets` | true | Where a dam's pond pours over its wall or through a breach, draw the water hanging down the wall as moving water. |
| `OwnSurface` | true | A kept pool, and a dam's pond, drawn as a body of water of its own at its level instead of bending the river's sheet up to it. Off under NorgerWater. |
| `FallsLook` | Soft | Yours only. The look of waterfalls: Soft, Old, Mix, White, Turquoise, Clear, Wild or Peat. Changes at once, also while you play. What each one looks like is under [Features](#features). New in 0.1.8. |
| `WaterMask` | true | Over a drained cofferdam, hide the game's water with the mask Valheim's own ships use to keep it out of their hulls, so the pit seen from past 128 m (where Valheim draws its far water at the sea's level) shows its bed inside its walls instead of water. |
| `FallsSeeThrough` | 77 | Yours only. How much you see through falling water. Lower is more see-through. 15 is clearly see-through. The range is 10 to 120. New in 0.1.7. |
| `FarRivers` | true | Yours only. Rivers are drawn out to about 900 m past the zones loaded round you, so they do not come in zone by zone as you walk (only the big ones past about 450 m). A picture only: the currents, foam, waves and sound stay with the loaded zones. Off: past the loaded zones the rivers lie at the sea's level, as before. New in 0.1.7. |

**`[14 Sound and HUD]`** (your own, not shared): Sounds and the lines under the minimap.

| Setting | Default | What it does |
|---|---|---|
| `SoundEnabled` | true | Rivers murmur where they flow, roar where they run white, and a swallow hole pours (made from the physics of bubbles: no recordings). |
| `SoundVolume` | 1 | Loudness of those sounds (through the game's ambient volume; 0 = silent). |
| `FlowMap` | true | Yours only. The flow map on the big map (M). New in 0.1.9, like all `FlowMap` settings. |
| `FlowMapKey` | F | The key that turns the flow map on and off while the big map is open. None: only the box on the map does. |
| `FlowMapArrows` | false | Arrow heads on the lines. |
| `FlowMapDetail` | All | Way: the direction only. Speed: the speed too. All: the depth too. |
| `FlowMapStrokes`, `FlowMapSize`, `FlowMapBrightness` | 1 | How many lines, how large, how bright. |
| `FlowMapDriftKey` | Left Shift | Hold it on the big map to see where a floating thing goes. |
| `FlowMapDriftMinutes` | 20 | How many minutes ahead that line looks. |
| `FlowMapCalm`, `FlowMapFast` | ready-made colors | The colors for calm and for fast water. |
| `TideClock` | true | Under the minimap, while you're by tidal water: how the tide runs and when it turns. |
| `BoatSpeed` | true | Under the minimap, while you're aboard a boat: its speed through the water and over the ground, and how much the current adds to it or takes from it along its heading. |

**`[99 Admin]`** (not shared, except `ThroughUnexplored`, which the server sends): Admin and testing tools. Leave alone for play.

| Setting | Default | What it does |
|---|---|---|
| `NewWaterPlaces` | 3 (1 with two cores or fewer) | On the server or host. How many places can have the new water at a time, 1 to 3. Each one takes some of the computer's time and 35 to 175 MB of memory, by its size. None is added while less than 500 MB are free. New in 0.1.9. |
| `NewWaterLargePonds` | true (false with two cores or fewer) | On the server or host. Ponds wider than 160 m get the new water too, one at a time. Off: they keep the old water. What it needs is under [The new water](#the-new-water). New in 0.1.9. |
| `NewWaterFollowsFloods` | Auto | On the server or host. When a very large pond breaks its dam, the new water goes along with the flood, up to 400 m down the river. Auto: only if the PC is fast enough; the game tries that by itself. On: always. Off: never, the new water ends 32 m behind the wall. A change counts for the next pond that gets the new water. New in 0.1.9. |
| `NewWaterFastSums` | true | The fast files do the math. Turn it off only if I ask you to, to find an error. New in 0.1.9. |
| `WaterWhileLoading` | true | Yours only. Straumr prepares the water behind the loading screen. Turn it off if you have trouble when you join a world. New in 0.1.9. |
| `WorkerCores` | 0 | Yours only. How many processor cores Straumr's background work may count on, 0 to 64. 0: it finds out by itself. Set it if a rented server shows more cores than you pay for, and the game stutters or stands still while a world loads. New in 0.1.9. |
| `BackupBeforeUpdate` | true | On the server or host. The first load of a world after an update of Straumr copies that world's water files before the new version changes them. The last 3 copies of each world stay. See [Upgrading](#upgrading). New in 0.1.9. |
| `AtlasPort` | 8765 | The port on this computer the atlas serves its page on (http://localhost:<port>). |
| `AtlasHiddenSeeds` | (empty) | Seeds the atlas won't show (comma-separated): a world you'd rather keep a surprise. Write each as # and the first 16 characters of its SHA-256 (lowercase hex) so this file doesn't give the seed away; a plain seed works too. |
| `NewWorldSeed` | (empty) | A helper for server admins (Valheim's dedicated server can't be given a seed): every new world this game creates, server or not, gets this seed (as Valheim shows it, e.g. pLDaB3MAS5) instead of a random one. Leave blank for normal play. |
| `CurrentProbe` | false | Every 2 s, write the current where you stand, part by part (open water, obstacles, stream jets, swallow holes, season), to Straumr-stream.txt. |
| `PerfCounters` | false | For `straumr perf` and `straumr report`: also time what runs per call on every lookup and count the bytes each part allocates. Costs a little on every lookup; leave off for play. |
| `ConsoleDetail` | false | Also show in the console what Straumr writes only to its log file by default: what a look found or didn't, dams judged again, set-ups, retries. Faults, version mismatches and answers to what you just built are always shown. Leave off for play; `straumr here` and `straumr report` have the rest. New in 0.1.7. |
| `RepeatNotes` | false | Write again to the log file each time you walk back to a place the cofferdam look has already said something about (a sea structure that is not a ring), and a slow look's time each minute, as 0.1.6 did. Off: a note only where somebody just built (with `LogDams` on: everywhere), once per place and verdict per game, and a slow look's time once. Faults and warnings are always written. Leave off for play. New in 0.1.7. |
| `FallsDump` | false | For bug reports; leave off for play. On: the first time a dam's falls are drawn in a session, a scene dump there is written into `BepInEx/config/Straumr-scenes/falls`, once per dam. The folder keeps only the newest. New in 0.1.7. |
| `VerdictDiff` | false | A lab diagnostic; leave off for play. On: the server builds each free-water set-up a second time as it was before floors (no piece floor, the old ground sampler) and says in its log whether the verdicts differ ("floors verdict"). Each set-up costs twice the worker's time. New in 0.1.7. |
| `LogLoadAndPerf` | false | Write to the log file the lines about what Straumr measures at load (the piece shapes, one line each) and its slow-frame reports. Off: Straumr is quiet by default and writes only its load line, its alarms, the answers to commands you type, and a refusal once. Turn on only to report a bug. Leave off for play. New in 0.1.7. |
| `LogCurrents` | false | Write to the log file the lines about the currents (the field and the sea solved, the rivers read again). Off: Straumr is quiet by default and writes only its load line, its alarms, the answers to commands you type, and a refusal once. Turn on only to report a bug. Leave off for play. New in 0.1.7. |
| `LogDams` | false | Write to the log file the lines about dams (a dam's land changed, a dam gone). Off: Straumr is quiet by default and writes only its load line, its alarms, the answers to commands you type, and a refusal once. Turn on only to report a bug. Leave off for play. New in 0.1.7. |
| `LogFalls` | false | Write to the log file the lines about falls (a bake that failed). Off: Straumr is quiet by default and writes only its load line, its alarms, the answers to commands you type, and a refusal once. Turn on only to report a bug. Leave off for play. New in 0.1.7. |
| `LogFreeWater` | false | Write to the log file the lines about free water (a way round cut off or waiting, floors verdicts, the status each 30 s). Off: Straumr is quiet by default and writes only its load line, its alarms, the answers to commands you type, and a refusal once. Turn on only to report a bug. Leave off for play. New in 0.1.7. |
| `LogRiversTides` | false | Write to the log file the lines about the rivers' levels and the tides (the cost each 40 states, how the zones' water is drawn). Off: Straumr is quiet by default and writes only its load line, its alarms, the answers to commands you type, and a refusal once. Turn on only to report a bug. Leave off for play. New in 0.1.7. |
| `LogOther` | false | Write to the log file the lines about driftwood, river fish and a door or gate used. Off: Straumr is quiet by default and writes only its load line, its alarms, the answers to commands you type, and a refusal once. Turn on only to report a bug. Leave off for play. New in 0.1.7. |
| `LocationCheck` | false | For screening a new world on the game that hosts it: checks in the background how many zones could hold each key location and how walkable the land is. Keeps a CPU core busy for a while. Leave off for play. |
| `WorldGenCommand` | (empty) | Runs one command on the game that hosts the world when the file is saved, then clears itself (made for the dedicated server, which has no console): `survey`, `flowmap [x z]`, `atlas` and `atlas stop`, `rocks ...`, `driftwood remove`, `fish remove`, `freewater on|off|status|test`, and the test and lab commands. |
| `ThroughUnexplored` | false | For testing on a lab server: carry things on into zones nobody has explored yet (off: they wait at the last explored one, so a log is never put where a zone's vegetation is spawned later). |
| `LayoutVersion` | 2 | The layout of this file (a number Straumr sets: leave it alone). |

### Where the settings were before 0.1.7

Settings that moved, by their new place. Settings that did not exist in 0.1.6 (marked "New in 0.1.7" above) are not listed. `[LogDrive] ScreenPieces` and `WallPieces` are gone since 0.1.8.

| Now | Was in 0.1.6 and older |
|---|---|
| `[01 Start here] CurrentsEnabled` | `[Currents] Enabled` |
| `[01 Start here] Speed` | `[Currents] Speed` |
| `[01 Start here] Boats` | `[Currents] Boats` |
| `[01 Start here] Players` | `[Currents] Players` |
| `[01 Start here] TideRange` | `[Currents] TideRange` |
| `[01 Start here] RiverLevels` | `[Currents] RiverLevels` |
| `[01 Start here] Seasons` | `[Stage] Seasons` |
| `[01 Start here] Weather` | `[Stage] Weather` |
| `[01 Start here] FloodsEnabled` | `[Floods] Enabled` |
| `[01 Start here] DamsEnabled` | `[Dams] Enabled` |
| `[01 Start here] CofferdamsEnabled` | `[Cofferdams] Enabled` |
| `[01 Start here] PoolsEnabled` | `[Pools] Enabled` |
| `[02 Rivers] VanillaSpeed` | `[Currents] VanillaSpeed` |
| `[02 Rivers] MaxSpeed` | `[Currents] MaxSpeed` |
| `[02 Rivers] Chutes` | `[Currents] Chutes` |
| `[02 Rivers] Bends` | `[Currents] Bends` |
| `[02 Rivers] Splits` | `[Currents] Splits` |
| `[02 Rivers] Seams` | `[Currents] Seams` |
| `[02 Rivers] Riffles` | `[Currents] Riffles` |
| `[02 Rivers] Boils` | `[Currents] Boils` |
| `[02 Rivers] Inflows` | `[Currents] Inflows` |
| `[02 Rivers] Obstacles` | `[Currents] Obstacles` |
| `[02 Rivers] LeeEddies` | `[Currents] LeeEddies` |
| `[02 Rivers] LeeEddyCover` | `[Currents] LeeEddyCover` |
| `[03 River levels] RiverLevelScale` | `[Currents] RiverLevelScale` |
| `[03 River levels] RiverFlooding` | `[Currents] RiverFlooding` |
| `[03 River levels] SpringFlooding` | `[Currents] SpringFlooding` |
| `[03 River levels] FloodScale` | `[Floods] FloodScale` |
| `[03 River levels] FloodRoom` | `[Floods] FloodRoom` |
| `[03 River levels] FloodPonds` | `[Floods] FloodPonds` |
| `[04 Seasons] Spring` | `[Stage] Spring` |
| `[04 Seasons] Summer` | `[Stage] Summer` |
| `[04 Seasons] Fall` | `[Stage] Fall` |
| `[04 Seasons] Winter` | `[Stage] Winter` |
| `[04 Seasons] RainSwell` | `[Stage] RainSwell` |
| `[04 Seasons] StormSwell` | `[Stage] StormSwell` |
| `[04 Seasons] Snowmelt` | `[Stage] Snowmelt` |
| `[04 Seasons] IceFreeSpeed` | `[Stage] IceFreeSpeed` |
| `[05 Sea] Tides` | `[Currents] Tides` |
| `[05 Sea] OceanSpeed` | `[Currents] OceanSpeed` |
| `[05 Sea] StormSurge` | `[Currents] StormSurge` |
| `[05 Sea] SpringNeap` | `[Currents] SpringNeap` |
| `[05 Sea] TidalMonth` | `[Currents] TidalMonth` |
| `[05 Sea] Whirlpools` | `[Currents] Whirlpools` |
| `[05 Sea] WhirlpoolFunnel` | `[Currents] WhirlpoolFunnel` |
| `[05 Sea] Rips` | `[Currents] Rips` |
| `[05 Sea] Longshore` | `[Currents] Longshore` |
| `[05 Sea] WindDrift` | `[Currents] WindDrift` |
| `[05 Sea] StormDrift` | `[Currents] StormDrift` |
| `[05 Sea] WaveDrift` | `[Currents] WaveDrift` |
| `[05 Sea] Windrows` | `[Currents] Windrows` |
| `[05 Sea] Breakwaters` | `[Currents] Breakwaters` |
| `[05 Sea] NaturalShelter` | `[Currents] NaturalShelter` |
| `[06 Swimmers] Mobs` | `[Currents] Mobs` |
| `[06 Swimmers] Rapids` | `[Currents] Rapids` |
| `[06 Swimmers] WhiteFroude` | `[Flecks] WhiteFroude` |
| `[06 Swimmers] WhiteFroudeFull` | `[Flecks] WhiteFroudeFull` |
| `[06 Swimmers] WhiteMinSpeed` | `[Flecks] WhiteMinSpeed` |
| `[06 Swimmers] Strid` | `[Currents] Strid` |
| `[06 Swimmers] WhirlpoolGrip` | `[Currents] WhirlpoolGrip` |
| `[06 Swimmers] Wading` | `[Currents] Wading` |
| `[06 Swimmers] SwimWithCurrent` | `[Currents] SwimWithCurrent` |
| `[06 Swimmers] SwimAgainstCurrent` | `[Currents] SwimAgainstCurrent` |
| `[06 Swimmers] CreaturesFollowTide` | `[Currents] CreaturesFollowTide` |
| `[07 Boats] BoatMinSpeed` | `[Currents] BoatMinSpeed` |
| `[07 Boats] MooringReach` | `[Currents] MooringReach` |
| `[07 Boats] BoatTurn` | `[Currents] BoatTurn` |
| `[07 Boats] BoatYaw` | `[Currents] BoatYaw` |
| `[07 Boats] AnchorEmptyBoats` | `[Currents] AnchorEmptyBoats` |
| `[08 Logs] LogDrift` | `[Currents] LogDrift` |
| `[08 Logs] Items` | `[Currents] Items` |
| `[08 Logs] Screens` | `[LogDrive] Screens` |
| `[08 Logs] DamApproach` | `[LogDrive] DamApproach` |
| `[08 Logs] ServerDrive` | `[LogDrive] ServerDrive` |
| `[08 Logs] ServerItems` | `[LogDrive] Items` |
| `[08 Logs] CaughtIsBase` | `[LogDrive] CaughtIsBase` |
| `[09 Building] Ceiling` | `[Dams] Ceiling` |
| `[09 Building] DragUnder` | `[Dams] DragUnder` |
| `[09 Building] CofferdamDrainRate` | `[Cofferdams] DrainRate` |
| `[09 Building] StandingRuins` | `[World] StandingRuins` |
| `[10 Server world] DriftwoodEnabled` | `[Driftwood] Enabled` |
| `[10 Server world] DriftwoodEveryMinutes` | `[Driftwood] EveryMinutes` |
| `[10 Server world] DriftwoodPrefab` | `[Driftwood] Prefab` |
| `[10 Server world] FishEnabled` | `[Fish] Enabled` |
| `[10 Server world] FishEveryMinutes` | `[Fish] EveryMinutes` |
| `[10 Server world] FishPerSpot` | `[Fish] PerSpot` |
| `[10 Server world] FishKinds` | `[Fish] Kinds` |
| `[10 Server world] RocksBig` | `[Rocks] Big` |
| `[10 Server world] RocksSmall` | `[Rocks] Small` |
| `[10 Server world] RocksDoorway` | `[Rocks] Doorway` |
| `[11 Foam] Enabled` | `[Flecks] Enabled` |
| `[11 Foam] Radius` | `[Flecks] Radius` |
| `[11 Foam] Rate` | `[Flecks] Rate` |
| `[11 Foam] MaxFlecks` | `[Flecks] MaxFlecks` |
| `[11 Foam] Size` | `[Flecks] Size` |
| `[11 Foam] CalmSpeed` | `[Flecks] CalmSpeed` |
| `[11 Foam] Opacity` | `[Flecks] Opacity` |
| `[11 Foam] Brightness` | `[Flecks] Brightness` |
| `[11 Foam] Lifetime` | `[Flecks] Lifetime` |
| `[11 Foam] Rafts` | `[Flecks] Rafts` |
| `[11 Foam] Spray` | `[Flecks] Spray` |
| `[11 Foam] SoftEdges` | `[Flecks] SoftEdges` |
| `[11 Foam] Lift` | `[Flecks] Lift` |
| `[11 Foam] WhiteWater` | `[Flecks] WhiteWater` |
| `[12 Surface] FlowOverlay` | `[Surface] FlowOverlay` |
| `[12 Surface] Ripples` | `[Surface] Ripples` |
| `[12 Surface] Glints` | `[Surface] Glints` |
| `[12 Surface] SkyLight` | `[Surface] SkyLight` |
| `[12 Surface] Lift` | `[Surface] Lift` |
| `[12 Surface] RippleSize` | `[Surface] RippleSize` |
| `[12 Surface] FlowPeriod` | `[Surface] FlowPeriod` |
| `[12 Surface] SoftEdges` | `[Surface] SoftEdges` |
| `[12 Surface] MistEnabled` | `[Mist] Enabled` |
| `[12 Surface] MistAmount` | `[Mist] Amount` |
| `[13 Built water] SpillSheets` | `[Dams] SpillSheets` |
| `[13 Built water] OwnSurface` | `[Pools] OwnSurface` |
| `[13 Built water] WaterMask` | `[Cofferdams] WaterMask` |
| `[14 Sound and HUD] SoundEnabled` | `[Sound] Enabled` |
| `[14 Sound and HUD] SoundVolume` | `[Sound] Volume` |
| `[14 Sound and HUD] TideClock` | `[Hud] TideClock` |
| `[14 Sound and HUD] BoatSpeed` | `[Hud] BoatSpeed` |
| `[99 Admin] AtlasPort` | `[Atlas] Port` |
| `[99 Admin] AtlasHiddenSeeds` | `[Atlas] HiddenSeeds` |
| `[99 Admin] NewWorldSeed` | `[World] NewWorldSeed` |
| `[99 Admin] CurrentProbe` | `[Diagnostics] CurrentProbe` |
| `[99 Admin] PerfCounters` | `[Diagnostics] PerfCounters` |
| `[99 Admin] LocationCheck` | `[Diagnostics] LocationCheck` |
| `[99 Admin] WorldGenCommand` | `[Diagnostics] WorldGenCommand` |
| `[99 Admin] ThroughUnexplored` | `[LogDrive] ThroughUnexplored` |

## Commands

Type these in the console (F5). A command marked * needs `devcommands` first, or admin rights on a server.

| Command | What it does |
|---|---|
| `straumr here` | the water at your feet, each part of the current (river, tide, sea, rocks...), what nearby is bending it, its way to the sea, and the river's level and state: how full it runs and why, how much water it carries, the next four hours |
| `straumr newwater` | whether the new water is on, where it is, and why a dam has the old water |
| `straumr perf server` | how much time Straumr needs on the server |
| `straumr foamcard on` / `off` / `status` | the foam on your graphics card, to compare; until the game closes |
| `straumr report` | writes a file describing the water where you stand, including what's standing in it and the settings package's size, for bug reports |
| `straumr waterlevel` | the water level here: the sea's usual level, the tide and the river's rise, the water's actual surface, and whether they all agree |
| `straumr weather` | the rain the rivers follow: this weather spell's in the lowlands, your sky against it, how swollen the rivers are, whether your weather is the server's, and the next rains |
| `straumr flood` | the levels' hourly step, the flood here and ahead, and what holds the water here |
| `straumr dam` | the dams near you, their pools, what the river below carries, and each one's gates; `straumr dam show` marks where each dam within 1 km spills, in your game; `straumr dam off` clears the marks |
| `straumr pools`, `straumr cofferdam` | the kept pools and the cofferdams near you and their state |
| `straumr refresh` | the dams and overflow ponds within 500 m of you are looked at again as the land stands now; `straumr refresh all` does the whole world. It can take some minutes, says when it is done and deletes nothing. A pond may rise or fall. When you play alone or host you need no `devcommands`; on a server only its admins can use it |
| `straumr restore` | the copies of this world's water files from before an update. `straumr restore 1` puts the first one back when the world is left or the server stops; `straumr restore off` takes that back. On a server only its admins can use it |
| `straumr gate 0.5` | needs `devcommands`: the door you look at, set as a sluice gate that far open (0 to 1; `off` = as the door stands) |
| `straumr work` | the water power within 10 m and the best drop within 30 m, as another mod would read it from the API |
| `straumr drift 5` | where something floating dropped here ends up over 5 minutes (up to 10), as the water runs now |
| `straumr drive` | the barriers across the rivers near you that catch logs |
| `straumr seam` | where Rivers and Lakes' streams run into Straumr's water (`on`, `off`, `show`) |
| `straumr perf` | how hard Straumr is working (turn on `[99 Admin] PerfCounters` for the lookups too) |
| `straumr overlay` | turns the moving surface off and on in your game, to compare, and says whether it's running |
| `straumr overlay river` | draws an outline of where the rivers within 300 m ran before any dam, in your game; again to remove it; `off`, `status` (what it costs) and `test` too |
| `straumr freewater` | what this game draws of the free water and, on the server, what it carries and costs; `look own` / `look valheim` set its colours in your game; `on` / `off` set the server's switch (admins, or `devcommands` on a game hosting its world) |
| `straumr atlas` | the seed atlas in your browser (works from the main menu too) |
| `straumr tide` | how the tide is running and when it turns* |
| `straumr tide flood` | hold the tide (`flood`, `ebb`, `high`, `low`, `spring`, `neap`) in your game; `straumr tide auto` lets go* |
| `straumr races` | the strongest tidal races and whirlpools within 4 km* |
| `straumr rain thunder` | a test rain on the rivers (`light`, `rain`, `thunder`; `off` ends it): on a server for everyone, and the server checks its admin list* |
| `straumr map` | write this world's flow map to a file* |
| `straumr waterstep` | a test: steps the water up zone by zone near you; `straumr waterstep off` undoes it* |
| `straumr ownwater`, `straumr mask` | compare built water drawn as bodies of their own, and the water mask over drained cofferdams, against the old look, in your game* |
| `straumr scenedump` | dumps the water and ground round you for offline review: use it for anything wrong with the water you see. Needs `devcommands`* |
| `straumr seamtest`, `screens`, `sheettest` | testing tools for building test scenes; mostly for the author and for reports* |

The lab tools `selftest`, `damtest`, `spilltest`, `drivetest`, `pooltest`, `ownwater test`, `freewater test`, `scenedump series`, `scenedump selftest` and `kit` are not in the release file: they answer "a lab tool, not in this build". Plain `straumr scenedump` is unchanged.

## FAQ and troubleshooting

**I built a wall across a river and no pond rises.**
The water most likely has another way round: a side channel, a swamp or low ground that joins the river above your wall to the river below. Run `straumr dam`. If it says the dam *"goes round it at the river's own level"*, run `straumr dam show` to see where the water leaves. This is common on flat, braided land such as river deltas and swamps. Wall off the way round as well, and the pond rises until it finds the next way out. Also check that the wall reaches from bank to bank and stands 10 cm or more over the river's ordinary level. Raised ground counts too, also alone. A wall of fences, gates or grates lets the water through. If the pond would reach further than about 2 km round the dam, it is not judged: `straumr dam` says so. See [Limits](#limits).

**My pond stops rising.**
It has reached its spill level: the lowest part of the wall, or a way round. `straumr dam show` marks it. A pond also stops at its ceiling (60 m over the sea by default: `[09 Building] Ceiling`); `straumr dam` then says "held at the cap".

**My old walls turned into dams, or my rings are draining, after I updated.**
Dams, cofferdams, kept pools, free water and floods are on by default. To keep a world as it was, set `DamsEnabled`, `CofferdamsEnabled`, `PoolsEnabled`, `FreeWaterEnabled` and `FloodsEnabled` to false in `[01 Start here]`. On a server, set them in the server's config.

**A pond stands at another level since I updated.**
In 0.1.9 a dam gets only the water that you can see in its river, so most ponds stand lower. See [Upgrading](#upgrading). If you come from 0.1.7: 0.1.8 also counts more places where water can leave, and fences, gates and grates let water through. If a level looks wrong, load the world once more, then type `straumr refresh`. See [If something looks off](#if-something-looks-off).

**The first load after the update was slow.**
Straumr works out the rivers and the ways of the water once, and again after any mod changes. Later loads read them from the disk. See [Files](#files).

**Rivers broke after I updated Riverheim to 1.3.**
Update Straumr. 0.1.2 cannot read Riverheim 1.3. This version works with Riverheim 1.2.x and 1.3.x.

**The log fills with `NullReferenceException` in `ZNetScene.RemoveObjects`.**
This is a fault in Valheim, not in Straumr. When an object is gone but the game still lists it, the error comes back in every frame and nothing unloads any more. I saw it once on a test server, just after a stone wall was taken down. Start the game or the server again to stop it. The mods ValheimCommunityPatch and NullReferenceFix say that they repair it. I have not tested them for this.

**Do I need Straumr on the server?**
Yes: on the server and on every player's game. The server decides the dams, cofferdams and kept pools, and sends its physics settings to everyone who joins. See [Multiplayer](#multiplayer).

**The water jumped after I skipped time.**
A night's sleep or a console time skip moves the dams' clock too, so ponds fill or drain by the time that passed. This is correct. See [Dams and ponds](#features).

**Floods do not seem to do anything.**
Floods are on by default since 0.1.7 (`[01 Start here] FloodsEnabled`). If your settings file had them off before the update, you have them on now; if you set FloodsEnabled to false, they are off. Without floods, the rivers follow only the great rivers' rain.

**I cannot see the moving ripples.**
They switch themselves off where they cannot run (no shader for your platform, or a graphics card that cannot run it), with NorgerWater, while Seasonality has the water frozen, on Rivers and Lakes' water, and toward the Deep North. `straumr overlay` says whether they are running, and why not.

**The water pulled me under, or shoved me.**
Whirlpools, the Strid, white water and a hole low in a dam's wall can do this. You can always walk out of a current. To turn them off, see [Read before you start](#read-before-you-start).

### Reporting a bug

1. Stand where it looks wrong.
2. Run `straumr report`. It writes a file about the water where you stand. For anything about dams, ponds or falls, also run `devcommands` and then `straumr scenedump` **while the fault is on screen**: some glitches fix themselves within seconds. Use `scenedump` for anything wrong with the water you see.
3. Search `BepInEx/LogOutput.log` for `ALARM` and send those lines. Each one names what went wrong and where. An ALARM is written once per cause, then counted.
4. Take a screenshot.
5. Post them in the [Straumr Discord](https://discord.gg/bU9AD8hb8M), with what you built or broke just before.

## Known issues

This is a beta. Straumr was checked in a lab, played by one player, and run for an evening on a private server with up to 4 players, who built no dam. What changed in each version is in the [CHANGELOG.md](https://github.com/lwackahg/Straumr/blob/v0.1.9/CHANGELOG.md).

**Tiers**, from worst to least:
- **Breaking:** a crash, a broken save, or water plainly wrong in ordinary play. A release does not ship with one.
- **Noticeable:** wrong where you will see it in normal play, and it stays.
- **Situational:** needs a particular build or timing (the line says which). It settles, or it is small.
- **Minor:** very small, or over in seconds, and rare.
- **Not built yet** is its own list. Those are limits, not faults.

Drawing faults change only what you see, not the water's levels or flows. A ring is a closed loop of walls in a river.

### Breaking

No known Breaking issues.

### With the new water

These are the faults that I know of.

- Water can look a bit rough where a wall meets the ground.
- Waterfalls over dirt look rougher than waterfalls over wood or stone.
- Odd shapes, like logs and round pieces, can make the water look strange.
- After you build or break something, the water can look wrong for a few seconds. Give it a moment.
- After a really big break, the water can pile up for a moment.
- When two small dams stand close together, the water behind the upper one can stay a little sloped.
- Very large ponds need some time. You see the old water first, then the new water.
- Very large ponds use a lot of memory. You can turn them off.
- If you play with friends, your water can look a little different from theirs for a few seconds.
- On a busy PC, you can still see short stutters near a big dam. It is worst when the dam breaks.
- If a pond grows very big while you stand next to it, walk away and come back. Then it gets the new water.
- A boat can make a small jump now and then.

### With the old water

You can still see the old water. This happens when you have more than three dams close by, when a pond waits for the new water, or when you turn the new water off. This list is from 0.1.8. Some of it may be fixed by now.

- **Noticeable:** building at a large dam can still stutter. So can the first minute after you load in.
- **Noticeable:** after a game start, the falls of a large dam can take 10 to 30 seconds to appear. Until then the pond is a plain sheet.
- **Noticeable:** water through an open gate or a grate can look like thick, dark slabs.
- **Noticeable:** odd shapes can still look weird. Logs, beams, fences and round or corner edges can give thin strips, gaps or a sheet in a wrong place.
- **Noticeable:** seams, or a thin line of ground, can show where two waters or two falls meet.
- **Noticeable:** water over a block on the crest can look like a glass dome, and ragged strips can hang under a deck.
- **Noticeable:** the wave after a dam breaks can still look rough, or small for the size of the dam.
- **Noticeable:** current and foam can pour out of, or into, one spot mid-river, most on worlds with 1.2-style rivers.
- **Situational:** where a deep pond stands over two valleys, the water that runs out through the higher one can be missing from the picture. The pond's surface then ends in the air there, like a glass shelf. Its level is right. 0.1.7 does this too.
- **Situational:** if a second wall stands in a pond's shore and has an open door or gate, the pond treats that door as shut. It can stand up to about 1.3 m too high.
- **Situational:** a new wall built under water inside a pond, across the pond's own way out, can make the pond drop by some metres for a few minutes. Its rivers fill it again.
- **Situational:** a wall broken while the water is frozen shows its new falls as hanging ice until the thaw.
- **Situational:** after you break the upper of two close dams, the water between them can jump up and down by some metres, and its two sides can stand at different levels. It settles after some minutes.
- **Situational:** on a server with nobody near, a dam's flow waits for a player to come.
- **Minor:** after a load, a pond can stand a little off until a player comes near its dam or somebody builds or digs within 512 m.
- **Minor:** after a restart, a pond that was filling or draining can come back a little lower for a few seconds.
- **Situational: a world from before 0.1.7.** A dam on a steep river that an older version held as a drained ring heals by itself: at the first look after loading, the ring fills from the river and the dam's pond rises again. Measured once in the lab, at one place.

### Other known issues (free water, rings, other mods)

Kept from the earlier guide. None of these is in the README list. These lines were written for 0.1.7 and not checked again on 0.1.8, so some may be gone.

- **The canal's mouth.** Where free water leaves a canal, the dam's pond is drawn over the cut's mouth on its 4 m footprint, and its edge stands over the cut's floor beside the free water: 0.3 m in the first lab case, 2.7 to 4.6 m in a player's scene dumps. It stays.
- **A ring in a pond.** A cofferdam ring in a pond that is overtopped is drawn full at once by the pond's own surface while its record is still filling. It stays.
- **Free water: ways round past a wall's end.** Free water carries a way round only where the 1 m ground's saddle lies within 24 m of the record's pass and under the pond. In a lab test of 27 set-ups, 19 were not carried and keep the ribbon: 13 because the pond's 4 m footprint reaches past the dam's own wall (the 1 m water starts past the pass), 4 because the set-up came in the first seconds of passing water (two were carried 60 s later), and 2 at a ring. No limit was changed.
- **Free water: a wall lower down a run.** Since 0.1.7, for a dam within 512 m each way of the piece (its cut, its pass or where its way round ends): the server looks at that dam's wall at once, even after a restart with nobody near the dam. After a server start, a wall farther than that from all three is seen only once someone has come near the dam (from then on the dam's whole searched box is read again in turn).
- **Free water: a high pond.** At a high pond (36 m³/s at the checked dam) the water at the canal's mouth stands 1.2 to 2 m over the pond.
- **Free water: after a cut-off.** The drawn area barely shrinks in the first minute (a thin sheet drains at a sheet's pace, up to 180 s), and then what is left goes at once. While it drains, a new way round of the same dam elsewhere waits for it, and its ribbon is not drawn meanwhile. When it ends, what stands in hollows goes at once.
- **Free water: the wait after a break.** The canal's water comes again 5 to 15 s after you mend or break a wall, as the falls do: the dam's record is judged again (1.6 to 3 s), then the next look.
- **Free water: the first ~70 s.** A player who joins in the first 70 s or so after a server start sees the ribbon, then free water. A rising pond does not reset the hold, so the ribbon can stay up to 60 s after the saddle is wet.
- **Free water at two dams** whose ways round leave by one pass: one is carried, the other's ribbon is drawn over it.
- **The server's log drive** pauses for 0.16 to 0.74 s every 1 to 3 minutes while it moves logs on the lab server. It is long enough to feel as lag, is not seen with the drive off, and its cause is not found (the crest rule runs inside the drive's timed step, outside the pauses).
- **Boats over a crest** are off by default (`[07 Boats] BoatsOverCrest`); not tried in play.
- **Logs and floating things:** whether a log crosses a notch unshoved, a jam, and the hand-over between your game and the server mid-crest are checked in the lab only.
- **A far ring after a restart** is watched only once someone has been near it. A far dam's wall changes are not seen with nobody near.
- **A ring built fresh in a pond** after the pond is worked out again starts full to the river's level, not the pond's.
- **A piece standing on a wide wall top** above the pond: the pond's edge is drawn on the wall's middle line.
- **Far ponds past 896 m:** a pond that reaches farther from you ends there, and far zones show no digging until they load.
- **Some distances do not scale (Expand World Size, "Stretch world" 2).** A few distances are fixed in metres, so at stretch 2 they cover less of the land. It was tested only with Expand World Size 1.45, in the lab, not in play. It stays. It is left for later.
- **Riverheim's map is cut off (Expand World Size, radius not matching the stretch).** Riverheim's map keeps its own size, times the stretch. On a 7 km radius world in the lab, 45 rivers had no way out (0 on a full-size world). On a bigger radius, the extra is sea. It stays.
- **Console wording.** `straumr here` in a kept pool can read "dry" at one point where it reads "joined" at another.
- **Free water: the jumpy fill.** It fills downhill in zone-sized steps (a stamp for each zone once a second, eased over 1 s, one zone laid a frame).
- **Free water has no waves** of its own; it keeps the sheet's ripples, white fronts and clarity, which differ from Valheim's water.
- **A dam that closes again** flickers for 2 frames (a record transient).
- **A 4 m² pocket ring** between a wall and the bank flickered closed and open once in a lab run; a way round's mark at a ring can be placed a few metres off in `straumr dam show`.
- **About 3% low after a restart (ring).** You see the pond above a breached ring come back about 3% low (756 to 921 m³ of about 28,800). To see it: breach a ring so the breach joins two ponds, then restart the server (a clean stop or a crash). It is not checked if it settles. It was also in 0.1.4. A fix is planned.
- **The last 8 cm (ring removed soon after a breach).** You remove a ring within a minute of its breach. Its pond drains in about 10 s, then the last 8 cm drops at once. It ends with that drop. In 0.1.4 the whole pond vanished at once. A fix is planned.
- **A join or leave while a seed world builds (Expand World Size, atlas).** Do not join or leave a world while an atlas seed world builds. A seed world takes the played world's size, not Valheim's.

- **Small drawing glitches.** Two dams about 10 m apart can draw a small sliver of water past a wall's end. The lab flags a few places at rings and cofferdams, as since 0.1.3. All are rare.

- **Situational: Seasonality's freeze.** Straumr's ponds, kept pools, free-water canals and falls freeze with Seasonality (*lab only*; changed in 0.1.7). A frozen pond is drawn as ice out to its shore, with ice to walk on, slippery as Seasonality's is. A dam's falls hang as a still ice curtain, silent. A free-water run past its box is drawn as ice with nothing to stand on. Logs lying on the ice can still be pushed about. Open water (`[04 Seasons] IceFreeSpeed`) still shows as 64 m squares, so it stays off.

### Not built yet

Limits, not faults.
- **No backwater above a pond.** A pond slows the river above it (since 0.1.8) but does not raise it. Where a dam's water is open to the river above, the water goes round at the river's own level. Planned.
- **Dug cuts.** A dug low area beside a pond fills as part of that pond and empties when the dam goes. In 0.1.7 a cut dug round a dam's end back into the river just below the wall was not found: the pond rose over the crest, and the dug ground beside it showed dry. Not checked again on 0.1.8.
- **No building and no editing in free water.** Planned.
- **Ponds have no ripples or glints.** The river's surface has them. A later version may add them.
- **In the old water, surges follow the river's line.** A surge spreads over the low land beside the river, but not into side channels, round islands or into bays. Planned.
- **With Expand World Size: tides are untuned on resized worlds.** A bigger radius makes tidal streams about twice as fast over the same land. At "Stretch world" 2, tidal races mostly vanish. Left for later.

### Not checked yet

- the new water with a second player in a normal game;
- dams with a large group of players at once;
- the whole mod on a Linux server (I tested only the file with the fast math there);
- a dam, a freeze or a thaw with shudnal's Seasons in a normal game (it ran on a test server without errors);
- free water in play beyond its drawing: swimming, getting wet, floating, the push, its colours, the drain, the save and a restart;
- a world with its edge past 16 km (Expand World Size);
- Straumr with NorgerWater in game;
- the log drive in play, and logs over a crest in play;
- the river overlay after its fix, in play;
- roofs, fences and docks standing in a pond.

### Not in 0.1.9

- A pond does not raise the river above it (no backwater yet); it only slows it.
- A kept pool does not trade water with a dam's pond through a gap dug between them. The gap holds: no water passes it either way.

## Roadmap

Plans, not promises; the next steps depend on what players find.

- **Next:** the new water at more places, and for more of the river.
- **Later:** stones just under the surface showing a riffle, fish that hold in seams and behind rocks, ice that freezes where the water stands, culverts and other small water works, a flood that travels down a river after rain.
- **Further on:** water that remembers what happened: lakes filling and draining, a log jam backing a river up and then bursting; a breach's surge as a true travelling wave all the way down the river (today the new water has it near the dam).
- **Not planned:** new models or textures (water wheels, mills, nets). Those belong to other mods, built on the API.
