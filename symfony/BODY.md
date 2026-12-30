| Q             | A
| ------------- | ---
| Branch?       | 7.4
| Bug fix?      | yes
| New feature?  | no
| Deprecations? | no
| Issues        | -
| License       | MIT

`camel()` splits words with `/[^\pL0-9]++/u`. Combining marks are not letters, so they are deleted as separators (with `u()`, the ones that have no precomposed form), and `pascal()`, `snake()` and `kebab()` inherit it:

| | before | after
| --- | --- | ---
| `u('हिन्दी भाषा')->camel()` | `हनदभष` | `हिन्दीभाषा`
| `u('ọ̀rọ̀ Yorùbá')->snake()` | `ọ_rọ_yorùbá` | `ọ̀rọ̀_yorùbá`
| `u('İstanbul Şehir')->lower()->snake()` | `i_stanbul_şehir` | `i̇stanbul_şehir`

A mark now stays with the letter before it, and the word boundaries of `camel()` and `snake()` look past it. Marks after anything else are still separators, so the variation selector of `❤️` or the keycap of `1️⃣` doesn't end up in the result.

Strings without marks give the same result, except that `snake()` and `kebab()` now also see the boundary after a letter that gets a mark when its case changes, like `İ` (`İ Foo` gives `i̇_foo` instead of `i̇foo`).

Merge-up to 8.3: `camel()` and `provideCamel()` conflict. Keep the 8.3 body of `camel()` and change only its two patterns; keep the rows of both sides in the provider. The String tests pass there with this resolution.

```php
$parts = explode(' ', trim(preg_replace('/\pL\pM*+(*SKIP)(*F)|[^\pL0-9]++/u', ' ', $this->string)));
// ...
if (!preg_match('/^.\pM*+\p{Lu}/u', $parts[0])) {
```
