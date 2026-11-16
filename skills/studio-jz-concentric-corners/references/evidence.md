# Evidence · JZ-009 Concentric corners

Every claim in the skill, where it is confirmed, and whether it has been checked in the full paper. A skill is released only when every row says yes.

| Claim | Where | Verified in full text | Note |
|---|---|---|---|
| With the same radius inside and out, the gap at the corner diagonal is √2 times the padding (11.3 pt for 8 pt padding), about 41% wider than along the sides, whatever the radius. | Circle geometry; two equal arcs whose centers are offset by the padding on both axes | **no** | Derivation, not a source. Check the arithmetic once. |
| With inner radius = outer radius − padding, both arcs share one center and the gap equals the padding all the way around (24 pt − 8 pt = 16 pt); when the padding is at least the radius, the inner radius is 0. | Circle geometry; a circle inset around the same center keeps its center and loses the inset from its radius | **no** |  |
| Since iOS 26, SwiftUI's ConcentricRectangle matches a shape's corners to its container's corners. | Apple Developer Documentation, SwiftUI ConcentricRectangle | **no** | Confirm the availability (iOS 26) and the wording in Apple's current documentation. |
| The subtraction is exact for quarter-circle corners and close, not exact, for continuous corners. | Geometry; an inset of a continuous-curvature corner is not a smaller copy of it | **no** |  |

## Sources
- Apple Developer Documentation. ConcentricRectangle (SwiftUI), iOS 26. developer.apple.com/documentation/swiftui/concentricrectangle
- Geometry: a circle inset around the same center keeps its center; its radius shrinks by the inset.

## Status
In review: 4 claim(s) still to check in the full paper. Not distributed until then.

Software Behavior Field Notes by Joost van der Zwan · Studio JZ · CC BY 4.0 · softwarebehavior.com
