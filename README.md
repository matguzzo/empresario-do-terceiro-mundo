# Empresário do Terceiro Mundo · Third World CEO

Single-page website for the film by Mateus Guzzo (Brazil, 2026, 66 min). Portuguese by default, with English and Spanish (`?lang=pt|en|es`; a visitor’s choice is remembered). A navigation bar slides in once the top image scrolls away.

- `index.html`: the whole site: copy, styles and scripts. All text lives in the `I` object near the top of the script.
- `assets/fonts/`: Archivo (SIL Open Font License), shared with matguzzo.com.
- `press/`: world-premiere and LatinUy 18 laurels (white and black, transparent PNG, per language).
- `og.jpg`: social preview card.

The look follows the film's poster: cream stock, black condensed capitals, a blue star (Belém flag blue), sections alternating paper and ink. The hero is a full-screen still with the laurels and languages over it and the white title at the bottom (grows with the screen up to tablet size, then holds; a compact block, lines staggered right, left, centre). Moving the mouse over it grows a circle from the cursor (about 2.4 s) whose rim is a dithered seam between the current still and the next of 18; touch screens advance on their own. Then: logline with the Idade Mídia link; the radio dial across the full width, opening the synopsis; trailer; photographs (drag or scroll sideways); premiere (photo: `assets/premiere.jpg`); credits; sales agent, press kit and newsletter (set a subscribe URL in `NEWSLETTER_ACTION`); footer.

Google Analytics 4: put the measurement ID in `window.GA_ID` at the top of `index.html`. Consent mode starts with storage denied (no cookies).

Static, no build step. Served by GitHub Pages from `main` through `.github/workflows/static.yml`.
