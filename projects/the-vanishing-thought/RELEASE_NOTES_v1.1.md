# The Vanishing Thought — Version 1.1

**Status:** Readable-source candidate; pull request #16, pending review and browser acceptance.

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
- [ ] Browser-based end-to-end test of the full performance and RESET cycle.
- [ ] Visual check at desktop and narrow/mobile viewport sizes.
- [ ] Review and merge pull request #16.
- [ ] Confirm GitHub Pages deployment and open the published v1.1 URL.

Static syntax and token comparisons establish that the formatting pass did not alter the JavaScript or CSS tokens. They do not replace browser-based runtime and visual acceptance testing.

## Version relationship

- **v1.0** remains the current published baseline.
- **v1.1** is a separately named readable-source copy of v1.0.
- The accepted development prototype and earlier historical baselines remain preserved.

The v1.1 candidate should not be described as a completed release until browser acceptance and publication checks are complete.
