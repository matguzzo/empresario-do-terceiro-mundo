# Empresário do Terceiro Mundo · Third World CEO

Single-page website for the film by Mateus Guzzo (Brazil, 2026, 66 min). English, Spanish and Portuguese, switchable on the page (`?lang=en|es|pt`).

- `index.html`: the whole site: copy, styles and scripts. All text lives in the `I` object near the top of the script.
- `assets/fonts/`: Archivo and Rubik (SIL Open Font License), shared with matguzzo.com.
- `press/`: world-premiere and LatinUy 18 laurels (white and black, transparent PNG, per language) and 2:3 posters per language.
- `og.png`: social preview card.

The hero holds only the title (per language), logline, laurels, trailer button and newsletter sign-up. Behind it, nine film stills are colour-dithered (8×8 Bayer, 5 levels per channel) and drawn interlaced after the film’s 60i footage, with two slowly drifting radio rings shimmering through. Moving the mouse over it starts a slow dissolve to the next still; touch screens advance on their own. The newsletter form needs a subscribe URL in `NEWSLETTER_ACTION`. `?still=1–9` picks the first frame.

Posters are the page itself in poster mode: open `index.html?lang=pt&poster` at 1000×1500 and screenshot at 2×.

Static, no build step, no tracking. Served by GitHub Pages from `main`.
