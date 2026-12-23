# Straumr

**Valheim's water doesn't move. Straumr works out how it would.** Rivers flow, the sea rises and falls with the tide, and you can dam a river and watch the pond fill, pour over your wall and run on downhill.

Screenshots: [GALLERY.md](GALLERY.md)

Straumr runs on Valheim's own worlds and shows best on Riverheim's. **It requires only BepInEx:** no framework, no library and no config mod. **This is a beta** (0.1). It works, it is still being tuned, and you can [switch off a part](#if-something-looks-off) that gives you trouble.

> **Want more?** The full guide (every feature, setting, command and known issue) is on GitHub: [GUIDE.md](https://github.com/lwackahg/Straumr/blob/v0.1.8/GUIDE.md). For mod makers: [API.md](https://github.com/lwackahg/Straumr/blob/v0.1.8/API.md). Questions and bug reports: the [Straumr Discord](https://discord.gg/bU9AD8hb8M). Every version's changes: [CHANGELOG.md](https://github.com/lwackahg/Straumr/blob/v0.1.8/CHANGELOG.md).

## New in 0.1.8

- **Falls follow your building.** Take a piece out of a dam and the new fall is there in about 0.65 seconds. That is the middle value of eight tries at one large dam, with a preview of this version. In 0.1.7 it took two to three seconds.
- **Pick the look of your falls.** Eight looks: Soft, Old, Mix, White, Turquoise, Clear, Wild and Peat. Each player chooses their own, also while playing: `[13 Built water] FallsLook`.
- **Overflow makes real ponds.** Water that leaves a dam runs downhill, fills the hollows on its way, spills on to the next one, and goes on until it meets a river, a lake or the sea. Hollows that lie side by side become one pond when they are full.
- **Ponds and streams are on your map** and the minimap.
- **Fences, gates and grates let water through** by the size of their real gaps.
- **A wall of raised earth can be a dam.** No built piece is needed.
- **Water running over a wall top or a deck pushes you gently** from 25 cm deep, and fully from 50 cm. Before, the push came all at once at 50 cm.
- **A river slows down where a pond stands in it.**
- **A pond no longer runs out through a second wall** that stands in its shore. In 0.1.7 such a pond could stand too low.
- **Taking a wall away no longer makes a lake jump up.** In 0.1.7 a lake could rise by a metre or more in one step.
- **Falls no longer keep their old pictures in memory** while you build. 0.1.7 did.
- **Shorter hitches** when you host or play alone and stand near many built pieces or ruins. With Rivers and Lakes, Straumr also no longer reads all of that mod's water every 30 seconds, which was a short hitch for every player.
- **Many building mods?** Loading a world a second time in one session could take minutes. That is repaired.
- **New command `straumr refresh`:** it looks at the dams and overflow ponds round you again and puts their levels right.
- **River levels are kept on disk.** They were worked out in 18.5 seconds at the first load of one world and read back in 0.47 seconds at a later one. Both run beside the game, not in it.

**Coming from 0.1.7?** Ponds and lakes can settle at a new level. If one looks wrong, load the world once more, then type `straumr refresh`. It can take some minutes, and it deletes nothing.

**What else can look different:** a pond held by fences, gates or grates can drop, because water now runs through them. A second wall across a pond's shore now really holds the water, so a pond behind one can stand higher than before. Falls start in the look Soft.

**Next: 0.1.9 is about speed.** Some of you have been saying that Straumr is heavy, and I hear you. The plan for 0.1.9 is to make it lighter, and to bring rivers, ponds and falls together in one water engine. If it runs badly for you, tell me on the [Discord](https://discord.gg/bU9AD8hb8M) where you stood and what PC you have. That helps me find the slow spots. Creeks too loud? Set `SoundVolume` to 0.5 under `[14 Sound and HUD]`, or to 0 for silence. It is your own setting. In 0.1.9 I want to make creeks quieter from the start.

**How it was checked.** Self-tests, test servers and one player's own play. A preview of this version also ran for 4 hours 46 minutes on a private server, with up to 4 players in survival. Straumr logged no error, and the server needed no restart. Nobody built a dam that evening, and the repairs for hitches and loading came after it. Another preview ran 40 game days on a test server without a crash. Nobody has tried dams with several players at once yet. A version two small repairs before the final one ran on a test server for 12 game days of sleep and then 90 minutes awake, with floods on, 8 dams and a thunderstorm: no error, and every pond was still there. An earlier one ran awake for 3 hours, and its memory stayed level. The final version went through ten tests with saved worlds on Valheim 1.0.32, also with saves from 0.1.5, 0.1.6 and 0.1.7: no error, and the only dam that was gone was the one whose data I had damaged on purpose.

## What it does

**Rivers and their levels.** Every river flows from its source to its mouth, faster where it narrows. Rivers stand above the sea. Where fast water runs shallow it turns white, and it shoves and dunks swimmers. In a slot (the Strid) the water below can pull a swimmer under for half a second. You can always walk out. With Seasonality rivers rise in spring and fall in winter.

**Dams and ponds** (experimental). Build a wall across a river, bank to bank, and a pond backs up behind it until it spills over the lowest part of the wall, or round its end. Break the wall and the pond falls through the gap. A door in the wall is a sluice gate.

**Cofferdams** (experimental). Wall off a patch of river, lake or sea, standing above the water. The water inside drains. Break the ring and it comes back. **Kept pools** (experimental): dig a basin, let river water in, then fill the channel in. The basin keeps its water.

**Free water** (experimental). Where a pond runs round its dam over land, real water runs over the ground there, your digging included. You swim in it, and logs float on it.

**Floods.** Rain raises the rivers: creeks first, great rivers later.

**The sea and tides.** Wind-driven currents run along the coasts. The tide moves the sea up to 0.6 m, twice a game day. Whirlpools off tidal straits can pull you under. `straumr atlas` shows the rivers, currents and tides of any seed. Other mods can read the water through a public API.

## The builder's limits

- The server holds 16 dams, 64 kept pools and 64 cofferdams. The next one is not taken. Only the server's console and log say so, once. Every player's walls count toward the 16, so one player can take them all. Ponds made by overflow do not count.
- A dam's wall must cross the river from bank to bank, 10 cm or more over its ordinary level.
- A pond is judged up to about 2 km from its dam. A pond stands up to 60 m over the sea by default. A cofferdam ring is judged in one 128 m square.
- A dam takes up to 8 doors as gates and up to 4 ways round.
- A piece with gaps passes water by its open share. A piece less than 15 % open is a wall. A dam of fences holds only a little water back, and a cofferdam of fences leaks.
- A grate laid flat as a floor lets nothing fall through.
- **Slanted walls leak.** A slope made of several roof panels, one above the other, does not hold water back.
- More limits are in the [guide](https://github.com/lwackahg/Straumr/blob/v0.1.8/GUIDE.md#limits).

## Install and update

- Install Straumr on the server **and** on every player's game. **Update them all together.**
- A game on another Straumr version gets a notice on screen, not a refusal: the water may differ from everyone else's. Tried once: a 0.1.7 game could join a 0.1.8 server, the player and the server's log were both told, and that game did not see the overflow ponds. A 0.1.8 game on a 0.1.7 server was not tried.
- **Before you update, copy `BepInEx/config/Straumr-water`** together with your world. That folder holds your dams, pools and free water.
- **The first load of a world after an update is slower than later ones.** The same goes for the first load after you add or change any mod. Straumr works out the rivers and the ways of the water again and keeps them on disk. Load once more before you judge it.
- Small worlds saved by 0.1.5, 0.1.6 and 0.1.7 were loaded on 0.1.8 on a test server. The dam in each was there, the water stood at the same level, and there was no error.
- Going back to 0.1.7 with a world saved by 0.1.8 was tried on a small world: the dam was still there, at the same level. 0.1.7 does not show the overflow ponds. Keep the copy you made before the update.
- **If something looks wrong,** search `BepInEx/LogOutput.log` for `ALARM` and send those lines with your report. Each one names what went wrong and where.
- Settings are in `BepInEx/config/wackah.straumr.cfg`. All of them are in the [guide](https://github.com/lwackahg/Straumr/blob/v0.1.8/GUIDE.md#settings).

## Works with other mods

**It requires only BepInEx.** Everything here is optional. Details, and the settings that turn Straumr's part off: the [guide](https://github.com/lwackahg/Straumr/blob/v0.1.8/GUIDE.md#works-with).

- **Vanilla worlds:** Straumr works on them. Dams and ponds come alive on Riverheim's rivers, which stand above the sea.
- **Riverheim** 1.3.x (played with 1.3.1). 1.2.x is read too. Back up your world before you change Riverheim's version.
- **Rivers and Lakes** (played with 1.4.0): Straumr puts currents in its rivers and lakes and draws its ponds round them. Its water does not freeze.
- **Seasonality:** supported. Rivers follow its seasons, and ponds and falls freeze and thaw with it.
- **Seasons (shudnal's mod): first support.** Straumr follows its calendar, and its water freezes and thaws with it. That ran right on a test server, on a Riverheim world and on a plain Valheim world. Nobody has looked at it in a game yet, so tell me what you see.
- **NorgerWater:** Straumr steps aside by itself, but its tide is flattened. Not tested in game.
- **Atlas Pirate Ships:** its ships get no current until a player takes the helm.
- **ValheimRAFT:** its vehicles are carried by currents (`[01 Start here] Boats` = 0 stops that).
- **Expand World Size:** its larger worlds are read. If the world's edge is more than 16 km from the middle, water below a dam does not fill hollows. Dams and ponds should work as always. I have not tried such a world in the game yet.
- **Undertow and Fires Valheim Galaxies:** both move the sea too. Do not run them beside Straumr.

## Read before you start

- **Dams, cofferdams, kept pools, free water and floods are ON by default.** On load, walls you built across a river become dams, and closed rings start to drain. To keep a world as it is, set `DamsEnabled`, `CofferdamsEnabled`, `PoolsEnabled`, `FreeWaterEnabled` and `FloodsEnabled` to false (all in `[01 Start here]`). On a server, use the server's config.
- **The water can hurt a player.** Whirlpools and the Strid pull swimmers under, white water shoves them, and a hole low in a dam's wall pulls swimmers through it. To turn these off, set `[05 Sea] Whirlpools` and `[06 Swimmers] Strid`, `Rapids` and `Wading` to 0, and `[09 Building] DragUnder` to false.
- **It needs more memory than 0.1.7.** Straumr now keeps a map of where water runs in your world. Only the server, or the game that hosts, does this. Making it took between 170 and 990 MB in my tests, and larger worlds take more. On a small rented server, leave 1 GB free. The map is then kept on disk (22 MB for that world) in `BepInEx/cache/Straumr`. You can delete that folder at any time; it is made again.
- **If you remove Straumr,** your walls stay as walls and the ponds are plain Valheim water again. Straumr's files stay in `BepInEx/config`.

## Commands you need most

Type `straumr` commands in the console (F5). `straumr here` shows the water at your feet. `straumr report` writes a file about the water where you stand: send it with a bug report. `straumr scenedump` (needs `devcommands`) saves the scene round you: use it for anything wrong with the water you see.

## If something looks off

Switch off the part that gives you trouble. A saved change works after a few seconds. Your walls stay, and so do Straumr's saved files. "Server" means the server's settings file, or your own when you play alone or host.

| What you see | What to do | Who | Load the world again? |
|---|---|---|---|
| A pond or dam stands wrong after an update | Type `straumr refresh` (500 m round you) or `straumr refresh all`. It looks at every dam and overflow pond again and deletes nothing. A pond may rise or fall. It can take some minutes | You, when alone or host. On a server its admins | No |
| Dams or their ponds are wrong | `[01 Start here] DamsEnabled` = false | Server | Yes, to clear overflow ponds |
| A dug basin or an overflow pond is wrong | `[01 Start here] PoolsEnabled` = false | Server | No |
| Water runs over land where it should not | `[01 Start here] FreeWaterEnabled` = false. A plain strip is drawn instead | Server for all, or each player for their own game | No |
| Waterfalls look broken | `[13 Built water] SpillSheets` = false. Hides them, the water still flows | Each player | No |
| Boats are pushed about | `[01 Start here] Boats` = 0 | Server | No |
| Swimmers are pushed or pulled | `[01 Start here] Players` = 0, `[06 Swimmers] Wading` = 0 | Server | No |
| The sea rises and falls too much | `[01 Start here] TideRange` = 0, `[05 Sea] StormSurge` = 0 | Server | No |

**Your dams are not lost.** Switch them on again, load the world, and they are back with the water they last had in a save. Rain, logs, sounds and more: see the [guide](https://github.com/lwackahg/Straumr/blob/v0.1.8/GUIDE.md#if-something-looks-off).

## Known issues

Tiers: **Breaking** (a crash, a broken save, or water plainly wrong in ordinary play), **Noticeable**, **Situational**, **Minor**. No known Breaking issues.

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
- **Minor:** after a load, a pond can stand some centimetres off until a player comes near its dam or somebody builds or digs within 512 m.
- **Minor:** after a restart, a pond that was filling or draining can come back a little lower for a few seconds.

More known issues, with their causes, are in the [guide](https://github.com/lwackahg/Straumr/blob/v0.1.8/GUIDE.md#limits).

## Not in 0.1.8

- A pond slows the river above it but does not raise it.
- A kept pool does not trade water with a dam's pond through a gap dug between them. The gap holds: no water passes it either way.

**Also on:** [Thunderstore](https://thunderstore.io/c/valheim/p/Wackah/Straumr/) · [Hexium](https://valheim.hexium.gg/mods/Wackah/Straumr) · [Nexus Mods](https://www.nexusmods.com/valheim/mods/5130)

## Thanks

Inspired by the river worlds of Riverheim and the waterfalls of Rivers and Lakes. Go give them a look:

- **Riverheim:** [Thunderstore](https://thunderstore.io/c/valheim/p/Gurebu/Riverheim/) · [Discord](https://discord.gg/ES3J7mu6kW)
- **Rivers and Lakes:** [Thunderstore](https://thunderstore.io/c/valheim/p/Voxheim/RiversAndLakes/) · [Discord](https://discord.gg/vuHnDRqfjn)
- **FlowingWater** by Shuiei (MIT): some ideas for the free water come from this open prototype. [GitHub](https://github.com/Shuiei/valheim-flowing-water)

Built with help from Claude, Anthropic's AI.
