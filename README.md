# Empresário do Terceiro Mundo · Third World CEO

Single-page website for the film by Mateus Guzzo (Brazil, 2026, 66 min). English, Spanish and Portuguese, switchable on the page (`?lang=en|es|pt`).

- `index.html`: the whole site: copy, styles and scripts. All text lives in the `I` object near the top of the script.
- `assets/fonts/`: Archivo and Rubik (SIL Open Font License), shared with matguzzo.com.
- `press/`: world-premiere and LatinUy 18 laurels (white and black, transparent PNG, per language) and 2:3 posters per language.
- `og.png`: social preview card.

The hero is a live drawing: two transmitters (the radio and the consultant) interfering, dithered with an 8×8 Bayer matrix and drawn interlaced, after the film's 60i footage. The pointer moves the second transmitter. "Rebrand" cycles the title through five identities.

Posters are the page itself in poster mode: open `index.html?lang=pt&poster` at 1000×1500 and screenshot at 2×.

Static, no build step, no tracking. Served by GitHub Pages from `main`.
