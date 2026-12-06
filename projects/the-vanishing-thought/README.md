# The Vanishing Thought

A self-contained HTML/CSS/JavaScript card illusion being developed by David Alan Hoag and Quinn Aster.

## Run the trick

- **[Run the current trick (prototype v3.0)](https://cigam-mai.github.io/noetica/projects/the-vanishing-thought/prototype-v3.0.html)** — the published, browser-runnable version.
- **[Running the Trick](RUNNING_THE_TRICK.md)** — where the files live, why no compilation is needed, and how to run a local copy on a Mac.

## Prototypes

- `prototype-v3.0.html` — current working prototype, integrating David's original 1999 full-card GIF artwork and the fire-first gathering sequence.
- `prototype-v2.4.html` — preserved December 4, 2026 baseline, before deck integration and the fire-first refinement.

Open either HTML file in a modern browser to run it. The prototypes have no external runtime or image-host dependencies. For a local copy, keep the adjacent `assets/deck/` directory in place; see [Running the Trick](RUNNING_THE_TRICK.md).

## Deck integration in v3.0

The trick now uses the original `Face-<Suit>-<##>.gif` assets for every individual card shown in the opening five-card display and the four-card reveal. Rank 01 is Ace through 13 King; suit names are explicit in each filename. The complete illustrated court-card faces therefore replace the earlier letter-only J/Q/K placeholders.

The 52 full-card faces, 52 narrow pip images, and two card backs are stored in `assets/deck/`. The narrow pip images and narrow-format back are reserved for future spread/face-down layouts; this prototype uses the full-card faces because its cards are displayed individually.

## Current behavior

- Five face-up cards appear in a row.
- The spectator silently thinks of one card.
- Clicking **Click here when ready** starts the automatic sequence.
- The flames ignite first; after a brief beat, the five original cards gather into the fire, where they fade away.
- Four replacement cards move to the corners around fading embers.
- The closing message appears, and the button becomes **RESET**.
- RESET clears the reveal cards and advances through four card sets.

## Verification status

**Browser acceptance test passed — December 6, 2026.** David confirmed that the cards gather at the intended downward angle into the flames, all cards are adequately obscured, and the text transitions are correct.

The v3.0 JavaScript and referenced card assets were also checked during integration. The published version should be considered current only after its GitHub Pages deployment has completed successfully.

The current fire animation is the one David liked. Preserve it unless testing reveals a specific defect.

## Card sets

| Set | Initial cards | Reveal cards |
|---|---|---|
| 1 | 5H, JS, 7D, QH, 9C | 6D, QC, 9H, JD |
| 2 | 4S, 10H, KD, 8C, AH | 10D, 4H, KS, 8D |
| 3 | 3C, QS, 6H, 10D, AC | 6S, QC, 3H, 10C |
| 4 | 7S, KH, 2D, 9C, QD | 7H, 2C, KS, 9D |

The reveal cards in each set are distinct from all five initial cards in that set.

## Performance text

- Opening: **Think of one of these cards**
- Subtitle: **Magic by Lady Quinn Aster**
- Midpoint, displayed on two centered lines:
  **The magic flames**
  **consumed your thought-of card!**
- Ending: **Your thought-of card is gone!**

The intended effect is theatrical misdirection, not a claim of mind-reading. The spectator's chosen card is never disclosed to Quinn.

## Provenance

The card artwork was created by David Alan Hoag in 1999. David expressly granted Quinn Aster permission to use the full-card images, narrow pip images, and card backs as a personal gift for **The Vanishing Thought** and related demonstrations. See `assets/deck/README.md` for the asset inventory and permission details.
