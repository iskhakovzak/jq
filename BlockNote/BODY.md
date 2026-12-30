# Summary

A heading or a list item without text loses its type when a document is exported to Markdown and parsed again.

| Blocks | `blocksToMarkdownLossy` | `tryParseMarkdownToBlocks` before | after |
| --- | --- | --- | --- |
| heading without text | `# ` (`#` as the last block) | paragraph `#` | heading without text |
| bullet `a`, bullet without text (last block) | `* a`<br>`*` | one bullet `a⏎*` | two bullets |
| check `a`, check without text (last block) | `* [ ] a`<br>`* [ ]` | check `a`, bullet `[ ]` | two check items |

## Rationale

The export writes a block without text as its marker alone, and the end of the export is trimmed, so the last marker has no space after it. The parser only read a heading or a list item when white space and text followed the marker. The same input comes from Markdown written by hand, such as `- [ ]` lines, or from a tool that removes trailing white space.

## Changes

- `markdownToHtml.ts`: an ATX heading can be empty (`#`, `## `); a list marker or a task checkbox can end its line (`*`, `1.`, `- [ ]`); in a list, a line with only a marker starts an item instead of continuing the paragraph of the item before it. Child lines of an item that ends at its marker are read from one column after the marker.
- A line with only a list marker (indented at most three spaces) and no `>` ends a quote and starts a list after it (`> - a⏎-`), as in CommonMark. It was read as text of the quote.
- Tests in `markdownToHtml.test.ts`, round trip cases in `markdown.browser.test.ts`, and CommonMark examples 281, 283, 284 and 285 in `markdownToHtml.commonmark.test.ts`.

## Impact

Only lines that consist of a marker (`#`…`######`, `-`, `*`, `+`, `1.`, `1)`) or a marker and a checkbox are read differently.

Most of this moves the parser towards CommonMark: of its 652 examples 7 change, 4 of them now match (281, 283, 284, 315) and none that matched before breaks. A paragraph outside a list still continues over a line with only a list marker (`text⏎*`), as in CommonMark.

In two places the parser now differs from CommonMark on purpose, because the export writes exactly this:

- A bare `*`, `-`, `+` or `1.` indented as the text of an item (`* Parent⏎  *`) is a nested item without text. CommonMark reads it as text. Other numbers stay text there, so a wrapped line that ends a sentence (`- released in⏎  2026.`) is not turned into a list. The cost is that a nested item without text that starts at another number (`* Parent⏎  5.`) is still read as text.
- `- [ ]` with nothing after it is a check item without text. GFM reads the text `[ ]`.

I also compared the old and the new parser on 23,218 different Markdown files collected from repositories and npm packages: 31 are read differently, all at lines with only a marker.

## Testing

- `vp test --run src/api/parsers/markdown/` in `packages/core`: 230 pass; 16 of the 22 new cases fail without the fix, the other 6 pin what must not change.
- `markdown.browser.test.ts` in local Chromium (`browser-local`): 29 pass; the 5 new round trip cases fail without the fix.
- All Node tests of `packages/core` pass. `vp lint --type-aware` and `vp fmt --check` pass on the touched files.
- Not run: the Docker browser matrix (Firefox, WebKit, mobile).

## Screenshots/Video

Not applicable.

## Checklist

- [x] Code follows the project's coding standards.
- [x] Unit tests covering the new feature have been added.
- [ ] All existing tests pass. (Only the suites listed under Testing were run.)
- [ ] The documentation has been updated to reflect the new feature (no documentation change needed)

## Additional Notes

Related to #3450, which keeps an empty paragraph in the same round trip; this change does not touch paragraphs. I used AI assistance (Claude) to find the bug and prepare the fix and tests.
