# Empresário do Terceiro Mundo · Third World CEO

Single-page website for the film by Mateus Guzzo (Brazil, 2026, 66 min). English, Spanish and Portuguese, switchable on the page (`?lang=en|es|pt`).

- `index.html`: the whole site: copy, styles and scripts. All text lives in the `I` object near the top of the script.
- `assets/fonts/`: Archivo (SIL Open Font License), shared with matguzzo.com.
- `press/`: world-premiere and LatinUy 18 laurels (white and black, transparent PNG, per language).
- `og.png`: social preview card.

The look follows the film's poster: cream stock, black condensed capitals, a blue star (Belém flag blue), sections alternating paper and ink. The hero is a full-screen still with the laurels and languages over it and the white title at the bottom (staggered: right, left, centre). Moving the mouse over it opens a ball at the cursor that slowly spreads into the next of 18 stills (about 7 s); touch screens advance on their own. Then the black radio dial; the logline, a link to Idade Mídia and the trailer button; synopsis, trailer, photographs, the premiere (drop a photo at `assets/premiere.jpg` and it appears), sales agent, ending with the credits and the newsletter sign-up (set a subscribe URL in `NEWSLETTER_ACTION`).

Static, no build step, no tracking. Served by GitHub Pages from `main`.
