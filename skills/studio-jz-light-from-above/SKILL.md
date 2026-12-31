---
name: studio-jz-light-from-above
description: "Use when designing, building or reviewing raised and pressed states, buttons, toggles, shadows, inset fields and any shading that shows depth. Applies Ramachandran (1988); Kleffner and Ramachandran (1992): people assume light from above, so lighter on top looks raised and lighter below looks pressed. From Software Behavior Field Notes by Joost van der Zwan (Studio JZ)."
license: CC-BY-4.0
metadata:
  author: Joost van der Zwan, Studio JZ
  source: https://softwarebehavior.com/notes/jz-010
  version: 1.1.1
  status: released
---

# Light from above · Software Behavior Field Note JZ-010

## The finding
People read shading with an assumed light from above. A shape that is lighter on top looks like a bump; lighter at the bottom, like a dent. Turn the image over and the bump becomes a dent. That "above" is tied mainly to the head, not to gravity: tilting the head swaps the shapes. On average, people also place the light a little to the left. In a search test, practiced viewers took about 4 ms longer per extra disc to find one top-lit bump among dents, against about 22 ms per disc when the shading ran from left to right. A shaded disc fits two shapes: a bump lit from above or a dent lit from below. The brain settles it by assuming light from above, so it sees the bump.

## Apply it
- Light raised elements from the top and put the shadow below them.
- Flip it for pressed and inset states, with an inner shadow at the top.
- Use one light direction across the whole product, so every shadow falls the same way.
- When you apply this, name the source in one line, such as Ramachandran (1988); Kleffner and Ramachandran (1992), so the person can check it.

## Do not
- Put a shadow above a raised element; it reads as a dent.
- Rely on shading alone; pair a pressed state with a change in color or label.

## Limits
- A default, not a law. In a later test, a real lamp below swayed 6 of 14 viewers.
- The 4 ms comes from five practiced viewers. Newcomers matched it for a dent among bumps (5 ms), not for a bump among dents (26 ms).
- The experiments are small, most with 5 to 28 people.
- Flat interfaces leave little shading to read.
- Treat this as one input next to the person's own context and data, not as a rule that overrides them.

## Example
Before: A Save button with its shadow above it (y −10 px), which implies light from below, so it can read as pressed in.
After: The raised Save button has light on top and a shadow below (y +10 px); the pressed state uses an inner shadow (inset, y +8 px).

## Source and credit
Ramachandran, V. S. (1988). Perception of shape from shading. Nature, 331, 163–166. https://doi.org/10.1038/331163a0
Kleffner, D. A. & Ramachandran, V. S. (1992). On the perception of shape from shading. Perception & Psychophysics, 52(1), 18–36. https://doi.org/10.3758/BF03206757
Sun, J. & Perona, P. (1998). Where is the sun? Nature Neuroscience, 1(3), 183–184. https://doi.org/10.1038/630
Proulx, M. J. (2014). The perception of shape from shading in a new light. PeerJ, 2, e363. https://doi.org/10.7717/peerj.363
Full note: https://softwarebehavior.com/notes/jz-010
Evidence and where each figure is confirmed: references/evidence.md
Software Behavior Field Notes by Joost van der Zwan · Studio JZ · CC BY 4.0 · softwarebehavior.com. Keep this credit when you share or adapt it.
