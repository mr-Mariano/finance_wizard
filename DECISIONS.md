# Decisions

What we settled, why, and what we chose against. Newest first.
Design decisions made before this file existed are in the Figma file, on page "00 · Decisiones y notas".

## 2026-12-31: Badge tint is a brighter yellow, with dark text in light mode

**Decision:** Riesgo uses a tint of yellow #FFB900. In light mode the label of both badges is near-black (#191919), and the icon keeps the status color: amber #9A6700 for Riesgo, red #C9372C for Faltante. In dark mode the label and icon use the bright status color.

**Why:** The first mockup's amber looked dull. The brighter yellow is too pale for text or icons on white, so in light mode it is only the background.

**Options considered:**

| Option | Gain | Cost |
| --- | --- | --- |
| Yellow tint, dark text (chosen) | Clearly yellow, label contrast about 15 to 1 | Light-mode labels lose their color |
| Solid yellow, dark text | Shows the exact yellow, contrast about 10 to 1 | The loudest thing on Home |
| Yellow tint, yellow text | One color throughout | Contrast about 1.5 to 1, too low to read |

**What it changes:** Refines "Status badges use a flat tinted pill" below.

**Status:** Chosen. The amber icon is a proposal to check in the Figma copy. Not yet applied in Figma.

## 2026-12-31: Status badges use a flat tinted pill

**Decision:** The Riesgo and Faltante badges on Home become flat pills with a light amber or red tint. The glow, raised edge and shadow go away.

**Why:** The glowing badges looked out of place next to the flat, neutral screens.

**Options considered:**

| Option | Gain | Cost |
| --- | --- | --- |
| Flat tinted pill (chosen) | Easiest to notice, closest to the earlier badge | Needs an exception to the neutral background rule |
| Flat grey pill, colored icon | Matches the sync error message | A shortfall and a sync error look similar |
| No pill, icon in the sentence | Calmest, saves a line | Easier to miss |

**What it changes:**

- Replaces the glowing badge approved on 2026-09-30.
- Adds one exception to the 2026-09-29 rule that backgrounds are only white or neutral grey: status badges may use a tint.

**Status:** Chosen, not yet applied in Figma.
