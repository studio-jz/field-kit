---
name: studio-jz-dark-mode-weight
description: "Use when designing, building or reviewing text and icons in dark mode, dark themes, and type systems with both modes. Applies Kremkow et al. (2014); Palmén et al. (2023): light on dark looks larger, so dark mode text can look bolder; thin it for looks, not reading speed. From Software Behavior Field Notes by Joost van der Zwan (Studio JZ)."
license: CC-BY-4.0
metadata:
  author: Joost van der Zwan, Studio JZ
  source: https://softwarebehavior.com/notes/jz-012
  version: 1.0.0
  status: in-review
---

# Dark mode looks bolder · Software Behavior Field Note JZ-012

## The finding
A light patch on a dark ground looks larger than the same dark patch on a light ground: the irradiation illusion. A 2014 study traced it to how nerve cells early in the visual system respond to light and dark. Two later studies varied the grade (stroke thickness) of text for 459 readers. In dark mode, grade had no detected effect on reading. Light mode was read faster overall. In dark mode, white strokes appear to spread into the black around them, so the letters look a little heavier. This step from patches to letters is reasoning, backed by designers' reports; these studies did not measure it.

## Apply it
- Look for a grade axis (GRAD) in the font file or documentation. If present, lower it in dark mode with font-variation-settings, starting around −50. Widths stay the same, so nothing reflows.
- No grade axis? Lower the weight slightly if the font allows it, such as 500 to 475, and check line breaks.
- Match text and the icons beside it by eye on a real screen.
- When you apply this, name the source in one line, such as Kremkow et al. (2014); Palmén et al. (2023), so the person can check it.

## Do not
- Promise faster reading or better accessibility from thinner text.
- Thin small text until it loses contrast; keep its original weight.
- Give a value without its support (tested, reasoning, vendor guidance or practice), or leave out what was not judged.

## Limits
- The 2014 recordings come from cats, monkeys and people viewing patches and patterns, not letters.
- The reading studies used one typeface, Roboto Flex, at 14 and 16 px. They neither support nor negate grade as a fix for glow, and did not measure how bold text looked.
- The effect varies by screen and text rendering.
- The values −50 and 475 are practice, not science.
- Treat this as one input next to the person's own context and data, not as a rule that overrides them.

## Example
Before: A dark theme reuses weight 500 at grade 0: worth checking, not an error.
After: Dark mode sets "GRAD" −50; the smallest text keeps grade 0.

## Source and credit
Kremkow, J., Jin, J., Komban, S. J., Wang, Y., Lashgari, R., Li, X., Jansen, M., Zaidi, Q. & Alonso, J.-M. (2014). Neuronal nonlinearity explains greater visual spatial resolution for darks than lights. PNAS, 111(8), 3170–3175. https://doi.org/10.1073/pnas.1310442111
Palmén, H., Gilbert, M. & Crossland, D. (2023). How bold can we be? The impact of adjusting font grade on readability in light and dark polarities. CHI ’23. https://doi.org/10.1145/3544548.3581552
Google Fonts. Material Symbols guide, section on grade. developers.google.com/fonts/docs/material_symbols
Full note: https://softwarebehavior.com/notes/jz-012
Evidence and where each figure is confirmed: references/evidence.md
Software Behavior Field Notes by Joost van der Zwan · Studio JZ · CC BY 4.0 · softwarebehavior.com. Keep this credit when you share or adapt it.
