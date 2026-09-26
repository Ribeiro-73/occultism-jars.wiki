# JEI Integration

Optional. It loads only when JEI is installed (**19.0.0** or newer on Minecraft
1.21.1, **29.0.0** or newer on 26.1.2); the mod works the same without it.

## Catalysts

The blocks are listed in Occultism's own JEI categories, next to Occultism's spirits:

| Category | Listed blocks |
|----------|---------------|
| Crushing (`occultism:crushing`) | Spirit Jar, Holographic Base |
| Crystallizing (`occultism:crystallize`) | Spirit Jar, Holographic Base |
| Spirit Trade (`occultism:spirit_trade`) | Holographic Base (traders don't fit in jars) |
| Spirit Fire (`occultism:spirit_fire`) | Spirit Fire Chamber |

Look up a block in JEI and press the uses key (`U` by default) to see everything it
can run.

The jar and the base are **not** listed in the furnace, blast furnace, smoker or
campfire categories, even though a smelter spirit inside them uses those recipes.
They only cook with a smelter (or a demonic partner) inside, so listing them there
would make them look like furnaces.

## The `+` button

With a jar's or base's screen open, click **`+`** on a recipe in JEI and the
ingredient moves from your inventory into the input slot. It works for:

- Crushing, Crystallizing, Spirit Trade
- Smelting, Blasting, Smoking, Campfire cooking

The input slot still only accepts what the spirit inside can process, so `+` on a
recipe the spirit can't do won't move anything.

The Spirit Fire Chamber has no screen, so there's no `+` for it.

## Rituals

The three rituals are Occultism ritual recipes, shown in Occultism's *Ritual*
category with their pentacle. See [[Rituals]].
