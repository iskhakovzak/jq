# Summary

A numeric `fillOpacity`, `floodOpacity`, `stopOpacity`, `strokeOpacity` or `strokeMiterlimit` in a `style` object gets a `px` unit, and browsers drop the declaration because none of these properties takes a length.
The fix adds these five SVG properties to the unitless list.
Only style objects that pass a number to one of them change; the risk is low, since the old output was invalid CSS.

# Description

```tsx
<path style={{ fillOpacity: 0.5, strokeOpacity: 0.2 }} />
// before: style="fill-opacity:0.5px;stroke-opacity:0.2px"  -> both declarations are dropped
// after:  style="fill-opacity:0.5;stroke-opacity:0.2"
```

`strokeWidth`, `strokeDasharray` and `strokeDashoffset` are left as they are: they are valid with `px`.

Kebab-case keys are not covered: `'fill-opacity': 0.5` still gives `fill-opacity:0.5px`, the same way `'z-index': 5` gives `z-index:5px` today, because the unitless lookup only knows camelCase names. That is a separate change.

Checked in Chromium 159 (`element.style.cssText = 'fill-opacity:0.5px'` leaves `cssText` empty, the unitless form is kept). Not checked in Firefox or Safari.

Tests run: `pnpm vitest run packages/qwik/src/core/shared/utils/styles.unit.ts packages/qwik/src/core/tests/render-styles.spec.tsx packages/qwik/src/core/tests/render-namespace.spec.tsx`, plus prettier and eslint on the touched files. The full unit and e2e suites were not run locally.

<details open><summary><code>packages/qwik/src/core/shared/utils/styles.unit.ts</code></summary><blockquote>
<details open><summary>stringifyStyle</summary><blockquote>
<details open><summary>object values</summary><blockquote>
<details open><summary>regular objects</summary><blockquote>
✓ should stringify object with unitless properties<br>
+ should not add "px" to SVG properties that never take a length: { fillOpacity: 0.5 } gives fill-opacity:0.5
</blockquote></details>
</blockquote></details>
</blockquote></details>
</blockquote></details>

I prepared this change with the help of an AI assistant (Claude).

# Checklist

- [x] My code follows the [developer guidelines of this project](https://github.com/QwikDev/qwik/blob/main/CONTRIBUTING.md)
- [x] I performed a self-review of my own code
- [x] I added a changeset with `pnpm change`
- [x] I added new tests to cover the fix / functionality
