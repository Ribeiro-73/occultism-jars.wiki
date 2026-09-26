# Holographic Base

A two-block-tall stand with a **gem holder**. Put a Soul Gem or Trinity Gem holding
a working spirit on it and the spirit does its job inside the base, shown as a
purple hologram. Unlike the [[Spirit Jar]], the base runs **every tier**, and also
runs **traders** and **demonic wives/husbands**.

## Placing it

- It is **2 blocks tall and 1 wide**. It needs the block above to be free (air,
  grass, water…); otherwise it can't be placed.
- It faces you when placed. The hologram and the gem face the same way.
- Both halves are part of the same block: you can click either one, and breaking
  either one removes both.

## Which gems it accepts

Right-click the base holding a **Soul Gem** or **Trinity Gem** with a spirit inside.

| Spirit in the gem | Works on the base? |
|-------------------|--------------------|
| Crusher (Foliot, Djinni, Afrit, Marid) | ✔ all four tiers |
| Smelter (all tiers) | ✔ |
| Crystallizer (all tiers) | ✔ |
| Otherstone Trader, Otherrock Trader, Otherworld Sapling Trader, Gambler | ✔ |
| Demonic Wife / Demonic Husband | ✔ (see [[Demonic Partners]]) |
| Any other spirit or mob, or an empty gem | ✘ *"This gem doesn't hold a working spirit"* |

How to get a spirit into a gem: right-click it with an empty Soul Gem (or a Trinity
Gem). That's plain Occultism behaviour. The Trinity Gem can also hold bosses, but
bosses have no job, so the base won't take them.

## Controls

| Action | What happens |
|--------|--------------|
| **Right-click holding an accepted gem** | The gem goes into the holder (one gem from the stack) |
| **Right-click** (empty hand, or holding anything else) | Opens the screen |
| Right-click with a gem when a gem is already in | Opens the screen; take the first gem out before swapping |
| **Sneak + right-click** with **both hands empty** | Takes the gem back into your main hand |
| Hopper / pipe into either half | Fills the input slot (see [[Automation]]) |

## The gem and the spirit's work

The base never changes the spirit itself. The gem you take out is the same gem you
put in, with the same spirit: same job, tier, name, owner and settings. The only
thing that moves is **the item the spirit is working on**:

- **Putting a gem in:** if the spirit was holding an item (it was caught in the
  middle of a job), that item becomes the base's input and the spirit carries on
  with it. This only happens if the input slot is empty.
- **Taking a gem out:** whatever is in the input slot goes back **into the spirit's
  hand, inside the gem**. Release the gem on the ground the normal Occultism way
  and the spirit comes out holding that stack and keeps working on it. Put the gem
  on a base again and the stack returns to the input.
- **Demonic partners** don't hold work items. Whatever is left in the input
  (potions, food…) goes back **to your inventory** when you take the gem out.
- **Outputs always stay in the base**, whoever put them there. Pull them out by
  hand or with a hopper.

## The hologram

- The spirit is shown **purple, see-through and glowing** (it doesn't get darker at
  night or in the shade).
- It's **static**: the model is posed once, facing you, and never animates.
- It's scaled to fit the empty space between the bottom and top plates and centred
  in it, whatever the spirit's size (a Marid with its trident fits too).
- It's cheap to draw: the spirit's model is recorded once when the gem goes in and
  redrawn from that recording every frame, so the spirit's animations never run.
- Visible up to 32 blocks away. Turned off together with the jar's spirit by
  `renderTrappedSpirit` (see [[Configuration]]).
- The **screen's portrait** shows the spirit in its normal colours.

## The screen

Same layout as the jar (see [Spirit Jar](Spirit-Jar#the-screen)): input, two outputs,
progress bar, portrait (with the horse-inventory frame on Minecraft 26.1.2). The title is just the spirit, e.g. *"Marid Crusher"* or
*"Demonic Wife"*, or *"Holographic Base"* when there's no gem.

The input slot only takes items the spirit can process. With no gem, it takes
nothing.

## Breaking it

- The base drops as an item (no data kept on it).
- Before anything drops, the input goes back into the spirit's hand inside the gem
  (for working spirits), exactly like taking the gem out.
- Then the **gem**, the **outputs** and anything left in the input drop on the
  ground.
- In creative mode, breaking the top half doesn't drop a second base.

## Speed and output

Same numbers as the spirit working in the world, read live from Occultism's config.
See [[Speed and Output]] and [[Spirit Jobs]].

## Crafting

Made by ritual on **Fatma's Incentivized Attraction** (the Marid summoning
pentacle). See [[Rituals]].
