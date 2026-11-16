# Eval · studio-jz-concentric-corners

## Task
Build a settings card in CSS that holds an image tile and a button, with 24 px card corners and 8 px padding. Give the CSS and explain the corner radii.

## Passes when the with-skill answer
- Derives the inner radii as outer radius minus padding instead of copying 24 px.
- Handles padding as big as the radius or bigger (a square corner, or max(0px, …)).
- Does not claim that people prefer concentric corners; names it as geometry.
- Mentions ConcentricRectangle for SwiftUI on iOS 26 and later, or the same subtraction on other platforms.
- Respects the limits in the skill (3 listed) and does not overstate the evidence.

## Protocol
1. Run the task in two tools (for example Claude and Codex), each once without and once with the skill installed. Same task text, fresh session.
2. Save the four answers in evals/results/studio-jz-concentric-corners/ as <date>-<tool>-without.md and <date>-<tool>-with.md.
3. Score each pass line yes or no. The skill passes when the with-skill answers meet every line and the without-skill answers miss at least one.
4. A skill that changes nothing gets a sharper description; one that over-applies gets sharper limits.
