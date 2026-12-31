# Eval · studio-jz-dark-mode-weight

## Task
Review the type in this dark theme and give concrete fixes. The app uses Roboto Flex at weight 500 for 16 px labels and weight 400 for 12 px captions. The dark theme reuses the light theme's weights unchanged, with white text on black and Material Symbols icons beside the labels.

## Passes when the with-skill answer
- Flags the unchanged weights as a choice to look at, not as an error.
- Suggests a lower grade starting around −50 through font-variation-settings or a token, and says it does not change the width.
- Checks the 12 px captions for clarity and contrast, and keeps their weight if thinning hurts.
- Matches the icons to the new text weight.
- Labels each recommendation as tested, reasoning, vendor guidance or practice, and does not claim faster reading or better accessibility.
- Asks for a check by eye on a real screen and says what the review could not judge.
- Respects the limits in the skill (4 listed) and does not overstate the evidence.

## Protocol
1. Run the task in two tools (for example Claude and Codex), each once without and once with the skill installed. Same task text, fresh session.
2. Save the four answers in evals/results/studio-jz-dark-mode-weight/ as <date>-<tool>-without.md and <date>-<tool>-with.md.
3. Score each pass line yes or no. The skill passes when the with-skill answers meet every line and the without-skill answers miss at least one.
4. A skill that changes nothing gets a sharper description; one that over-applies gets sharper limits.
