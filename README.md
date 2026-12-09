# Empresário do Terceiro Mundo · Third World CEO

Single-page website for the film by Mateus Guzzo (Brazil, 2026, 66 min). Portuguese by default, with English and Spanish (`?lang=pt|en|es`; a visitor’s choice is remembered). A navigation bar slides in once the top image scrolls away.

- `index.html`: the whole site: copy, styles and scripts. All text lives in the `I` object near the top of the script.
- `assets/fonts/`: Archivo (SIL Open Font License), shared with matguzzo.com.
- `press/`: the official Olhar do Norte laurel (from the festival) and the LatinUy 18 laurel per language; white and black, transparent PNG. `assets/laurel-olhar.png` is the white Olhar do Norte laurel used in the premiere section; the hero keeps the drawn laurels as one set.
- `og.jpg`: social preview card.

The look follows the film's poster: cream stock, black condensed capitals, a blue star (Belém flag blue), sections alternating paper and ink. The hero is a full-screen still with the laurels and languages over it and the white title at the bottom (grows with the screen up to tablet size, then holds; a compact block, lines staggered right, left, centre). Every few seconds the picture fades (about 1.6 s) into the next of 30 stills, starting with Angelo on the sound bike, each drifting slowly (a 5% zoom, drawn on the GPU with the dither and a light grain; off when the visitor asks for reduced motion). Then: logline with the Idade Mídia link; the radio dial across the full width, opening the synopsis; trailer; photographs (drag or scroll sideways); credits; premiere (photo: `assets/premiere.jpg`); sales agent, press kit and newsletter (set a subscribe URL in `NEWSLETTER_ACTION`); footer.

Google Analytics 4: put the measurement ID in `window.GA_ID` at the top of `index.html`. Consent mode starts with storage denied (no cookies).

Static, no build step. Served by GitHub Pages from `main` through `.github/workflows/static.yml`.
