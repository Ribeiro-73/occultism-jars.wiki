# JEI Integration

Optional. Loads only if JEI **19.0.0+** is present; the mod runs fine without it.

## Catalyst

The **Crusher Jar** is registered as a catalyst for Occultism's **Crushing**
category. Look up the jar in JEI and hit the recipe key (`R` by default) — or
click the jar shown next to a crushing recipe — to see every crushing recipe it
can run.

## Recipe transfer

With the jar's screen open, hover a crushing recipe in JEI and click the **`+`**
button. JEI moves the matching ingredient from your inventory into the jar's
input slot.

The transfer targets the input slot only (slot index 0); the two output slots are
never filled by transfer.

## Notes

- The plugin matches Occultism's crushing category by its id (`occultism:crushing`),
  so it stays wired up across Occultism updates without a hard code dependency on
  Occultism's JEI classes.
- No custom JEI category is added — crushing recipes are Occultism's, shown in
  Occultism's own layout.
