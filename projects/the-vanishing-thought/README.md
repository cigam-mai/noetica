# The Vanishing Thought

A self-contained HTML/CSS/JavaScript prototype of a card illusion being developed by David Alan Hoag and Quinn Aster.

## Archived prototype

- `prototype-v2.4.html` — the latest executable prototype from the December 4, 2026 conversation.

Open the HTML file in a modern browser to run it. It has no external runtime or image-host dependencies.

## Current behavior

- Five face-up cards appear in a row.
- The spectator silently thinks of one card.
- Clicking **Click here when ready** starts the automatic sequence.
- Five cards gather into the center, then the flame animation appears.
- Four replacement cards move to the corners around fading embers.
- The closing message appears, and the button becomes **RESET**.
- RESET clears the reveal cards and advances through four card sets.

## Known unfinished work — this is a checkpoint, not the final trick

The archived v2.4 source is the latest executable prototype, but it does not yet include the latest requested refinements:

1. Replace letter-only Jack/Queen/King faces with traditional illustrated court-card artwork.
2. Ignite the flames **before** moving the five original cards, so the flames obscure the cards during the gathering and prevent the top card from remaining visible.
3. Re-test repeated RESET cycles and the complete performance after those changes.

The number cards already use multi-pip arrangements. The current fire animation is the one David liked.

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
- Midpoint: **The Magic Flames consumed your thought-of card!**
- Ending: **Your thought-of card is gone!**

The intended effect is theatrical misdirection, not a claim of mind-reading. The spectator's chosen card is never disclosed to Quinn.

## Provenance

Archived December 4, 2026 as prototype v2.4. This snapshot preserves the working baseline before the court-art and fire-first refinements. It has not been represented as fully tested or final.
