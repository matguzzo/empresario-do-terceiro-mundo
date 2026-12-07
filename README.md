# Empresário do Terceiro Mundo · Third World CEO

Single-page website for the film by Mateus Guzzo (Brazil, 2026, 66 min). English, Spanish and Portuguese, switchable on the page (`?lang=en|es|pt`).

- `index.html`: the whole site: copy, styles and scripts. All text lives in the `I` object near the top of the script.
- `assets/fonts/`: Archivo and Rubik (SIL Open Font License), shared with matguzzo.com.
- `press/`: world-premiere and LatinUy 18 laurels (white and black, transparent PNG, per language).
- `og.png`: social preview card.

The look follows the film's poster: cream stock, black condensed capitals, a blue star. The hero holds only the title (per language), logline, laurels, trailer button and newsletter sign-up, around a full-colour still, finely dithered like printed grain. Moving the mouse over the picture cascades a dissolve outward from the cursor into the next still; touch screens advance on their own. `?still=1–9` picks the first frame. The newsletter form needs a subscribe URL in `NEWSLETTER_ACTION`.

Static, no build step, no tracking. Served by GitHub Pages from `main`.
