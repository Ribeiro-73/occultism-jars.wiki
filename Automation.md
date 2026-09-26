# Automation

All three blocks work with **hoppers** and with any mod that moves items through
NeoForge's item capability: **Pipez**, **Logistics Network** and so on, on both
Minecraft 1.21.1 and 26.1.2. No filters are
needed on your side; each block refuses what it can't use.

## Spirit Jar and Holographic Base

They expose three slots to machines:

| Slot | Machines can insert | Machines can extract |
|------|---------------------|----------------------|
| Input | ✔ only items the spirit can process right now | ✘ |
| Output 1 | ✘ | ✔ |
| Output 2 | ✘ | ✔ |

- Every side works the same: insert from the top, a side or the bottom, extract
  from any side. The usual layout is a hopper on top and one underneath.
- The **Holographic Base** accepts pipes and hoppers on **both halves**, top and
  bottom.
- The input can only be taken out **by hand** (in the screen), by releasing the
  spirit or taking the gem out, or by breaking the block.
- A block with **no spirit** (empty jar, base without a gem) accepts nothing.

### What counts as "can process"

- Crusher: has an `occultism:crushing` recipe for the spirit's tier.
- Crystallizer: has an `occultism:crystallize` recipe for the spirit's tier.
- Smelter: has a furnace, blast furnace, smoker or campfire recipe.
- Traders: has an `occultism:spirit_trade` recipe for that trader.
- Demonic partners: a potion or suspicious stew with at least one good, non-instant
  effect, cursed honey, or food with a smoker recipe.

### Mixed inputs

The input is one slot, so the spirit works on one kind of item at a time. When the
stack runs out, the next valid item can go in. If you feed several kinds of ore
through the same pipe, they're simply processed one stack after the other.

### When outputs fill up

If neither output slot can take the next result, the spirit stops and its progress
bar goes back to zero. It starts again as soon as something pulls the outputs.
Nothing is dropped on the floor.

## Spirit Fire Chamber

| Slot | Machines can insert | Machines can extract |
|------|---------------------|----------------------|
| Input | ✔ items with an `occultism:spirit_fire` recipe, only while lit | ✘ (always shows empty) |
| Results 1–4 | ✘ | ✔ |

- Items are converted **the moment they go in**; there's no waiting.
- When the 4 result stacks are full, the chamber takes only what fits and refuses
  the rest, so the hopper or pipe keeps it.
- Any side works for both inserting and extracting.

## Throughput tips

- A higher tier on a Holographic Base is faster and, for crushers and
  crystallizers, gives more output.
- Several jars or bases side by side, fed from the same pipe, work in parallel.
- Occultism's `operationCount` makes a spirit take several items per cycle.
- The mod's `jarTimeMultiplier` speeds up all jars and bases at once.

Formulas and numbers: [[Speed and Output]].
