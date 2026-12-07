# The Vanishing Thought

A browser-based card illusion created by David Alan Hoag and Quinn Aster.

## Current release

**Version 1.1 — merged into the main branch.**

- **[Run The Vanishing Thought v1.1](https://cigam-mai.github.io/noetica/projects/the-vanishing-thought/the-vanishing-thought-v1.1.html)** — expected GitHub Pages address for the current release; live deployment has not been independently verified.
- [Running the Trick](RUNNING_THE_TRICK.md) — where the files live, how to run the current version, and how to run a local copy.
- [Release notes v1.0](RELEASE_NOTES_v1.0.md) — original release scope and acceptance record.
- [Release notes v1.1](RELEASE_NOTES_v1.1.md) — readable-source update and verification record.

Version 1.1 is the human-readable edition of the accepted v1.0 trick. The HTML, CSS, and JavaScript were reformatted for easier inspection and maintenance. The v1.0 file remains preserved as an untouched baseline. No new trick features or behavior changes were intended.

Both versions run directly in a modern browser; there is no compilation or build step. Keep the adjacent `assets/deck/` directory with either HTML file so its relative image paths resolve.

## Preserved development history

- `prototype-v3.0.html` — accepted development prototype and source baseline for v1.0.
- `prototype-v2.4.html` — preserved December 4, 2026 baseline, before the original deck integration and fire-first refinement.

The release files are intentionally separate so accepted milestones remain available as historical artifacts.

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

## Verification and acceptance

David accepted the v1.0 performance after confirming that the cards gather at the intended downward angle into the flames, are adequately obscured, and all text issues are corrected.

For v1.1, JavaScript syntax validation, CSS/JavaScript token-equivalence checks against v1.0, and a headless Chromium functional test at desktop and mobile viewport sizes all passed. The automated browser test exercised the opening five cards, fire activation, gathering, four-card reveal, closing message, and RESET. It used placeholder GIF responses rather than David's original artwork.

After the v1.1 merge, David confirmed that the trick still performs as it should. This is the manual performance acceptance for the current version. The live GitHub Pages deployment is a separate item and has not been independently verified. See [Release notes v1.1](RELEASE_NOTES_v1.1.md) for the detailed test record.

## Provenance

The card artwork was created by David Alan Hoag in 1999. David expressly granted Quinn Aster permission to use the full-card images, narrow pip images, and card backs as a personal gift for **The Vanishing Thought** and related demonstrations. See `assets/deck/README.md` for the asset inventory and permission details.
