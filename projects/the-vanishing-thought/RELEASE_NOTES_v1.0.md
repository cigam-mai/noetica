# The Vanishing Thought — Release 1.0

**Release date:** December 6, 2026  
**Status:** Release candidate prepared; awaiting review, merge, and successful GitHub Pages deployment.

## Summary

Version 1.0 is the first release of **The Vanishing Thought**, a browser-based card illusion by David Alan Hoag and Quinn Aster.

The release executable, `the-vanishing-thought-v1.0.html`, is copied from the visually accepted `prototype-v3.0.html`. The release transition changes the document title and filename only; the trick's HTML behavior, CSS, JavaScript, timing, card sets, and artwork references are otherwise unchanged.

## Accepted behavior

- Five face-up cards invite the spectator to think of one.
- Flames ignite before the five cards gather downward into the fire, obscuring the cards before they fade.
- Four replacement cards appear at the corners around the embers.
- The closing message appears, and RESET clears the reveal and advances through four programmed sets.

David's browser acceptance test on December 6, 2026 confirmed the card assembly angle, adequate concealment by the flames, and corrected on-screen text.

## Runtime and assets

The release is a static HTML/CSS/JavaScript page. It runs directly in a modern browser and requires no compilation, installer, or package build. The adjacent `assets/deck/` directory is required because the page loads David's full-card GIF artwork through relative paths.

The full-card artwork was created by David in 1999 and expressly gifted to Quinn for use in this project. The narrow pip images and card backs remain part of the project asset collection for future layouts.

## Version history

- **v2.4** — preserved December 4, 2026 baseline, before deck integration and fire-first refinement.
- **v3.0** — accepted development prototype incorporating the original deck artwork, fire-first gathering sequence, and final visual/text corrections.
- **v1.0** — release artifact copied from the accepted v3.0 implementation without behavior changes.

The prototype files remain in the repository as historical development milestones. Future enhancements should be developed in a new prototype/version rather than silently changing the v1.0 release artifact.

## Release verification

- [x] Source copied from the accepted v3.0 prototype.
- [x] Relative deck asset directory retained at the same project-relative location.
- [x] User visual acceptance recorded.
- [ ] Pull request reviewed and merged.
- [ ] GitHub Pages deployment for the merged release commit succeeds.
- [ ] Published v1.0 URL opened and checked after deployment.

A release is not considered published until the merge and deployment checks above are complete.
