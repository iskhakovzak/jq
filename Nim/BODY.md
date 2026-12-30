## Summary

`wrapWords` begins its result with `newLine` when the first word does not fit into the space that is left on the first line:

```nim
import std/wordwrap
echo wrapWords("abcdefgh ij", 5, splitLongWords = false).repr
# devel:   "\nabcdefgh\nij"
# this PR: "abcdefgh\nij"
```

It happens whenever the first word is moved to the next line or split before anything was written, for example:

| call | devel | this PR |
|---|---|---|
| `"abcdefgh ij".wrapWords(5, splitLongWords = false)` | `"\nabcdefgh\nij"` | `"abcdefgh\nij"` |
| `"   abcd ef".wrapWords(5)` | `"\nabcd\nef"` | `"abcd\nef"` |
| `"     abcdefgh".wrapWords(5)` | `"\nabcde\nfgh"` | `"abcde\nfgh"` |
| `"abc".wrapWords(0)` | `"\na\nb\nc"` | `"a\nb\nc"` |

## Root cause

`lib/std/wordwrap.nim` writes `newLine` whenever a word does not fit into `spaceLeft`, in the branch that moves a word to the next line and in the loop that splits a long word. Neither place checks whether anything has been written yet, so a first word that is too long, or that follows leading separators which used up the line, is preceded by a line break.

## Changes

- `lib/std/wordwrap.nim`: write `newLine` only if `result` is not empty (two places).
- `tests/stdlib/twordwrap.nim`: a block with the cases above (except width 0), a custom `newLine`, several long words in a row, and one unchanged neighbouring case (leading separators that leave at least one column are kept).

Leading separators that are followed by a word which does not fit are dropped, as separators at every other line break already are; before, they were dropped as well, but the line break was kept.

## Reproduction

```nim
import std/wordwrap
doAssert "abcdefgh ij".wrapWords(5, splitLongWords = false) == "abcdefgh\nij"
```

fails on devel d2dbaa929.

## Testing

- `tests/stdlib/twordwrap.nim` with the new block fails on devel at the first new assertion and passes with the change on `--mm:orc`, `--mm:refc` and with `nim js -r` (Linux x86_64, node 22).
- `tests/destructor/tnewruntime_strutils.nim` (it also calls `wrapWords`) and the `runnableExamples` of the module (`nim doc lib/std/wordwrap.nim`) pass.
- I compared the old and the new implementation on 60 000 random inputs (ASCII, multi-byte and combining characters, different separators, widths 1..12, both `splitLongWords` values, three `newLine` strings): 50 619 results are identical, 9 381 differ only by the removed leading `newLine`, and there is no other difference. All 20 816 inputs with `splitLongWords = true` and no leading separator are identical (widths 1..12; with `maxLineWidth <= 0` these lose the leading `newLine` too).

Not run: the full testament suite and the other platforms.

## Related issue

None found. #26183 / #26184 and #14579 are different `wrapWords` problems.

I prepared this change and its tests with the help of an AI assistant (Claude).
