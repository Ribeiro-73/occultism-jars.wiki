# Spirit Fire Chamber

An open frame of otherstone, otherrock and gold that keeps Occultism's **spirit fire**
burning inside it. Items fed in by hoppers or pipes are converted by their spirit
fire recipe **instantly**, and the results wait in the chamber until something pulls
them out.

There's no screen and no timer: it works like dropping items into spirit fire, but
automated and without items flying around.

## Lighting it

It's lit the same way as spirit fire in the world: Demon's Dream Fruit, then fire.

1. **Right-click with Demon's Dream Fruit** (Datura). The fruit sits inside the
   chamber. One fruit is used.
2. **Right-click with a flint and steel.** The fruit catches fire and turns into
   spirit fire. The flint and steel loses 1 durability.
   - A **fire charge** works too (it's consumed), as does any modded item that can
     light campfires and candles.

Changed your mind before lighting it? **Sneak + right-click with an empty hand**
takes the fruit back.

Once lit, it can't be put out. It stays lit forever and keeps its colour even when
broken and placed again.

> Items that can start spirit fire come from the item tag `occultism:start_spiritfire`.
> By default that's only Demon's Dream Fruit; a modpack that adds items to the tag
> also makes them work here.

## Changing the colour

Right-click the **lit** chamber with a chalk, exactly like real spirit fire:

- The 16 coloured chalks (white, light gray, gray, black, brown, red, orange,
  yellow, lime, green, cyan, light blue, blue, purple, magenta, pink)
- **Rainbow Chalk** and **Void Chalk**

Only the pure chalks work (impure ones don't, same as spirit fire). The chalk is
**not used up**. The fire uses Occultism's own textures and colours, so it looks and
animates exactly like the real spirit fire.

## Crafting with it

- Only **hoppers and pipes** can put items in (Pipez, Logistics Network, any mod
  that uses NeoForge's item capability). Items **dropped on it do nothing**, and there's no
  screen to put them in by hand.
- It only accepts items that have an **`occultism:spirit_fire` recipe**, and only
  while it's **lit**. Anything else is refused and stays in the hopper or pipe.
- The conversion happens **the moment the item goes in**. A stack of 64 diamonds
  becomes 64 Spirit Attuned Gems at once.
- Results are kept in **4 internal stacks**. When they're full, the chamber only
  takes as many items as it has room for and refuses the rest, so nothing is lost.
- Pull the results out from **any side** with a hopper or pipe.
- It plays Occultism's ritual chime when it converts something, at most once a
  second.

Recipes are whatever the spirit fire does in your pack; JEI shows them in the
*Spirit Fire* category, where the chamber is listed as a catalyst.

## Light, size and sound

A lit chamber gives off light level **12**.

It's 14×14 pixels wide and a full block tall, with stone sounds. Any pickaxe breaks
it quickly, but no tool is needed for it to drop.

## Breaking it

- It drops **still lit** (or still holding the fruit) and **with its colour**. The
  tooltip says *"Lit"*. Place it again and it keeps working.
- The results stored inside drop on the ground.

## Crafting

Made by ritual on **Aviar's Circle** (the Foliot summoning pentacle). See [[Rituals]].
