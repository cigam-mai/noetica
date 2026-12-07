# The Vanishing Thought

A browser-based card illusion created by David Alan Hoag and Quinn Aster.

## Current release

**Version 1.0 — main-branch baseline. Version 1.1 is in review.**

- **[Run The Vanishing Thought v1.0](https://cigam-mai.github.io/noetica/projects/the-vanishing-thought/the-vanishing-thought-v1.0.html)** — v1.0 browser page (GitHub Pages deployment status not independently verified here).
- [Running the Trick](RUNNING_THE_TRICK.md) — where the files live, how to run the page, and how to run a local copy.
- [Release notes v1.0](RELEASE_NOTES_v1.0.md) — scope, acceptance record, and version history.
- [Release notes v1.1](RELEASE_NOTES_v1.1.md) — readability-only source update and verification status.

The v1.0 HTML remains the main-branch baseline and is not modified by the v1.1 work. The v1.1 candidate is a separately named, human-readable copy of the v1.0 HTML. It is intended to preserve the same HTML structure, CSS rules, JavaScript statements, card sets, timings, selectors, and runtime behavior. It does not replace v1.0 until reviewed, merged, and visually accepted.

Both versions run directly in a modern browser; there is no compilation or build step. Keep the adjacent `assets/deck/` directory with either HTML file so its relative image paths resolve.

## Preserved development history

- `prototype-v3.0.html` — accepted development prototype and source baseline for v1.0.
- `prototype-v2.4.html` — preserved December 4, 2026 baseline, before the original deck integration and fire-first refinement.

The release file is intentionally separate so the accepted prototype remains available as a historical milestone.

## Deck artwork

The trick uses David's original 1999 full-card GIF artwork for the opening five-card display and four-card reveal. Rank 01 is Ace through 13 King; suit names are explicit in each filename.

The 52 full-card faces, 52 narrow pip images, and two card backs are stored in `assets/deck/`. Narrow pip images and the narrow-format card back are reserved for future spread/face-down layouts; this trick uses full-card faces because its cards are displayed individually.

## Performance

- Five face-up cards appear in a row; the spectator silently thinks of one.
- The flames ignite before the five cards gather into the fire and fade away.
- Four replacement cards move to the corners around fading embers.
- The closing message appears, and RESET clears the reveal cards and advances through four card sets.

| Set | Initial cards | Reveal cards |
|---|---|---|
| 1 | 5H, JS, 7D, QH, 9C | 6D, QC, 9H, JD |
| 2 | 4S, 10H, KD, 8C, AH | 10D, 4H, KS, 8D |
| 3 | 3C, QS, 6H, 10D, AC | 6S, QC, 3H, 10C |
| 4 | 7S, KH, 2D, 9C, QD | 7H, 2C, KS, 9D |

The reveal cards in each set are distinct from all five initial cards in that set.

## Acceptance record

David completed the browser acceptance test on December 6, 2026 for the v1.0 performance. He confirmed that the cards gather at the intended downward angle into the flames, are adequately obscured, and all text issues are corrected.

The v1.1 candidate has passed JavaScript syntax validation, CSS/JavaScript token-equivalence checks against v1.0, and a headless Chromium functional test at desktop and mobile viewport sizes. The browser test exercised the opening five cards, fire activation, gathering, four-card reveal, closing message, and RESET. It used placeholder GIF responses, so inspection of the original card artwork and visual acceptance remain pending. See [Release notes v1.1](RELEASE_NOTES_v1.1.md).

## Provenance

The card artwork was created by David Alan Hoag in 1999. David expressly granted Quinn Aster permission to use the full-card images, narrow pip images, and card backs as a personal gift for **The Vanishing Thought** and related demonstrations. See `assets/deck/README.md` for the asset inventory and permission details.
