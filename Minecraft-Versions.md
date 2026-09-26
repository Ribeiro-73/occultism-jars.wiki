# Minecraft Versions

Occultism Jars **0.2** is made for two Minecraft versions. Both have the same blocks,
the same jobs, the same rituals and the same config; download the file that matches
your Minecraft version.

## Requirements

| | Minecraft 1.21.1 | Minecraft 26.1.2 |
|--|------------------|------------------|
| NeoForge | **21.1.249** or newer | **26.1.2.109** or newer |
| Occultism (required) | **1.224.0** or newer | **1.254.0** or newer |
| JEI (optional) | **19.0.0** or newer | **29.0.0** or newer |
| Java | 21 | 25 |

Install it on **both** the client and the server, together with Occultism.

Works with **Pipez** and **Logistics Network** on both versions (see [[Automation]]).

## What's different on 26.1.2

Gameplay is the same. The differences are only these:

- **The screen looks different.** Occultism 26.1.2 redid its screens and the texture
  the jar and base borrowed from it no longer exists. On 26.1.2 the screen uses the
  same frame as the vanilla horse inventory: the spirit's portrait in the black box
  on the left, the input and output slots in the grey panel on the right. The slots,
  the progress bar and the controls are the same as on 1.21.1.
- **Newer requirements** (table above).
- For modpack and datapack makers, the ritual recipe files use Minecraft 26.1's
  newer ingredient format. See [For Developers](For-Developers#differences-between-the-versions).

## Moving a world from 1.21.1 to 26.1.2

Moving a world between Minecraft versions is not tested for this mod. Blocks keep
their ids, but the way items and spirits are saved changed between the two versions,
so play it safe:

- **Start a new world**, or
- before moving the world: **release every spirit** from its Spirit Jar
  (sneak + right-click with empty hands), **take every gem** off the Holographic
  Bases, and **empty the outputs** of all three blocks. Back up the world first.

After moving, catch the spirits again and put the gems back.

## Upgrading from 0.1

Version 0.1 only existed for Minecraft 1.21.1. If you still have an old world with
Crusher Jars, read [[Upgrading from 0.1]] first.
