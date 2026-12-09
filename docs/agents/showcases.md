# Showcases and sync parsing

Open this file before changing the sync parsing, a section showcase, or the preview X-ray.

## Sources

| Source | Used for |
|---|---|
| WHATWG `multipage/indices.html` (element, attribute and event handler indices) | element list, short description, categories, parents, children, attributes, interface |
| WHATWG `multipage/obsolete.html` § 16.2 | obsolete elements and the replacement advice |
| WHATWG `multipage/` TOC | section numbers, titles, slugs, order |
| `github.com/mdn/content` (sparse clone) | MDN summary (first paragraph) and example (`interactive-example` fences, else the first `## Examples` subsection) |
| npm `@mdn/browser-compat-data` | deprecated / experimental / standard-track flags, first supported version |
| npm `web-features` | Baseline status, through the feature that lists the element's compat key |

The WHATWG pages omit optional end tags, so the sync splits rows and cells on start tags
rather than parsing a tree.

## Section showcases

- Each standard section page opens with a hand-written demo page that uses every element of
  the section: `src/showcases/<slug>.html`, plus optional `.css` and `.js` (4.1 and 4.2 are
  full documents and keep their CSS inside).
- `src/showcases.ts` fails the build when a standard section has no showcase or a showcase
  skips one of its elements; `src/showcase-document.ts` builds the complete document that
  `vp run validate` checks. Obsolete and proposals have no showcase, by choice.
- `Example.astro` with the `showcase` prop draws a browser-window bar (the tab shows the
  demo's `<title>` and icon), a "Show tags" toggle and the section's elements as chips.
- The preview runs `xrayAgent` (`src/scripts/examples.ts`): it outlines the section's
  elements, labels the one under the pointer, asks the page to open an element's details on
  click, and reports which elements are not drawn (dashed chips). The page sends it commands
  through a `MessagePort` the preview hands over at startup, because the page's
  `postMessage` to the sandboxed frame threw "Illegal invocation" in headless Chromium
  (observed 2026-11-05, cause not isolated).
- `validate` tolerates only the checker's CSS errors on `appearance: base-select` and
  `::picker(select)` (its CSS parser does not know customizable select yet) and still prints
  them.
