# For Developers

## Building from source

The two Minecraft versions live on separate branches:

| Minecraft | Branch | JDK |
|-----------|--------|-----|
| 1.21.1 | `master` | 21 |
| 26.1.2 | `port-26.1.2` | 25 (Gradle downloads it by itself if it's missing) |
| 26.1.2 for NeoForge 26.1.2.106 / Occultism 1.249.0 | `port-26.1.2-neo106` | 25 |

```bash
git clone https://github.com/Ribeiro-73/occultism-jars
cd occultism-jars
git checkout port-26.1.2   # only for Minecraft 26.1.2 (or port-26.1.2-neo106)
./gradlew build
```

The jar lands in `build/libs/occultismjars-<version>.jar`.

Occultism and JEI are `compileOnly`, pulled from Modrinth's and BlameJared's mavens;
versions are pinned in `gradle.properties` (`occultism_version`, `jei_version`,
`neo_version`).

### Running in dev

```bash
./gradlew runClient
```

Occultism and its dependencies must be in `run/client/mods/` for the addon to load
at runtime:

- **1.21.1:** Occultism, Modonomicon, Curios, GeckoLib, SmartBrainLib
- **26.1.2:** Occultism, Modonomicon, Curios, GeckoLib (on the `neo106` branch:
  Modonomicon 2.6.0 or older)

`./gradlew runGameTestServer` (with the same mods in `run/gameTestServer/mods/`)
starts a headless server, loads every recipe, loot table and tag, and stops. It's a
quick way to catch broken data files.

## Ids

| Thing | Id |
|-------|----|
| Blocks / items | `occultismjars:spirit_jar`, `occultismjars:holographic_base`, `occultismjars:spirit_fire_chamber` |
| Block entities | same ids as the blocks |
| Menu | `occultismjars:spirit_worker` (shared by the jar and the base) |
| Data component | `occultismjars:contained_spirit` |
| Ritual recipes | `occultismjars:ritual/craft_spirit_jar`, `…/craft_holographic_base`, `…/craft_spirit_fire_chamber` |
| Ritual dummy items | `occultismjars:ritual_dummy/craft_spirit_jar`, `…/craft_holographic_base`, `…/craft_spirit_fire_chamber` |

The ids are the same on both Minecraft versions.

## Stored data

### Spirit Jar

The trapped spirit is the data component **`occultismjars:contained_spirit`**
(a `CompoundTag`, persistent and synced), on the jar item and on the block entity:

```
{
  tier:   int,      // from the job id, e.g. crush_tier2 -> 2
  job:    string,   // "crusher" | "smelter" | "crystallizer"
  entity: string,   // "occultism:foliot" etc.
  data:   { ... },  // the spirit's full entity save, including "id"
  heldItem: { ... } // only between capture and placing: the item it was working on
}
```

The loot table copies it with `minecraft:copy_components` (`source: block_entity`).

### Holographic Base

The block entity keeps the **whole gem** as an `ItemStack` under `gem`. The spirit
is read from the gem's `minecraft:entity_data`. Its job comes from
`spiritJob.factoryId` (demonic partners are recognised by entity id instead).

Occultism spirits keep their main hand in **slot 0 of their own `inventory`**, not in
the vanilla hand slots; that's where the base puts and reads the work item.

### Spirit Fire Chamber

Block state: `stage` (`empty` / `datura` / `lit`) and `color` (Occultism's spirit fire
colour property). The loot table uses `minecraft:copy_state` for both. The block
entity stores the 4 result stacks under `outputs`.

## Differences between the versions

Same features and ids; what changes is how Minecraft and NeoForge work underneath.

| | 1.21.1 | 26.1.2 |
|--|--------|--------|
| Gem data | `minecraft:entity_data` is custom data with the full entity, `id` included | `minecraft:entity_data` is typed entity data: the entity type is kept apart and the saved data has **no `id`**; the base puts it back when reading |
| Spirit's hand item in the gem | `inventory` holds an item handler save | `inventory.stacks` (Occultism uses NeoForge's transfer API) |
| Block entity inventories | item handler saves (`inventory`, `outputs`) | resource handler saves (`inventory.stacks`, `outputs.stacks`) |
| Automation | `Capabilities.ItemHandler.BLOCK` (`IItemHandler`) | `Capabilities.Item.BLOCK` (`ResourceHandler<ItemResource>`, with transactions) |
| Rendering | classic block entity renderers | render states + submit; the hologram is recorded once and drawn as custom geometry |
| Screen | Occultism's `inventory_spirit.png` | vanilla `horse.png` frame + `container/slot` sprites |
| Item models | `models/item/*.json` | also `items/*.json` item definitions |

### Ritual recipe format

The recipes are the same rituals with the same ingredients, written in each version's
format.

**1.21.1** uses ingredient objects:

```json
"activation_item": { "item": "occultism:book_of_binding_bound_foliot" },
"ingredients": [
  { "tag": "c:glass_blocks/colorless" },
  { "item": "occultism:spirit_attuned_gem" }
]
```

**26.1.2** uses plain strings, with `#` for tags:

```json
"activation_item": "occultism:book_of_binding_bound_foliot",
"ingredients": [
  "#c:glass_blocks/colorless",
  "occultism:spirit_attuned_gem"
]
```

Component ingredients also changed. The base ritual needs an **empty** Soul Gem and a
**water** bottle:

- **1.21.1:** `{"type": "neoforge:components", "items": "occultism:soul_gem",
  "components": {}, "strict": true}`
- **26.1.2:** `{"neoforge:ingredient_type": "neoforge:components", "items":
  "occultism:soul_gem", "components": {"!minecraft:entity_data": {}}}`

On 26.1.2 the key is `neoforge:ingredient_type` instead of `type`, and `"strict": true`
means *every* component of the item has to be listed, so an empty list never
matches. Use `"!component": {}` to require that a component is **absent**.

## Code map

| Class | What it does |
|-------|--------------|
| `SpiritWorkerBlockEntity` | Shared by jar and base: inventory, automation view, the job logic (`findWork`), recipe cache, menu, display entity |
| `SpiritJarBlockEntity`, `HolographicBaseBlockEntity` | Where the spirit comes from (jar component / gem) |
| `SpiritJob` | The supported jobs, their tiers and how they're recognised |
| `HologramMesh` | Records the posed model once, redraws it as the purple hologram |
| `SpiritFireChamberBlockEntity` | Instant spirit fire conversion, 4-stack buffer |
| `SpiritWorkerMenu` / `SpiritWorkerScreen` | The shared screen |
| `CaptureHandler` | Catching a spirit with an empty jar |
| `JeiCompat` | Catalysts and transfer handlers |

Job numbers are read from `Occultism.SERVER_CONFIG.spiritJobs` every tick, so the
blocks always match the spirits in the world. Recipes are looked up on the server
only.

## Overriding

- **Rituals:** `data/occultismjars/recipe/ritual/*.json` (Occultism `occultism:ritual`
  recipes). Override with a datapack or KubeJS, in the format of your Minecraft
  version (see above).
- **Models / textures:** `assets/occultismjars/…`.
  - **Spirit Jar:** `block/spirit_jar` (glass body, neck and lid), outline 8×8×15
    pixels.
  - **Holographic Base:** 34 pixels tall, split in two models. `block/holographic_base`
    is the lower block (rotated by the blockstate, front facing north);
    `block/holographic_base_upper` holds the parts above the first block and isn't
    rotated. The panel in front is where the gem is drawn.
  - **Spirit Fire Chamber:** a multipart blockstate (frame, fruit, and one fire model
    per colour group, tinted with Occultism's spirit fire colours).
- **Languages:** `assets/occultismjars/lang/{en_us,pt_br}.json`.

## Issues / PRs

<https://github.com/Ribeiro-73/occultism-jars/issues>
