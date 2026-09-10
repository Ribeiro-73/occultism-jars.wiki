# Demon Extractor Blade

An item that releases the spirit trapped in a Crusher Jar.

## Crafting

```
. . g       g = Spirit Attuned Gem (occultism:spirit_attuned_gem)
. g .       s = Stick
s . .
```

A diagonal blade shape: stick in the bottom-left, two Spirit Attuned Gems running
up the diagonal. Yields one blade. It stacks to 1.

## Use

Right-click a **filled** Crusher Jar with the blade:

1. The trapped spirit is recreated as a live entity from its stored data.
2. Whatever is in the jar's **input slot** is placed into the spirit's hand, so it
   resumes crushing that exact item where it left off. (If for some reason the
   stored entity isn't a living creature, the item just pops out on top of the
   jar instead.)
3. The spirit spawns one block above the jar and keeps its Crusher job — it
   carries on working wherever it lands.
4. A bottle-empty sound plays and the jar is now empty.

Right-clicking an **empty** jar with the blade does nothing.

## Why use it instead of breaking the jar

Breaking the jar keeps the spirit in the item too — both are valid. The blade is
for when you want the spirit **loose in the world again** (to reassign its job, to
move it through a door, to put it back on a floor crusher setup) without breaking
your block.
