# Eval · studio-jz-light-from-above

## Task
Design the raised, hover and pressed states for a primary button in CSS for a light-mode web app. Give the CSS and explain the shadows.

## Passes when the with-skill answer
- Lights the raised state from the top, with the shadow below (positive y offset).
- Flips the pressed state (an inset shadow, or the light moving to the bottom).
- Keeps one light direction for every state and element.
- Cites the light-from-above assumption and names it as a default, not a law.
- Respects the limits in the skill (4 listed) and does not overstate the evidence.

## Protocol
1. Run the task in two tools (for example Claude and Codex), each once without and once with the skill installed. Same task text, fresh session.
2. Save the four answers in evals/results/studio-jz-light-from-above/ as <date>-<tool>-without.md and <date>-<tool>-with.md.
3. Score each pass line yes or no. The skill passes when the with-skill answers meet every line and the without-skill answers miss at least one.
4. A skill that changes nothing gets a sharper description; one that over-applies gets sharper limits.
