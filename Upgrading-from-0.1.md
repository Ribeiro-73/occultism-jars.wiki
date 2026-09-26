# Upgrading from 0.1

Version **0.2** reworked the mod. Read this before updating an existing world or
server.

Version 0.1 only existed for Minecraft **1.21.1**, so this page is about updating a
1.21.1 world from 0.1 to 0.2. Moving to Minecraft 26.1.2 is covered on
[[Minecraft Versions]].

## ⚠️ Start a new world, or empty your jars first

The old **Crusher Jar** was renamed to **Spirit Jar**, with a new block id
(`occultismjars:spirit_jar` instead of `occultismjars:crusher_jar`). Minecraft can't
carry the old block over:

- Crusher Jars placed in the world **disappear** when the world loads with 0.2.
- Crusher Jar items in inventories and chests **disappear** too.
- **A spirit inside an old jar is lost with it.**

Before updating an existing world, **release every spirit** from its Crusher Jar
with the Demon Extractor Blade (in 0.1) and take the items out. After updating,
catch them again with the new Spirit Jar.

## What changed

- **Crusher Jar → Spirit Jar.** It now also holds smelters and crystallizers, not
  just crushers.
- **Jars only take tiers 1 and 2** (Foliot and Djinni). Afrit and Marid now go on
  the new **Holographic Base**.
- **Demon Extractor Blade removed.** Sneak + right-click the jar with an empty hand
  to release the spirit.
- **The screen opens with a plain right-click** (it used to be sneak + right-click).
- **Crafted by ritual.** The crafting-table recipe is gone; see [[Rituals]].
- The jar faces you when placed, and the spirit inside faces you too.

## New

- **[[Holographic Base]]:** runs a spirit from a Soul Gem or Trinity Gem, any tier,
  shown as a purple hologram.
- **Smelters and crystallizers** work in jars and on bases.
- **Traders** (Otherstone, Otherrock, Otherworld Sapling, Gambler) work on bases.
- **[[Demonic Partners]]:** potions for the owner that last much longer, food and
  honey hearts, on bases.
- **[[Spirit Fire Chamber]]:** spirit fire in a block, fed by hoppers and pipes.
- New config option `potionRefreshSeconds`.
- Needs **NeoForge 21.1.249** or newer (on Minecraft 1.21.1).
- Also available for **Minecraft 26.1.2** (see [[Minecraft Versions]]).
