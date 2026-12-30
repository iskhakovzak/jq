- [x] I have followed (at least) the [PR section of the contributing guide](https://github.com/mui/material-ui/blob/HEAD/CONTRIBUTING.md#sending-a-pull-request).

## Summary

When the image of an `Avatar` fails to load, the fallback shows the first letter of `alt`. If that letter is stored as several code points, the avatar shows a different letter or half a character:

| `alt` starts with | before | after |
| :-- | :-- | :-- |
| `Й` decomposed (`И` + U+0306), as in `"Йорген".normalize('NFD')` | `И`, another letter | `Й` |
| `한` decomposed (U+1112 U+1161 U+11AB) | `ᄒ`, the first jamo only | `한` |
| `🇺🇿` | `🇺`, a lone regional indicator | `🇺🇿` |
| `👍🏽` | `👍`, skin tone lost | `👍🏽` |
| `👩‍💻` | `👩` | `👩‍💻` |

## Root cause

`Avatar.js` takes the first code point of the text, `[...alt][0]`. A letter followed by a combining mark, a decomposed Hangul syllable, a flag and an emoji with a skin tone or a zero width joiner are one character for the reader but several code points.

## Changes

- `packages/mui-material/src/Avatar/Avatar.js`: take the first grapheme cluster with `Intl.Segmenter`, using one lazily created instance for the module.
- `Intl.Segmenter` is missing in Firefox 121–124, which are still in `.browserslistrc`, so it is feature-detected the same way as `Intl.NumberFormat` in `locale/utils/buildFormatNumber.ts`. Those browsers keep the first code point.
- No prop, type or docs change. The docs sentence "the first letter of the `alt` text" still holds.
- The fallback text is only rendered after the image has failed on the client, so server rendering and hydration are not affected.

## Reproduction

```jsx
<Avatar src="/broken.png" alt={'Йорген'.normalize('NFD')} />
```

The avatar shows `И` instead of `Й`. With `alt="🇺🇿 Uzbekistan"` it shows `🇺` instead of the flag.

## Testing

- Added 4 cases to `Avatar.test.js` next to the test from #49862 (flag, skin tone, zero width joiner sequence, letter with a combining mark) and one test for browsers without `Intl.Segmenter`.
- `TZ=UTC TEST_SCOPE=node pnpm exec vitest --run packages/mui-material/src/Avatar/Avatar.test.js`
  - without the source change: 4 failed | 48 passed | 5 skipped, for example `to have text 'Й', but the text was 'И'` and `to have text '🇺🇿', but the text was '🇺'`;
  - with it: 52 passed | 5 skipped. The existing BMP and non-BMP tests are unchanged.
- With the feature check removed, the test for browsers without `Intl.Segmenter` fails, so that path is covered.
- `Avatar/`, `AvatarGroup/`, `ListItemAvatar/`, `CardHeader/` and `Chip/Chip.test.js`: 231 passed | 25 skipped.
- `prettier --check` and `eslint --report-unused-disable-directives --max-warnings 0` on the two touched files: clean.
- The decomposed Hangul row of the table was checked in the component locally; it is not one of the added tests.
- Not run locally: the browser test projects (Chromium, Firefox, WebKit) and the full unit suite, `pnpm typescript` (no TypeScript file changed), `pnpm proptypes && pnpm docs:api` (no API change).
- Bundle size: not measured with the repository's size tooling. Minifying only `Avatar.js` with esbuild before and after gives +124 B minified and +61 B gzipped.

## Related issue

No open issue. #49862 (merged) fixed the surrogate-pair case, and its description named this as a remaining limitation: "ZWJ emoji and flags still only get their first emoji, that would need `Intl.Segmenter`". The helper sits right below `useLoaded`, which open PR #50283 also edits, so whichever lands second may need a rebase.

I prepared this change and its tests with the help of an AI coding assistant (Claude).
