# Spirit Jar

A glass jar that holds **one** working spirit and runs its job inside the block.
Hoppers and pipes feed it, the spirit does the work, nothing ends up on the floor.

## Which spirits fit

A jar only holds the **lower half of a job's tiers**. Every job the jar can run has
4 tiers, so a jar takes tiers **1 and 2**:

| Job | Tier 1 | Tier 2 | Tier 3 | Tier 4 |
|-----|--------|--------|--------|--------|
| Crusher | Foliot ✔ | Djinni ✔ | Afrit ✘ | Marid ✘ |
| Smelter | Foliot ✔ | Djinni ✔ | Afrit ✘ | Marid ✘ |
| Crystallizer | Foliot ✔ | Djinni ✔ | Afrit ✘ | Marid ✘ |

- Tier 3 and 4 spirits are refused with *"This spirit is too powerful for a jar"*.
  Put them on a [[Holographic Base]] instead.
- Traders (Otherstone, Otherrock, sapling, Gambler) have no tiers, so they don't fit
  in a jar at all: *"This spirit only works on a Holographic Base"*.
- Spirits with any other job (lumberjack, farmer, transporter, janitor, machine
  operator…) are ignored. Right-clicking them does whatever Occultism normally does.
- Only Foliot, Djinni, Afrit and Marid spirits can be caught. The tier comes from
  the spirit's **job** (`crush_tier2`, `smelt_tier1`…), which for a ritual-summoned
  spirit always matches its kind.

## Catching a spirit

1. Summon the spirit with its normal Occultism ritual (for example *Summon Foliot
   Crusher*).
2. Hold an **empty** Spirit Jar and **right-click the spirit**.
3. The spirit vanishes with a bottle-fill sound. One jar from your stack is filled
   and goes to your inventory (or drops at your feet if it's full).

The filled jar's tooltip shows what's inside, e.g. *"Contains: Foliot Crusher"*.

If the spirit was in the middle of processing something, that item is taken along:
it becomes the jar's input as soon as the jar is placed, so the spirit carries on
where it stopped.

A filled jar can't catch a second spirit.

## Placing it

- The jar faces you when placed, and the trapped spirit is drawn inside it, frozen
  in place and looking at you. It's the spirit's real model, scaled down.
- The drawing is visible up to 24 blocks away and can be turned off with
  `renderTrappedSpirit` (see [[Configuration]]).
- It's 8×8 pixels wide and 15 pixels tall, with glass sounds. Any pickaxe
  breaks it quickly, but no tool is needed for it to drop.

## Controls

| Action | What happens |
|--------|--------------|
| **Right-click** (empty hand or holding an item) | Opens the jar's screen |
| **Sneak + right-click** with **both hands empty** | Releases the spirit |
| Sneak + right-click holding a block | Places the block, like any other block |
| Hopper / pipe into the jar | Fills the input slot (see [[Automation]]) |

## The screen

- **Title:** *"Spirit Jar - Foliot Crusher"* (or whatever is inside); just *"Spirit
  Jar"* when empty.
- **Input slot** (top right): only accepts items the spirit can actually process at
  its tier. Everything else is refused, by hand, shift-click, hopper or pipe.
- **Two output slots** (below): results only, nothing can be put in them.
- **Progress bar**: the purple bar between input and outputs.
- **Portrait**: the trapped spirit, in its normal colours, frozen.
- On **Minecraft 26.1.2** the screen has the frame of the vanilla horse inventory
  (portrait in the black box on the left, slots on the right); the slots and
  controls are the same. See [[Minecraft Versions]].
- **Shift-click** an item in your inventory to send it to the input slot.
- The JEI `+` button fills the input slot from a recipe (see [[JEI Integration]]).

An **empty** jar (no spirit) accepts nothing.

## Releasing the spirit

**Sneak + right-click the placed jar with both hands empty.** The spirit appears on
top of the jar:

- It keeps everything it had: job, name, owner, work settings.
- It is **holding the whole input stack**, so it keeps working on it where it lands
  (a crusher keeps crushing that ore, and so on).
- The **outputs stay in the jar**. Take them out by hand or with a hopper.

The jar becomes empty and can catch another spirit.

## Breaking it

- The jar drops **with the spirit still inside** (the tooltip still shows it).
  Place it again and the spirit is back, facing you.
- The input and output slots drop their items on the ground.

## Speed and output

A jar uses exactly the same numbers as the same spirit working in the world, read
live from Occultism's config. See [[Speed and Output]].

## Crafting

Made by ritual on **Aviar's Circle** (the Foliot summoning pentacle). See [[Rituals]].
