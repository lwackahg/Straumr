# Straumr

**Valheim's water does not move. Straumr works out how it would.** Rivers flow. The sea rises and falls. You can dam a river, watch the pond fill, and see the water pour over your wall.

Pictures: [GALLERY.md](https://github.com/lwackahg/Straumr/blob/v0.1.9/GALLERY.md)

**You only need BepInEx.** Straumr works on normal Valheim worlds. It looks best on Riverheim worlds. **This is a beta.** If a part gives you trouble, you can [turn it off](#if-something-looks-wrong).

> **More help:** [Guide](https://github.com/lwackahg/Straumr/blob/v0.1.9/GUIDE.md) (all settings and commands) · [All changes](https://github.com/lwackahg/Straumr/blob/v0.1.9/CHANGELOG.md) · [For mod makers](https://github.com/lwackahg/Straumr/blob/v0.1.9/API.md) · [Discord](https://discord.gg/bU9AD8hb8M) (questions and bugs)

## New in 0.1.9

**Many of you told me Straumr was heavy. I hear you.** This is the big speed-up, and the water in your dams is new.

- **Much lighter.** Next to a small dam, Straumr now needs less than a third of the time it needed before.
- **New water in your dams.** The river, the pond, and the waterfall now move as one.
- **Real waves.** Break a dam, and a wave runs down the valley. If your PC is fast enough, the new water follows the flood of a very large dam down the river.
- **Water above water.** Near a dam, you can build a pond on a deck or a channel over a river.
- **Flow map.** Open the big map (M). Moving lines show where the water flows and how fast.
- **More dams.** A world can have 32 dams. Before, it was 16.
- **Quieter creeks, rapids, and waterfalls.**
- **Safer updates.** Straumr now copies your water files before an update changes them. It does not copy Valheim's own world save.

**Do not be surprised:** your ponds stand lower than before. The first load after the update takes longer.

## What you can do

| | |
|---|---|
| **Build a dam** | Build a wall across a river, from bank to bank. A pond fills behind it. A door in the wall is a gate. |
| **Break a dam** | The pond runs out through the hole and floods the valley. |
| **Make dry ground** | Build a closed ring of walls in a river, a lake, or the sea. The water inside drains. |
| **Keep a pool** | Dig a basin and let river water in. Then close the channel. The water stays. |
| **Follow the water** | Water that leaves a pond runs downhill and fills the low ground on its way. You can swim in it, and logs float on it. |
| **Live with the weather** | Rain makes the rivers rise. The tide moves the sea by about 0.6 m, sometimes 0.8 m, two times each game day. |

## Install and update

1. **Copy your world and the folder `BepInEx/config/Straumr-water`.** That folder holds your dams and pools.
2. Install Straumr on the server **and** in every player's game. **Update all of them together.**
3. Load the world. The first load is slow. Load it one more time before you judge the speed.

On a small rented server, leave 1 GB of memory free. With two processor cores or fewer, only one dam at a time gets the new water. Very large ponds then keep the old water. You can change this in the settings.

## Read before you start

- **Dams, rings, pools, free water, and floods are ON.** When you load an old world, a wall across a river becomes a dam. To stop this, turn them off in `[01 Start here]` before you load.
- **The water can hurt you.** Whirlpools and very fast, narrow rivers can pull you under. The [guide](https://github.com/lwackahg/Straumr/blob/v0.1.9/GUIDE.md) shows how to turn this off.
- **If you remove Straumr,** your walls stay. The ponds become normal Valheim water again.

## Limits for builders

- A world can have 32 dams, 64 pools, and 64 dry rings.
- Up to three dams can have the new water at a time. The other dams keep the old water until a place is free.
- Dams at the open sea keep the old water.
- The wall must go from bank to bank. It must be at least 0.1 m higher than the river.
- A dam can have 8 doors.
- Fences and grates let water through. A piece that is less than 15 % open is a wall.
- With the old water, a slope made from many roof pieces can leak.
- I have not tried the new water with a second player yet. Tell me how it goes.

## If something looks wrong

All settings are in the file `BepInEx/config/wackah.straumr.cfg`. A change works after a few seconds. "Server" also means you, if you host or play alone. **Your dams are not lost.** To get them back, close the world, turn the part on, and load the world again.

| What you see | What to do | Who |
|---|---|---|
| The water in a dam looks wrong | Set `[01 Start here] NewWater` to false. The old water comes back. Ponds keep their new, lower level. | Server |
| You want to know why a dam has the old water | Type `straumr newwater` in the console (F5). | Everyone |
| A pond is wrong after the update | Type `straumr refresh` in the console (F5). It deletes nothing. | Server, admins |
| Floods of very large dams run in slow motion | Set `[99 Admin] NewWaterFollowsFloods` to Off. | Server |
| Very large ponds need too much memory | Set `[99 Admin] NewWaterLargePonds` to false. | Server |
| Trouble when you join a world | Set `[99 Admin] WaterWhileLoading` to false. | Each player |
| You want the water from before the update | Type `straumr restore` in the console (F5). It lists the copies. Then type `straumr restore 1` for the first one, and leave the world. What you built stays as it is. | Server, admins |
| Dams give you trouble | Set `DamsEnabled` and `NewWater` to false. Both are in `[01 Start here]`. | Server |
| Water runs over land where it should not | Set `[01 Start here] FreeWaterEnabled` to false. | Server |
| The current pushes your boat | Set `[01 Start here] Boats` to 0. | Server |
| The current pushes you | Set `[01 Start here] Players` to 0. | Server |
| The sea moves too much | Set `[01 Start here] TideRange` to 0. | Server |
| Creeks are too loud | Set `[14 Sound and HUD] SoundVolume` to a lower number. | Each player |

**To send a bug report,** stand where it looks wrong and type `straumr report`. Send me that file on [Discord](https://discord.gg/bU9AD8hb8M). A picture helps a lot.

## Other mods

Straumr needs none of them.

| Mod | How it works together |
|---|---|
| **Riverheim** | Works. Its rivers are the best place for dams. |
| **Rivers and Lakes** | Works. Straumr adds currents to its water. |
| **Seasonality** | Works. Rivers, ponds, and falls follow the seasons. While the water is frozen, you see the old water. |
| **Seasons** (shudnal) | Works on my test server. Not tried in a normal game yet. |
| **ValheimRAFT** | The current moves its ships. |
| **Atlas Pirate Ships** | Its ships feel no current until a player steers them. |
| **Expand World Size** | Its larger worlds are read, but I have not tried one in the game. |
| **NorgerWater** | Straumr turns off its ponds and river levels. Not tried in the game. |
| **Undertow, Fires Valheim Galaxies** | Do not use them together with Straumr. They move the sea too. |

## Known issues

- On a busy PC, you can still see short stutters near a big dam. It is worst when the dam breaks.
- Water can look a bit rough where a wall meets the ground.
- Waterfalls over dirt look rougher than waterfalls over wood or stone.
- Odd shapes, like logs and round pieces, can make the water look strange.
- After you build or break something, the water can look wrong for a few seconds. Give it a moment.
- After a really big break, the water can pile up for a moment.
- When two small dams stand close together, the water behind the upper one can stay a little sloped.
- Very large ponds need some time. You see the old water first, then the new water.
- Very large ponds use a lot of memory. You can turn them off.
- If you play with friends, your water can look a little different from theirs for a few seconds.

The [guide](https://github.com/lwackahg/Straumr/blob/v0.1.9/GUIDE.md#known-issues) has the full list.

**Also on:** [Thunderstore](https://thunderstore.io/c/valheim/p/Wackah/Straumr/) · [Hexium](https://valheim.hexium.gg/mods/Wackah/Straumr) · [Nexus Mods](https://www.nexusmods.com/valheim/mods/5130)

## Thanks

- **Riverheim:** [Thunderstore](https://thunderstore.io/c/valheim/p/Gurebu/Riverheim/) · [Discord](https://discord.gg/ES3J7mu6kW)
- **Rivers and Lakes:** [Thunderstore](https://thunderstore.io/c/valheim/p/Voxheim/RiversAndLakes/) · [Discord](https://discord.gg/vuHnDRqfjn)
- **FlowingWater** by Shuiei (MIT): some ideas for the free water come from this open prototype. [GitHub](https://github.com/Shuiei/valheim-flowing-water)

Built with help from Claude, Anthropic's AI.
