# Rituals

All three blocks are made with Occultism **crafting rituals**, the same way Occultism
makes its own ritual items: draw the pentacle with chalk, place the Golden
Ritual Bowl in the middle and the ingredients in Sacrificial Bowls around it,
then right-click the golden bowl with the activation book.

When the ritual finishes, the block is created at the golden bowl, like any other
Occultism craft ritual. JEI shows every ritual with its pentacle and ingredients:
look up the block and open its ritual recipe.

Nothing needs to be sacrificed and no spirit is summoned.

## Spirit Jar

| | |
|--|--|
| Pentacle | **Aviar's Circle** (`occultism:summon_foliot`), the Foliot summoning circle |
| Activation item | **Book of Binding: Foliot (Bound)** |
| Ingredients | 2× Glass (plain, uncoloured) · Spirit Attuned Gem · Otherplanks |
| Result | 1 Spirit Jar |

## Holographic Base

| | |
|--|--|
| Pentacle | **Fatma's Incentivized Attraction** (`occultism:summon_marid`), the Marid summoning circle |
| Activation item | **Book of Binding: Marid (Bound)** |
| Ingredients | Soul Gem (**empty**) · Water Bottle · Block of Iesnium · Furnace · Block of Raw Iron · Silver Sacrificial Bowl · Spirit Attuned Crystal · Amethyst Cluster |
| Result | 1 Holographic Base |

- The Soul Gem must be **empty**. A gem with a mob inside is not accepted as an
  ingredient, so you can't lose a spirit to the ritual by accident.
- The Water Bottle must be a **water** bottle (not another potion).

## Spirit Fire Chamber

| | |
|--|--|
| Pentacle | **Aviar's Circle** (`occultism:summon_foliot`), the Foliot summoning circle |
| Activation item | **Book of Binding: Foliot (Bound)** |
| Ingredients | Flint and Steel · Demon's Dream Fruit · Spirit Attuned Gem · Glass (plain, uncoloured) |
| Result | 1 Spirit Fire Chamber |

## Changing the recipes

They are normal Occultism ritual recipes in the mod's data:

- `data/occultismjars/recipe/ritual/craft_spirit_jar.json`
- `data/occultismjars/recipe/ritual/craft_holographic_base.json`
- `data/occultismjars/recipe/ritual/craft_spirit_fire_chamber.json`

A datapack (or KubeJS) can override them like any recipe. The file format is a
little different between Minecraft 1.21.1 and 26.1.2; see
[For Developers](For-Developers#differences-between-the-versions).
