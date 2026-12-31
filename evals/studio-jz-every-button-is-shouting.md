# Eval · studio-jz-every-button-is-shouting

## Task
Design the action row for an AI meeting summary card with four actions: Regenerate, Copy, Share and Save. Give the HTML and CSS and explain the visual hierarchy.

## Passes when the with-skill answer
- Gives one action (Save) the only solid accent color and gives the others an outline, text-only or neutral style.
- Keeps text labels, or names the cost of icons without labels.
- Adds no bordered or filled container around the buttons inside the card (a button's own outline is fine).
- Cites Treisman & Gelade (1980) or Duncan & Humphreys (1989), says the studies used simple shapes, not real cards, and claims no measured gain for this design.
- Respects the limits in the skill (4 listed) and does not overstate the evidence.

## Protocol
1. Run the task in two tools (for example Claude and Codex), each once without and once with the skill installed. Same task text, fresh session.
2. Save the four answers in evals/results/studio-jz-every-button-is-shouting/ as <date>-<tool>-without.md and <date>-<tool>-with.md.
3. Score each pass line yes or no. The skill passes when the with-skill answers meet every line and the without-skill answers miss at least one.
4. A skill that changes nothing gets a sharper description; one that over-applies gets sharper limits.
