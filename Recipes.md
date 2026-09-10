# Recipes

Both are plain shaped crafting recipes — they work in a vanilla crafting table
with no advancement or research needed. (Occultism items still have to be
obtained the Occultism way first.)

## Crusher Jar

`occultismjars:crusher_jar` ×1

|   |   |   |
|:-:|:-:|:-:|
| Glass | Otherplanks Slab | Glass |
| Glass | Spirit Attuned Gem | Glass |
| Glass | Glass | Glass |

- **Glass** — `minecraft:glass`
- **Otherplanks Slab** — `occultism:otherplanks_slab`
- **Spirit Attuned Gem** — `occultism:spirit_attuned_gem`

## Demon Extractor Blade

`occultismjars:demon_extractor_blade` ×1

|   |   |   |
|:-:|:-:|:-:|
|  |  | Spirit Attuned Gem |
|  | Spirit Attuned Gem |  |
| Stick |  |  |

- **Stick** — `minecraft:stick`
- **Spirit Attuned Gem** — `occultism:spirit_attuned_gem` ×2

## Changing the recipes

They're just JSON at `data/occultismjars/recipe/crusher_jar.json` and
`.../demon_extractor_blade.json`. Override them with a datapack or KubeJS if you
want different ingredients.
