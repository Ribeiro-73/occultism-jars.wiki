# Demonic Partners

A **Demonic Wife** or **Demonic Husband** in a gem on a [[Holographic Base]] does for
its **owner** what it does when the owner hands it an item, only automated. They
don't fit in a [[Spirit Jar]].

The owner is whoever the partner is tamed to (the player who summoned it). The base
reads that from the gem.

## What goes in and what comes out

| Input | What happens | Output |
|-------|--------------|--------|
| **Potion** (drinkable, splash or lingering) | The owner gets its effects for **5× the duration** | Glass bottle |
| **Suspicious Stew** | The owner gets its effects for **50× the duration** and is fed as if eating the stew twice | Bowl |
| **Raw food** | Cooked with the smoker recipe | The cooked food |
| **Cursed Honey** | Made into a heart, once every 10 minutes | Sweet-Honey-Heart |

Each item takes **1 second**. These numbers are Occultism's own (the same ×5, ×50
and 10 minutes as handing the item to the partner yourself).

## Effects reach the owner anywhere

The effects go to the owner **wherever they are on the server**, in any dimension.
If the owner is **offline**, the base waits and doesn't use the potion.

## It doesn't waste potions

Fill the input with potions and the base keeps the effect running without burning
through the stack:

- A potion is only used when **at least one** of its effects is missing on the
  owner, is weaker than the potion's, or has **less than 30 seconds left**.
- Otherwise the potion waits in the input slot (the bar stays empty).
- The 30 seconds can be changed with `potionRefreshSeconds` (see [[Configuration]]).

So a stack of Potions of Swiftness in a hopper keeps the owner fast for a very long
time, one potion at a time.

## Harmful and instant effects are ignored

Since the effect reaches the owner from far away, anyone could otherwise drop a
harmful potion into the hopper and hurt them. So:

- **Harmful effects** (poison, slowness, weakness, wither, harming…) are never
  applied.
- **Instant effects** (instant health, instant damage) are never applied.
- A potion or stew with **only** such effects is **refused** by the input slot.
- A potion that mixes good and bad effects (for example Turtle Master: slowness +
  resistance) is accepted, and **only the good ones** are applied.

## Sweet-Honey-Heart cooldown

- One heart every **10 minutes** (12 000 ticks), counted from the last heart this
  partner made, by the base **or** by hand in the world.
- The cooldown is stored **in the partner itself**, inside the gem. Moving the gem
  to another base or releasing the partner doesn't reset it.
- While on cooldown, the honey waits in the input.

## Food

- Anything with a **smoker** recipe gets cooked (raw meat, fish, potatoes and so on).
- One item per second.

## Taking the gem out

Partners don't hold a work item, so whatever is still in the input slot (potions,
food, honey) is put **back in your inventory** when you take the gem out. Outputs
stay in the base.

## Sound

A brewing sound when an item is done.
