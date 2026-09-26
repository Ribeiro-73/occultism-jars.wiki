# Spirit Jobs

What each spirit does inside a [[Spirit Jar]] or on a [[Holographic Base]]. The
work is the same as the spirit does in the world; the difference is that items come
in and go out through the block instead of being picked up and dropped.

## Where each job works

| Job | Spirits | Spirit Jar | Holographic Base |
|-----|---------|------------|------------------|
| Crusher | Foliot, Djinni, Afrit, Marid | tiers 1–2 | all tiers |
| Smelter | Foliot, Djinni, Afrit, Marid | tiers 1–2 | all tiers |
| Crystallizer | Foliot, Djinni, Afrit, Marid | tiers 1–2 | all tiers |
| Otherstone / Otherrock / Sapling Trader | Foliot | ✘ | ✔ |
| Gambler | Djinni | ✘ | ✔ |
| Demonic Wife / Husband | — | ✘ | ✔ ([[Demonic Partners]]) |

Jobs that need to walk around the world (lumberjack, farmer, transporter, janitor,
machine operator) and the one-shot weather/time spirits don't work in either block.

## Crusher

- Recipes: **`occultism:crushing`** (ores to dusts and so on).
- Tier matters: a recipe can require a minimum or maximum tier, and a spirit only
  does the recipes allowed for its tier. A Foliot can't do a recipe that needs a
  Djinni.
- Speed, output multiplier and batch size: `crusher_tier1..4` in Occultism's config.
- Sound: Occultism's crunching sound, every 2 seconds and when an item finishes.

## Smelter

- Recipes: the **furnace** recipe first; if there's none, the **blast furnace**,
  then the **smoker**, then the **campfire**. Same order as the smelter spirit.
- Tier only changes **speed**. Every smelter can do every cooking recipe.
- There is **no output multiplier** for smelting (Occultism doesn't have one).
- Speed and batch size: `smelter_tier1..4` in Occultism's config.
- Sound: fire crackling.

## Crystallizer

- Recipes: **`occultism:crystallize`**.
- Tier matters, like the crusher.
- Speed, output multiplier and batch size: `crystal_tier1..4` in Occultism's config.
- Sound: amethyst.

## Traders

Traders swap items using **`occultism:spirit_trade`** recipes. Each trader only does
its own trades:

| Trader | Takes | Gives (default recipes) |
|--------|-------|--------------------------|
| Otherstone Trader | any stone (`c:stones`) | Otherstone |
| Otherrock Trader | any stone | Otherrock |
| Otherworld Sapling Trader | **Unstable** Otherworld Sapling only | Otherworld Sapling |
| Gambler | any gem (`c:gems`) | a **random** gem or nugget |

- The Sapling Trader does **not** take normal saplings (oak, birch…), only the
  unstable Otherworld one that drops from wild Otherworld trees. That's how the
  spirit works in Occultism too.
- **Gambler:** the result is rolled when each trade finishes, with the same weights
  as the spirit in the world. With Occultism's default recipes that's iron, gold or
  silver nuggets most of the time, sometimes a gem (amethyst, lapis, quartz,
  prismarine, spirit attuned) and rarely a diamond, emerald or iesnium nugget. If the rolled gem doesn't fit in the outputs, the
  base waits with the bar full until there's room, then rolls again.
- Speed and batch size: `trader_sapling`, `trader_otherstone`, `trader_otherrock`,
  `trader_gem` in Occultism's config.
- Sound: Occultism's ritual chime, only when a trade finishes.
- Traders only work on the Holographic Base.

## Demonic Wife / Husband

Potions for their owner, cooking and honey hearts. Full details on
[[Demonic Partners]].

## When the spirit stops

A spirit stops (the progress bar empties) when:

- the input is empty;
- the input item has no recipe for this spirit at its tier (it can't get in anymore,
  but a stack already inside stays until it's taken out);
- **both output slots are full** with something the next result can't stack onto.
  The bar goes back to zero and it starts again once there's room.
- there's no spirit (empty jar, base without a gem).

Nothing is ever dropped on the floor.
