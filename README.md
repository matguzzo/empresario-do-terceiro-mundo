# Empresário do Terceiro Mundo · Third World CEO

Single-page website for the film by Mateus Guzzo (Brazil, 2026, 66 min). English, Spanish and Portuguese, switchable on the page (`?lang=en|es|pt`).

- `index.html`: the whole site: copy, styles and scripts. All text lives in the `I` object near the top of the script.
- `assets/fonts/`: Archivo (SIL Open Font License), shared with matguzzo.com.
- `press/`: world-premiere and LatinUy 18 laurels (white and black, transparent PNG, per language).
- `og.png`: social preview card.

The look follows the film's poster: cream stock, black condensed capitals, a blue star (Belém flag blue), sections alternating paper and ink. The hero: a full-colour still on top with the laurels and languages over it, then the title (staggered: right, left, centre), logline, trailer button and newsletter. Moving the mouse onto the picture opens a ball at the cursor that slowly spreads into the next still (about 7 s); touch screens advance on their own. `?still=1–9` picks the first frame. The newsletter form needs a subscribe URL in `NEWSLETTER_ACTION`. Credits close the page.

Static, no build step, no tracking. Served by GitHub Pages from `main`.
