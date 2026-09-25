# For Developers

## Building from source

Requires **JDK 21**.

```bash
git clone https://github.com/Ribeiro-73/occultism-jars
cd occultism-jars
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

Occultism and its dependencies (Modonomicon, Curios, GeckoLib, SmartBrainLib) must
be in `run/client/mods/` for the addon to load at runtime.

## Ids

| Thing | Id |
|-------|----|
| Blocks / items | `occultismjars:spirit_jar`, `occultismjars:holographic_base`, `occultismjars:spirit_fire_chamber` |
| Block entities | same ids as the blocks |
| Menu | `occultismjars:spirit_worker` (shared by the jar and the base) |
| Data component | `occultismjars:contained_spirit` |
| Ritual recipes | `occultismjars:ritual/craft_spirit_jar`, `…/craft_holographic_base`, `…/craft_spirit_fire_chamber` |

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
vanilla `HandItems`; that's where the base puts and reads the work item.

### Spirit Fire Chamber

Block state: `stage` (`empty` / `datura` / `lit`) and `color` (Occultism's spirit fire
colour property). The loot table uses `minecraft:copy_state` for both. The block
entity stores the 4 result stacks under `outputs`.

## Code map

| Class | What it does |
|-------|--------------|
| `SpiritWorkerBlockEntity` | Shared by jar and base: inventory, automation view, the job logic (`findWork`), recipe cache, menu, display entity |
| `SpiritJarBlockEntity`, `HolographicBaseBlockEntity` | Where the spirit comes from (jar component / gem) |
| `SpiritJob` | The supported jobs, their tiers and how they're recognised |
| `HologramMesh` | Records the posed model once, redraws it as the purple hologram |
| `SpiritFireChamberBlockEntity` | Instant spirit fire conversion, 4-stack buffer |
| `SpiritWorkerMenu` / `SpiritWorkerScreen` | The shared screen |
| `JeiCompat` | Catalysts and transfer handlers |

Job numbers are read from `Occultism.SERVER_CONFIG.spiritJobs` every tick, so the
blocks always match the spirits in the world.

## Overriding

- **Rituals:** `data/occultismjars/recipe/ritual/*.json` (Occultism `occultism:ritual`
  recipes). Override with a datapack or KubeJS.
- **Models / textures:** `assets/occultismjars/…`. The base model is a single
  16×32×16 model on the lower block (`block/holographic_base`), front facing north;
  the upper half uses an empty model. The chamber is a multipart blockstate (frame,
  fruit, and one fire model per colour group).
- **Languages:** `assets/occultismjars/lang/{en_us,pt_br}.json`.

## Issues / PRs

<https://github.com/Ribeiro-73/occultism-jars/issues>
