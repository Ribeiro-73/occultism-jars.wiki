# Speed and Output

The jar and the base have **no speed or output numbers of their own**. Every tick they
read the same values from Occultism's `occultism-server.toml` that the spirit uses
in the world, and add one optional multiplier from this mod.

Change the Occultism config and spirits in jars and bases follow it straight away,
just like the ones walking around.

## Where the numbers live

`occultism-server.toml`, section `[spirit_job]`:

- Singleplayer: `saves/<world>/serverconfig/occultism-server.toml`
- Server: `world/serverconfig/occultism-server.toml`
- To seed new worlds: `defaultconfigs/occultism-server.toml`

### Crushers and crystallizers

Sub-sections `crusher_tier1` … `crusher_tier4` and `crystal_tier1` … `crystal_tier4`:

| Key | Meaning |
|-----|---------|
| `tier` | Which recipe tier this spirit may do |
| `timeMultiplier` | Multiplies the recipe's time. **Lower = faster** |
| `outputMultiplier` | Multiplies the result count (unless the recipe opts out) |
| `operationCount` | How many items are processed per cycle |

### Smelters

Sub-sections `smelter_tier1` … `smelter_tier4`: `timeMultiplier`, `operationCount`.
There's no `tier` or `outputMultiplier` for smelters.

### Traders

Sub-sections `trader_otherstone`, `trader_otherrock`, `trader_sapling`, `trader_gem`
(the Gambler):

| Key | Meaning |
|-----|---------|
| `operationTimer` | Ticks per trade |
| `operationCount` | How many items are traded per cycle |

## Occultism's default values

### Crusher

| Section | Spirit | tier | timeMultiplier | outputMultiplier | operationCount |
|---------|--------|------|----------------|------------------|----------------|
| `crusher_tier1` | Foliot | 1 | 2.0 | 1.0 | 1 |
| `crusher_tier2` | Djinni | 2 | 1.0 | 1.5 | 1 |
| `crusher_tier3` | Afrit | 3 | 0.5 | 2.0 | 1 |
| `crusher_tier4` | Marid | 4 | 0.3 | 3.0 | 1 |

### Crystallizer

| Section | Spirit | tier | timeMultiplier | outputMultiplier | operationCount |
|---------|--------|------|----------------|------------------|----------------|
| `crystal_tier1` | Foliot | 1 | 1.0 | 1.0 | 1 |
| `crystal_tier2` | Djinni | 2 | 0.5 | 1.5 | 1 |
| `crystal_tier3` | Afrit | 3 | 0.3 | 2.0 | 1 |
| `crystal_tier4` | Marid | 4 | 0.1 | 3.0 | 1 |

### Smelter

| Section | Spirit | timeMultiplier | operationCount |
|---------|--------|----------------|----------------|
| `smelter_tier1` | Foliot | 1.0 | 1 |
| `smelter_tier2` | Djinni | 0.5 | 1 |
| `smelter_tier3` | Afrit | 0.1 | 1 |
| `smelter_tier4` | Marid | 0.01 | 1 |

### Traders

| Section | Trader | operationTimer | operationCount |
|---------|--------|----------------|----------------|
| `trader_otherstone` | Otherstone Trader | 10 | 4 |
| `trader_otherrock` | Otherrock Trader | 10 | 4 |
| `trader_sapling` | Otherworld Sapling Trader | 20 | 1 |
| `trader_gem` | Gambler | 200 | 16 |

These are Occultism's defaults; your modpack may have changed them.

## The formulas

`jarTimeMultiplier` comes from this mod's config (default `1.0`, see
[[Configuration]]). Progress goes up by 1 every tick (20 per second).

### Crusher and crystallizer

```
items       = min(operationCount, items in the input)
outMult     = recipe ignores the multiplier ? 1.0 : outputMultiplier
result      = floor(recipe result count × items × outMult)
ticks       = max(1, ceil(recipe time × timeMultiplier × jarTimeMultiplier))
```

Some recipes are marked to ignore the crushing/crystallizing multiplier; they never
get the output bonus, in a block or in the world.

### Smelter

```
items       = min(operationCount, items in the input)
result      = recipe result count × items
ticks       = max(1, ceil(cooking time × timeMultiplier × jarTimeMultiplier))
```

"Cooking time" is the furnace/blast furnace/smoker/campfire recipe's own time.

### Traders

```
items       = min(operationCount, items in the input)
result      = traded result count × items
ticks       = max(1, ceil(operationTimer × jarTimeMultiplier))
```

### Demonic partners

A fixed **20 ticks (1 second)** per item. Not affected by `jarTimeMultiplier`.

## Worked example: crushing

A typical ore → dust recipe: 200 ticks, 2 dust. Default config, `jarTimeMultiplier = 1.0`:

| Spirit | Where | Time per ore | Dust per ore |
|--------|-------|--------------|--------------|
| Foliot | jar or base | 200 × 2.0 = **400 ticks (20 s)** | floor(2 × 1.0) = **2** |
| Djinni | jar or base | 200 × 1.0 = **200 ticks (10 s)** | floor(2 × 1.5) = **3** |
| Afrit  | base only | 200 × 0.5 = **100 ticks (5 s)** | floor(2 × 2.0) = **4** |
| Marid  | base only | 200 × 0.3 = **60 ticks (3 s)** | floor(2 × 3.0) = **6** |

## Making things faster

- **Everything, world spirits included:** lower `timeMultiplier` (or raise
  `operationCount`/`outputMultiplier`) in `occultism-server.toml`.
- **Only jars and bases:** lower `jarTimeMultiplier` in `occultismjars-common.toml`.
  `0.5` makes every jar and base twice as fast. It doesn't change output amounts
  and doesn't touch spirits in the world.
