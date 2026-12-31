# Decisions

What we settled, why, and what we chose against. Newest first.
Design decisions made before this file existed are in the Figma file, on page "00 · Decisiones y notas".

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
