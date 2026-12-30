## 0.1.9

**Requires only BepInEx.** Update the server and every player together.

**Many of you told me Straumr was heavy. I hear you.** I measured every part of the mod and rebuilt the slow parts. This is the big speed-up, and the water in your dams is new. Straumr is still a beta.

### Speed

I measured both versions on my PC, in the same world, at the same places, with the picture on.

| | 0.1.8 | 0.1.9 |
|---|---|---|
| Straumr's work for each frame, next to a small dam | 4.2 ms | 1.2 ms |
| The same, next to a big dam | 3.7 ms | 1.5 ms |
| The same, while the big dam breaks | 5.4 ms | 2.4 ms |
| New memory each minute, next to a small dam | 334 MB | 79 MB |
| New memory each minute, while the big dam breaks | 1,404 MB | 628 MB |
| Slowest 1 % of frames at a river without a dam | 7.9 ms | 2.6 ms |

At 60 frames per second, the whole game has 16.7 ms for each frame. The game must stop now and then to clean up old memory. Less new memory means fewer of these stops.

What I changed:

- **Faster math.** The heavy math of the new water runs as native code, in the background. In my tests it is about four times as fast as before.
- **Calm water rests.** A calm pond needs very little work. It wakes up when you open a gate, change a piece, or send a flood.
- **Far water waits.** The water nearest to you comes first.
- **Large jobs are split.** Straumr does them in small steps, not all in one frame.
- **Less memory.** Straumr leaves much less for the game to clean up. When you leave a big dam, most of its memory comes back.
- **Lighter foam.** Your graphics card now draws the foam (`[11 Foam] OnGraphicsCard`).
- **Water loads with the world.** Straumr prepares the water behind the loading screen (`[99 Admin] WaterWhileLoading`).
- **New places cost less.** Straumr reads dug and levelled ground bit by bit when you arrive.
- **Lighter server.** With floods on, a short hitch came again and again near many pieces in water. That work is now split too.

### The new water

- **One body of water.** The river, the pond, the water over the wall, and the waterfall are connected.
- **Small dams came first.** Most of you build small dams, so I worked on those the most. A small dam gets the new water some seconds after you build it or come near.
- **Quick reaction.** Where the new water is, it moves about one second after you remove a piece or open a gate.
- **Real waves.** When a dam breaks, a wave runs down the valley. Part of it comes back to the wall.
- **It follows the flood.** When a very large dam breaks, the new water goes along with the flood. It goes up to 400 m down the river. This needs a fast PC. The game tries for about a second whether yours is fast enough. If it is not, the new water ends 32 m behind the wall. The old flood goes on from there.
- **Slow motion on a slow PC.** If a flood is too much work, the new water runs slower for a while. It does not stop.
- **Smooth floods.** Fast water near you moves smoothly instead of in small jumps. Your graphics card does this.
- **Water above water.** Near a dam, you can build a pond on a deck or a channel over a river. A room can flood through its door.
- **Dug ponds too.** Ponds that you dig, ponds near other dams, and ponds near the sea can have the new water.
- **Very large ponds.** They get the new water too, one at a time. In my tests this took from ten seconds to a little over a minute. You see the old water until then.
- **Three places at a time.** Up to three dams can have the new water. The other dams keep the old water until a place is free.
- **If you join a server,** you see the new water at the dams near you. On a PC with two cores you see it only at the nearest one. I have not tried the new water with a second player yet.
- **Small PCs and servers.** With two cores or fewer, Straumr starts with one place and without the very large ponds. You can change this.
- **Saved with your world.** The water is there when you load the world again, also in the middle of a flood. It is in the folder `BepInEx/config/Straumr-water`. Copy this folder too when you copy your world.

### Dams and ponds

- **32 dams.** A world can have 32 dams. Before, it was 16.
- **Your ponds stand lower.** A dam now gets only the water that you can see in its river. Before, it got up to five times as much. In my test world, most ponds fell by less than 0.7 m, and one fell by 1.3 m.
- **Better signs.** `straumr dam show` now tells you which pond spills where, and where its water goes.
- **Tiny rings stay quiet.** A dock can make a very small closed ring in the water by accident. It no longer floods and closes again each time the water moves a little.
- **Dams come back.** If you turn dams off and on again, your dams and their water come back.
- **A shorter log.** The log no longer fills with lines about docks and old ruins in the water.

### Safer updates

- **A copy before each update.** The first time a new version loads your world, Straumr copies the world's water files. It does this before it changes them. The copies are in `BepInEx/config/Straumr-water/before-update`. Straumr keeps the last three of each world.
- **What is in it.** Your dams, ponds, pools, and flowing water. Valheim's own world save is not in it, so copy that one yourself.
- **No copy possible?** If the disk is full, for example, your world still loads and saves as always. The log tells you.
- **To go back by hand,** see [Upgrading](https://github.com/lwackahg/Straumr/blob/v0.1.9/GUIDE.md#upgrading) in the guide.
- **To go back with a command,** type `straumr restore`. It lists the copies. `straumr restore 1` puts the first one back when you leave the world or the server stops. Straumr copies today's files first. `straumr restore off` takes your request back.

### Map, look, and sound

- **Flow map.** Open the big map (M). Moving lines show where the water flows and how fast. Point at water to see its speed and depth. Press F or click "Water flow" to turn it on or off.
- **See where things drift.** Hold Left Shift on the big map. A line shows where a floating thing goes.
- **Flow map settings.** Click the gear on the map to change the number, size, brightness, and colors of the lines.
- **Signs of flow.** Posts and rocks leave wakes. Leaves and twigs float on rivers. The first rush of a flood is brown. You can turn each of these off.
- **Less foam.** Water that flows smoothly has no loose white flecks any more. To get them back, turn on `[11 Foam] LooseFlecks`.
- **Quieter.** Creeks, rapids, and waterfalls are quieter. A large waterfall is louder than a small one, and you hear it from farther away.

### Rivers and floods

- **Calmer floods.** Floods stay nearer to the river. Low ground stays dry more often. (`[03 River levels]`: `FloodRoom` is now 4, before 8. `FloodPonds` is now 64, before 256.)
- **Gentler pull.** Narrow, fast rivers pull you under less. (`[06 Swimmers] Strid` is now 0.5, before 1.)

### Other mods

- **Season mods.** When a season mod freezes the water, you see the old water until the thaw. Your dams stay.
- **Safer with other mods.** Straumr checks the numbers that it gets from other mods.
- **For mod makers.** Other mods can turn the flow map on or off and change it. See [API.md](https://github.com/lwackahg/Straumr/blob/v0.1.9/API.md).

### Settings

There are 28 new settings. The [guide](https://github.com/lwackahg/Straumr/blob/v0.1.9/GUIDE.md#settings) has all of them. Values that you changed stay. Only the three defaults above changed, and only if you never touched them. These are the main new ones:

| Setting | Section | What it does |
|---|---|---|
| `NewWater` | `[01 Start here]` | Turns the new water on or off. |
| `ShownFlow` | `[02 Rivers]` | On: a dam gets as much water as you see in its river. This is why ponds are lower now. Off: a dam gets more, like in 0.1.8. |
| `NewWaterPlaces` | `[99 Admin]` | Sets how many dams can have the new water at a time, 1 to 3. |
| `NewWaterLargePonds` | `[99 Admin]` | Lets very large ponds have the new water. One takes up to 600 MB of memory on the host or the server. If 16 GB are free, it takes up to 900 MB. Each player who sees it needs up to 400 MB. It can use more while a dam breaks. |
| `NewWaterFollowsFloods` | `[99 Admin]` | Auto: the new water follows a flood down the river if the PC is fast enough. On: always. Off: the new water ends 32 m behind the wall. |
| `WorkerCores` | `[99 Admin]` | For rented servers that show more processor cores than you pay for. Set the number that you have. |
| `BackupBeforeUpdate` | `[99 Admin]` | Copies a world's water files before a new version changes them. |
| `WaterWhileLoading` | `[99 Admin]` | Prepares the water behind the loading screen. Turn it off if you have trouble when you join a world. |

**To get the old water back,** set `NewWater` to false. Do this on the server, or in your own settings if you host or play alone. Your ponds stay at their new, lower level. If you want the old levels too, also set `ShownFlow` to false. Try this first if the water looks wrong. Then tell me about it on [Discord](https://discord.gg/bU9AD8hb8M).

### Technical details

- The native code is in two files: `StraumrWater_win.dll` for Windows and `StraumrWater_linux.so` for Linux. Keep them in the same folder as `Straumr.dll`.
- When the world loads, Straumr compares the file with its own C# math. It uses the file only if both give exactly the same numbers. If not, Straumr runs the C# math. The water is the same, but the work takes longer.
- To check this, look for "the file for fast sums" in the log.

### How it was checked

I tried these things in the real game on my test servers, with test versions of 0.1.9:

- Small dams, big dams, and very large dams: build, break, save in the middle of a flood, load.
- A normal Valheim world with only BepInEx and Straumr.
- Worlds saved by 0.1.5, 0.1.6, 0.1.7, and 0.1.8. Every dam was still there. I also went back to 0.1.8 and forward again.
- Winter and thaw with Seasonality, and two starts with Seasons (shudnal).
- A run of 80 minutes with the picture on. The memory did not grow after the first half hour.
- A server with two processor cores.
- The Linux file by itself, on Ubuntu. It gave the same numbers as the Windows file.

I have not tried these things:

- The new water with a second player.
- The whole mod on a Linux server.
- A large group of players at dams.

### Known issues

- On a busy PC, you can still see short stutters near a big dam. It is worst when the dam breaks.
- Water can look a bit rough where a wall meets the ground.
- Waterfalls over dirt look rougher than waterfalls over wood or stone.
- Odd shapes, like logs and round pieces, can make the water look strange.
- After you build or break something, the water can look wrong for a few seconds. Give it a moment.
- After a really big break, the water can pile up for a moment.
- When two small dams stand close together, the water behind the upper one can stay a little sloped.
- Very large ponds need some time. You see the old water first, then the new water.
- Very large ponds use a lot of memory. You can turn them off.
- Dams at the open sea keep the old water. On Riverheim worlds, so do dams at a river's mouth.
- If you play with friends, your water can look a little different from theirs for a few seconds.
- The first load after the update is slower.

Do you see something else? Tell me on [Discord](https://discord.gg/bU9AD8hb8M). A picture helps a lot.

## 0.1.8

2026-12-23. **Requires only BepInEx.** Update the server and every player together.

### What you will see

- **Falls follow your building faster.** After you take a piece out of a dam, the new fall is there in about 0.65 seconds. In 0.1.7 it took two to three seconds. That is the middle value of eight tries at one large dam, with a preview of this version.
- **The fall and the pond's edge change together,** in one frame. The old fall stays until the new one is ready.
- **Eight looks for the falls:** Soft, Old, Mix, White, Turquoise, Clear, Wild and Peat. Each player chooses with `[13 Built water] FallsLook`. The change shows at once, also while you play. Falls start in Soft.
- **Ponds and streams are on your map** and the minimap.
- **Water through a gate or a grate is drawn as one sheet,** as wide as the piece.
- **Falls that land on dry ground run on** as real water down to the next river or hollow, when you play alone or host. In 0.1.7 that water ended after 40 m. On a dedicated server the water starts to run some seconds after a player comes within 400 m of the dam or logs in there. It ends when every player is more than 500 m away. Checked on a test server, not yet confirmed by a player.
- **The streaks in a fall stay in place** when you change something beside them.
- **When a dam breaks,** the wave down the river moves in every frame, not in steps. It spreads from the river out over the land, and no longer ends in a straight, square edge.
- **Small gaps closed** between two ponds that meet, and between a pond and the wall that holds it. Not all of them: see Known issues.

### How the water behaves

- **Overflow makes real ponds.** Water that leaves a dam fills the hollows it comes to, spills on, and goes on until it finds a river, a lake or the sea. Hollows that lie side by side fill one after the other. When they are full they become one pond, which runs out over its real rim. These ponds are saved with the world and do not count toward the 64 kept pools.
- **Fences, gates and grates let water through** by the size of their real gaps. A dam with fences in it loses water through them. A cofferdam with fences in it leaks.
- **Fences slow the sea, they do not stop it.** The current goes through a fence, and a fence gives less shelter from waves than before. A solid wall shelters as it did.
- **A wall of raised earth can be a dam,** with no built piece in it.
- **Free water has no fixed number of dams.** In 0.1.7 it carried the 6 nearest a player.
- **A river slows down where a pond stands in it.** Its level above the pond does not rise yet.
- **Water running over a wall top or a deck pushes you gently from 25 cm** and fully from 50 cm. Before, the push came all at once at 50 cm.
- **Taking a piece out of a large dam no longer makes the whole pond jump.** I saw one rise 1.6 m in two seconds. Every version since 0.1.3 could do this.
- **A cofferdam inside a dam's pond gives back the water it took,** also when the river rose or fell in the meantime. Before, the pond came back too high or too low.
- **A pond no longer runs out through a second wall.** When another wall stood in a pond's shore, the pond could find its way out behind that wall, as if the wall was not there, and stood too low. 0.1.7 did this too.
- **A ring of walls with no open water beside it no longer stops the server's work on rings.** From that moment on, other pits and basins were not looked after until the world was loaded again. 0.1.7 had this fault too.
- **Taking a wall away no longer makes a lake jump up.** In 0.1.7 the lake beside it could rise by a metre or more in one step. Now it keeps its level and can rise a little for some seconds.
- **A deep pond now also runs out through a lower second valley** beside it. In 0.1.7 it could count both valleys as one: the pond stood too high, and its surface ended in the air over the lower one.
- **Water on its way from one pond to the next is counted and saved,** so a restart in between does not lose it.

### Loading, and work your PC does not do again

- **River levels are kept on disk.** On one world they took 18.5 seconds to work out at the first load and 0.47 seconds to read at a later one. Both run beside the game. The files are in `BepInEx/cache/Straumr`. After an update of Straumr, or after any mod is added or updated, the first load of a world works them out again and is slower than later ones.
- **The ponds nearest to you are drawn first.**
- **A change at one dam looks at that dam,** not at all of them. A fall that would come out the same is not made again.
- **A pond at rest sends nothing to the players.** Its water is sent again when a player would see it about 1 cm off, and at once when a wall or a gate changes.
- **Falls no longer keep their old pictures in memory.** Every change at a dam left one behind until you left the world. 0.1.7 did this too. I have not measured yet how much it helps.
- **Shorter hitches near many built pieces or ruins** when you play alone or host. Straumr looked at all of them again every 2 seconds, also when nothing had changed. Now it looks only at what changed. 0.1.7 did this too.
- **With Rivers and Lakes,** Straumr reads that mod's water again only when it has changed. 0.1.7 read all of it every 30 seconds, which was a short hitch for every player.
- **Loading a world a second time in one session no longer takes minutes** with mods that add hundreds of building pieces. The game could look frozen. 0.1.7 did this too. One player loaded the same world twice with such mods and saw no freeze.
- **One broken modded piece no longer stops the others from being measured.** The log names the first one.
- **The pattern in the falls is worked out in the loading screen.** Before, it was done when the first fall appeared, and the game stood still for that moment.
- **A dam whose falls cannot be made no longer tries without end.** Before, it kept one core of your PC busy. Now it tries again after 5 seconds, after 30, then every 2 minutes, and when the wall or its water changes.
- **It needs more memory than 0.1.7** on the server, or in the game that hosts. Making a new map of where water runs took between 170 and 990 MB in my tests.
- **Very large worlds get no such map** (edge more than 16 km from the middle, as with Expand World Size). Water below a dam does not fill hollows there. Dams and ponds should work as always. I have not tried such a world in the game yet.

### Other mods

- **Seasons (shudnal's mod): first support.** Straumr follows its calendar, and its water freezes and thaws with it. That ran right on a test server, on a Riverheim world and on a plain Valheim world. Nobody has looked at it in a game yet, so tell me what you see.

### Settings

- **New command:** `straumr refresh` looks at the dams and overflow ponds within 500 m of you again, `straumr refresh all` at those in the whole world. On a server only its admins can use it. It deletes nothing, but a pond may rise or fall. It can take some minutes. When you play alone or host, you need no cheats for it.
- **New:** `[13 Built water] FallsLook`. Yours only, not sent by a server.
- **Gone:** `[08 Logs] ScreenPieces` and `WallPieces`. Straumr now measures how open each piece is. If you had changed these lists, your list is no longer read, and the log says so once.
- One log message about pieces in the water no longer repeats all the time.
- With Server Devcommands installed, typing `straumr` offers its words, and the error "Too many parameters!" is gone.

### Worlds you already have

- **Coming from 0.1.7?** Ponds and lakes can settle at a new level. If one looks wrong, load the world once more, then type `straumr refresh`. It can take some minutes, and it deletes nothing.
- Levels change because more places where water can leave are counted. A pond held by fences, gates or grates can drop. A second wall across a pond's shore now really holds the water, so a pond behind one can stand higher than before.
- One damaged line in the file of the dams costs that one dam, as in 0.1.7. The others load, and the line stays in the file as it was.
- Copy `BepInEx/config/Straumr-water` with your world before you update.
- Worlds saved by 0.1.5, 0.1.6 and 0.1.7 load on 0.1.8 with their dams (tried on a test server with small worlds).
- Going back to 0.1.7 kept the dam and its level on a small test world. 0.1.7 does not show the overflow ponds.
- A 0.1.7 game can join a 0.1.8 server, but it does not see the overflow ponds (tried once). The player and the server's log are both told that the versions differ. Update everyone together.
- A server with very many large dams can now send all of them to a joining game. In 0.1.7 a join message over 400 KB went out without the dams and pools. A 0.1.7 game still gets none in that case.

### For mod makers

- New: `StraumrApi.WaterGeometryChanged(root, before, after)`. Call it after you change the shape, size or pose of a placed piece, so that the falls follow.
- A closed ring's `MinutesToDry` is -1 when a leak through its walls keeps water in it.
- While a storage above a river is falling, `FlowShare` and `Discharge` give the flow as it is shown.
- The API version is still 1.

### Known issues

The README lists them in one line each. The guide has their causes.

## 0.1.7

2026-12-08. 0.1.7 adds free water (real water over the ground where a dam's pond runs round the dam), redraws a dam's falls and the water behind them, lets a dam have several ways round, and moves the settings into 15 numbered sections. **Standalone: requires only BepInEx.** Riverheim and Rivers and Lakes are read by name when they are there, and never required.

**How it was checked.** Self-tests and dedicated lab servers driven by scripts, a re-mesh of scenes captured from play, and one player's play and screenshots on a dedicated server, build by build. It was **not** tested with a group of players. Each entry says what you will see and, where it matters, what was only checked in the lab.

### Dams and ponds

- **Free water (beta, on by default).** Where a dam's pond runs round the dam over land (a dug canal, a low saddle), the server runs a water engine on the 1 m ground there, your digging included, and every game draws that water in place of the old flat ribbon. It adds no water: it only carries and draws what the dam already passes round.
  - **Felt.** You swim in it where it is deep, logs and items float on it, and the current pushes you downhill. `straumr here` tells you its level, depth and speed.
  - **Stone floors.** A paved canal, a stone floor or a thick lining under free water counts as a floor: the water stands on it at its real depth and meets a thick wall as a bank. A deck on posts (more than 25 cm over what it stands on) is not a floor.
  - **Drains when cut off.** A wall across the canal, a breach, or a pond that falls under the way's sill cuts it off. The water in it runs away downhill and is booked, until nothing is wet past the sill, it has stood still for 10 looks, or 3 minutes have passed. What is left sinks away over 8 s in each game.
  - **Saved with the world,** in `BepInEx/config/Straumr-water/<world>.free.txt`, written with the world's save.
  - **Limits.** Free water carries the 6 dams nearest a player. Its box runs from the dam's pass 128 m along the way round, 40 m wider, at most 4 by 4 zones (256 m). On the dam it was measured on it costs 25 to 28 ms of one worker thread a second. A way round it cannot carry keeps the ribbon and is tried again after 60 s.
  - **Setting.** `[01 Start here] FreeWaterEnabled` (default on) is each game's own and is not sent by the server. On the server, off means no engine and every game draws the ribbon. On your game, off means you draw the ribbon and feel none of it. As an admin, `straumr freewater off` and `on` set the server's switch.
  - *Played: the drawing, at one dam. Lab only: the feel, the drain, the floors and the save.*
- **A dam can have several ways round.** A dam's record held one way round, its lowest. It now holds up to 4, each over its own saddle. A way is taken only where free water's 1 m ground finds water going that way. Ponds behind lined or walled cuts can settle higher than before, because the 1 m ground sees thin walls that the old 4 m ground read through. *Lab only.*
- **The server acts on a dam's doors and digs at once.** A door, a dig, or a piece placed or broken near a dam is acted on within about a second, not at the next sweep. A cofferdam ring is not part of this: its look runs on a 2 s clock while players are near. In the lab: a gate's state was set 3 to 12 ms after the door was used, and a dug zone was taken 0.5 s after the stroke. The pond's new level still takes a few seconds to work out, because the whole valley is judged again. *Lab only.*
- **Swimmers are carried through a breach and over a spilling crest.** Where the water over an opening is at least 0.5 m deep and moving, it carries you out over it at its speed, never over `[02 Rivers] MaxSpeed`, eased in over the last metre before the wall. Before, a swimmer who drifted into a breach's gap stopped dead at the wall. Where the water over a sill is under 0.5 m you stand on it and are not carried. `[09 Building] DragUnder` set to false turns this off too. *Not checked as a whole in the lab: a lab server builds no current round a wall, so only the rules were tested. The fault itself was seen in play.*
- **Logs and floating things go over a dam's crest** where the water is deep enough: a fir log needs about 0.6 m of water over the crest, oak about 2.2 m. A log across a narrow notch jams until you turn it. Boats do not go over (`[07 Boats] BoatsOverCrest`, off by default).
- **Cofferdams are on, and drain by default.** `[01 Start here] CofferdamsEnabled` is on and `[09 Building] CofferdamDefault` is Dry: a closed ring of walls standing in water, with tops 10 cm over the highest water and no gap, drains by itself with no sign. A sign inside a ring reading "wet" keeps its water, and "dry" drains it. Wet wins. Set CofferdamDefault to Wet to keep every ring's water. `CofferdamSigns` is on by default. Water outside that rises over a ring's wall fills the ring, and the ring keeps its water up to the top it came over when the water falls. `straumr here` inside a ring says which rule applies. *The overtopping part: lab only.*
- **Floods are on by default.** `[01 Start here] FloodsEnabled` was off in 0.1.6. A value you changed is kept. One exception: floods. A file with floods off (the old default) has them on after the update; to keep them off, set FloodsEnabled to false again after the first start.
- **Far ponds are drawn to their shore,** 896 m away at least, and further at a long draw distance (2,400 m at most). Before, a pond past the loaded ground was a flat slab with straight sides.
- **Seasonality's freeze.** A pond or kept pool keeps its own surface all winter, drawn as ice and out to its shore. A dam's falls hang as still ice, with no drops, no foam and no sound. A canal's free water freezes with its pond. Ice holds you, and is slippery as Seasonality's is. Rivers stay on Seasonality's own ice. A free-water run past its box has the ice look but nothing to stand on. *Lab only: not played. Rivers and Lakes' own ice beside a Straumr pond was not looked at.*

### The falls and the water behind them

The falls changed the most. These entries are what you see on a dam. They were judged on pictures from the lab's re-mesh of captured scenes and on one player's screenshots, build by build. Some are not yet seen in game. "The checked dam" is the one large dam most of them were measured on.

- **One sheet.** The falls over a dam's crest, its blocks and its breach are one sheet that runs over the stones and falls off every free edge, with no plank per stone and no water standing on air. A notch 1 to 3 m deep pours as one tongue joined to the pond. After a break the falls fade over to the new shape in under half a second.
- **They reach the water.** A fall whose neighbours stop sooner is drawn down to where its water lands, as its own 0.2 m ribbon.
- **Every piece at its real shape.** Posts, poles, beams, logs, woodwalls, decowalls, ladders and roof slabs count at their real width. Stairs, arches, piles and chests are stone to the falls. Rugs, garlands and hanging cloths no longer cut the falls. A boat or cart parked by a dam no longer shapes them. `straumr shapes` writes the table of piece shapes.
- **A new daylight look.** In daylight the falls are glassy at the brink and white with the drop, under a brightness cap, not paper-white, and darker where a dam's shadow falls on them. Your beams and posts cast shadows on the falls. At night they no longer glow.
- **"Falls see-through".** `[13 Built water] FallsSeeThrough`: yours only. The default is unchanged. Lower is more see-through. 15 is clearly see-through. The range is 10 to 120.
- **Basins under the falls keep their water.** Water that pools behind a front wall (a hollow with a rim 0.25 m or more over its floor) is kept by the server as a basin. It stands at the level it really has, rises as it fills, and shows its surface where a fall lands in it. A basin that overflows is drawn sloping down to its rim, and pours over it. Falls that land in it end on its surface. The thin gap along the rim is closed.
- **The pond's edge at a dam's end.** Holes in the pond beside a dam's wall are closed, and a pond no longer stands in the air past a dam's end. At a dam's end the pond rounds down to the bank. Checked on one large dam.
- **Falls steady while you build.** When you place or break a piece, only the water it reaches reshapes, over about half a second. The trough and the lower films stay drawn while a pond fills.
- **Falls come in sooner after you load.** The first build of a dam's falls is made in 3 ms slices a frame, and no longer waits for other mods' water. On a very large build, the falls can take some seconds to appear after you arrive.
- **Water runs on under hanging walls and boards** over a pool. A dam fed by a dam above no longer keeps a thin trickle over a crest that should stand still, and a small pour from the dam above carries on into the dam below.
- **At a notch between posts the pond reaches the brink.** The box of water in a deep notch is gone, and the sky under the pond's edge at the centre notch of the checked dam is closed. At the second notch with posts a small patch of sky can still show.
- **Smoother partings, and heads that hang from the pond.** Jagged teeth at the top of a parting are smoothed (side view). A fall's top hangs from the water it leaves, so for a few seconds after a sharp drop in flow it no longer rises up to a hand's width over the pond.
- **Dam ends pour as one fall.** At the checked dam's south-west end the water now pours across the crest as one fall (it was dry stone with one thin stream). A new fall pours off its north-east end's stone top. A fall drawn under the water at another dam's sunken stair is gone. This acts only within 1.0 m under the crest.
- **Decks and blocks over water carry water.** A deck or block that falls land on now shows that water and sheds it off its free edges. Across the checked dam's captures the picture checks count 56 fewer blunt fall feet. *Checked on re-meshed pictures of captured scenes; not yet seen in game.*
- **Thin water on a deck runs from where it comes on to the edges it leaves by.** Its ripples move all the way to the far end, and the slowest parts now show them moving too (a drawn speed of at least 0.3 m/s where water moves; what the water carries is unchanged, and dry stays dry). A very thin flow over an edge shows no falling water. *Checked in the lab on a 10 x 2.5 m deck fed at one end.*
- **No dark blue patch at a notch's posts.** The pond now draws its own depth first, so what lies under its surface (a fall's top at the slot posts) is not drawn over it. *Checked on re-meshed pictures; not yet seen in game.*
- **Code cleanup behind the falls.** Two stages of cleanup: the same water, except that a point is now tested against the exact solid shape of a piece, so a film's outline on a top can move by up to about 0.4 m (measured: 0.12-0.39 m on the 28 Nov captures, film edges only).

### Settings, commands and the console

- **A new settings file layout.** The file has 15 numbered sections, `[01 Start here]` first and `[99 Admin]` last. A value you changed carries to its new place by itself. A value still at the old default takes the new default. The old file is kept once as `wackah.straumr.cfg.before-0.1.7`. `[Dams] SpillRamp` is retired with its code. The server's names on the wire are 0.1.6's, so a 0.1.6 game still gets the settings it has. Mixed versions were not tested together: see "Mixed versions" below.
- **Defaults.** The only default that differs from 0.1.6 is `FloodsEnabled`. Free water, `BoatsOverCrest`, `CofferdamSigns` and `CofferdamDefault` are new.
- **A quieter console.** Straumr no longer fills the console with what it checked. A fault or a version mismatch is shown. An answer to what you just did (a wall standing short, a dam closed) is shown once, in plain words. Everything else goes to the log file (`BepInEx/config/Straumr-stream.txt` and `LogOutput.log`). Straumr no longer repeats "no closed ring" notes near other mods' sea buildings; the Straumr Quiet helper mod is no longer needed. `[99 Admin] ConsoleDetail` (default off, each game's own) shows those lines in the console again.
- **`[99 Admin] RepeatNotes`** (bool, default off). Straumr writes each note about a place (for example a sea structure that is not a closed ring) to its log once per game, never to the console unless you just placed a piece there. Turn RepeatNotes on to have the note written again every time you walk back, as 0.1.6 did. It sits beside `ConsoleDetail`, which still sends the log-only lines to the console.
- **A quieter log.** Seven log types each have their own switch in `[99 Admin]`, and all seven are off by default: `LogLoadAndPerf` (the piece shapes measured at load, one line each, and the slow-frame reports), `LogCurrents` (the field and the sea solved, the rivers read again), `LogDams` (a dam's land changed, a dam gone), `LogFalls` (a bake that failed), `LogFreeWater` (a way round cut off or waiting, floors verdicts, the status each 30 s), `LogRiversTides` (the rivers' levels cost each 40 states, how the zones' water is drawn) and `LogOther` (driftwood, river fish, a door or gate used). Faults, `ALARM` lines and the answers to commands you type are not behind a switch. With the defaults, ten minutes on an idle server wrote 18 Straumr lines, all in the first two minutes, while the world and its rivers loaded (the same 18 beside Riverheim 1.2 and beside Riverheim 1.3, both with Rivers and Lakes). To report a bug, turn on the types you need and send the log with a note of which.
- **`straumr overlay river`** draws, in your game only, an amber outline of where the rivers within 300 m ran before any dam. It shows through water and hills. Type it again to remove it.
- **`straumr here` says why the ground holds no water.** Your game does not have the server's grid of floors, so `straumr here` now also asks the server once, and the server answers once on your console. It now also names a wall the water goes round and the closed cofferdam rings the server holds (held, drains so many m a minute).
- **The log is written off the game's main thread.** One log line once held a frame for 520 ms on a player's client.

- **The lab tools are out of the release file.** `selftest`, `damtest`, `spilltest`, `drivetest`, `pooltest`, `ownwater test`, `freewater test`, `scenedump series`, `scenedump selftest` and `lookbench` answer "a lab tool, not in this build". Plain `straumr scenedump` is unchanged. Straumr no longer patches `Game.FixedUpdate` or `ObjectDB.UpdateRegisters` (both did nothing in play).
- **Seven copied flood fills now share one routine.** No output changes: each old copy was checked against the new routine on the same grids, cell by cell.

### Dedicated servers

- **Other mods now get real answers from a dedicated server within about half a minute of the world being ready (25 s in the lab).** The API's `Ready` was false on a server for good before; it is true from about world-ready + 10 s plus the field's build. Its river reads (levels, rises, crests, banks) were 0 or none on a server before and are now the plan's values.
- **A dedicated server builds the same river field as a game that hosts its own world,** so dams, driftwood and rocks read the river's level from one plan. The server's own second plan (the cofferdam look's plan and a plan LevelsFor made on its own) is deleted.
- **If the river field cannot be built,** the server writes one `ALARM` and goes on without river levels. Nothing waits for ever: a wait ends at the field's failure or after 600 s. The `floods at` command on the main thread takes the plan in hand and no longer waits (it could freeze a server for up to 600 s).
- **Cost.** A dedicated server solves its sea two times at load: the live field's 1.26 s and the cofferdam look's own 0.96 s. Load time only. The first look near newly built water took 23 to 46 ms once in the lab; later looks stayed under 20 ms (three places, about 4 minutes each).
- **With NorgerWater,** driftwood lands above the tides only and springs get no river level.

### Fixes

- **Springs and drains.** You saw the current and foam pour out of, or into, one spot mid-river. On plain Riverheim 1.3.1 the audit went from 25 cells of springs (5 spots) to none. On a Riverheim 1.2.1 world it went from 70 cells (14 spots) to 68 (13 spots), and the drains stayed at 18 cells (4 spots). On the played world, springs went from 94 cells (21 spots) to 85 (19) and the drains stayed at 35 (10).
- **A time skip or a night's sleep no longer floods the valley** below a free-water canal. After a skip of 580 s the lab dam drew 3,250 to 3,438 cells with the worker at 26 to 29 ms a second. Before the fix it drew 27,827 cells at 265 to 698 ms.
- **The world save no longer waits for free water.** It took 737 ms of the main thread in one player's log. In the lab it now takes 0.3 to 2.6 ms.
- **Loading in near a canal dug from a pond** no longer shows a block of water over the valley.
- **Fewer frame spikes** when a dam is broken and closed again, and when a world loads: the dams' lower-priority work is held to 1 ms a tenth of a second and the nodes' to 3 ms a tick. One 290 ms frame about 4 s after the world is ready remained in the lab. Not measured on a player's game.

- **ALARM lines.** 11 fault catches that could repeat now go through one helper: an `ALARM` line is written once per cause and counted after that, so one line no longer hides that it fired thousands of times.
- **A line that cannot be read costs only itself.** A dam line or a kept-pool upgrade that throws on read is counted, kept as it was read and written back unchanged; the other dams and pools load. The free-water kept-water file is read through the same guard: a bad line, or a blob that cannot be restored, costs only its own dam and is carried verbatim.
- **A scaled piece takes the scaled path.** A piece at scale 2 whose collider has the same pose as at scale 1 used to be read as unmoved; the falls now read its real shape.
- **For mod makers:** `StraumrApi.BestDrop` cuts its reach to the far-water reach (896 m or more). `straumr work` keeps its own 200 m cap.
- **Falls re-bake.** A re-bake that comes out bit-equal to the bake shown is kept and not uploaded again, and the compare runs on a worker. A shown bake is never written to. A bake's memo is published only when its work has finished. Nothing visible changes.
- **A server took numbers from a game's records unchecked.** Now a piece with a NaN or out-of-range place or scale is skipped and said once, a terrain record over 256 KiB is refused (Valheim's largest real one is 109,882 bytes), a NaN door opening counts as shut, and a NaN river half-width reads the 10 m size. Only a broken or modified game sends such numbers. *Read from the code.*

### Present since 0.1.6, fixed here
- **The self-tests are out of the release file.** `straumr selftest` and the other lab commands answer "a lab tool, not in this build" (the self-tests are not in the release file). Before, any player with the console could run `straumr selftest`, and it held the game for minutes. Present since 0.1.6.

- **Ships thrown across the sea with Atlas Pirate Ships.** A player's test with Atlas Pirate Ships 1.0.1 showed its ships being thrown about when boarded, with Straumr's current on. In 0.1.6 Straumr shifted a ship's velocity in a prefix and back in a postfix on `Ship.CustomFixedUpdate` with no Harmony priority (v0.1.6 `CurrentPush.cs:228` and `:278`), so another mod's own prefix and postfix on that method ran inside a frame shifted on one side only, and its restore could lose or add the whole carried current every step. Now Straumr's prefix runs first and its postfix last (`CurrentPush.cs:322`, `:381`), and a ship another mod drives (a component of another mod on it) gets no current until a player takes its helm (`ShipTrust.cs`). Valheim's own ships and other mods' plain player ships are carried as before. *Read from the code (the file:lines above). The fix was seen working in game by eye once; a player reported the fault and it was not measured.*
- **A kept pool beside a dam's pond lost or made water through the gap between them.** When a gap was dug from a kept pool into a dam's pond, 0.1.6 let water through that gap in both directions but booked it on neither side (v0.1.6 `KeptPools.cs:170`, "not yet counted into its inflow: lost to it"). A pool higher than the pond lost the water it let through; a pond higher than the pool gave water to the pool that the pond never lost. Now the gap holds: no water passes it in either direction, and the pool's other ways are as before (`KeptPools.Rig`, `OutNow`). Trading water with the pond through the gap is not in 0.1.7. *Measured in the lab: on the code before the fix, a pool at 30.50 beside a pond at 29.80 went from 250.000 to 180.000 m³ in 600 s, and a pool at 30.00 beside a pond at 30.60 went from 200.000 to 260.000 m³. With the fix, both stay at their start to 0.001 m³ and no water passes the gap.*
- **A kept pool's river outflow could go to no river.** 0.1.6 looked for a river only at the pool's first way to a river, within 64 m of it (v0.1.6 `KeptPools.cs:501-517`). If that way ended more than 64 m from a river, the pool's outflow went into no river, even when another of its ways ended at one. Now every way to a river is tried within 64 m, then the nearest river within 256 m. A pool with no river that near is counted and named once in the status file. *Measured in the lab: a pool whose first way ends 80 m from a river and whose second ends 10 m from one was credited to no river before the fix, and to the second way's river after it. A pool 300 m from every river is credited to none.*
- **Fixed-size physics lists that dropped hits without a word.** Two places asked Unity for the colliders at a spot into a list of fixed size and ignored the rest: the water volumes over one point (64, `BuiltVolumes.cs`) and the parts round a boat and the bank beside it (256, `CurrentPush.cs`). Both now grow their list when it fills, up to 4,096 and 16,384, and raise one named alarm if even that fills. *Read from the code (v0.1.6 `BuiltVolumes.cs:107`, `CurrentPush.cs:350`). No player case that fills them was seen.*
- **A dam across a steep river was read as a small cofferdam.** Before, a wall across a steep river could be judged a closed ring: the pond never filled. The same fault ran on the real 0.1.6. Now an enclosure that a river runs into, or that a river begins in, is never drained as a cofferdam. A deck or floor over a bank does not count as a wall. The server waits for the rivers to be worked out before it judges a ring. *Measured on the real 0.1.6 and in the lab; the rule is read from the code.* An old world where such a dam was held as a drained ring heals by itself at the first look after loading (measured once in the lab, at one place).
- **A dam on a steep reach made no dam record.** Before, a wall across a steep river could find no place to cut, so no dam record was made. The same fault ran on the real 0.1.6. Now the search walks such a stretch over the ground that lies under the river's own level. *Measured on 0.1.6 (no dam record); the fix is read from the code.*

### Not in 0.1.7

- A pond does not raise the river above it (no backwater yet).
- A kept pool does not trade water with a dam's pond through a gap dug between them. The gap holds: no water passes it either way.

### Upgrading and going back

- **Upgrading from 0.1.6 and going back:** a world saved by 0.1.6 loaded on 0.1.7 with no world damage and no error (tested). Going back to 0.1.6 and up again also gave no error, but 0.1.6 drops what it cannot read: see the next point.
- **Do not go back to 0.1.6 on a world saved by 0.1.7.** 0.1.6 (at most 16 ways round a pool, and it reads basin shapes 2 to 5 only) drops a kept-pool line it cannot read, and its next save writes the file without it. So every pool this build writes with 17 to 64 ways, and every shape-6 basin, is lost for good if a world goes back to 0.1.6. *Read from v0.1.6 `KeptPoolsServer.cs:3443` and MostWays 16.*
- **Settings.** Your old settings file is kept once as `wackah.straumr.cfg.before-0.1.7`.
- **Mixed versions.** Another Straumr version gets a notice on screen, not a refusal. A game and a server on different versions were not tested together: use the same version on both.
- **A joining game gets no dams or pools** if the server's join message passes 400 KB. 16 dams that each cover about 0.4 km² of pond reach that line. One played world sends 29 KB.
- **Checked:** the release build's md5 is `be5b9bcb516825cacd49381877ca6fe9`.

### Known issues

No Breaking issues are open. The README lists the known issues in one line each; their numbers and causes are in the guide's limits. Limits of this release, in plain words:

- With NorgerWater, driftwood lands above the tides only and springs get no river level.
- **Situational: an old world.** A dam on a steep river that an older version held as a drained ring heals by itself: at the first look after loading, the ring fills from the river and the dam's pond rises again. Measured once in the lab, at one place.

## 0.1.6

A hotfix for Worldhalla 1.0.1 (13 November 2026). Worldhalla 1.0.1 no longer has the property through which 0.1.5 found Riverheim's world. With 0.1.5 on Worldhalla 1.0.1, Straumr said "couldn't read Riverheim" at start and used Valheim's own rivers for the session, so Riverheim's rivers didn't flow. 0.1.6 finds Riverheim's world on Worldhalla 1.0.0 and 1.0.1. Checked on a dedicated server with Riverheim 1.3.1: the same rivers and flows read on both.

- **Driftwood: a list.** `[Driftwood] Prefab` takes several prefab names separated by commas. Each spot gets one of them at random, and a name given twice comes twice as often. A name the game doesn't know is named in the status line and left out; if none is known, nothing washes up. Any networked prefab is taken, as before, not only pickables: a creature or a building piece would come at every spot along every river, and again whenever it's gone. The setting's description now says so.
- **Docs:** the README's line on dug cuts said a cut lower than the dam's crest is found. A cut dug round a dam's end back into the river just below the wall is not found yet: the pond rises over the crest, and the dug ground shows dry.

Nothing else changed from 0.1.5.

## 0.1.5

0.1.5 redraws how built water looks, fixes how it comes back after a crash and what a ring's breach does to the pond above it, and reads worlds of any size with Expand World Size. The water's behaviour (levels, storage, flows) is the same as 0.1.4's apart from those fixes; what else changed is where Straumr draws water the server has already decided on. The drawing was played by one player on a dedicated server through successive builds, each fixing what the last one showed (see [Known issues](https://github.com/lwackahg/Straumr/blob/v0.1.5/GUIDE.md#known-issues) for what is still open). Still **Standalone: requires only BepInEx.** No setting was added, renamed, removed or given a new default.

- **After a crash, ponds come back as at the last world save.** The server now writes the dams' file (`BepInEx/config/Straumr-water/<world>.dams.txt`) only with the world's save, as it does the kept pools'. In 0.1.3 and 0.1.4 it was also written between saves, every 30 s while a dam changed; after a crash or a kill that file was newer than the world, was moved back onto the world's clock, and ran the minutes in between a second time, so a pond came back ahead of the world, with water made or lost. A clean stop was never affected. A pond's saved state is now the world's, like every other object: what happened after the last save is gone with it.

- **Water over a wall follows the wall's own top.** The top is drawn as a height surface: water runs across it as it would over ground, a sheet across a flat top at its critical depth, a drop at every step down, a hollow in the top filling and leaving by its lowest gap, and the fall to the water or ground below starting at the top's real downstream edge. A wall several pieces thick (four stone walls side by side), a stepped wall and an uneven top draw their overflow across the top instead of a waterfall hanging in the air over it, and the last metres of a long wall past what the dam's record covers are poured too. A level shelf below a wall carries the water across it to its edge and over. Water leaves by every edge it reaches, the sides too, not only the downstream one.

- **Falls that join up.** Stretches of one wall face in line meet, with no gap between them and no dry strip between falls; falls are joined across a wall's joins; a fall's foot is fanned where a column goes into the water a row later; a wall's end is followed on past a stub and poured where the dam's record holds no wall.

- **Falls that land on dry ground run on down it.** A fall that lands on a bank and never reaches the water carries its water on from where it landed, down the ground the steepest way to the water it reaches, a stream's width. None runs where water already stands within 3 m of the fall's foot, where it reaches none, or where the fall was under a metre, and a run never climbs a step of more than 0.5 m. Water running on what's under it is milky by its speed, at most 0.15 white.

- **Spills beside a dam are drawn.** Where a pond rises over a low point beside its wall or goes round the wall's end, the spill now runs over the land from the pond's edge to where it joins the river (or to a hollow's floor), at the flow the dam's record sends round at the pond's level. It is drawn from edges within 32 m of the way the record sends it, where the edge stands up to 1.5 m over the ground, and not at all while the pond stands under its level.

- **Fewer seams.** A big pond's pieces beside one that is worked out again are worked out and swapped in with it, so a seam no longer shows while you build at it (checked on a scripted pond: 0 of 32 border points unshared, 7 before). A pond piece built in the tick its zone loads no longer cuts a hole round the sea's level in the pond.

- **A pond is full when you join.** Built water is drawn at its level from the moment a game sees it. Before, a game joining a server drew a pond at the river's level for about half a minute to a minute, and then it rose (in play, 53 s and 8.9 m on a big pond). This changes only what is drawn.

- **Expand World Size: any world size.** Straumr no longer assumes a 10 km world. It reads Expand World Size's live radius, edge and stretch by name (nothing of it is needed), and the sea's currents are solved out to the world's own edge; before, nothing past 10.5 km was solved and everything past 10.4 km counted as open sea. On a default world nothing changes: the same field, byte for byte. Limits are under [Known issues](https://github.com/lwackahg/Straumr/blob/v0.1.5/GUIDE.md#known-issues).

- **The atlas's `@here` works on a dedicated server** (its admin starts it with `[Diagnostics] WorldGenCommand` = `atlas`; the key is written to `BepInEx/config/Straumr-atlas-key.txt` while it runs): the server's own world, for looking at the water of a live world.

- **Mod makers:** on a dedicated server a pond's lift is now part of `StraumrApi`'s `Sample`, river rise and river state (before, it counted as 0 there). The server's own river levels stay at the sea's level. `ApiVersion` stays 1.

- **A ring's breach no longer leaves a pond rising over it.** In 0.1.4, after a ring (a closed ring of walls between two dams) was breached, the pond above it could stay held together with the pool below, on out-of-date figures, and rise over the ring's crest for ever: in the lab a pond of about 4 ha drawn 3 m over the river, and the ring's inside about 1.1 m over its stone. Now the pool is judged again from the walls as they stand, finds the river going round the ring at its own level, and its water leaves round the ring at the river's level, at the water's own pace. The lab's water accounting balanced through it: 0 m³ made or lost. Also fixed, mostly: taking a ring away while its pond was held made the whole pond vanish at once in 0.1.4 (113,514 m³ in the lab's first case); now the pond drains round the gap in about 10 s and its last ~8 cm goes at once (see [Known issues](https://github.com/lwackahg/Straumr/blob/v0.1.5/GUIDE.md#known-issues)). On 0.1.4 the only thing found that clears the first fault was removing the ring, which deleted the pond's water. The one-edit lab scenario for it is `fuzzmut-20261110-3-MF`.

- **Expand World Size's "Stretch world" works.** Riverheim's rivers were read at their original size, so on a world stretched to 2 every river line lay at half its distance from the middle, and the currents were pulled toward lines on dry land, which showed as springs and drains in the water (a player's report). Now Straumr reads the rivers' lines and widths at the world's stretch. On that player's setup (radius 21 km, edge 22 km, stretch 2, water depth 0.75, Riverheim 1.3.1) in the lab: the share of river-line points on water went from 34% to 99.4%, and the rivers with no way out from 110 (of 325) to 0. The worst step between neighbouring river levels fell from 49 m to 32 m (at one river mouth). Counted over the same land, 6 springs and 0 drains against 25 and 0 on a default world (8 m cells). A default world is unchanged, byte for byte. A dam built in the lab on that setup holds, spills and breaches. Limits are under [Known issues](https://github.com/lwackahg/Straumr/blob/v0.1.5/GUIDE.md#known-issues).

- **The atlas no longer undoes Expand World Size in the world you play.** Opening the atlas for another seed, in a world with non-default Expand World Size settings, used to undo its changes for the world you were playing until a restart: all of the ground changed (265 m on average), and new zones saved their trees, rocks and locations on the wrong ground. The atlas's seed worlds are now built beside the played world with Expand World Size's patch left alone, and the live ground measured 0% changed (it was 100%). A seed world built while you play takes the played world's radius, edge and stretch. If Expand World Size's inside differs from the version Straumr was written against (1.45), the atlas builds no seed world while you play rather than risk yours. The atlas page now reads the world's edge, so a bigger world shows whole, with its stretched rivers, and the detail squares reach the edge.

Upgrading to 0.1.5 from 0.1.3 or 0.1.4: no setting was added, renamed, removed or given a new default. Upgrading from 0.1.2: `[Currents] Undertow` is now `[Currents] Strid` and your value carries over once. No other setting was renamed, removed or given a new default. Upgrading from 0.1.0: if your foam settings are still 0.1.0's untouched defaults, they move to the new ones by themselves; anything you changed stays as you set it.

**Checked:** the release build's md5 is `e2d1adbbd137a51e78f71e5d1743fcd2`. Against the build of the drawing rounds every method difference is classified and no drawing code differs; a default world gives the same water (214 of 214 squares byte-identical); restart 0 of 88 comparisons different; worlds saved on 0.1.3 and on 0.1.4 load unchanged (43 comparisons each, 0 different) and a 0.1.5 save resumes on 0.1.4 unchanged; the closed-form tests pass; no slower than 0.1.4, and the stall from writing the dams' file between saves is gone. Mixed versions: neither direction is refused and each side is told the versions differ; a live 0.1.4 client joining a 0.1.5 server was not tried. Expand World Size is lab-tested, not played.

**Known issues** ([GUIDE.md](https://github.com/lwackahg/Straumr/blob/v0.1.5/GUIDE.md#known-issues) lists each by tier). No Breaking issues are open. Noticeable: springs and drains in the currents; with Seasonality, a pond drawn at the frozen river's level. 11 Situational and 4 Minor issues are listed there, with what is not built yet (dirt alone is not a dam, no backwater above a pond, dug cuts). Still not tested with a group of players.

## 0.1.4

A hotfix for hitches when hosting big, heavily built worlds. Nothing about the water changes.

- **Fewer hitches on big bases.** When you host (or play single-player, or run a server) with a large base, the server's check for dams, cofferdams, kept pools and log barriers read every piece in a zone the first time it looked there, which could freeze the game for a fraction of a second when you walked or teleported into a big base. It now reads ahead in spare moments, at most 1 ms a frame, so the check finds the zone already read. On a lab base of about 3,500 pieces, the hitch on walking in fell from about 46 ms to about 10 ms, and the log drive's barrier checks from up to 38 ms to under 2 ms.
- The very first check after a world loads can still take a few tens of milliseconds while its code warms up.
- A player on 0.1.3 joining a 0.1.4 server is told the versions differ; the water is the same, but updating is recommended.

## 0.1.3

**Standalone: BepInEx only.** Straumr still needs only BepInEx. Riverheim, Rivers and Lakes and Worldhalla are read by reflection when they're there, and never required.

0.1.2 let you see the current and feel it; 0.1.3 gives the rivers height, lets players change the water, and works with Riverheim 1.3. Rivers stand above the sea, climb gently toward their sources, and rise and fall with the seasons and the rain. Dams, cofferdams and kept pools are new, experimental and **on by default** (turn each off in the config if you don't want it); floods are new and off by default. The currents were checked against 0.1.2 on the same Riverheim world.

**Multiplayer\*:** tested on a dedicated server with lab clients and the join, config-sync and restart tests; not yet tested with a group of players.

**Riverheim:** 1.2.x and 1.3.x both work (1.3.x is read through Worldhalla). 0.1.2 doesn't work with Riverheim 1.3. Worlds made with Riverheim_Config's settings need Riverheim_Config 3.1.1 or later on Riverheim 1.3.x, or their terrain changes. Old Riverheim 1.2 worlds convert one way the first time 1.3.x saves them, so back up the `.fwl` and `.db` first.

**Upgrading with dams on by default:** walls you already built across a river become dams, and rings you already closed start to drain, as soon as Straumr 0.1.3 loads a world. A dam standing with no record is taken as long closed, its pool full. To keep the world as it was, set `[Dams] Enabled`, `[Cofferdams] Enabled` and `[Pools] Enabled` to false (on a server, in the server's config). A dedicated server also needs `[Currents] RiverLevels` on, which is the default.

### Highlights

- **Rivers stand above the sea.** Each river's surface climbs toward its source (up to 1.34 m in an ordinary season on the test world), stands lower where the banks can't hold it, and slopes smoothly across the 64 m squares of water, with no steps.
- **Seasons, rain and snowmelt move the levels,** not only the speed: higher in spring (with Seasonality), spreading over flood plains, snow-fed rivers rising on spring afternoons, rain raising them a little. The rain is Valheim's lowland weather rebuilt from the server's clock, the same for every player.
- **Dams** (`[Dams] Enabled`, on by default): a wall across a river raises a pool that fills on the clock and spills over its lowest part; the river below carries only what comes over; doors in the wall are sluice gates. The pond is drawn as a body of water of its own.
- **Breaches and surges.** Break a dam's wall and the pool drains through the gap, its water running down the river as a front you can watch. A hole broken low in the wall pulls swimmers toward it.
- **Cofferdams** (`[Cofferdams] Enabled`, on by default): wall off a patch of water, and it drains to a bare bed; break the ring and it comes back, or, under a breaking dam, fills from that dam's pond at a pace you can watch.
- **Kept pools** (`[Pools] Enabled`, on by default): a basin you dig and cut off from the river keeps its water.
- **Floods** (`[Floods] Enabled`, off by default): rain raises each river's level by its own size's rain, with backwater where a high river meets a smaller one.
- **Built water is the server's and survives restarts:** the server decides each dam, cofferdam and kept pool, every game follows it, and the server keeps them with the world.
- **Riverheim 1.3 works,** through Worldhalla, with Straumr still needing only BepInEx.
- **Chutes, carried water and eddies:** white, faster water where a river runs down into a stretch its banks hold lower; rivers that know how much water they carry and share it at splits; eddies behind bars, islands and points.
- **Whirlpools that take hold, and a dry Deep North:** whirlpools draw swimmers to the eye and the sea dips into a funnel there; the tide fades out over the Deep North's ice so water no longer stands on it.
- **Breakwaters and log drives:** calmer waves behind what you build; logs and floating items carried down rivers by the server until a wall, dam or screen catches them.
- **Strid:** the river "Undertow" is renamed so it isn't mistaken for the sea mod; your setting carries over.

### Everything

**Rivers and levels**
- Rivers stand above the sea. Running water needs a slope to push it, so each river's surface climbs gently toward its source, worked out from the speed the river shows. On the Riverheim world it was checked on, the banks let rivers stand up to 1.34 m above the sea in an ordinary season.
- The banks decide how high: where a 64 m square's water can't rise to the river's full height without spilling over land away from the river or leaving ponds in hollows, it stands lower there, and the river runs down into it at up to 3 cm a metre.
- No steps between squares: the water slopes smoothly from one to the next. Swimming, boats and floating things meet the same surface you see.
- With Seasonality the rivers stand higher in spring and lower in winter. How high goes with the speed squared, so mid-spring's 1.4 times the speed stands about twice as high where the banks allow. In spring the rivers may spread over more of the low ground beside them, and the flood plains dry out again as the season turns. In spring, snow-fed rivers rise in the afternoons as the melt peaks. In Seasonality's freeze the rivers, ponds and kept pools settle to the sea's level.
- Rain follows the lowlands' weather (Meadows, Black Forest, Plains, Mistlands) as Valheim draws it for each weather spell, worked out again from the server's clock: the same rivers for every player wherever they stand, and for anyone joining late. Swamp rain doesn't count (it always rains there), nor does snow. A creek fills in about two minutes and drains in about eight; a great river's flood comes about ten minutes later, fills over some 25 minutes and drains over about 45. Rain raises the levels a little too, following the great rivers.
- Rivers know how much water they carry: from the land draining into each river on Riverheim worlds, from the length of channel above on Valheim's own. A river sounds as full as the water it carries, so a big river sounds big.
- A loop's far side or a lake's second way out runs at its share of the water, from how easily each way runs, instead of a flat 30% of the river's speed (`[Currents] Splits`). About 0.3% of the water runs differently. On Riverheim's rivers, where the water parts both ways (a divide), it drifts at 60% of the river's speed instead of 30%.
- Chutes: where a river runs down into a stretch its banks hold lower, it looks and sounds white and runs faster along the river, up to the typical river's speed at the steepest (`[Currents] Chutes`; 0 = only the look and the sound).
- Eddies behind the ground: behind a sand bar, an island or a point the water curls back into the lee while it stands out of the water, fading as the tide, the river and the waves cover it (`[Currents] LeeEddies`, `LeeEddyCover`).
- The current at a bend below a dam follows the channel instead of running into the bank.
- Driftwood washes up just above each river's spring high water: a strandline that shows how high the water can come. Branches left from before at spots that no longer exist are taken away where nobody sees.
- Rivers and Lakes: where one of its streams comes down a fall, the jet starts at the foot of the fall, and the plunge drives it out faster (up to half again for a fall of 10 m or more). Streams pouring into a raised river meet it at the river's level. Where a stream runs into Straumr's water at the sea's level, Straumr's water is the water there. A pond drawn over Rivers and Lakes' water covers it. As before, the jets need the Rivers and Lakes update that shares its water with other mods.

**Water bodies and dams** (experimental, on by default)
- Pieces you build across a river from bank to bank, 10 cm or more over its ordinary level, dam it: the water backs up behind them over the ground joined to it, at the river's own flow (an hour's filling takes an in-game hour), until it spills over the dam's lowest part or finds a way round it. Below, the river carries only what comes over, and runs lower while the pool fills.
- A pool stands up to `[Dams] Ceiling` over the sea (60 m by default); Valheim's own water ends 10 m over the sea, and above that Straumr's own water volumes carry it.
- A dam's pond is drawn as a body of water of its own: one wet footprint on the ground's own shoreline and the wall, one continuous surface, with the game's water look (`[Pools] OwnSurface`). It follows the pieces you built round it as well as the wall, so a hand-built wall no longer leaves a hole in the pond or an edge hanging in the air. Where it pours over the wall or through a breach, the water hangs off the pond's edge down the wall (`[Dams] SpillSheets`). A hole flush with the ground behind its wall is drawn as a chute rather than a hanging pour. Water over the crest falls as far as the water or ground below it, however tall the drop (a fixed length used to leave tall drops hanging short of what's below: 12 m of fall over dry ground, 30 m over water), and is drawn again once the ground below it loads, so it no longer falls through a river whose ground hadn't loaded. The back of a long wall seen past the end of its face no longer cuts the pond short or draws water past the wall. `[Dams] SpillRamp` draws the pool's level down a 2-4 m ramp below the crest instead of a step.
- Doors in a dam's wall are sluice gates (up to 8 a dam): a weir over the sill and an orifice under the lintel, both ways, opening and shutting over 5 in-game minutes. A mod can set one with `SetGateOpening`.
- Two walls found together become two dams, and two dams close together no longer confuse which one is upstream. Two dams in a row: the water between them is a cofferdam while nothing flows into it, and fills as the lower dam's pond once the upper pours into it. Where an upper dam's breach opens straight into the lower pond's water, the two are one water held by the lower wall.
- A pond open to other water (the river above it round the wall's end, another channel of a braided river, or the river above through a broken upper wall) can't stand above that water by more than its flow needs to get through the opening; where the water can go round, the dam lets it go round at the river's own level. (Found in play on a sea-level delta, where ponds stood 1-3 m over the river beside them; lab replays of those spots now go round at the river's level.)
- Two dams in a row where the upper dam's water goes round it and comes back into the river below the lower dam: the lower pond no longer takes the whole river (in play it filled the short reach between to its crest in 2 s and stood 1.2 m over it).
- Breaking the upper of two walls opens the water between them to the river above: the lower pond falls to that water instead of standing as if the upper wall were whole.
- A wall built across a broken dam's water closes it again.
- A new dam's pond is worked out on the server's background threads (a quarter of its cores at most), so a big pond's first flood, about a second for a 1 km stretch, doesn't stall the game.
- A wall in a river's tidal reach is a dam when its crest stands above the highest tide and a full storm's surge there; otherwise the tide tops it and it isn't judged.
- A pond handed to the pool below makes and loses no water, and no longer jumps (lab routine scene: the lower pond had jumped 3.7 m; it now moves no more than half a metre at a time).
- `straumr dam` lists the dams near you; `straumr dam show` marks where each one within 1 km would spill, with a beam, a ring, a label and a map pin, including the way round.

**Breaches and drawdown**
- Break a wall and the pool drains through the gap as over a weir, fast at first and slowing as the head falls, its water running down the river as a surge: a front at real speed, the river standing higher behind it. A pool below takes the surge into its own pool. Overtopping never breaks a dam.
- A pour never runs faster than water can at its depth (critical flow), so a breach doesn't drain a pond faster than it could.
- Widths are measured along the wall: a breach, a hole or a gap in a ring on a diagonal wall counts its true length (a 6 m cut on a 45-degree wall now passes 6.36 m, not 4.50 m), and stone taken down beside a break widens it (one lab case: a 9 m breach became 26.2 m for 28.5 m of lowered stone).
- Crest runs are measured along the wall too: diagonal dams used to spill about 1.3 to 1.4 times too easily.
- A pond that spills round the end of its wall stands the weir's head over the col's real width, not the width of all the water behind it, so a pond built higher collects higher.
- A hole in the wall with pieces still standing over it, or an open gate under its lintel, pulls swimmers within one and a half times its height toward it, and through if it is a metre or more each way (`[Dams] DragUnder`).
- The lower dam's water now reaches the line of an upper wall that's gone, so no wall of water is left standing after you delete a wall.
- When the corner of a wall is broken while a ring below it fills, the pond no longer holds back most of its outflow, so it falls at its openings' rate; a reshaped wall carries its water, not its old level, so no water is made in the new hollow. A rebuilt corner's pond is drawn. (Lab corner scene: pieces taken off, rebuilt, volume kept.)

**Cofferdams and kept pools** (experimental, on by default)
- A patch of river, lake or sea walled off on every side by pieces standing 10 cm above the highest water outside (with the highest spring tide and a full storm's surge where the tide reaches) drains at `[Cofferdams] DrainRate`, 0.5 m a real minute, laying the bed bare; break the ring and it comes back through the gap. Ground or a bank may close the ring too. Rings at most 128 m across.
- `[Cofferdams] WaterMask` hides the game's water over a drained cofferdam, so from past 128 m the pit shows its bed instead of flat water.
- A ring breaches only the dam whose wall broke, and a cofferdam takes the pool between two dams by its cells. A cofferdam breached from several sides fills from all round, with no jet from its middle.
- Kept pools: water you cut off from the river with ground alone keeps its own water instead of following the river. It keeps its water, not its level: dig it deeper or wider and it stands lower, throw earth in and it rises. A gap dug in its rim lets it fill or drain to the water outside; a door in its rim is a gate; two kept pools joined by digging come level.

**The timing curve**
- A dry cofferdam below a dam that breaks fills from that dam's pond through the opening, by the head across it. Dams run on Valheim's day (48 times faster than the water's own time with a 30-minute day), which would make a short fill over before you saw it. Now a short fill plays near its own length and a long one is sped up only as much as it needs, never past the clock's own 48 times: 5 s of the water's own time plays in about 5 s, 30 s in about 24 s, 1 minute in about 36 s, 5 minutes in about 68 s, 20 minutes in about 96 s, 80 minutes in about 2 minutes. This pacing applies to that fill, and to a ring refilled by its own river when no dam above pours into it (that used to come back at the clock's 48 times: a lab ring of about 1,100 m³ fed 27 m³/s refilled in about a second, and now takes about 29 s); ponds, spills and surges keep the clock's pace and the surge's own speed.
- When the ring is full, the pace eases up to the clock's over 10 seconds and the two dams come level.

**Surges and floods**
- Floods (`[Floods] Enabled`, off by default): rain raises each river's level by its own size's rain: creeks within an in-game hour of a storm, great rivers about a day later. A high river holds the rivers running into it up (backwater). Stretches whose low banks hold the river down spill over them in a flood (`FloodRoom`, `FloodPonds`). The levels step every in-game hour (75 real seconds). Without floods, the levels follow only the great rivers' rain.
- A server-wide test rain: an admin's `straumr rain` on a server sends every game a rain, so every game's rivers rise, it ends at the same moment everywhere, and late joiners get it.

**Restarts kept**
- The server keeps dams and cofferdams in `BepInEx/config/Straumr-water/<world>.dams.txt` (kept pools in `<world>.txt`), written when the world saves, and (in 0.1.3 and 0.1.4 only) a dam's record also between saves, at most every half minute while it changes. 0.1.5 writes it only with the world's save. After a restart a pond resumes filling, spilling or draining where the world was saved (0.1.5; 0.1.3 and 0.1.4 resumed it where the file was), and a ring resumes draining, or filling from a breach, from there. The clock doesn't advance while the server is off, so nothing finishes during downtime.
- A dam standing with no record there (a world from before, or `[Dams]` just turned on) is taken as long closed, its pool full.
- Restart tests on the lab server: a restart in the middle of a filling pond, a spill, a drained cofferdam, a ring of two dams and a breach left no differences in any of the five scenes, and was run again at each later build.
- A file from an older build is still read, and an older build reads what it knows and passes over the new parts.

**Network**
- The server's settings now include `[Floods]`, `[Dams]`, `[Pools]`, `[Cofferdams]` and `[LogDrive]` (see *Changed settings*), and the records of its dams, cofferdams, kept pools and log-drive barriers.
- The settings package is built in tagged, length-prefixed blocks: a game reads the blocks it knows and skips the rest, so a damaged or newer block costs only itself. Bodies over 8 KB are compressed. Packages go only to players through the game's own handshake, and wait while a player's send queue is full; one over 400 KB goes without the water block rather than stall the connection. Nothing is sent to a connection the server has turned away.
- A 0.1.3 game answers the first package with a hello. The server tells a player whose game has an older Straumr, or none, on screen that their water will differ. A player is told when the server has no Straumr, or an older one.
- A shared setting the server doesn't send is held at its default, not the player's own. A 0.1.2 server's `Undertow` is taken as `Strid`.
- Late joiners and players coming back after being far away get the same pond, surge and levels.

**Riverheim 1.3 and Worldhalla**
- Riverheim 1.2.x and 1.3.x both work. Riverheim 1.3 is a Worldhalla plugin; Straumr reaches its world through Worldhalla's public API by reflection, with no reference to Worldhalla. Straumr still needs only BepInEx.
- Every call into Riverheim now fails soft: the first failure is said once in the log, and from then on Straumr uses Valheim's own rivers instead of throwing. (0.1.2 read Riverheim 1.2's internals, which 1.3 removed, so its rivers break on Riverheim 1.3.)
- Checked on a lab server with Riverheim 1.3.1 and Worldhalla 1.0.0: a new world and a converted 1.2.1 world both read all their rivers (325) with their flow. `straumr selftest` has a new line that says how Riverheim was read.
- The seed atlas binds a Riverheim seed through Worldhalla on 1.3. (Not yet checked live.)
- Old 1.2 worlds keep their terrain, but the upgrade is one way: the first save in 1.3.x writes Worldhalla's format, which Riverheim 1.2 can't read. A player's game asks first, and a dedicated server just does it. Back up the `.fwl` and `.db` first. Riverheim's own notes cover it too.
- Worlds made with Riverheim_Config's settings need Riverheim_Config 3.1.1 or later on Riverheim 1.3.x, or their terrain changes (in the lab test, 325 rivers instead of 657).

**Whirlpools and tide**
- A turning whirlpool draws swimmers in gently at the rim of its core and faster than you can swim within 0.4 of it, carrying you into the eye, where it pulls you under for a second every 4 s and costs stamina until after 6 s it lets go (`[Currents] WhirlpoolGrip`). Boats and floating things aren't gripped.
- The sea dips into a funnel at the eye, deeper as the spin is faster; you swim, float and sail in the dip (`[Currents] WhirlpoolFunnel`).
- Over the Deep North's ice the tide and the storm surge fade to nothing (back to the full tide over about a kilometre), and tidal streams and whirlpools fade there too, so water no longer stands on the game's ice.
- Breakwaters: walls and other built pieces standing in the water, and ground raised above it, calm the waves in their lee (`[Currents] Breakwaters`, and `NaturalShelter` for the land as the world made it). Boats ride the same calmer waves that are drawn.

**Building and the kit**
- Log drives: a wall or dam across a river catches what floats down against it; still water backed up against it drifts toward it. Pieces with gaps at the waterline (a lattice, a table's legs, an open frame) pass water and catch what is thicker than their gaps, and never close a cofferdam or make a dam (`[LogDrive] Screens`). On the server, logs and floating items in a river with nobody near are carried on down it until a barrier catches them (`ServerDrive`, `Items`); caught things count as inside a base (`CaughtIsBase`).
- Test scenes for dams, breaches, holes, gates, kept pools and logs, built and cleared with `straumr kit` (needs `devcommands`); walls follow the hammer's 22.5-degree steps.

**Performance**
- The rivers' levels are planned on a worker thread.
- A dam's record is stamped about half a second after the last change to a piece in it, instead of every two to four seconds.
- Straumr's own per-frame work was trimmed: the foam's current grid and drops are batched, the moving surface re-bends only the zones that changed, the sea's sheets skip bends that change nothing, and the Rivers and Lakes seam is planned one at a time and kept when nothing changed.
- The server's look at its dams, rings and pools took about 4 ms every 2 seconds in the lab with two dams standing.

**Diagnostics, console and the lab**
- New: `straumr weather`, `flood`, `dam`, `dam show`/`off`, `gate`, `pools`, `cofferdam`, `work`, `drift`, `drive`, `seam`, `rain`, `ownwater`, `mask`, `kit`, `scenedump`, and the closed-form tests `damtest`, `pooltest`, `spilltest`, `drivetest`, `seamtest`.
- `straumr here` adds the river's level and state (how full it runs and why, what it carries, its next four hours, who has the upper hand at a mouth, and which river the water finally joins) and, near a Rivers and Lakes stream mouth, how far the stream falls. `waterlevel` shows the tide and the river's rise separately and whether they agree. `selftest` checks the river outlook and the levels' own consistency; it gains live checks of the sea's sheets, the foam's grid, the current and the ground, and of how Riverheim was read. `perf` names the longest game frame a minute and the slow parts, and `report` adds the settings package's size.
- Atlas: layers for River levels, Fords, Water power and Built water, and a Drift tool; point at a spot for its levels.
- `straumr scenedump` writes the world round you to a file for a bug report. The rest of the author's lab (scripted and fuzzed scenes, replays of recorded play, restart and join tests) is how each build was checked; players don't need it.

**API** (see [API.md](https://github.com/lwackahg/Straumr/blob/v0.1.5/API.md); `ApiVersion` stays 1)
- `FlowSample` gains `Discharge`, `RiverRise`, `RiverRiseUsual`, `RiverRiseHigh`, `FloodPlain`, `RiverStage`, `SurfaceFall`, `Flooded` and `FloodDepth`. `SurfaceHeight`, `WaterLevel` and `Depth` include a river's rise, and dams' pools and surges.
- New members: `Outlook` (and `RiverOutlook`), `LevelsChanged`, `DriftPath`, `WaveShelter`, `WaveFactor`, `TestRain`, `StartTestRain`, `StopTestRain`, `TestRainChanged`, `Cofferdam`, `CofferdamChanged`, `Dam`, `Dams`, `DamChanged`, `Head`, `HydraulicPower`, `Work`, `BestDrop`, `SetGateOpening`.
- Where the Deep North's ice lies, `TideHeight`, `TidalStream` and `FloodStream` fade to zero.

**Fixes**
- Water standing on the Deep North's ice (the tide put it there).
- The river "Undertow" no longer shares a name with the sea mod's (renamed Strid).
- A dam's pond, cofferdam and kept pool no longer show seams, stacked surfaces or edges hanging in the air in the cases found in testing: dams in series (including past an upper wall's stub end), a breach right after a wall is built, hand-built walls, and a corner broken and rebuilt.
- The sheet under a pond beside its wall no longer zigzags through the pond.
- Rain used to follow the weather in your own sky; it now follows the lowlands' weather rebuilt from the server's clock, the same for every player.
- Riverheim 1.3: Straumr no longer throws where Riverheim 1.2's internal names are gone.

### Known issues in 0.1.3

- **The overflow over a low point beside a dam isn't drawn yet:** where a pond spills round its wall's end, the water spills but the surface ends in a short edge hanging in the air.
- **Two dams built very close together (about 10 m) with a tiny ring between them** can draw water past a wall's end.
- **Occasional one-frame waterfall glitches right after a wall changes,** and a big pond's surface can show a seam for a few seconds while it is redrawn; both fix themselves. A surge follows the river's own line down, not into side channels, round islands or into bays beside it, and can show the edges of the 64 m tiles the water is drawn in; its front can look as if it stalls in places and then catches up.
- **Very big dams can still look odd in places:** a huge dam's pond that spills over a low saddle into a neighbouring channel is drawn over that channel at its own height instead of pouring into it; thick, stepped or uneven walls may not draw their overflow correctly across the top; a wall several pieces thick (four stone walls side by side, in play) draws its pour hanging over the top and can draw the surface short of its back; the last few metres of a long wall can show no waterfall. Breaking the dam puts it back to normal. Skipping time with a console command jumps the water's clock too, so ponds can change in one step.
- **A pond doesn't back the river up above it yet.** Where a dam's water is open to the river above it, the river above doesn't rise and spread with the pond: the dam lets the water go round at the river's level instead. A dam across one branch of a river that splits round an island still takes the whole river's flow, and the current just above a bypassed wall still runs into the wall instead of turning into the way round.
- Dam behaviour, overflow and rendering will be a main focus of the next patch.
- The latest dam fixes were checked in the lab and played by one player on a dedicated server. Roofs, fences and docks in a pond haven't been checked in play.
- Multiplayer has been tested on a dedicated server with lab clients, not with a group of players.

[GUIDE.md](https://github.com/lwackahg/Straumr/blob/v0.1.5/GUIDE.md#known-issues) has the full list of known faults.

### Changed settings

- **Renamed:** `[Currents] Undertow` is now `[Currents] Strid`. Your setting carries over once, and is shared like the rest of `[Currents]`. A 0.1.2 server's `Undertow` is read as `Strid` by a 0.1.3 game. Old configs keep working.
- **New, shared from the server** (default): `[Currents] RiverLevels` (true), `RiverLevelScale` (1), `RiverFlooding` (0.5), `SpringFlooding` (4), `Splits` (true), `Chutes` (1), `LeeEddies` (1), `LeeEddyCover` (0.4), `Breakwaters` (1), `NaturalShelter` (false), `WhirlpoolGrip` (1), `WhirlpoolFunnel` (3); `[Dams]` `Enabled` (true), `Ceiling` (60), `DragUnder` (true), `SpillRamp` (false: the server's value is now everyone's); `[Cofferdams]` `Enabled` (true), `DrainRate` (0.5); `[Pools]` `Enabled` (true); `[Floods]` `Enabled` (false), `FloodScale` (1), `FloodRoom` (8), `FloodPonds` (256); `[LogDrive]` `Screens` (true), `ScreenPieces` and `WallPieces` (empty), `DamApproach` (true), `ServerDrive` (true), `Items` (true), `CaughtIsBase` (true), `ThroughUnexplored` (false).
- **New, each player's own:** `[Dams] SpillSheets` (true), `[Pools] OwnSurface` (true), `[Cofferdams] WaterMask` (true).
- **Removed:** none. **Defaults changed:** none; every 0.1.2 setting keeps its default. (`[Dams] Enabled`, `[Pools] Enabled` and `[Cofferdams] Enabled` are new in 0.1.3 and default to true; `[Floods] Enabled` defaults to false.) Riverheim 1.3 support, the timing curve and the dam fixes added no settings.

## 0.1.2

0.1.1 made the current trustworthy; 0.1.2 lets you see it and feel it. Checked against 0.1.1 on a Riverheim world and on Valheim's own world.

**The water's surface**
- Ripples and sun glints move with the current: a thin sheet with its own shader that rides the game's waves and the tide (`[Surface]`). It shows from 0.05 m/s, in full from 0.5, and fades to half on windy open water. It steps aside under NorgerWater, on frozen water, on Rivers and Lakes' water and toward the Deep North. `straumr overlay` turns it off and on.
- Foam fades where it meets a bank or a rock instead of ending on a hard line (`[Flecks] SoftEdges`). Where the ripples show, slow water carries less foam; still water keeps all of its.
- River sound starts at slower water and grows fuller the deeper the river.

**Rivers and lakes**
- Far fewer springs and drains. On the Riverheim world: springs 182 to 71 (none left at lakes), spots where the current meets itself head-on 187 to 116, reversals 1,229 to 887.
- Lakes drain through their real way out, and a lake's outlets no longer pour water back into it.
- The long way round a loop, or a lake's second way out, drifts along instead of standing dead.
- Rocks bend the water by the part of them that's in the water, measured at the waterline, not by their whole size. A rock whose shape the game carries twice is counted once.
- Water nothing feeds lies still where it used to move only because of a flaw in the old calculation (river water under 0.05 m/s: 11% to 15%).

**Weather**
- Wind drifts lakes and broad slow reaches too, not only the sea, and a storm pushes harder than a breeze (`[Currents] StormDrift`).
- Storm surge: a storm raises the sea up to 0.3 m on top of the tide (`[Currents] StormSurge`).
- Fixed: the current dropped out on every wave crest more than 30 cm above the still sea.

**In the water**
- Wading: the current pushes you downstream as you wade (`[Currents] Wading`).
- Undertow: fast water through a deep, narrow slot now and then pulls swimmers under for a moment (`[Currents] Undertow`).
- Swimming effort with or against the current, optional and off by default (`SwimWithCurrent`, `SwimAgainstCurrent`).
- Waves carry floating things the way they run, in toward the beach over the shallows, and in a gale the surf pushes swimmers (`[Currents] WaveDrift`).
- Felled logs float and drift with the current and the waves (`[Currents] LogDrift`).

**Boats**
- A boat drifting free in a river swings round to lie along the current (`[Currents] BoatYaw`), and the current's turn on a boat is halved while someone steers.
- A boat left empty rides as if at anchor (`[Currents] AnchorEmptyBoats`). Jumping off into a river no longer lets the current carry the boat away from you.
- Boat speed under the minimap while you're aboard: through the water, over the ground, and what the current adds or takes (`[Hud] BoatSpeed`).

**For mod makers**
- `WaterLevel` and `Sample`'s `SurfaceHeight` give the water as it stands, tide and storm surge easing in; `TideHeight` is where it's heading.
- `Sample` and `Velocity` agree on another mod's water, and another mod's lakes never run white.

**Diagnostics**
- `straumr here` names the rocks bending the current where you stand, and says when a stretch of river carries no source's water (a divide, or draining one way).
- `straumr selftest` checks the current's consistency near you (PASS, or a NOTE where rivers meet across wide water).

## 0.1.1

Most of this release makes the water more correct, then measures it: a whole Riverheim world was checked before and after.

**Rivers**
- Where several rivers share the same water (Riverheim often runs a few through one channel, sometimes in opposite directions), that water gets one way down: its shortest way to the sea. The rivers in it agree instead of pouring sideways into each other, and the drains and springs along their lines are gone. A river keeps the way Riverheim drew it unless the other way to the sea is less than half as long.
- Where several of Riverheim's river lines run through the same water, the one nearest the sea owns it, so currents no longer come out in stripes running opposite ways.
- River ends that reach the sea only through a narrow or shallow passage count as reaching it (they used to count as closed lakes, and drew water toward them).
- A river ending in a lagoon or bay runs out through it, instead of the lagoon draining back into the river.
- Lakes no longer have pits where a river's lake and channel stretches alternated.
- A river's distance to the sea is worked out properly through lakes and confluences, so lakes no longer run backwards from their outlet.
- Creeks no longer outrun great rivers: each river's speed comes from the water it usually holds, not from Riverheim's designed channel.
- Water slides along banks and round islands instead of running into them, and narrows speed the water up instead of stalling it.
- The current carries on past a river's mouth instead of stopping (or turning back) at it.
- Riffles only in shallow rivers; seams follow the river round bends; a river's lines no longer hold the water still across a lake.
- A wall or dam across a channel stops the flow; the water above it lies still.
- Rivers and Lakes' water is left to it: Straumr's river currents no longer push in its lakes and streams.

**The sea and tides**
- Narrow mouths on big bays and inner seas race as they should (before, any sea wider than ~700 m counted as open ocean).
- Currents flow between islands.
- The tide's stream, the tide line and whirlpools follow the local tide's timing (later behind straits).
- Water levels ease to a new tide instead of jumping (on login, after a settings change, at a freeze).
- Longshore drift no longer adds up several times on ragged coasts; windrows and boils hold steady over long sessions.
- The tide line shows near any coast, not only by tidal races.
- Creatures (their water checks, path-finding, spawn heights) follow the tide: `[Currents] CreaturesFollowTide`.
- Shallow swamps and marshes no longer count as open sea (the sea's currents there were far too strong).

**Things in the water**
- Rowing against a current is no longer faster than in still water.
- Rivers and Lakes stream jets stop at the far bank and get carried off by a river they pour into, sized by the stream.
- Swallow holes only pull the water in their own pool, never through a bank, and never faster than you can swim.
- Rocks, walls and docks: walls block the water, the wake fits the object, and debris gathers in a small back-eddy behind them.
- Only what breaks the surface bends the current: a stone just under it no longer stops the water dead. A creature standing in the water is never taken for a rock.
- White water pulls swimmers under for a moment, then lets them be for a while.
- Moored boats: shallow water no longer counts as a bank.
- Driftwood and fish stay out of rocks and banks, and stay with the world they belong to.

**Foam, sound and mist**
- Foam redesigned: a few scraps on all water (still water too), much more where the water runs, shears and meets; nine kinds of foam (packed bubbles, lace, strands drawn out by the current); lit by the scene so it doesn't glow. New `[Flecks]` settings: `CalmSpeed`, `Opacity`, `Brightness`, `Lifetime`, `Rafts`, `Spray`.
- Water sounds are placed at the water (not at your height), stop in menus, and have a smoother rumble.
- Mist no longer shrinks as you walk into it.

**New**
- A public API for other mods (`Straumr.Api`, see [API.md](https://github.com/lwackahg/Straumr/blob/v0.1.5/API.md)): the water's current, depth, tide, white water and actual surface height at any point, river paths, power density, tide and flood events.
- Console: `straumr here` (the current split into its parts, and its way to the sea), `straumr report` (a file for bug reports, naming what stands in the water nearby), `straumr selftest` (PASS/FAIL checks where you stand), `straumr waterlevel`, `straumr perf`, `straumr waterstep` (a test).
- Atlas: a debug view (D) showing why the water does what it does at any spot. In the whole-world view, rivers carry as much foam as the sea, follow the water, and no longer loop round inside lakes. The atlas now only answers its own page and closes a few seconds after the page does.
- `[World] StandingRuins` makes visible an existing feature: world stonework doesn't crumble where a steep world leaves its edge hanging.

**Changed defaults**
- `[Diagnostics] LocationCheck` is now off (it's a tool for screening new worlds).
- `[Flecks]`: `Radius` 45 to 60, `Rate` 60 to 240 (it now counts how often the water is looked at, not flecks made), `MaxFlecks` 500 to 1500, `Size` 0.25 to 0.4. A config still holding all four of 0.1.0's defaults moves to the new ones by itself; anything you changed stays.

## 0.1.0: first beta

- Rivers that flow, from Valheim's own rivers and streams, or from Riverheim's river networks when it's installed.
- Froude-number white water, rapids that tumble swimmers, obstacles with wakes and eddies, bend flow, pools and riffles, confluence seams, boils.
- Sea currents, wind drift, rips and longshore drift.
- Tides that rise and fall, with tidal races at bay mouths, whirlpools off the straits, and the tide pushing up river mouths on the flood.
- A lunar month: spring tides at full and new moon, neaps between, high water a little later each day (one month per season with a seasons mod).
- A tide line under the minimap.
- Rain, seasons (with Seasonality) and spring snowmelt.
- Optional with Seasonality's winter freeze: fast water stays open (`[Stage] IceFreeSpeed`, off by default).
- ValheimRAFT vehicles drift with the current.
- Foam flecks on the water, synthesised water sounds, mist, driftwood and fish.
- Server settings sent to every player; weather swell replayed for late joiners.
- Flow map and seed atlas in the browser (`straumr atlas`), with a tide view (T): currents flooding and ebbing, the water rising and falling, a tide gauge.
