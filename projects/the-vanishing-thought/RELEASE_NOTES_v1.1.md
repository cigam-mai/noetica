# The Vanishing Thought — Version 1.1

**Status:** Merged into `main` in pull request #16. David has confirmed that the trick still performs as it should. GitHub Pages deployment has not been independently verified.

## Purpose

Version 1.1 introduces a human-readable layout for the HTML, CSS, and JavaScript. It makes the implementation easier to inspect, maintain, and modify.

## Scope

- Reformat the HTML into a consistently indented document structure.
- Expand CSS rules and declarations across readable lines.
- Expand JavaScript statements and blocks into readable, consistently indented code.
- Preserve the v1.0 release file as an untouched baseline.
- Preserve all card sets, timing values, selectors, strings, animation declarations, and control flow.

No new trick features, visual redesign, card artwork changes, or behavior changes were intended in this version.

## Verification

- [x] Separate v1.1 HTML file created; v1.0 remains unchanged.
- [x] JavaScript parses successfully in the available JavaScript engine.
- [x] JavaScript token sequence matches v1.0 when whitespace and comments are ignored.
- [x] CSS token sequence matches v1.0 when whitespace and comments are ignored.
- [x] Required HTML element IDs are present and unique.
- [x] Headless Chromium functional test completed at desktop (1440 × 900) and mobile (390 × 844) viewport sizes.
- [x] David confirmed that the v1.1 trick still performs as it should.
- [x] Pull request #16 merged into `main`.
- [ ] Independently confirm GitHub Pages deployment and open the published v1.1 URL.

### Browser test details

The headless Chromium test exercised the opening state (five cards), button activation, fire activation, five-card gathering, four-card replacement reveal, ember/message transition, final message, and RESET returning to the five-card opening state. Both viewport runs completed without JavaScript page errors.

For this isolated automated browser test, the deck image requests were answered with 1 × 1 placeholder GIFs. This verifies that the page's interaction sequence runs, but does **not** verify the appearance or loading of David's actual deck artwork. David's subsequent manual confirmation that the trick still performs as it should supplies the performance acceptance for v1.1.

### Source comparison

The JavaScript and CSS token sequences in v1.1 match v1.0 when whitespace and comments are ignored. The JavaScript also passes a syntax check. These checks establish that the readability pass did not change the executable JavaScript/CSS tokens; they do not replace browser acceptance.

## Version relationship

- **v1.0** remains preserved as the original release baseline.
- **v1.1** is the current release on the `main` branch and the readable-source edition of v1.0.
- Pull request [#16](https://github.com/cigam-mai/noetica/pull/16) was merged on December 7, 2026.
- The accepted development prototype and earlier historical baselines remain preserved.

The v1.1 source and documentation are committed to the repository. The public GitHub Pages deployment should be considered confirmed only after its deployment status is checked and the published page is opened successfully.
