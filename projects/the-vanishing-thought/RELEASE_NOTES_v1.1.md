# The Vanishing Thought — Version 1.1

**Status:** Readable-source candidate; pull request #16, pending visual acceptance, review, and publication.

## Purpose

Version 1.1 introduces a human-readable layout for the HTML, CSS, and JavaScript. It is intended to make the implementation easier to inspect, maintain, and modify.

## Scope

- Reformat the HTML into a consistently indented document structure.
- Expand CSS rules and declarations across readable lines.
- Expand JavaScript statements and blocks into readable, consistently indented code.
- Preserve the v1.0 release file as an untouched baseline.
- Preserve all card sets, timing values, selectors, strings, animation declarations, and control flow.

No new trick features, visual redesign, card artwork changes, or behavior changes are intended in this version.

## Verification

- [x] Separate v1.1 HTML file created; v1.0 remains unchanged.
- [x] JavaScript parses successfully in the available JavaScript engine.
- [x] JavaScript token sequence matches v1.0 when whitespace and comments are ignored.
- [x] CSS token sequence matches v1.0 when whitespace and comments are ignored.
- [x] Required HTML element IDs are present and unique.
- [x] Headless Chromium functional test completed at desktop (1440 × 900) and mobile (390 × 844) viewport sizes.
- [ ] Visual acceptance with David's original card artwork at desktop and narrow/mobile viewport sizes.
- [ ] Review and merge pull request #16.
- [ ] Confirm GitHub Pages deployment and open the published v1.1 URL.

### Browser test details

The headless Chromium test exercised the opening state (five cards), button activation, fire activation, five-card gathering, four-card replacement reveal, ember/message transition, final message, and RESET returning to the five-card opening state. Both viewport runs completed without JavaScript page errors.

For this isolated browser test, the deck image requests were answered with 1 × 1 placeholder GIFs. This verifies that the page's image elements load and the interaction sequence runs, but it does **not** verify the appearance or loading of David's actual deck artwork. The real-artwork visual check remains a manual acceptance step.

### Source comparison

The JavaScript and CSS token sequences in v1.1 match v1.0 when whitespace and comments are ignored. The JavaScript also passes a syntax check. These checks establish that the readability pass did not change the executable JavaScript/CSS tokens; they do not replace visual acceptance.

## Version relationship

- **v1.0** remains the main-branch baseline; the GitHub Pages deployment status was not independently verified during this test.
- **v1.1** is a separately named readable-source copy of v1.0.
- The accepted development prototype and earlier historical baselines remain preserved.

The v1.1 candidate should not be described as a completed release until visual acceptance and publication checks are complete.
