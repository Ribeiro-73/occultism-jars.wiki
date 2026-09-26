# FAQ & Troubleshooting

## Spirit Jar

### Right-clicking the spirit doesn't catch it

- The jar must be **empty** (no *"Contains: …"* in its tooltip).
- The spirit must be a Foliot, Djinni, Afrit or Marid with the **crusher, smelter or
  crystallizer** job. Other jobs are ignored.
- *"This spirit is too powerful for a jar"*: it's tier 3 or 4 (Afrit, Marid). Use a
  [[Holographic Base]].
- *"This spirit only works on a Holographic Base"*: it's a trader.

### The screen won't open / releases the spirit instead

Plain right-click opens it. **Sneak** + right-click with empty hands releases the
spirit. If you want to open it while sneaking, you can't; stand up.

### I broke the jar and the spirit is gone!

It's in the **jar item** you picked up (check the tooltip). Place it and it's back.

### I released the spirit and my outputs are still in the jar

That's intended: the spirit takes the **input** with it, the finished **outputs**
stay in the jar for you (or a hopper) to collect.

## Holographic Base

### The base won't take my gem

*"This gem doesn't hold a working spirit"* means the gem is empty, or the mob in it
has no job the base can run (see [[Spirit Jobs]]). Spirits that only walk around
(lumberjack, transporter…) can't be used.

### Right-clicking with a gem opens the screen instead

There's already a gem in the holder. Sneak + right-click with empty hands to take
it out first.

### I can't place the base

It's two blocks tall. The block above must be free (air, grass, water…) and inside
the world height.

### My items stayed in the base when I took the gem out

Only the **outputs** stay. The input goes into the spirit's hand inside the gem
(demonic partners: back to your inventory). Put the gem back, or release it in the
world, and the spirit carries on with it.

### The hologram is missing

- `renderTrappedSpirit` might be `false` (see [[Configuration]]).
- It's only drawn within 32 blocks.
- A few modded mobs can't be drawn outside a real world; they still work, just
  without a hologram.

### The demonic wife isn't using my potions

- The owner must be **online**.
- The owner already has all of the potion's effects with more than 30 seconds left
  (`potionRefreshSeconds`). That's on purpose, so potions aren't wasted.
- Potions with only harmful or instant effects are refused. See [[Demonic Partners]].

### The Sapling Trader won't take my saplings

It only takes the **Unstable Otherworld Sapling**, not normal saplings. Same as the
spirit in Occultism.

## Spirit Fire Chamber

### Hoppers won't put anything in

- It must be **lit** (Demon's Dream Fruit, then flint and steel).
- The item must have a spirit fire recipe (check JEI).
- The 4 result stacks might be full; pull them out.

### Dropping items on it does nothing

That's intended; it only works with hoppers and pipes.

### Can I put the fire out?

No. Once lit it stays lit, even when broken and placed again.

## General

### It stopped working

- The input is empty, or the item has no recipe for this spirit.
- Both outputs are full with something the next result can't stack onto.
- No spirit (empty jar, base without gem).

### It's too slow / too fast

See [[Speed and Output]]. Jars and bases use Occultism's `occultism-server.toml`
values plus the mod's `jarTimeMultiplier`.

### Does it need to be on the server?

Yes, on both the client and the server, together with Occultism.

### I updated from 0.1 and my Crusher Jars vanished

The block was renamed in 0.2; old jars can't be carried over. See
[[Upgrading from 0.1]].

### Crash or error on startup

Check that you downloaded the file for **your Minecraft version** and that the
other versions match:

| | Minecraft 1.21.1 | Minecraft 26.1.2 |
|--|------------------|------------------|
| NeoForge | 21.1.249+ | 26.1.2.109+ |
| Occultism | 1.224.0+ | 1.254.0+ |

On an older 26.1.2 setup (NeoForge 26.1.2.106–108 or Occultism 1.249.0–1.253), use the
**NeoForge 106** download instead, together with Modonomicon 2.6.0 or older; see
[Minecraft Versions](Minecraft-Versions#older-2612-setups-neoforge-106).

A wrong version shows up as a loading-screen error listing what's missing. More on
[[Minecraft Versions]].

### The screen looks different on 26.1.2

On Minecraft 26.1.2 the jar's and base's screen uses the frame of the vanilla horse
inventory, because the Occultism texture it used on 1.21.1 no longer exists. It
works the same way. See [[Minecraft Versions]].

### Can I move my world from 1.21.1 to 26.1.2?

It isn't tested. Release the spirits, take the gems out and empty the blocks first,
or start a new world. See [Minecraft Versions](Minecraft-Versions#moving-a-world-from-1211-to-2612).
