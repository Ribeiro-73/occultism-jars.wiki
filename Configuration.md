# Configuration

The mod has one config file: **`occultismjars-common.toml`**, in the instance's
`config/` folder. It's a COMMON config: the same for every world, and on a server it
must be set on the server.

```toml
#Whether a spirit jar plays a sound while it works.
playCrushingSound = true

#Whether the captured spirit is drawn inside the jar and in its screen.
renderTrappedSpirit = true

#Extra multiplier on a jar's crushing time, on top of Occultism's per-tier setting. Lower is faster.
#Range: 0.05 ~ 20.0
jarTimeMultiplier = 1.0

#A demonic partner on a holographic base only uses the next potion once the owner's effect
#has less than this many seconds left.
#Range: 1 ~ 3600
potionRefreshSeconds = 30
```

| Option | Default | What it does |
|--------|---------|--------------|
| `playCrushingSound` | `true` | Work sounds of jars and bases (crunching, fire, amethyst, trader chime, brewing). `false` makes them silent. The Spirit Fire Chamber's chime is not affected. |
| `renderTrappedSpirit` | `true` | Draws the spirit inside the jar, the hologram on the base, and the portrait in the screen. `false` hides all of them. Nothing else changes. |
| `jarTimeMultiplier` | `1.0` | Multiplies the time of **every** job in jars **and** bases (crushing, smelting, crystallizing, trading), on top of Occultism's own values. **Lower = faster.** Doesn't affect demonic partners, output amounts, or spirits in the world. |
| `potionRefreshSeconds` | `30` | A demonic partner waits until one of the owner's effects has less than this many seconds left before using the next potion. See [[Demonic Partners]]. |

Despite the old names (`playCrushingSound`, `jarTimeMultiplier`), both options apply
to every job and to the Holographic Base too.

Everything else (speed per tier, output multipliers, batch sizes) comes from
Occultism's own `occultism-server.toml`. See [[Speed and Output]].

## Changing it while playing

NeoForge reloads the file when it's saved, so changes normally apply without a
restart. If one doesn't seem to, restart the world or server. The cosmetic options
(`playCrushingSound`, `renderTrappedSpirit`) are always safe to change.

In game: **Mods → Occultism Jars → Config** edits the same file.
