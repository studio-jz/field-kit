---
name: studio-jz-concentric-corners
description: "Use when designing, building or reviewing nested cards, tiles and buttons inside cards, sheets with inner panels and any rounded shape inside another. Applies circle geometry; Apple SwiftUI documentation: copying the outer radius inside widens the corner gap by about 41%; subtracting the padding keeps it even. From Software Behavior Field Notes by Joost van der Zwan (Studio JZ)."
license: CC-BY-4.0
metadata:
  author: Joost van der Zwan, Studio JZ
  source: https://softwarebehavior.com/notes/jz-009
  version: 1.0.0
  status: in-review
---

# Concentric corners · Software Behavior Field Note JZ-009

## The finding
Copy the outer corner radius onto a card nested inside it, and the gap between the two is wider in the corners than along the sides: about 41% wider, whatever the radius. Subtract the padding instead (inner radius = outer radius − padding) and both curves share one center, so the gap stays even all the way around. A card with a 24 pt radius and 8 pt padding gets a 16 pt inner corner; if the padding is as big as the radius or bigger, the inner corner is square. Since iOS 26, SwiftUI's ConcentricRectangle derives the inner corner from its container. A circle inset around the same center keeps that center, and its radius shrinks by the inset, so two concentric arcs stay the same distance apart. Two arcs with the same radius sit on different centers; at the diagonal they are √2 times the padding apart. This is geometry, not a tested preference.

## Apply it
- Derive every inner corner: inner radius = outer radius − padding (24 pt outer and 8 pt padding give a 16 pt inner corner).
- Set the outer radius once and compute the rest: in CSS with max(0px, calc(var(--r): var(--p))), in SwiftUI, ConcentricRectangle (iOS 26 and later) works it out from the container's shape.
- Use a square inner corner when the padding is as big as the radius or bigger.
- When you apply this, name the source in one line, such as circle geometry; Apple SwiftUI documentation, so the person can check it.

## Do not
- Copy the outer radius onto nested elements; the corners swell.
- Claim that people prefer concentric corners; no test shows it.

## Limits
- Geometry, not a user study. No test shows that people prefer concentric corners; the math only guarantees an even gap.
- The formula is exact for ordinary rounded corners (quarter circles) and close, not exact, for continuous corners.
- ConcentricRectangle needs iOS 26 or later; earlier versions need the subtraction by hand.
- Treat this as one input next to the person's own context and data, not as a rule that overrides them.

## Example
Before: A card with 24 pt corners holds an image tile with the same 24 pt corners and 8 pt padding; the gap is 8 pt along the sides and about 11.3 pt in the corners.
After: The tile's corners are 16 pt (24 − 8), so the gap is 8 pt all the way around.

## Source and credit
Apple Developer Documentation. ConcentricRectangle (SwiftUI), iOS 26. developer.apple.com/documentation/swiftui/concentricrectangle
Geometry: a circle inset around the same center keeps its center; its radius shrinks by the inset.
Full note: https://softwarebehavior.com/notes/jz-009
Evidence and where each figure is confirmed: references/evidence.md
Software Behavior Field Notes by Joost van der Zwan · Studio JZ · CC BY 4.0 · softwarebehavior.com. Keep this credit when you share or adapt it.
